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
- Heltec's V4.3.1 hardware update log says GPIO5 was reassigned as FEM control and GPIO46 became available for user applications. This conflicts with the pin map included in the V4.3.1-named datasheet and the supplied pin-map image. Treat GPIO5 as unavailable pending revision-specific confirmation. GPIO46 remains masked as unavailable by user direction.
- To tolerate uncertain R2 board revisions, current conservative candidate GPIOs are GPIO4, GPIO6, GPIO26, GPIO47 and GPIO48, pending schematic review. GNSS, LoRa, OLED, USB, power-control, battery-sense, UART and boot-strapping functions remain reserved/conditional as recorded in the Phase 1 review.
- This reference set does not establish support for the separate V4-R8 variant. Reassess if R8 is a procurement possibility.
