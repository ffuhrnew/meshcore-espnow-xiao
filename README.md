# MeshCore over ESP-NOW on the XIAO ESP32S3

> **Why this exists:** I smashed the Wio-SX1262 of a XIAO ESP32S3 and wanted to do
> something useful with the ESP32S3 that survived.

Web flasher and setup: https://ffuhrnew.github.io/meshcore-espnow-xiao/

| Device | Hardware | Image (trifecta-beta16) |
|---|---|---|
| Companion | XIAO ESP32S3 | ESP32_S3_Zero_comp_radio_bridge_espnow_dual |
| Bridge | XIAO ESP32S3 + Wio-SX1262 | Xiao_S3_WIO_repeater_bridge_espnow_ip |

Firmware from https://github.com/smellyspice/MeshCore (MIT, unofficial beta).
The workflow downloads the images at deploy time and checks them against `firmware.sha256`.
No keys or passwords are stored here.

## Steps
1. Flash, then unplug and replug.
2. On the web page, set the same channel and key on both devices.
3. MeshCore app: Bluetooth, PIN 123456.

The bridge only needs power and must be within ESP-NOW range of the companion.
