# RGBW ceiling lamp

A round ceiling lamp turned into a WiFi RGBW light. An LED panel body holds strips with four
channels (red, green, blue, white), and a small hand-built ESP-12F board drives them. The wall
switch keeps working, and the lamp is also controlled from Home Assistant.

Built in early 2021. In December 2026 the board was redrawn (rev. 02) and the firmware added here.

![Inside the lamp: controller board and switch detector](images/inside_lamp.jpg)

*Inside the lamp: the controller board (top) and the wall switch detector (bottom).*

## How it works

```mermaid
flowchart LR
    SW[Wall switch] -- mains --> DET[Mains voltage detector<br/>optocoupler module]
    DET -- GPIO4 --> ESP[ESP-12F]
    HA[Home Assistant] <-- WiFi --> ESP
    ESP -- 4 PWM outputs --> Q[4 transistors]
    Q --> LED[24 V RGBW strips]
    PSU[24 V supply] --> LED
    PSU --> REG[LM317, 3.3 V] --> ESP
```

- **Colours.** Each colour has its own transistor, which switches the negative side of the strips.
  The ESP sets the brightness with PWM.
- **Wall switch.** It does not cut power to the lamp. A separate module detects whether the switch
  line has mains voltage, and every flip of the switch toggles the light.
- **Network.** ESPHome firmware: Home Assistant API, a web page on the lamp, updates over WiFi.

No mains voltage reaches the controller board: it stays on the detector module (and the 24 V supply).

## The lamp

![LED strips on the round plate](images/strips.jpg)

Short lengths of strip are stuck in rows on the round metal plate and joined end to end with five
wires (+24 V and the four colours). The cable through the plate goes to the controller on the back.

## The 2021 board

Hand-wired on perfboard.

![The 2021 board, numbered](images/board_2021_numbered.jpg)

| # | Part | What it does |
|---|---|---|
| 1 | 4 x BD137 | switch the red, green, blue and white channels |
| 2 | base resistors (330 ohm, 3 x 1k) | link the ESP outputs to the transistors |
| 3 | ESP-12F | WiFi module running the lamp |
| 4 | multiturn trimmer | sets the regulator output to 3.3 V |
| 5 | TO-220 regulator with heatsink (LM317 in rev. 02) | makes 3.3 V from 24 V |
| 6 | capacitors | filter the supply |
| 7 | 5-way terminal | to the strips: W, B, G, R, + |
| 8 | 3-way terminal | to the switch detector: 3.3 V, signal, ground |
| 9 | 2-way terminal | 24 V input |

The [2021 schematic](2021/schema/) does not show the supply part of the board.

## Rev. 02 (December 2026)

The same circuit, redrawn so it can be rebuilt. Two ways to build it:

### On perfboard, like the original

| Placement | Wiring, solder side |
|---|---|
| ![Component placement](v2/perfboard/layout_top.png) | ![Wiring](v2/perfboard/wiring_bottom.png) |

Hole-by-hole table and 3D model in [`v2/perfboard/`](v2/perfboard/README.md).

### As a PCB

![3D view of the PCB](v2/images/3d_front.png)

72 x 66 mm, two layers, through-hole parts, with MOSFETs instead of the BD137. Schematic, board,
Gerber files, BOM and 3D model in [`v2/`](v2/README.md).

## Firmware

[`v2/esphome/`](v2/esphome/README.md): the ESPHome configuration running on the installed lamps,
without passwords. It works with the 2021 board and with rev. 02 (same pins).

| Function | Pin |
|---|---|
| Red | GPIO14 |
| Green | GPIO13 |
| Blue | GPIO12 |
| White | GPIO5 |
| Wall switch | GPIO4 |

## What is in this repository

| Folder | Content |
|---|---|
| [`2021/`](2021/README.md) | original material: schematic and photos |
| [`v2/`](v2/README.md) | rev. 02: perfboard drawings, PCB files, firmware |
| `images/` | pictures used in this page, cut from the 2021 photos |

## Status

The 2021 lamps are in use. **Rev. 02 has not been built or tested.** Still to do: measure the strip
current, and check the supply wiring against the original board.

## Related

More devices of the same kind: [esphome-projects](https://github.com/Boogs77/esphome-projects).

## License

Hardware: [CERN-OHL-P-2.0](LICENSE). Firmware: [MIT](v2/esphome/LICENSE).
