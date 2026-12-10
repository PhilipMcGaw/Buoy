# Würth Elektronik WR-CRD microSD socket

Selected direct microSD socket for the Common PCB development design: Würth Elektronik WR-CRD horizontal push-push socket, MPN 693071030811. The RS listing (Stock No. 201-9071) showed stock when checked on 2026-12-10. This is the socket selection, not a complete breakout module.

## Sources

| Source | Information |
|---|---|
| [Würth Elektronik datasheet](https://www.we-online.com/components/products/datasheet/693071030811.pdf) | Dimensions, recommended SMT land pattern, pin assignments, card-detect switch, and ratings. |
| [Würth Elektronik product catalogue](https://www.we-online.com/en/components/products/em/connectors/input_output_connectors) | Product family, production status, and downloadable KiCad/library resources. |
| [RS Online product listing](https://uk.rs-online.com/web/p/memory-card-connectors/2019071) | RS identifies stock number 201-9071 and MPN 693071030811; lists 0.9 mm pitch and showed stock on 2026-12-10. |

## Project notes

- **Alternative retained as historical research:** Adafruit PID 4682 is a complete microSD SPI/SDIO breakout, not a socket. The user requires a socket purchasable from RS; do not use this module for the current direct-socket design. Its prior evaluation remains available in project history.
- 8 microSD card contacts; push-push horizontal insertion.
- Includes card detect. The mechanical switch is optional in this project: firmware will probe card presence at power-up, and powered card removal is not expected. No GPIO is required for card detect.
- The socket is a passive connector. The PCB must provide the card's supply, decoupling, and signal connections; it does not translate logic levels.
- The user selected SPI mode. Its signals are CLK, CMD/MOSI, DAT0/MISO, and DAT3/chip-select. Card detect is not required under the power-up probe approach. The WIZ820io shares the SPI data/clock lines with a separate chip select; verify carrier signal integrity and firmware/driver switching. Confirm software/card support up to 32 GB.
- RS lists 0.9 mm pitch. The user has explicitly allowed microSD card-holder contact pitch to deviate below 1.27 mm; the general 1.27 mm minimum remains for other connectors/components.
- microSD up to 32 GB is a system requirement. Confirm the selected card, formatting, and firmware/library support during implementation. V3 development is outside the current carrier scope.
