# MeshCore über ESP-NOW auf dem XIAO ESP32S3

Web-Flasher und Einrichtung: GitHub Pages dieses Repos.

| Gerät | Hardware | Image (trifecta-beta16) |
|---|---|---|
| Companion | XIAO ESP32S3 | ESP32_S3_Zero_comp_radio_bridge_espnow_dual |
| Brücke | XIAO ESP32S3 + Wio-SX1262 | Xiao_S3_WIO_repeater_bridge_espnow_ip |

Die Firmware stammt aus https://github.com/smellyspice/MeshCore (MIT, inoffizielle Beta).
Der Workflow lädt die Images beim Veröffentlichen und prüft sie gegen `firmware.sha256`.
Hier liegen keine Schlüssel oder Passwörter.

## Ablauf
1. Flashen, ab- und anstecken.
2. Auf der Seite bei beiden Geräten denselben Kanal und Schlüssel setzen.
3. MeshCore-App: Bluetooth, PIN 123456.

Die Brücke braucht nur Strom und muss in ESP-NOW-Reichweite des Companions stehen.
