# Würth Elektronik WR-CRD microSD socket

Preferred candidate for the Common PCB project: WR-CRD horizontal push-push microSD socket, order code 693071030811. The user is open to a similar compatible socket that meets the project's assembly constraint.

## Sources

| Source | Information |
|---|---|
| [Würth Elektronik datasheet](https://www.we-online.com/components/products/datasheet/693071030811.pdf) | Dimensions, recommended SMT land pattern, pin assignments, card-detect switch, and ratings. |
| [Würth Elektronik product catalogue](https://www.we-online.com/en/components/products/em/connectors/input_output_connectors) | Product family, production status, and downloadable KiCad/library resources. |
| [RS Online product listing](https://uk.rs-online.com/web/p/memory-card-connectors/2019071) | RS identifies stock number 201-9071 and MPN 693071030811; lists 0.9 mm pitch. |
| [Molex 47219-2001 product page](https://www.molex.com/en-us/products/part-detail/0472192001) and [sales drawing](https://www.molex.com/content/dam/molex/molex-dot-com/products/automated/en-us/salesdrawingpdf/472/47219/472192001_sd.pdf?inline) | Evaluated alternative: 8 contacts, hinged, 1.10 mm pitch, SMT, and no card-detect switch. |

## Project notes

- **Module alternative:** Adafruit PID 4682 is a complete microSD SPI/SDIO breakout, not the socket's manufacturer part number. The user reports its host header pitch as 2.45 mm, which meets the 1.27 mm hand-soldering threshold at the module interface; the socket is factory-mounted on the breakout. Adafruit's [guide](https://cdn-learn.adafruit.com/downloads/pdf/adafruit-microsd-spi-sdio.pdf) describes 3.3 V-only operation, SPI or SDIO signals, and card-detect with an onboard 4.7 kΩ pull-up. The board has no regulator or level shifter. Check mounting, header population, and ESP support before selecting it. The [Adafruit CAD parts directory](https://github.com/adafruit/Adafruit_CAD_Parts/tree/main/4682%20Micro%20SD%20Breakout) contains 3D models; the [PCB repository](https://github.com/adafruit/Adafruit-MicroSD-SPI-or-SDIO-card-breakout-PCB) contains EagleCAD schematic and board files.
- 8 microSD card contacts; push-push horizontal insertion.
- Includes card detect. Manufacturer pin assignment labels the switch CD; the switch is open with the card removed and closed with the card inserted.
- The socket is a passive connector. The PCB must provide the card's supply, decoupling, and signal connections; it does not translate logic levels.
- SPI mode uses CLK, CMD/MOSI, DAT0/MISO, and DAT3/chip-select. Card-detect can use a separate ESP GPIO. SPI vs SDMMC mode is not yet selected.
- RS lists 0.9 mm pitch. This is below the project's 1.27 mm minimum. Compare similar compatible sockets to find one that meets the assembly constraint; do not assume hand solderability for this candidate.
- microSD up to 32 GB is a system requirement. Confirm the selected card, formatting, and firmware/library support during implementation. Whether microSD must work during V3 development remains open.
- Molex 47219-2001 is an identified alternative socket, but its 1.10 mm termination pitch is below the 1.27 mm assembly constraint, and it has no detect switch. It does not resolve the assembly constraint as written.

The DFRobot DFR0229 module is not selected; its earlier evaluation is retained in [the DFR0229 reference note](../DFRobot%20DFR0229/README.md).
