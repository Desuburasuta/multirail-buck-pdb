# Multi-Rail Buck Power Distribution Board (48 V to 5 rails)

KiCad 10 project for IEEE VIT Round 2: a 48 V nominal input bus feeding five independent buck converters on a 2-layer SMD PCB.

- ERC: 0 errors, 0 warnings
- DRC (with schematic parity): 0 violations, 0 unconnected items, 0 warnings

## Specification

| Rail | Output | Max load | Net name |
|---|---|---|---|
| 1 | 28 V | 5 A | +28V |
| 2 | 12 V | 4 A | +12V |
| 3 | 24 V (set to 23.86 V) | 0.82 A | +24V |
| 4 | 5 V | 1 A | +5V_A |
| 5 | 5 V (independent) | 2.5 A | +5V_B |

Input: 48 V nominal (design maximum 55 V). Board size about 185 x 110 mm, 2 copper layers, SMD parts, 4 x M3 mounting holes.

## Repository contents

| File | Purpose |
|---|---|
| `*.kicad_pro` | KiCad project |
| `*.kicad_sch` | Schematic (single A2 sheet, 5 blocks) |
| `*.kicad_pcb` | PCB layout |
| `images/` | Screenshots and 3D renders used below |

## IC selection

All five rails use the **TPS54560BDDA** (Texas Instruments, 60 V input, 5 A, non-synchronous buck, 0.8 V reference, HSOIC-8 with thermal pad).

Why this IC:
- 60 V maximum input leaves margin over a 48 V nominal bus (55 V worst case assumed).
- 5 A continuous output covers every rail, including 28 V / 5 A.
- Integrated high-side switch keeps the part count low. One IC type for all rails means one footprint, one set of design equations and simpler assembly.
- Adjustable switching frequency (set by RT) and external compensation let each rail be tuned independently.
- Thermal-pad package spreads heat into the PCB copper.

Trade-offs:
- Non-synchronous: an external Schottky catch diode is needed and its conduction loss is higher than a synchronous design, especially at low output voltage.
- Rail 1 (28 V / 5 A) operates at the IC current limit, so it has little headroom. It is the hottest rail (estimated 2.5 to 3 W IC loss).
- Rail 3 needs only 0.82 A, so the IC is oversized there, but this keeps the design uniform.

Catch diode: **V10P10-M3/86A** (Vishay, 100 V, 10 A, TO-277A) on every rail.

## Design equations

Switching frequency: 400 kHz, RT = 243 k for every rail.

Output voltage (Vref = 0.8 V), with Rbot = 10.2 k on all rails:

```
Vout = 0.8 x (1 + Rtop / Rbot)
```

Compensation (target crossover fco = 20 kHz; gm_ps = 17 A/V, gm_ea = 350 uA/V):

```
Rc = (2 x pi x fco x Cout / gm_ps) x Vout / (Vref x gm_ea)
Cc = Vout x Cout / (Iout x Rc)
Cp = 1 / (pi x Rc x fsw)
```

Cout in these formulas is the effective output capacitance (derated for DC bias), and the values were rounded to standard E96/E12 parts.

Inductor ripple (ideal, at Vin = 48 V): `dI = Vout x (1 - Vout/Vin) / (L x fsw)`.

## Component values per rail

| Rail | Vout / Iout | Rtop | Rbot | Actual Vout | Rc | Cc | Cp | L | Output caps |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 28 V / 5 A | 348 k | 10.2 k | 28.09 V | 18.7 k | 6.8 nF | 47 pF | 22 uH | 6 x 10 uF 63 V |
| 2 | 12 V / 4 A | 143 k | 10.2 k | 12.02 V | 14.3 k | 10 nF | 56 pF | 22 uH | 4 x 22 uF 25 V |
| 3 | 24 V / 0.82 A | 294 k | 10.2 k | 23.86 V | 15.8 k | 47 nF | 47 pF | 68 uH | 6 x 10 uF 50 V |
| 4 | 5 V / 1 A | 53.6 k | 10.2 k | 5.00 V | 7.87 k | 39 nF | 100 pF | 33 uH | 2 x 47 uF 16 V |
| 5 | 5 V / 2.5 A | 53.6 k | 10.2 k | 5.00 V | 11.8 k | 15 nF | 68 pF | 15 uH | 3 x 47 uF 16 V |

