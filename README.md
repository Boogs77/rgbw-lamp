# RGBW ceiling lamp

ESP-12F controller for an RGBW LED ceiling lamp (early 2021). Schematic "Lampada RGBW ESP-12F",
rev. 1.1, 2 January 2021, drawn in EasyEDA.

## Design

- 24 V RGBW LED strips, one low-side BD137 transistor per colour.
- Red: GPIO14 (330 ohm base resistor). Green: GPIO13 (1k). Blue: GPIO12 (1k). White: GPIO5 (1k).
- Wall switch read through an optocoupler voltage detector module on GPIO4. The detector input is
  **mains voltage** (L, N).
- Board hand-built on perfboard.

## Files

| Folder | Content |
|---|---|
| [`2021/`](2021/README.md) | original material: photos of the board and of the lamp assembly |

Rev. 02 will go in `v2/`, with the same layout as [gate-wifi](https://github.com/Boogs77/gate-wifi).

## Plan (rev. 02)

1. Recover the 2021 schematic, EasyEDA project and firmware.
2. Redraw the same circuit with through-hole parts, checking it for errors.
3. Board, Gerber files, BOM, 3D model and views from Fusion 360.
4. Firmware (ESPHome) without secrets.

Status (12 December 2026): photos collected; schematic and project files still to be recovered.
