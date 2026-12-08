# Heltec WiFi LoRa 32 V3 references

Official Heltec source files downloaded on 2026-12-08. File signatures were checked after download.

| Local file | Manufacturer source | Notes |
|---|---|---|
| `WiFi_LoRa_32_V3.2_Schematic_Diagram.pdf` | https://resource.heltec.cn/download/WiFi_LoRa_32_V3/WiFi_LoRa_32_V3.2_Schematic_Diagram.pdf | V3.2 board schematic. |
| `Wi-Fi_LoRa32_V3.2_Pinmap.png` | https://resource.heltec.cn/download/WiFi_LoRa_32_V3/Wi-Fi_LoRa32_V3.2_Pinmap.png | V3.2 pin map. |

Product documentation: https://wiki.heltec.org/docs/devices/open-source-hardware/esp32-series/lora-32/wifi-lora-32-v3/

## Compatibility notes

The V3 is in the user-confirmed carrier support scope. Heltec compares it with V4 as an ESP32-S3FN8 board with a 36-pin peripheral interface, CP2102 USB-to-serial, and no native solar or GNSS interface. The carrier-side SH1.25-8Pin GNSS interface is required for V3; connector placement and host signal mapping remain unresolved. Fit against V4's 40-pin interface also remains unresolved. These files cover V3.2; verify any other supplied V3 hardware revision before treating GPIO availability as guaranteed.
