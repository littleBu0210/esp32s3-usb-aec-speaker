# ESP32-S3 USB Audio + Hardware AEC + 2×15W Class-D Speaker Mainboard (AI-Designed)

**[中文](README.md) | [English](README_EN.md)**

> A compact **70 × 50 mm clean-rectangle 4-layer ENIG desktop speaker mainboard (v1.11 Final Frozen Release / r11)** collaboratively designed and audited across 9 engineering dimensions via **JLCEDA Pro CLI + Claude + Gemini**: single USB-C cable for USB Audio (UAC) + HID volume control + full-duplex hardware-loopback Acoustic Echo Cancellation (AEC), powered by 12V DC driving dual 15W stereo Class-D amplifiers. The `ESP32-S3` PCB antenna protrudes `6.60 mm` off the right board edge while keeping a full 4-layer rectangular ground plane to the edge.

![Annotated PCB Overview](images/01-pcb-annotated.png)

---

## Key Specifications & Architecture

| Subsystem | Parts | Engineering Highlights |
|---|---|---|
| **MCU** | `ESP32-S3-WROOM-1-N16R8` | 16 MB Flash / 8 MB Octal PSRAM running USB UAC+HID composite device + ESP-SR AEC / NS / DSP; PCB antenna protrudes `6.60 mm` past the right edge (free-space radiation) while preserving full 4-layer ground plane to edge; I2S series damping resistors right at module pins (`1.9–4.0 mm`) |
| **Stereo DAC** | `ES8388` (QFN-28) | I2S0 stereo playback (~1.0 Vrms full-scale), powered by a dedicated low-noise audio LDO |
| **Mics & HW Loopback** | `ES7210` (QFN-32) + 2 × `MSM381ACBA24` | Dual bottom-port MEMS mics (66 dB SNR) on MIC1/MIC2; ES8388 L/R mixed via 2 × 10 kΩ into MIC3 for clock-synchronized hardware AEC reference |
| **Stereo Amp** | 2 × `NS4110B` (eSOP-8) | 12V BTL Class-D output, 47 kΩ gain resistors (6.4× gain, 10–15W @ 4Ω), GPIO enable control for pop-free power sequencing, 3A ferrite beads + 1 nF EMI filters |
| **Power Tree** | `AO4407A` + `SMBJ12A` + `SY8303` + `SY8088` + `ME6211` | 12V DC input (PMOS reverse-polarity protection + TVS + 2×470 µF solid polymer caps) → 1 MHz sync buck 5V → split digital 3.3V (buck) & analog 3.3V (LDO) |
| **USB Interface** | USB-C + `USBLC6-2SC6` + `CH334F` + `CH340K` | Single USB-C port for both native USB Audio and UART flashing/logging; VBUS detection controls hub reset to prevent back-powering when host sleeps; 12 MHz crystal right next to `CH334F` with zero foreign traces above/below |
| **Onboard Control** | Horizontal EC11 Encoder `EC11J 5DM20P1ZY15F7` | 20 detents / 20 pulses with push-to-mute switch, dual grounded metal mounting brackets for mechanical strength & ESD discharge, onboard 4.7 kΩ / 10 nF RC filtering |
| **PCB Process** | **70.0 × 50.0 mm · 4-Layer ENIG · 1.6 mm** | Clean 4-vertex rectangle; single-side JLCPCB Economic SMT (**140 parts / 43 BOM lines / 13 extended parts**, incl. `U4` module reflow) + **14 hand-soldered THT/large 2-pin parts (0 multi-pin ICs)**; 154 components, 104 nets, 446 connected pins |

---

## 4-Layer Stackup & 9-Dimension Final Audit Metrics

| Check | Raw Gerber / Drill / Netlist Audit Result |
|---|---|
| **Layer Assignment** | `L1` Balanced 5-column top layout & routing / `L2` Solid GND plane (0 non-GND signal tracks) / `L3` Dedicated analog audio layer (`DAC_L/R`, `MIC1/2`, `REF_MIX` with full GND guard pour) / `L4` Bottom paired reference ground & routing; analog spacing `≥ 0.89 mm` same-layer / `≥ 0.80 mm` cross-layer (**0 strict crossings**) |
| **ERC / DRC / Netlist** | 0 ERC errors, **0 DRC violations**, **0 unrouted ratlines**; flying-probe pin-net table matches Protel2 netlist across all **446 connected pins (0 mismatches)** and 50 NC pins |
| **Protruding Antenna & Full Ground** | Clean `70.0 × 50.0 mm` 4-vertex outline; `ESP32-S3` antenna extends `6.60 mm` past the right edge (`0.575 mm` solid margin from `U4_1`/`U4_40` pads to edge) with full 4-layer ground plane across `X ∈ [0.36, 69.64]` — optimal 2.4 GHz free-space efficiency with zero U-cutout mechanical weak points |
| **Pure SMT-Only Split Stencil** | All 7 exposed/center-pad parts (`U4–U10`) use segmented paste apertures (**52.6%–63.5%** coverage, clearing thermal vias by `≥ 0.132 mm` / `U4` `+0.207 mm`, 0 solder wicking); all **18 pads of the 9 hand-soldered SMD parts strictly `0.0%` paste** (clean bare ENIG pads for post-reflow hand-soldering); all 452 remaining SMT pads ≥ 50%; test pads `TP1–TP6` `0.0%` paste |
| **MEMS Acoustic Gasket & Keep-Outs** | Board mounts component-side down; `r = 3.05 mm` bottom gasket rings around both `MIC1` and `MIC2` sound ports have **0 vias, 0 bottom traces, and 0 solder-mask openings** (`I2S_MCLK` bottom trace `5.30 mm` from `MIC2` port); inductors `L1`/`L2`, bucks `U1`/`U2`, and crystal `X1` have **0.0 mm foreign trace intrusion** on both top & bottom |
| **Vias & High-Speed Return Paths** | **261 vias** total (`122` GND vias, `6` × `0.60/1.00 mm` 12V high-current vias), **100% bottom-tented**; every one of the **22 I2S / USB layer-change vias** has a nearby GND return stitching via within **`≤ 2.43 mm`**; min drill-to-edge `0.648 mm`, min hole-wall clearance `0.345 mm`, min annular ring `0.102 mm` |
| **Mechanical & Hand-Solder Access** | All 4 corner M2.5 mounting holes (`H1–H4`) clear M2.5 hex standoffs (`3.41–6.97 mm` to nearest body); widened hand-solder margins around all 14 manual parts (`C61` `0.83–1.31 mm`, `C69` `0.49–1.49 mm`, `ENC1` metal bracket `2.56 mm` to `U3`, `2.66 mm` to `R1`); `ENC1` shifted `0.50 mm` forward (`y = 3.80 mm`) so both datasheet mounting-surface tolerances (`4.25 / 4.60 mm`) clear the front edge by `0.45–0.80 mm`; includes printable A4 `1:1` dual-line template [`pcb-1to1.pdf`](hardware/pcb-1to1.pdf) |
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

