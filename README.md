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
| [`2021/`](2021/README.md) | original material: schematic, photos of the board and of the lamp assembly |

## Rev. 02 (December 2026)

[`v2/`](v2/README.md): a [perfboard version](v2/perfboard/README.md) with wiring drawings and a PCB
version with Gerber files, BOM and 3D model, same layout as [gate-wifi](https://github.com/Boogs77/gate-wifi).

![3D view](v2/images/3d_front.png)

The firmware running on the lamps is in [`v2/esphome/`](v2/esphome/README.md).

To do: measure the strip current, check the supply wiring against
the original board. Nothing of rev. 02 has been built or tested.

## License

Hardware: [CERN-OHL-P-2.0](LICENSE). Firmware: [MIT](v2/esphome/LICENSE).
