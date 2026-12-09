# Heltec WiFi LoRa 32 V4 references

Downloaded from manufacturer/primary sources on 2026-12-08. The PDFs and PNG were checked for their expected file signatures.

| Local file | Source | Notes |
|---|---|---|
| `WiFi_LoRa_32_V4.2.0.pdf` | https://resource.heltec.cn/download/WiFi_LoRa_32_V4/datasheet/WiFi_LoRa_32_V4.2.0.pdf | V4.2 datasheet, including pin definitions and schematic section. |
| `WiFi_LoRa_32_V4.3.1_Datasheet.pdf` | https://s.heltec.cn/download/WiFi_LoRa_32_V4/datasheet/WiFi_LoRa_32_V4.3.1_Datasheet.pdf | V4.3.1-named datasheet. Its published pin map appears to show GPIO5 as ADC-capable and GPIO46 as FEM_PA. |
| `WiFi_LoRa_32_V4.1_alpha.pdf` | https://resource.heltec.cn/download/WiFi_LoRa_32_V4/datasheet/WiFi_LoRa_32_V4.1_alpha.pdf | Alpha reference; not assumed to represent a production unit. |
| `WiFi_LoRa_32_V4.2_Schematic.pdf` | https://resource.heltec.cn/download/WiFi_LoRa_32_V4/Schematic/WiFi_LoRa_32_V4.2.pdf | Revision-specific V4.2 schematic. |
| `HTIT-WB32LAF_V4.3.pdf` | https://resource.heltec.cn/download/WiFi_LoRa_32_V4/Schematic/HTIT-WB32LAF_V4.3.pdf | Revision-specific V4.3 schematic. |
| `V4_pinmap.png` | https://resource.heltec.cn/download/WiFi_LoRa_32_V4/Pinmap/V4_pinmap.png | Manufacturer pin-map image; does not identify the user's PCB revision. |
| `ESP32-S3_Datasheet.pdf` | https://documentation.espressif.com/esp32-s3_datasheet_en.pdf | Espressif chip datasheet, supplemental to Heltec board-specific references. |

## Revision and pin-allocation cautions

- The user-provided board image identifies an R2 OLED version with the 8-pin GNSS interface, but does not reveal PCB revision.
- V4.2 uses GPIO5 as ADC and GPIO46 for FEM_PA. The V4.3 schematic and V4.3.1 update log move FEM control to GPIO5 and release GPIO46. The V4.3.1-named datasheet pin map still shows the older mapping and appears stale for these nets. Reserve GPIO5 across revisions; GPIO46 remains masked by user direction.
- The user has confirmed carrier support for V3, V4 R2 and V4 R8. GPIO4, GPIO6, GPIO26, GPIO47 and GPIO48 are screened as candidates in the currently available maps, but must remain unavailable until exact schematics and all in-scope hardware revisions confirm common availability. GNSS, LoRa, OLED, USB, power-control, battery-sense, UART and boot-strapping functions remain reserved/conditional as recorded in the Phase 1 review.
- V3 and V4 R8 source files are stored in the adjacent `Heltec WiFi LoRa 32 V3` and `Heltec WiFi LoRa 32 V4 R8` folders. V3 lacks a native GNSS connector and solar interface; R8 has variant-specific control-pin changes. The shared carrier still needs a mechanical and interface solution for all three supported boards; V3 development does not require a GNSS interface.


