# ESP32-S3 USB Audio + Hardware AEC + 2×15W Class-D Speaker Mainboard (AI-Designed)

**[中文](README.md) | [English](README_EN.md)**

> A compact **70 × 50 mm 4-layer desktop speaker mainboard** collaboratively designed and verified via **JLCEDA Pro CLI + Claude + Gemini**: single USB-C cable for USB Audio (UAC) + HID volume control + full-duplex hardware-loopback Acoustic Echo Cancellation (AEC), powered by 12V DC driving dual 15W stereo Class-D amplifiers.

![Annotated PCB Overview](images/01-pcb-annotated.png)

---

## Key Specifications & Architecture

| Subsystem | Parts | Engineering Highlights |
|---|---|---|
| **MCU** | `ESP32-S3-WROOM-1-N16R8` | 16 MB Flash / 8 MB Octal PSRAM running USB UAC+HID composite device + ESP-SR AEC / NS / DSP; strict 4-layer antenna keep-out |
| **Stereo DAC** | `ES8388` (QFN-28) | I2S0 stereo playback (~1.0 Vrms full-scale), powered by a dedicated low-noise audio LDO |
| **Mics & HW Loopback** | `ES7210` (QFN-32) + 2 × `MSM381ACBA24` | Dual bottom-port MEMS mics (66 dB SNR) on MIC1/MIC2; ES8388 L/R mixed via 2 × 10 kΩ into MIC3 for clock-synchronized hardware AEC reference |
| **Stereo Amp** | 2 × `NS4110B` (eSOP-8) | 12V BTL Class-D output, 47 kΩ gain resistors (6.4× gain, 10–15W @ 4Ω), GPIO enable control for pop-free power sequencing, 3A ferrite beads + 1 nF EMI filters |
| **Power Tree** | `AO4407A` + `SMBJ12A` + `SY8303` + `SY8088` + `ME6211` | 12V DC input (PMOS reverse-polarity protection + TVS + 2×470 µF solid polymer caps) → 1 MHz sync buck 5V → split digital 3.3V (buck) & analog 3.3V (LDO) |
| **USB Interface** | USB-C + `USBLC6-2SC6` + `CH334F` + `CH340K` | Single USB-C port for both native USB Audio and UART flashing/logging; VBUS detection controls hub reset to prevent back-powering when host sleeps |
| **Onboard Control** | Horizontal EC11 Encoder `EC11J 5DM20P1ZY15F7` | 20 detents / 20 pulses with push-to-mute switch, dual grounded metal mounting brackets for mechanical strength & ESD discharge, onboard 4.7 kΩ / 10 nF RC filtering |
| **PCB Process** | **70.0 × 50.0 mm · 4-Layer · 1.6 mm** | Single-side JLCPCB Economic SMT (139 parts / 42 BOM lines / 12 extended parts) + 15 hand-soldered THT/large parts; 154 components, 104 nets, 446 connected pins |

---

## 4-Layer Stackup & Verified DFM/Signal-Integrity Metrics

| Check | Raw Gerber / Drill Audit Result |
|---|---|
| **Layer Assignment** | `L1` Top components & routing / `L2` Solid GND plane (0 non-GND signal tracks) / `L3` Dedicated analog audio routing (`DAC_L/R`, `MIC1/2`, `REF_MIX` with GND guard pour) / `L4` Bottom paired analog ground reference & routing (**0 strict crossings** against `L3` analog traces) |
| **ERC / DRC / Netlist** | 0 ERC errors, **0 DRC violations**, **0 unrouted ratlines**; flying-probe pin-net table matches Protel2 netlist across all **446 connected pins (0 mismatches)** and 50 NC pins |
| **MEMS Acoustic Gasket** | Board mounts component-side down; `r = 3.05 mm` bottom gasket ring around both `MIC1` and `MIC2` sound ports has **0 vias, 0 signal traces, and 0 solder-mask openings** (nearest drill wall 3.35–3.40 mm) |
| **4-Layer Antenna Keep-Out** | `X ∈ [62.6, 70.0], Y ∈ [11.5, 31.4]` has **0 pads, 0 traces, and 0 copper pour** across all 4 copper layers |
| **Anti-Wicking Split Stencil** | All 6 exposed-pad ICs (`U5–U10`) use segmented top paste apertures (**52.6%–63.5%** coverage, ≥ `0.132 mm` clearance from thermal vias, 0 solder wicking); hand-soldered module `U4` has 0% paste |
| **Vias & Silkscreen** | All 259 vias are bottom-tented; minimum trace width `0.127 mm` (5 mil), min hole-wall clearance `0.345 mm`; 0 out-of-board silkscreen strokes, 0 silkscreen-on-via overlaps |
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
│   ├── jlc-bom.csv                 # JLCPCB single-side Economic SMT BOM (139 parts / 42 lines)
│   ├── jlc-cpl.csv                 # JLCPCB Pick-and-Place CPL (139 parts)
│   ├── netlist.net                 # Protel2 schematic netlist (104 nets / 446 pins)
│   ├── pcb/                        # 400 DPI Top / Bottom / Assembly engineering views
│   └── schematics/                 # 4 × A3 4K schematic PNG sheets
└── datasheets/                     # 13 official datasheets for the core ICs & encoder used in the final revision
```

---

## Review & Feedback Welcome

This repository publishes only the final pre-fab design outputs for open technical inspection. Hardware engineers are warmly invited to inspect `hardware/gerber.zip` and the schematics and open an Issue with any feedback on layout, return paths, EMC, thermal design, or DFM!

## License

Released under the [MIT License](LICENSE).