Rail 3 can be set to 22.2 V instead by using Rtop = 274 k.

### Inductors

| Rail | Part | Value | Approx. ripple at 48 V in |
|---|---|---|---|
| 1 | Coilcraft XGL1010-223MED | 22 uH | 1.3 A |
| 2 | Coilcraft XGL1010-223MED | 22 uH | 1.0 A |
| 3 | Bourns SRR1260-680M | 68 uH | 0.44 A |
| 4 | Bourns SRR1260-330M | 33 uH | 0.34 A |
| 5 | Coilcraft XAL1010-153MED | 15 uH | 0.75 A |

### Per-rail support parts

Each rail has a 100 nF boot capacitor, input capacitors (2 x 4.7 uF 100 V + 100 nF 100 V) placed against the VIN pin, 1 % 0603 resistors and a C0G compensation pole capacitor. A 100 uF / 100 V polarised bulk capacitor (C52) sits on the shared VIN input.

## Schematic

![Full schematic](images/schematic_full.png)

| Rail 1 | Rail 2 |
|---|---|
| ![Rail 1](images/schematic_rail1.png) | ![Rail 2](images/schematic_rail2.png) |

| Rail 3 | Rail 4 |
|---|---|
| ![Rail 3](images/schematic_rail3.png) | ![Rail 4](images/schematic_rail4.png) |

![Rail 5](images/schematic_rail5.png)

ERC result:

![ERC](images/erc_clean.png)

## PCB layout

Layout notes:
- Switch (SW) nodes are wide (about 2 mm) and kept short between IC, catch diode, inductor and boot capacitor.
- Power nets use a 1 mm net class; feedback, COMP, RT and BOOT use 0.25 mm.
- GND copper pours on both layers, stitched with vias around the IC thermal pads, diode anodes and capacitors.
- Each rail's feedback divider taps its own output voltage.

![PCB full](images/pcb_full.png)

| Front copper | Back copper |
|---|---|
| ![Front](images/pcb_front_copper.png) | ![Back](images/pcb_back_copper.png) |

DRC result:

![DRC](images/drc_clean.png)

## 3D renders

| Top | Bottom |
|---|---|
| ![Top](images/3d_top.png) | ![Bottom](images/3d_bottom.png) |

![Angled](images/3d_angle.png)

## Assumptions

- Input is 48 V nominal with a 55 V maximum. The 60 V IC and 100 V diodes and input capacitors leave margin.
- No input fuse, TVS or reverse-polarity protection. This is a deliberate simplification for the task and should be added in a real product.
- The EN pin is left floating so the IC's internal pull-up enables it (never tie EN directly to VIN).
- Minimum clearance is 0.2 mm, matching the IC package pad spacing.
- Compensation was calculated for a 20 kHz crossover and has not been verified on hardware or in simulation.

## Limitations

- Rail 1 (28 V / 5 A) runs at the IC's current limit and gets hot. Use airflow or extra copper, and treat 5 A as the maximum.
- Non-synchronous converters have extra diode loss and need a minimum load for stable operation in some conditions.
- The small inductors on Rails 3 and 4 can saturate during an output short circuit.
- Footprints for the XGL1010 and XAL1010 inductors share a land pattern placeholder and should be checked against the manufacturer drawing before manufacture.
- Screw terminal current rating should be confirmed against the datasheet for the 5 A paths (input and Rail 1).
- Some 3D models may be missing or generic.

## Tools

KiCad 10, Freerouting (autorouter, then manual checks).
