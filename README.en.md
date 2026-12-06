# LINUX EXPLODE

Hardware diagnostics and benchmarks for Linux, written in **Avalonia 11 + .NET 10**, distributed exclusively as a **Flatpak**. All hardware information is read directly from `/proc`, `/sys` and DMI — no WMI, no registry, no root required for core features.

[![status](https://img.shields.io/badge/status-functional-9BE8A8)](https://github.com/nbtech-prox/LinuxExplode)
[![CI](https://github.com/nbtech-prox/LinuxExplode/actions/workflows/ci.yml/badge.svg)](https://github.com/nbtech-prox/LinuxExplode/actions/workflows/ci.yml)

The evolution plan (what comes next, per version) is in **[ROADMAP.md](ROADMAP.md)**.
The user guide, page by page in plain language, is in the **[wiki](../../wiki)**.

## Download and update

Latest version: **[v0.20.18](https://github.com/nbtech-prox/LinuxExplode/releases/latest)** — build warnings cleaned up, .NET SDK 10.0.403 pinned via `global.json`, app version bumped to 0.20.18.

### Via the software manager (recommended)

The project publishes a **Flatpak repository** at `https://nbtech-prox.github.io/LinuxExplode/`. Add it once and updates appear in your software manager:

```bash
curl -fsSLO https://nbtech-prox.github.io/LinuxExplode/linux-explode-release.gpg
flatpak remote-add --user --gpg-import=linux-explode-release.gpg \
  linuxexplode https://nbtech-prox.github.io/LinuxExplode/
flatpak install --user linuxexplode pt.linuxexplode.LinuxExplode
flatpak update --user
```

The repository is **GPG signed**: the `summary` and commits are signed, and Flatpak refuses an update with an invalid signature. The release key is `Linux Explode Releases <nbtech-prox@users.noreply.github.com>`, ed25519, fingerprint `81F5CFA1CE36B58DD8C4308424CD0B309D2F80AC`; the public key is at `docs/linux-explode-release.gpg` (and on the gh-pages site).

**If you installed before 0.20.13** (with `--no-gpg-verify`), you can start verifying without reinstalling:

```bash
curl -fsSLO https://nbtech-prox.github.io/LinuxExplode/linux-explode-release.gpg
flatpak remote-modify --user --gpg-import=linux-explode-release.gpg linuxexplode
flatpak remote-modify --user --gpg-verify linuxexplode
flatpak update --user
```

### Via files

| File | Purpose |
|------|---------|
| `linux-explode.flatpak` (33 MB) | Flatpak x86_64 — `flatpak install --user linux-explode.flatpak` |
| `linux-explode-aarch64.flatpak` (29 MB) | Flatpak ARM64 (needs the aarch64 runtime) |
| `SHA256SUMS` | `sha256sum -c SHA256SUMS` |

Distribution is **Flatpak only**: no standalone installer, no `.tar.gz`. The runtime ships glibc, ICU and the Vulkan loader, so the same package runs on any distro — on x86_64 and aarch64.

A bundle installed this way is tied to a local origin **without URL** — the software manager may announce an update that fails. To update that way, use the repository above.

Versions rise **by 2** on the last number: 0.20.1 → 0.20.3 → 0.20.5 …

## What it does

| Module | What it shows | Source |
|--------|---------------|--------|
| **System** | distro, kernel, architecture, machine, motherboard, BIOS, CPU (cores/threads/frequencies/L3 cache), RAM and modules (manufacturer, part number, speed), GPUs and **suspend/resume test** | `/etc/os-release`, `/proc/cpuinfo`, `/proc/meminfo`, `/sys/class/dmi/id`, `/sys/class/drm`, `/sys/bus/nvmem` (SPD) |
| **Sensors** | temperature, fans, power, voltage, current and frequency, live (1 s), with type filter — in the **Frequency** filter CPU cores come first and GPU after; in the **Power** filter it opens with the **PC Consumption** card (RAPL + GPUs) before the hwmon list | `/sys/class/hwmon`, `/sys/devices/system/cpu`, `/sys/class/powercap` (RAPL) |
| **Disks** | model, size, SSD/HDD, partitions with usage, temperature, S.M.A.R.T. health and **short/long self-test with progress and history** | `/sys/block`, `/proc/mounts`, `smartctl`, `smartctl -t` |
| **Benchmark** | CPU score (deterministic path tracer 960×540, 1024 spp), GPU score (same path tracer in Vulkan compute shader 1280×720), RAM bandwidth and latency, **block-size latency curve**, **real-world task (decompress + compile)**, **local ranking with median of 3 runs**, sequential and 4K disk | CPU from the process itself, GPU via Vulkan + embedded SPIR-V, `O_DIRECT`, .NET `gzip` and system `cc` |
| **Devices** | PCI Express links (generation, width in use vs max, theoretical useful bandwidth), USB (what's connected, negotiated speed, classes, driver, power) and audio (cards, PCM streams, period/buffer latency and PipeWire xruns) | `/sys/bus/pci/devices`, `/sys/bus/usb/devices`, `/proc/asound`, `pw-top`, `pw-metadata` |
| **Network** | TCP latency (router and internet), jitter, loss, DNS, download/upload and **real throughput client/server** between two PCs with the app | sockets + Cloudflare; own TCP for real throughput |
| **Report** | a self-contained HTML with system, sensors, disks, benchmark ranking, last stress/cycles/VRAM and last recorded session (with graphs), or JSON for automation | `/sys`, `/proc`, DMI and stored measurements |

### Frequency — in the Sensors Frequency tab (cores first, GPU after)

Individual per-core frequency lives **only** on the **Sensors** page, in the **Frequency** button — there is no frequency panel on the System page. Order is fixed:

1. **CPU — frequency per core** (first card): one line per physical core, with values for each thread (`Core 0 → T0 5.50 GHz · T8 0.61 GHz`) and a note with cores/threads, driver/governor and min/avg/peak/turbo.
2. **GPU** (after): frequency sensors exposed by hwmon per card — `sclk` on core and `mclk` on memory, with PCI address in the title.

The page updates every second while visible. **Sensors** hides zero readings (clock gating), so an idle GPU may show only `mclk`; to see core and memory simultaneously, with maximums, use `LinuxExplode --cli freq` or the report.

CPU sources, in order: `cpufreq/scaling_cur_freq` → `cpuinfo_cur_freq` → `cpuinfo_avg_freq` → `cpu MHz` from `/proc/cpuinfo`. Limits from `cpuinfo_min_freq`/`cpuinfo_max_freq`. The physical core comes from `topology/core_id` + `physical_package_id` (with `/proc/cpuinfo` as fallback).

GPU sources: `amdgpu` publishes `hwmon/freq1_input` (sclk) and `freq2_input` (mclk) in Hz and the `pp_dpm_sclk`/`pp_dpm_mclk` tables (the line with `*` is the active level). On CLI and in the report, maximums come from the `pp_dpm` table (e.g. 2855 MHz core, 1000 MHz memory on RX 6700 XT) and the idle value is stated as such. Intel uses `gt_cur_freq_mhz`/`gt_max_freq_mhz`. NVIDIA does not publish clocks in sysfs — in that case it says there is no reading, it does not invent one.

Without any of these sources — common on ARM without a scaling driver and in VMs — the section displays `—` and explains why, instead of inventing values.

### Measured consumption (CPU + GPUs) — in the Sensors Power tab

The **Power** button on the Sensors page opens with the **Measured consumption — CPU (socket) and GPUs** card, updated every second, before the list of sensors exposed by hwmon. It measures what the sensors can measure — the CPU socket and the GPUs — and notes that **it is not** the wall socket consumption:

```
MEASURED CONSUMPTION — CPU (SOCKET) AND GPUS
CPU — socket (RAPL)                            23.5 W
CPU — cores (RAPL)                             1.7 W
...
```

Languages: interface, documentation and notes in **Portuguese (pt-PT)**, Spanish and English. The app always opens in Portuguese until you choose another language in the sidebar selector.

No telemetry, no accounts, nothing leaves your machine.
