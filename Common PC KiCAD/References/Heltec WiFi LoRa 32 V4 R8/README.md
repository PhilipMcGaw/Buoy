# Heltec WiFi LoRa 32 V4 R8 references

Official Heltec source files downloaded on 2026-12-08. File signatures were checked after download.

| Local file | Manufacturer source | Notes |
|---|---|---|
| `HTIT-WBR8H_V4.3.2.pdf` | https://resource.heltec.cn/download/WiFi_LoRa_32_V4-R8/Schematic/HTIT-WBR8H_V4.3.2.pdf | V4 R8 board schematic. |
| `WiFi LoRa 32 V4 R8 Pinmap.png` | https://resource.heltec.cn/download/WiFi_LoRa_32_V4-R8/pinmap/lora%20_32_v4-R8%20pinmap.png | R8 pin map. The manufacturer source filename is `lora _32_v4-R8 pinmap.png`. |

Product documentation: https://wiki.heltec.org/docs/devices/open-source-hardware/esp32-series/lora-32/wifi-lora-32-v4_r8_board/

## Compatibility notes

The V4 R8 is in the user-confirmed carrier support scope and is a distinct ESP32-S3R8 variant. Heltec documents 8 MB PSRAM and 16 MB external flash. Relative to V4 R2, its main control-pin changes include Vext_Ctrl GPIO36 to GPIO40, VGNSS_Ctrl GPIO34 to GPIO42, LED GPIO35 to GPIO46, PA_CTX on GPIO5, and removal of GNSS_RST and ADC_Ctrl. GPIO46 is unavailable by user direction. Confirm connector orientation and pin order against the schematic before circuit design.
