# DFRobot DFR0229 microSD module

Historical evaluation note for RS Stock No. 216-3754, manufacturer part DFR0229. The user later rejected this module in favour of a Würth WR-CRD microSD socket. This folder is retained for decision history and source provenance; DFR0229 is not an active candidate.

## Sources

| Source | Information |
|---|---|
| [DFRobot DFR0229 product page](https://www.dfrobot.com/product-875.html) | Module overview and 5 V, SPI, 20 mm x 28 mm specifications. |
| [DFRobot Wiki](https://wiki.dfrobot.com/dfr0229/) | Product specifications, pinout, sample use. |
| [DFR0229 Schematic v1.0.pdf](DFR0229%20Schematic%20v1.0.pdf) ([manufacturer source](https://dfimg.dfrobot.com/enshop/image/data/DFR0229/MicroSD%20ModuleV1.0_Sch.pdf)) | Module schematic. |
| [DFRobot support response on 3.3 V MCU use](https://www.dfrobot.com/forum/topic/335238) | Says the module is 5 V and requires a logic-level converter between the module and a 3.3 V MCU. |

## Project assessment

- The module uses SPI and exposes MISO, SCK, chip-select, MOSI, GND, and 5 V on its host connector.
- DFRobot specifies 5 V operation and a 20 mm x 28 mm board. It is intended for Arduino UNO/Mega-style use.
- A Heltec ESP32-S3 uses 3.3 V GPIO. Do not connect this module directly; DFRobot's support response calls for logic-level conversion.
- No card-detect signal is listed on the module's six-pin host interface.
- DFRobot's sample material recognises SDHC cards, but does not explicitly confirm this module with a 32 GB card. Verify the target card and library in prototype use.
- A shared SPI bus with a 3.3 V Ethernet module is not established. The mixed logic voltages need an intentional bus-translator and chip-select design, or separate SPI wiring.
- This is an evaluated candidate only. Interface selection, V3 support, and GPIO assignments remain open.

The DFR0229 schematic PDF is stored in this folder under the descriptive filename above.
