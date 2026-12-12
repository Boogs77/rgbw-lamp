# RGBW ceiling lamp, rev. 02

![3D view](images/3d_front.png)

Two builds of the same controller:

- [`perfboard/`](perfboard/README.md): placement and wiring on perfboard, following the board built in 2021 (BD137).
- PCB: 72 x 66 mm, two layers, through-hole parts, drawn for Fusion 360 / Eagle.

## Files

| Path | Content |
|---|---|
| `eagle/` | schematic and board |
| `gerber/` | Gerber and drill files, `rgbw_lamp_v2_gerber.zip` for the PCB maker |
| `docs/BOM.csv` | bill of materials |
| `rgbw_lamp_v2.step` | 3D model (nominal component sizes) |
| `esphome/` | firmware, without secrets |
| `images/` | schematic, copper and 3D views exported from Fusion 360 |

![Schematic](images/schematic.png)
![Board](images/board_copper.png)
![Top](images/3d_top.png)

## Differences from 2021

- **Q1-Q4: IRLB8721 MOSFETs instead of BD137.** With 1 k base resistors the BD137 probably do not
  saturate with these strips (about 0.5 A per colour, estimated from a photo, not measured).
- **R8-R11 (100 k)** keep the MOSFETs off while the ESP boots. New.
- **R5, R6** (EN pull-up, GPIO15 pull-down) and the **LM317 supply** (IC1, R7, RV1, C1, C2) are not in
  the 2021 schematic. They are standard circuits, not copied from the original board.
- Wiring of the strips, switch detector and GPIOs is unchanged: red GPIO14, green GPIO13,
  blue GPIO12, white GPIO5, switch GPIO4.

The optocoupler mains detector stays a separate module: no mains voltage on this board.

## Before fitting the ESP-12F

Power the board with 24 V without the module and turn RV1 until J3 `3V3` reads 3.3 V.
IC1 needs its heatsink (about 2 W). Do not use a trimmer above 500 ohm.

## Checks done

- Fusion 360 DRC: 0 errors.
- Netlist rebuilt from the Gerber files: 19 nets, no opens or shorts.

**The board has not been manufactured or tested.** Before ordering, compare the screw terminal,
trimmer and heatsink footprints with the parts you actually have.
