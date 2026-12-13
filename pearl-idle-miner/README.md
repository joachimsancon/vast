# pearl-idle-miner

Mine **Pearl (PRL)** with [SRBMiner-Multi](https://github.com/doktor83/SRBMiner-Multi) on a
**Vast.ai host only while its GPUs are idle** – and get out of the way instantly when a renter
(or one of Vast's own tests) starts a container.

- Starts mining after the host has been completely idle for 20 s (no containers, no other GPU processes)
- Watches Docker events: any `docker create/start` **kills the miner and resets GPU clocks in ~0.3 s**,
  before the renter's container uses the GPU
- Locks GPU core/memory clocks **only while its own miner runs** – renters always get a stock GPU
- Multi-GPU aware (one SRBMiner per GPU); default `MODE=all` only mines when *all* GPUs are idle
- Always runs the **latest SRBMiner** release from GitHub, verified against GitHub's SHA256 digest
- Runs the miner as an unprivileged user; logs per GPU in `/var/log/srbminer-gpuN.log`
- Stops all mining if a GPU falls off the bus or the GPU numbering changes (so it can never start on a renter's card)

## Why not Vast's built-in "default job" (idle job)?
It works, but while a default job runs, **the machine disappeared from the "available" search in the
Vast console** in our tests (it still showed as rentable in the API). That costs rentals. Running the
miner on the host keeps the machine looking completely idle. Vast skips its periodic bandwidth test while
a default job runs; with this script the tests still run – the miner simply stops for them.

## Install
```bash
git clone https://github.com/joachimsancon/vast.git
cd vast/pearl-idle-miner
sudo ./install.sh
sudo nano /etc/pearl-idle-miner.conf      # set WALLET (and clocks)
sudo systemctl enable --now pearl-idle-miner
```
Requirements: Linux host with NVIDIA driver (`nvidia-smi`), Docker, `curl`, `sha256sum`, systemd, `lspci` (pciutils, for the GPU health check).
For `MODE=pergpu`: cgroup v2 and `bpftool` (Ubuntu: `linux-tools-common` + `linux-tools-$(uname -r)`) – without them the script falls
back to the env index, which can be wrong.
Tested on Ubuntu 22.04/24.04 Vast hosts.

## Logs
```bash
tail -F /var/log/srbminer-gpu0.log          # miner console (use -F, the file is recreated on restart)
journalctl -t pearl-idle-miner -f           # start/stop events and reasons
```

## Tuning (locked clocks, memory at 810 MHz, SRBMiner 3.8.9–3.9.5, PearlHash)
Efficiency matters more than raw hashrate when electricity costs money. Measured on our hosts
(short clock sweeps per card, plus 7-day averages for the clocks we run in production):

| GPU | Core clock | Power | Hashrate | TH/W | Source |
|---|---|---|---|---|---|
| RTX 4070 Ti Super | 2100 MHz | 106 W | 141 TH/s | **1.33** | 7-day average |
| RTX 5060 Ti | 2100 MHz | 61 W | 77 TH/s | 1.25 | sweep (7-day avg: 66 W) |
| RTX 5060 Ti | 1800 MHz | 46 W | 66 TH/s | 1.43 | sweep |
| RTX 5060 Ti | 1500 MHz | 32 W | 55 TH/s | **1.69** | sweep |
| RTX 5060 Ti | 1200 MHz | 25 W | 43 TH/s | 1.69 | sweep |
| RTX 4060 Ti | 2300 MHz | 81 W | 80 TH/s | 0.99 | sweep |
| RTX 4060 Ti | 2100 MHz | 63 W | 73 TH/s | 1.16 | 7-day average |
| RTX 4060 Ti | 1800 MHz | 54 W | 62 TH/s | **1.15** | sweep |
| RTX 3060 | 1600 MHz | 85 W | 46 TH/s | 0.54 | sweep |
| RTX 3060 | 1100 MHz | 45 W | 31 TH/s | 0.70 | sweep |
| RTX 3060 | 900 MHz | 37 W | 26 TH/s | **0.70** | 7-day average |

Best TH/W is not the same as best profit: the GPU draws some power anyway and earnings scale with
hashrate. At $0.22/kWh a 5060 Ti nets about $0.85/day at 2100 MHz versus $0.68/day at 1500 MHz, so
we run 2100. Pick the lower clocks if your electricity is expensive.

Notes: on RTX 50-series the memory clock lock made no measurable power difference. GTX 10/16-series
are not worth it for Pearl. Change `LGC`/`LMC` in the config – it is picked up live.

## Real-world results (7 days, 5–12 Dec 2026)
Averages from the SRBMiner logs on 22 hosts, 30 GPUs, 1880 GPU-hours mined (idle GPUs only, SRBMiner 3.9.x,
3060 locked at 900 MHz, the rest at 2100 MHz). Earnings use the pool rate at the time, 0.0149 $/TH/day –
it moves with price and difficulty, so treat the dollar columns as an estimate.

| GPU | Hashrate | Power mining | Power idle | TH/W | Extra kWh/day | Earned $/day (24 h) |
|---|---|---|---|---|---|---|
| RTX 4070 Ti Super | 141 TH/s | 106 W | 15 W | **1.33** | 2.19 | 2.10 |
| RTX 5060 Ti | 77 TH/s | 66 W | 6 W | 1.16 | 1.43 | 1.14 |
| RTX 4060 Ti | 73 TH/s | 63 W | 7 W | 1.16 | 1.33 | 1.08 |
| RTX 3060 | 26 TH/s | 37 W | 16 W | 0.70 | 0.49 | 0.39 |

"Extra kWh" is mining power minus what the idle GPU draws anyway, so it is the real cost of mining.
Net per GPU per day = earned − extra kWh × your price. Break-even electricity price at this pool rate:
about **$0.96/kWh** for the 4070 Ti Super, **$0.80/kWh** for 4060 Ti / 5060 Ti and the 3060.
At $0.22/kWh (our marginal price in December) the fleet netted about $4.80/day, roughly 74 % of gross.

## How it decides a GPU is busy
Vast starts every rental container with the NVIDIA runtime and `NVIDIA_VISIBLE_DEVICES` set to a GPU
index – but **that index does not always match the physical GPU**. On two 2-GPU hosts a container with
`NVIDIA_VISIBLE_DEVICES=1` was really on the GPU that `nvidia-smi` calls 0 (Vast's own occupancy view
agreed with the physical card, not with the env). An idle renter uses no VRAM, so nothing else shows it.

The reliable source is the container's **cgroup v2 device filter**: the eBPF program Docker attaches
lists exactly which `/dev/nvidiaN` (char major 195, minor N) the container may open. The script reads it
with `bpftool cgroup list` + `bpftool prog dump xlated` and maps minor N to a GPU via
`/proc/driver/nvidia/gpus/*/information` (Device Minor + PCI bus id). Only the host side is read –
nothing is run inside the renter's container.

A GPU counts as **busy** if any of these is true:
1. A running/paused/restarting container may open it according to its cgroup device filter.
2. Fallback when that cannot be decided (container only "created", no `bpftool`, a rule allowing all
   GPUs …): the container has it in `NVIDIA_VISIBLE_DEVICES` (index or UUID); `all`, empty or unknown
   values mark **every** GPU busy, and so do two containers claiming the same index.
3. There are as many GPU containers as GPUs – then **every** GPU is busy.
4. A process other than SRBMiner uses it (`nvidia-smi --query-compute-apps`, matched by PCI bus id).
5. More than `VRAM_BUSY_MIB` (default 100) MiB of its memory is in use while our miner is not running on it.

Extra safety:
- **GPU health check** before every round: if a card has fallen off the bus (Xid 79), `nvidia-smi` fails,
  the number of healthy GPUs differs from the NVIDIA cards on the PCI bus, or the index -> PCI bus mapping
  has changed since start, all miners are stopped and nothing starts until every card is back. CUDA only
  sees healthy cards, so `--gpu-id N` would otherwise point at a different physical GPU – possibly the
  renter's. This happened on one of our hosts before the check existed.
- **Any** `docker create/start` still kills **all** miners and resets **all** clocks immediately,
  also in `MODE=pergpu`. Idle GPUs are only restarted after `IDLE_SEC` seconds without new events –
  except right after one of Vast's own test containers (`vastai/test*`) is destroyed: then they restart
  immediately. Vast runs its bandwidth test up to ~13 times an hour on an idle machine (~5 s each);
  this cut the downtime per test from ~22 s to ~7 s.
- SRBMiner runs with `CUDA_DEVICE_ORDER=PCI_BUS_ID`, so `--gpu-id N` is the same GPU as `nvidia-smi -i N`
  (CUDA's default ordering is "fastest first" and can differ from nvidia-smi).
- A guard checks every 2 s which GPU each SRBMiner process is actually running on (by PCI bus id).
  If one is on a GPU it was not started on, or on a busy GPU, all miners are stopped and it is logged.

Nothing else from the renter's container is read (only `NVIDIA_VISIBLE_DEVICES` and its cgroup device filter).

`MODE=pergpu` (mine on the idle GPU of a partly rented host) now runs on 17 hosts. It is still not the
default – test it on one host and watch `journalctl -t pearl-idle-miner` before rolling it out.

## Disclaimer
Use at your own risk. Check the terms of service of your marketplace before mining on hosted hardware.
The miner is stopped on every container start, but you are responsible for your hosts and renters.
SRBMiner-Multi includes a developer fee set by its author.

License: MIT.
