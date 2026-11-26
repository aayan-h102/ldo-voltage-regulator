# LDO Voltage Regulator — 5 V to 3.3 V

A small 30 × 20 mm, two-layer board that steps 5 V down to 3.3 V with an AMS1117-3.3 linear regulator. Designed in KiCad 10 as the reference project for the MUES Electrical Committee PCB Design Workshop (Toronto Metropolitan University, Nov 2026).

![3D render](images/3d-render.png)

## Circuit

![Schematic](images/schematic.png)

| Ref | Part | Footprint | Purpose |
|---|---|---|---|
| J1 | 2-pin header | 2.54 mm pin header | 5 V input |
| C1 | 10 µF | 0805 | Input capacitor |
| U1 | AMS1117-3.3 | SOT-223 | 3.3 V linear regulator |
| C2 | 22 µF | 0805 | Output capacitor (stability) |
| C3 | 100 nF | 0805 | High-frequency decoupling |
| R1 | 1 kΩ | 0805 | LED current limit |
| D1 | LED | 0805 | Power indicator |
| J2 | 2-pin header | 2.54 mm pin header | 3.3 V output |

## Layout notes

- 0.8 mm traces on +5V and +3V3 (Power net class), 0.25 mm for signals
- GND poured on both F.Cu and B.Cu, stitched with vias
- U1's tab is tied to its pin-2 (output) copper for heat spreading
- Passes ERC and DRC

## Files

- `LDO Voltage Regulator.kicad_pro` / `.kicad_sch` / `.kicad_pcb`: KiCad 10 project
- `gerbers/`: Gerber and Excellon drill files, ready to zip and upload to a fab such as JLCPCB
