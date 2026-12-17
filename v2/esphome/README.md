# Firmware (ESPHome)

`rgbw_lamp.yaml` is a copy of the configuration running on the installed lamps (December 2026), with
secrets, network addresses and room names replaced. The pins are the same on the 2021 board, the
perfboard version and the rev. 02 PCB. This copy has not been compiled separately.

| Function | GPIO |
|---|---|
| red / green / blue / white (PWM) | 14 / 13 / 12 / 5 |
| wall switch detector | 4 |

1. Copy `secrets.example.yaml` to `secrets.yaml` and fill it in (never commit it).
2. First flash over serial on the bare module: `esphome run rgbw_lamp.yaml`. Later updates go over WiFi.

The native API is encrypted, OTA updates ask for a password and the web page asks for a login,
with firmware upload from the page disabled.

`dark.js` forces the dark theme of the ESPHome web page.

Licensed under the [MIT license](LICENSE).
