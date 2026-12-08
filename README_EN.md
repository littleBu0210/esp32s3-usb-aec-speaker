# ESP32-S3 USB Audio + Hardware AEC + 2×15W Class-D Speaker Mainboard (AI-Designed)

**[中文](README.md) | [English](README_EN.md)**

> A compact **70 × 50 mm 4-layer ENIG desktop speaker mainboard (v1.7)** collaboratively designed and verified via **JLCEDA Pro CLI + Claude + Gemini**: single USB-C cable for USB Audio (UAC) + HID volume control + full-duplex hardware-loopback Acoustic Echo Cancellation (AEC), powered by 12V DC driving dual 15W stereo Class-D amplifiers, with a U-shaped antenna board cutout and 4-layer wing copper pullback for native future Wi-Fi speaker support.

![Annotated PCB Overview](images/01-pcb-annotated.png)

---

## Key Specifications & Architecture

| Subsystem | Parts | Engineering Highlights |
|---|---|---|
| **MCU** | `ESP32-S3-WROOM-1-N16R8` | 16 MB Flash / 8 MB Octal PSRAM running USB UAC+HID composite device + ESP-SR AEC / NS / DSP; U-cutout under PCB antenna + 4-layer wing copper pullback (Wi-Fi ready) |
| **Stereo DAC** | `ES8388` (QFN-28) | I2S0 stereo playback (~1.0 Vrms full-scale), powered by a dedicated low-noise audio LDO |
| **Mics & HW Loopback** | `ES7210` (QFN-32) + 2 × `MSM381ACBA24` | Dual bottom-port MEMS mics (66 dB SNR) on MIC1/MIC2; ES8388 L/R mixed via 2 × 10 kΩ into MIC3 for clock-synchronized hardware AEC reference |
| **Stereo Amp** | 2 × `NS4110B` (eSOP-8) | 12V BTL Class-D output, 47 kΩ gain resistors (6.4× gain, 10–15W @ 4Ω), GPIO enable control for pop-free power sequencing, 3A ferrite beads + 1 nF EMI filters |
| **Power Tree** | `AO4407A` + `SMBJ12A` + `SY8303` + `SY8088` + `ME6211` | 12V DC input (PMOS reverse-polarity protection + TVS + 2×470 µF solid polymer caps) → 1 MHz sync buck 5V → split digital 3.3V (buck) & analog 3.3V (LDO) |
| **USB Interface** | USB-C + `USBLC6-2SC6` + `CH334F` + `CH340K` | Single USB-C port for both native USB Audio and UART flashing/logging; VBUS detection controls hub reset to prevent back-powering when host sleeps |
| **Onboard Control** | Horizontal EC11 Encoder `EC11J 5DM20P1ZY15F7` | 20 detents / 20 pulses with push-to-mute switch, dual grounded metal mounting brackets for mechanical strength & ESD discharge, onboard 4.7 kΩ / 10 nF RC filtering |
| **PCB Process** | **70.0 × 50.0 mm · 4-Layer ENIG · 1.6 mm** | Single-side JLCPCB Economic SMT (**140 parts / 43 BOM lines / 13 extended parts**, incl. `U4` module reflow) + **14 hand-soldered THT/large 2-pin parts (0 multi-pin ICs)**; 154 components, 104 nets, 446 connected pins |

---

## 4-Layer Stackup & Verified DFM/Signal-Integrity Metrics

| Check | Raw Gerber / Drill Audit Result |
|---|---|
| **Layer Assignment** | `L1` Top components & routing / `L2` Solid GND plane (0 non-GND signal tracks) / `L3` Dedicated analog audio routing (`DAC_L/R`, `MIC1/2`, `REF_MIX` with GND guard pour) / `L4` Bottom paired analog ground reference & routing (**0 strict crossings** against `L3` analog traces) |
| **ERC / DRC / Netlist** | 0 ERC errors, **0 DRC violations**, **0 unrouted ratlines**; flying-probe pin-net table matches Protel2 netlist across all **446 connected pins (0 mismatches)** and 50 NC pins |
| **MEMS Acoustic Gasket** | Board mounts component-side down; `r = 3.05 mm` bottom gasket ring around both `MIC1` and `MIC2` sound ports has **0 vias, 0 signal traces, and 0 solder-mask openings** (nearest drill wall 3.35–3.40 mm) |
| **Antenna U-Cutout & Wing Keep-Out** | Right-edge U-cutout at `X ∈ [63.4, 70.0], Y ∈ [11.5, 31.4]` removes FR-4 dielectric directly beneath the PCB antenna (`0.575 mm` solid margin past `U4_1`/`U4_40`); 4-layer copper pour pulled back to top/bottom edges on upper (`X ∈ [65.3, 70.0], Y ∈ [31.4, 50.0]`) and lower (`X ∈ [64.2, 70.0], Y ∈ [0.0, 11.5]`) wings with 0 corner dead-copper slivers |
| **Anti-Wicking Split Stencil** | All 7 exposed/center-pad parts (`U4–U10`) use segmented top paste apertures (**52.6%–63.5%** coverage; `U4` 3×3 center grid at `53.3%` / `+0.207 mm` from thermal vias, `U5–U10` ≥ `0.132 mm`, 0 solder wicking); all 470 remaining top SMD pads carry full paste openings |
| **Vias & Silkscreen** | All 259 vias are bottom-tented; minimum trace width `0.127 mm` (5 mil), min hole-wall clearance `0.345 mm`; 0 silkscreen-on-via overlaps |
| **Custom Encoder Footprint** | Custom 7-pad THT footprint per drawing `EC11J-002`: 5 × `Ø1.20 mm` signal drills + 2 × `1.60 × 2.20 mm` plated G85 slots (`9.35 mm` inner / `12.55 mm` outer span), 0 foreign traces routed between pads |