## Repository Contents (Final Frozen Outputs Only)

```text
├── images/                         # Annotated 2D PCB, raw Gerber renders, 4-layer stackup, schematics overview & assembly map
├── hardware/
│   ├── gerber.zip                  # Final 4-layer Gerbers, drills/G85 slots & flying-probe netlist (r11)
│   ├── bom.csv                     # Full 154-part BOM (51 unique parts)
│   ├── jlc-bom.csv                 # JLCPCB single-side Economic SMT BOM (140 parts / 43 lines, incl. U4 MCU)
│   ├── jlc-cpl.csv                 # JLCPCB Pick-and-Place CPL (140 parts)
│   ├── netlist.net                 # Protel2 schematic netlist (104 nets / 446 pins)
│   ├── pcb-1to1.pdf                # Printable 1:1 A4 test-fit template (100% scale, dual 4.6 / 4.25 mm datum lines)
│   ├── pcb/                        # 400 DPI Top / Bottom / Assembly engineering views
│   └── schematics/                 # 4 × A3 4K schematic PNG sheets
└── datasheets/                     # 13 official datasheets for the core ICs & encoder used in the final revision
```

---

## Changelog

- **v1.11 / r11 (2026-12-09 · Final Fab Freeze)**: Resolved the `4.60 mm` vs `4.25 mm` datasheet discrepancy on the `EC11J-002` rotary encoder mounting-surface datum via a surgical `-0.50 mm` Y-shift of `ENC1` (`y = 4.30 → 3.80 mm`) with zero rerouting of the rest of the board — ensuring the mounting surface protrudes `0.45–0.80 mm` clear of the front PCB edge under both specs while increasing clearance to `MIC1` and the rear RC filter; moved the bottom `"旋钮"` label cleanly behind the rear pins (`1.5 mm`), added dual datum lines to `pcb-1to1.pdf`, and confirmed via `gerber_diff` zero changes to all other traces, 261 vias, stencil apertures, and BOM/CPL.
- **v1.10 / r10 (2026-12-09)**: Completed three final mechanical/DFM/SI refinement passes and passed a 9-dimension zero-assumption raw-Gerber audit (0 P0 / 0 P1):
  1. **Protruding Antenna on Clean Rectangle**: Replaced v1.7's U-cutout with a clean 4-vertex `70 × 50 mm` board outline; shifted `U4` right so the `ESP32-S3` PCB antenna extends `6.60 mm` off the board edge while maintaining full 4-layer ground planes straight to the edge;
  2. **Balanced 5-Column Relayout & Mechanical Margins**: Rebalanced all functional groups across 5 clean columns, placed I2S series damping resistors right at `U4` (`1.9–4.0 mm`), rotated `Q1`/`Q2` 180° away from `H4` (`3.90 mm`), widened soldering clearances around all 14 hand-soldered parts, and added `pcb-1to1.pdf`;
  3. **Pure SMT-Only Stencil & High-Speed Return Stitching**: Masked all 18 pads of the 9 hand-soldered SMD parts to `0.0%` top solder paste; added GND return stitching vias within `≤ 2.43 mm` of all 22 I2S/USB layer-change vias; eliminated all foreign trace intrusions under `X1` (`0.0 mm`); shortened `I2C_SDA` (`82.2 mm`) & `I2S_DIN` (`24.1 mm`) and moved `I2S_MCLK` bottom trace `5.30 mm` clear of `MIC2`.
- **v1.7 (2026-12-08)**: Adopted community RF review feedback and moved `U4` (`ESP32-S3-WROOM-1-N16R8`) into JLCPCB SMT reflow (43 lines / 140 parts), leaving 14 hand-soldered large 2-pin/THT parts (0 multi-pin ICs); temporarily used a U-cutout beneath the antenna (superseded by the protruding-antenna rectangle in v1.10).
- **v1.6 (2026-12-08)**: Initial public release with custom 7-pad grounded horizontal rotary encoder footprint (`EC11J 5DM20P1ZY15F7`) and independent raw-Gerber audit.

## Review & Feedback Welcome

This repository publishes only the final frozen pre-fab design outputs for open technical inspection. Hardware engineers are warmly invited to inspect `hardware/gerber.zip` and the schematics and open an Issue with any feedback on layout, return paths, EMC, thermal design, or DFM!

## License

Released under the [MIT License](LICENSE).
