# Amazon Echo 1st Gen (`SK705DI` / `doppler`) Porting Notes

Work-in-progress hardware bring-up and TECHO5 porting guide for the **Amazon Echo (1st Generation)** (`SK705DI`, FCC ID `ZWJ-0823`, codename `doppler`, 2015–2016 hardware revision with exposed 18-pad bottom debug port).

## Hardware & Mainline Linux Status

Upstream Linux already includes a mainline Device Tree for this exact device since Linux 5.6: `arch/arm/boot/dts/ti/omap/omap3-echo.dts` (`compatible = "amazon,omap3-echo", "ti,omap3630", "ti,omap3"`). A reference snapshot is saved in [docs/dumps/omap3-echo.dts](dumps/omap3-echo.dts).

| Subsystem | Component | Mainline Linux (`omap3-echo.dts`) Status |
|---|---|---|
| **SoC** | Texas Instruments `DM3725CUS100` (OMAP3 / DaVinci, 1 GHz single-core Cortex-A8) | Supported (`dm3725.dtsi`) |
| **RAM** | Samsung `K4X2G323PD-8GD8` (256 MiB LPDDR1) | Supported (`198 MB` in DTS; remainder stock-reserved for DSP) |
| **Storage** | External SD (`mmc1`, 4-bit) + 4 GB SanDisk eMMC (`mmc2`, 8-bit) | Supported (`&mmc1`, `&mmc2`) |
| **Wi-Fi / BT** | Qualcomm Atheros `QCA6234X-AM2D` (`mmc3` SDIO, reset `GPIO_21`) | Wi-Fi supported (`atheros,ath6kl` / `ath6kl_sdio`; firmware extracted from unit's eMMC) |
| **PMIC** | TI `TPS65910A1` (`i2c1 @ 0x2d`) | Supported (`tps65910.dtsi`) |
| **Speaker DAC & Amp** | TI `TLV320DAC3203` (`i2c3 @ 0x18`, `mcbsp2`) + TI `TPA3110D2` (`GPIO_129`) | Supported (`ti,tlv320aic32x4` + `simple-audio-amplifier`, card `"Misto Speaker"`) |
| **LED Ring (12 RGB)** | 4× TI `LP55231` (`i2c2 @ 0x32..0x35`, enable `GPIO_109`, quadrants `q1`–`q4`) | Supported (`national,lp5523` multi-LED nodes) |
| **Buttons** | Mute (`GPIO_70` → `KEY_MUTE`), Action (`GPIO_72` → `KEY_HELP`) | Supported (`gpio-keys`) |
| **Rotary Volume Ring** | Quadrature encoder (`GPIO_69` & `GPIO_76` → `REL_X`) | Supported (`rotary-encoder`) |
| **Microphones (7-mic)** | 4× TI `TLV320ADC3101` (ring of 6 + center) | **Not yet in `omap3-echo.dts`** — needs I²C/McBSP wiring from stock dump / board schematic |
| **Stock Boot Chain** | TI X-Loader 1.51 → U-Boot 2010.06 → Linux `2.6.37` | Plain embedded Linux (no Android / Fire OS) |

## 18-Pad Bottom Debug Port

Peeling back the bottom rubber foot on 2015–2016 `SK705DI` units exposes an 18-pad (`4×5`, 2 mm pitch, ~1×1 mm pads) debug header carrying UART (`115200 8N1`), external SD/MMC (`mmc-0`), LEDs, factory reset, and `+15V` power.

![SK705DI 18-Pad Debug Pinout](images/doppler-pinout.png)

**Orientation (matching the photo above):** TOP = `RESET` pinhole edge, BOTTOM = power slot / `CE0984` side.

| Row | Col 1 (Left) | Col 2 | Col 3 (Center) | Col 4 | Col 5 (Right) |
|---|---|---|---|---|---|
| **Row 1 (Top — near RESET)** | **UART TX** | SDMMC D3 | SDMMC D1 | SDMMC D2 | **SDMMC Power (3V in)** |
| **Row 2** | Factory Reset | **GND** | *(no pad)* | Network LED | **SDMMC Clock** |
| **Row 3** | **UART RX** | **GND** | *(no pad)* | Power LED | **GND** |
| **Row 4 (Bottom — near power slot)** | **VCC +15V** | **VCC +15V** | **SDMMC CMD** | **SDMMC D0** | **GND** |

> **Safety warning:**
> - **Row 4, Col 1–2 carry `+15V`** (note the three copper power vias directly below them). Never short them to neighboring pads or to USB-UART / SD adapters.
> - These 1×1 mm pads lift easily with excess heat — use a 2 mm pogo-pin jig if possible, or thin 30 AWG wire with flux and a brief low-heat touch.

## Bring-Up Milestones

### M0 — UART Verification & Read-Only Backup (Current Step)
- [ ] Multimeter check (15V power connected): confirm Row 4 Col 1–2 = **~+15V** vs `GND`, and measure idle **`UART TX`** (Row 1 Col 1) logic voltage before attaching a USB-UART adapter.
- [ ] Capture stock boot log over **`UART TX` + `GND`** at **`115200 8N1`**; verify X-Loader probes `mmc-0` first (`Starting X-loader on mmc-0...failed!`).
- [ ] Wire external microSD breakout (`D0`–`D3`, `CMD`, `CLK`, `GND`, `3.0V–3.3V` to `SDMMC Power`).
- [ ] Boot Linux from SD card (`mmc-0`) **without modifying internal eMMC (`mmc-1`)**, take a full backup of internal eMMC, and extract:
  - QCA6234 Wi-Fi/BT firmware files (for mainline `ath6kl_sdio`)
  - Stock kernel config, `/proc/iomem`, `i2cdetect` across all I²C buses (to locate the 4× `TLV320ADC3101` mic ADCs and McBSP audio wiring)
  - `aplay -l`, `arecord -l`, `amixer`, `/proc/bus/input/devices`

### M1 — Mainline OMAP3/DM3725 Linux Kernel (`omap3-echo.dts`)
- [ ] Stock Linux `2.6.37` is too old for Go 1.27 (`echod/go.mod` requires Linux ≥ 3.2).
- [ ] Cross-compile a mainline ARMv7 Linux kernel with `omap3-echo.dtb` + Alpine armv7 rootfs on SD card; verify UART console, Wi-Fi (`ath6kl_sdio`), speaker (`Misto Speaker`), 12-LED `lp5523` ring, buttons (`KEY_MUTE`/`KEY_HELP`), and rotary volume ring (`REL_X`).
- [ ] Add `TLV320ADC3101` microphone array nodes + McBSP capture to `omap3-echo.dts` and verify clean 16 kHz mic capture via `arecord`.

### M2 — TECHO5 Daemon (`echod`) Support
- [ ] Add `doppler` board detection and profile under `echod/internal/layout/` (`GOARCH=arm GOARM=7 CGO_ENABLED=0`, `-tags dot`).
- [ ] Wire up audio capture/playback (`Misto Speaker` + mic array), software AEC, `lp5523` sysfs/multi-LED ring driver, rotary volume ring (`REL_X`) input handler, and `KEY_MUTE`/`KEY_HELP` buttons.
- [ ] Benchmark CPU & RAM within 256 MiB / single-core Cortex-A8 (test on-device `microWakeWord` vs Home Assistant server-side wake word `onha`).

## References
- Upstream mainline DTS: `arch/arm/boot/dts/ti/omap/omap3-echo.dts` (saved in [docs/dumps/omap3-echo.dts](dumps/omap3-echo.dts))
- Ike Clinton, Lance Cook, Dr. Shankar Banik — *"A Survey of Various Methods for Analyzing the Amazon Echo"* (18-pad pinout, X-Loader/U-Boot logs)
- Alex Vanderpot — *"Amazon Echo Rooting"* Parts 1 & 2 (`vanderpot.com/2016/06/amazon-echo-rooting-part-1/`, `part-2/`)
- Mark Barnes (MWR InfoSecurity) — *"Alexa, are you listening?"* (2015–2016 `SK705DI` external SD boot method)