---

## PCB & Schematic Visuals

### 2D Top & Bottom Renders (Rendered Directly from Raw Gerbers)

| Top Side (Component Side) | Bottom Side (Solder / MEMS Acoustic Port Side) |
|---|---|
| ![Top Gerber Render](images/02-pcb-2d-top.png) | ![Bottom Gerber Render](images/03-pcb-2d-bottom.png) |

### 4-Layer Copper Stackup

![4-Layer Copper Stackup](images/04-pcb-4layer-stackup.png)

### Full Schematics (Click Links Below for 4K Original Sheets)

![Schematics Overview](images/05-schematics-overview.png)

- [Sheet 1: Power Tree (12V PMOS / SY8303 5V / SY8088 3.3V / ME6211 Audio LDO)](hardware/schematics/schematic-1-power.png)
- [Sheet 2: ESP32-S3 MCU, USB-C Hub/UART & Onboard Rotary Encoder](hardware/schematics/schematic-2-mcu-usb.png)
- [Sheet 3: ES8388 Stereo DAC, ES7210 ADC, Dual MEMS Mics & Hardware Loopback](hardware/schematics/schematic-3-audio-mics.png)
- [Sheet 4: Dual NS4110B Class-D Amplifiers & Output EMI Filtering](hardware/schematics/schematic-4-amp.png)

---

## Repository Contents (Final Outputs Only)

```text
├── images/                         # Annotated 2D PCB, raw Gerber renders, 4-layer stackup, schematics overview & assembly map
├── hardware/
│   ├── gerber.zip                  # Final 4-layer Gerbers, drills/G85 slots & flying-probe netlist
│   ├── bom.csv                     # Full 154-part BOM (51 unique parts)
│   ├── jlc-bom.csv                 # JLCPCB single-side Economic SMT BOM (140 parts / 43 lines, incl. U4 MCU)
│   ├── jlc-cpl.csv                 # JLCPCB Pick-and-Place CPL (140 parts)
│   ├── netlist.net                 # Protel2 schematic netlist (104 nets / 446 pins)
│   ├── pcb/                        # 400 DPI Top / Bottom / Assembly engineering views
│   └── schematics/                 # 4 × A3 4K schematic PNG sheets
└── datasheets/                     # 13 official datasheets for the core ICs & encoder used in the final revision
```

---

## Changelog

- **v1.7 (2026-12-08)**: Adopted community RF review feedback with zero component moves or rerouting: (1) added an 8-vertex U-shaped PCB cutout beneath the `ESP32-S3` antenna (`x = 63.4 mm`) plus full-height 4-layer copper-pour pullbacks on the upper/lower right-edge wings to maximize 2.4 GHz radiation efficiency for future Wi-Fi audio streaming; (2) moved `U4` (`ESP32-S3-WROOM-1-N16R8`) into JLCPCB SMT reflow (43 lines / 140 parts, full paste restored on all 49 pad primitives incl. center 3×3 RF ground grid), reducing hand-soldering to 14 large 2-pin/THT parts (0 multi-pin ICs).
- **v1.6 (2026-12-08)**: Initial public release with custom 7-pad grounded horizontal rotary encoder footprint (`EC11J 5DM20P1ZY15F7`) and independent raw-Gerber audit.

## Review & Feedback Welcome

This repository publishes only the final pre-fab design outputs for open technical inspection. Hardware engineers are warmly invited to inspect `hardware/gerber.zip` and the schematics and open an Issue with any feedback on layout, return paths, EMC, thermal design, or DFM!

## License

Released under the [MIT License](LICENSE).
