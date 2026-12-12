# Perfboard version

Same arrangement as the board built in 2021, on a 20 x 22 hole perfboard (2.54 mm pitch,
about 54 x 59 mm). Holes are named from the component side: columns A-T from the left, rows 1-22
from the top. The Q1-Q4 transistors and the heat sink stick out of the board, as in 2021.

![Component side](layout_top.png)

![Solder side](wiring_bottom.png)

## 3D model

![3D view](3d_components.png)
![3D solder side](3d_solder_side.png)

`rgbw_lamp_perfboard.step`, nominal component sizes.

## Before fitting the ESP-12F

Power the board with 24 V **without the module** and turn RV1 until J3 `3V3` reads 3.3 V.
R7 (270 ohm) limits the output to about 3.6 V with a 500 ohm trimmer; do not use a larger trimmer.

## What is not in the 2021 schematic

The supply (IC1, R7, RV1, C1, C2) and the boot resistors (R5 on EN, R6 on GPIO15) are **not** in the
2021 schematic. They are the standard circuits, not copied from the original board: check them
against it if you can see its solder side.

The ESP-12F pins are 2 mm apart and do not fit the 2.54 mm grid: solder a short wire to each
used pad and bend it into the hole shown.

## Parts

| Part | Value | Holes |
|---|---|---|
| Q1 | BD137 (R) | B=A3, C=A4, E=A5 |
| Q2 | BD137 (G) | B=A7, C=A8, E=A9 |
| Q3 | BD137 (B) | B=A11, C=A12, E=A13 |
| Q4 | BD137 (W) | B=A15, C=A16, E=A17 |
| R1 | 330 | 1=C3, 2=G3 |
| R2 | 1k | 1=C7, 2=G7 |
| R3 | 1k | 1=C11, 2=G11 |
| R4 | 1k | 1=C15, 2=G15 |
| IC1 | LM317T + heatsink | ADJ=I2, OUT=J2, IN=K2 |
| RV1 | 500 | 1=I4, 2=J4, 3=K4 |
| R7 | 270 | 1=H6, 2=L6 |
| C1 | 100n | 1=M2, 2=M4 |
| C2 | 100u 35V | +=P2, -=P4 |
| R5 | 10k | 1=M6, 2=Q6 |
| R6 | 10k | 1=K16, 2=O16 |
| U1 | ESP-12F | VCC=K8, IO13=L8, IO12=M8, IO14=N8, EN=P8, GND=K14, IO15=L14, IO4=N14, IO5=O14 |
| J1 | 24 V in | +=T3, -=T5 |
| J2 | LED strips | W=I21, B=K21, G=M21, R=O21, +=Q21 |
| J3 | switch detector | -=T14, OUT=T16, 3V3=T18 |

## Wires (solder side)

| Net | From | To |
|---|---|---|
| +24V | J1.+ (T3) | C1.1 (M2) |
| +24V | C1.1 (M2) | IC1.IN (K2) |
| +24V | J1.+ (T3) | J2.+ (Q21) |
| GND | J1.- (T5) | C2.- (P4) |
| GND | C2.- (P4) | C1.2 (M4) |
| GND | C1.2 (M4) | RV1.3 (K4) |
| GND | J1.- (T5) | J3.- (T14) |
| GND | J3.- (T14) | R6.2 (O16) |
| GND | R6.2 (O16) | U1.GND (K14) |
| GND | RV1.3 (K4) | Q1.E (A5) |
| GND | Q1.E (A5) | Q2.E (A9) |
| GND | Q2.E (A9) | Q3.E (A13) |
| GND | Q3.E (A13) | Q4.E (A17) |
| +3V3 | IC1.OUT (J2) | R7.1 (H6) |
| +3V3 | R7.1 (H6) | R5.1 (M6) |
| +3V3 | R5.1 (M6) | U1.VCC (K8) |
| +3V3 | IC1.OUT (J2) | C2.+ (P2) |
| +3V3 | R5.1 (M6) | J3.3V3 (T18) |
| ADJ | IC1.ADJ (I2) | RV1.1 (I4) |
| ADJ | RV1.1 (I4) | RV1.2 (J4) |
| ADJ | RV1.2 (J4) | R7.2 (L6) |
| EN | R5.2 (Q6) | U1.EN (P8) |
| IO15 | U1.IO15 (L14) | R6.1 (K16) |
| IO14 | U1.IO14 (N8) | R1.2 (G3) |
| IO13 | U1.IO13 (L8) | R2.2 (G7) |
| IO12 | U1.IO12 (M8) | R3.2 (G11) |
| IO5 | U1.IO5 (O14) | R4.2 (G15) |
| B_R | R1.1 (C3) | Q1.B (A3) |
| B_G | R2.1 (C7) | Q2.B (A7) |
| B_B | R3.1 (C11) | Q3.B (A11) |
| B_W | R4.1 (C15) | Q4.B (A15) |
| LED_R | Q1.C (A4) | J2.R (O21) |
| LED_G | Q2.C (A8) | J2.G (M21) |
| LED_B | Q3.C (A12) | J2.B (K21) |
| LED_W | Q4.C (A16) | J2.W (I21) |
| SW | U1.IO4 (N14) | J3.OUT (T16) |
