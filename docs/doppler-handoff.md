# Echo 1st Gen (`SK705DI` / `doppler`) — Project Handoff & Continuation Log

Use this file to pick up the project seamlessly on any machine after cloning `https://github.com/nor24o/techo5_fork.git`.

## Quick Summary of Where We Are (2026-12-20)

1. **Repo & Fork Setup:**
   - Forked `HuskerMinion/techo5` → `nor24o/techo5_fork`.
   - Note: `techo5` holds the shared Go daemon (`echod/`, built with `GOARCH=arm GOARM=7 CGO_ENABLED=0 -tags dot` for headless Echo speakers), while headless kernel/rootfs build recipes for MediaTek Echoes live upstream in `HuskerMinion/techo5-dot`.
2. **Exact Hardware Confirmed (via physical inspection & bottom label photos):**
   - Initially thought the unit was an Echo Plus 1st Gen (`ZE39KL` / `sonar`, MediaTek MT8163, no public unlock).
   - Bottom label inspection confirmed it is actually an **Amazon Echo 1st Generation**:
     - **Model No:** `SK705DI`
     - **FCC ID:** `ZWJ-0823`
     - **Codename:** `doppler`
     - **Power:** `15V ⎓ MAX 1.4A` (no 3.5 mm aux jack)
   - Peeling back the rubber foot confirmed the **exposed 18-pad (`4×5`) bottom debug port**, proving this is the **2015–2016 SD-card-bootable hardware revision** (2017 revisions removed/disabled external SD boot).
3. **Key Findings Saved in This Repo:**
   - Annotated 18-pad pinout overlaid onto the actual unit photo: [docs/images/doppler-pinout.png](images/doppler-pinout.png) (orientation physically verified by the two solid bottom-left `+15V` pads above 3 power vias).
   - Full porting plan & hardware matrix: [docs/doppler-porting.md](doppler-porting.md).
   - Upstream mainline Linux Device Tree (`Linux 5.6+` onward) downloaded to [docs/dumps/omap3-echo.dts](dumps/omap3-echo.dts) — confirming mainline Linux **already supports** `SK705DI` CPU/PMIC, SD (`mmc1`), eMMC (`mmc2`), Wi-Fi (`ath6kl_sdio` on `mmc3`), speaker (`tlv320aic32x4` + `TPA3110D2`), all 4× `LP5523` LED ring drivers (12 RGB LEDs), `KEY_MUTE`/`KEY_HELP` buttons, and the rotary volume ring (`REL_X`).
   - Only the **7-mic array** (4× `TLV320ADC3101`) still needs to be mapped into `omap3-echo.dts` once we boot Linux via SD and inspect the hardware.
4. **Network Check (Stock Firmware Behavior Observed Live):**
   - Stock `SK705DI` drops inbound ICMP ping (`iptables`), so it does not show up in standard ping sweeps — discoverable via **mDNS multicast (`224.0.0.251:5353`)** as `dp-<id>.local` (`dp-` = `doppler`).
   - Stock Avahi advertises `_workstation._tcp`, `_ssh._tcp`, and `_sftp-ssh._tcp`, **but `iptables` blocks inbound TCP `22`** (as well as `23`, `80`, `443`, `5555`, `6053`).
   - Open TCP ports observed on stock firmware: **`4070`** (Spotify Connect), **`55442`** (local HTTP), and **`55443`** (local TLS).
   - Confirms there is no remote shell over Wi-Fi; hardware access via the 18-pad bottom debug port is the verified path in.

## Exact Next Step When You Resume

1. **Multimeter check** (Echo plugged into 15V power, referencing [docs/images/doppler-pinout.png](images/doppler-pinout.png)):
   - Confirm the two bottom-left pads read **~+15V** relative to `GND` (bottom-right pad next to `B`).
   - Measure idle voltage on **`UART TX`** (top-left pad) relative to `GND` (confirm 1.8V vs 3.0–3.3V before attaching a USB-UART adapter).
2. **Capture UART boot log (`115200 8N1`)** using just **`GND`** + **`UART TX` → Adapter `RX`**:
   - Confirm X-Loader prints `Starting X-loader on mmc-0...failed!` before falling back to `mmc-1` (eMMC).
3. **Build bootable microSD card** (`sdcard.img` — 3 MBR partitions: `p1` 16 MB bootable FAT32 with `MLO` + `u-boot.bin`, `p2` `ext3` rootfs with `/boot/uImage`, `p3` clean `ext3` rootfs copy for eMMC install):
   - **Recommended fastest path (already working on `SK705DI`):** Use [`pzbitskiy/echoroot2026`](https://github.com/pzbitskiy/echoroot2026) (or [`crimeofheart/echoroot2026`](https://github.com/crimeofheart/echoroot2026) with Sendspin) to build `sdcard.img` in Docker, keeping the stock C64x+ DSP 7-mic beamformer/AEC + offline wake word + stock LEDs + ESPHome API (port 6053) for Home Assistant. Includes 1-bit / 20 MHz SD mode (`MISTO_SD1BIT` + `uImage-1bit`) if hand-soldered wires fail at 4-bit / 48 MHz.
   - **Alternative TECHO5 mainline path:** Build mainline OMAP3 Linux (`omap3-echo.dtb`) + Alpine armv7 + `echod` (`-tags dot`), then bring up the 4× `TLV320ADC3101` mic array.
   - Either way, **back up internal eMMC (`/dev/mmcblk1` → `EchoBackup.dd`) and verify MD5 before touching internal flash!**

## Ready-to-Paste Prompt for Continuing on Another Device

> **Active Echo 1st Gen (`SK705DI` / `doppler`) Firmware Repo:** [`https://github.com/nor24o/echoroot-doppler`](https://github.com/nor24o/echoroot-doppler)
>
> Clone `https://github.com/nor24o/echoroot-doppler.git` (with `--recursive`) and read `README.md`, `kit/README.md`, `kit/doppler-pinout.png`, `kit/pogo-jig.scad`, `kit/ci-release.yml`, and `extras/README.md`. It already includes `v0.2.0` with Built-in Web UI (`:8080`), OTA self-updates + Home Assistant `Update` entity + `S60satellite` rollback, standalone local alarms, LED Ring Studio, opt-in Room Audio Monitor, AirPlay/Snapcast extras, and a C unit/integration test suite (`satellite/test/unit_test.c`). Pick up from building & testing on Linux/Docker (`kit/README.md` Step 3 & Step 5).
