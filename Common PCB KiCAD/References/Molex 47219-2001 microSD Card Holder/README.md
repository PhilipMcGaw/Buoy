# Molex 47219-2001 microSD card holder

Evaluated alternative for the Common PCB microSD interface. The user identified this socket from the Adafruit 4682 breakout's EagleCAD package description.

## Sources

| Source | Information |
|---|---|
| [Molex product page](https://www.molex.com/en-us/products/part-detail/0472192001) | Manufacturer part identity and product specifications. |
| [Molex sales drawing](Molex%2047219-2001%20Sales%20Drawing.pdf) ([online source](https://www.molex.com/content/dam/molex/molex-dot-com/products/automated/en-us/salesdrawingpdf/472/47219/472192001_sd.pdf?inline)) | Mechanical dimensions and recommended PCB land pattern. |
| [Adafruit EagleCAD schematic](https://github.com/adafruit/Adafruit-MicroSD-SPI-or-SDIO-card-breakout-PCB/blob/master/Adafruit%20SDIO%20microSD.sch) | The `MICROSD_FLIP` package description identifies Molex drawing `472192001_sd.pdf`. |

## Project notes

- 8-contact, 1.10 mm pitch, surface-mount, hinged microSD holder.
- No card-detect switch. Card detect is desirable in the project, so this is a trade-off against the Würth WR-CRD socket.
- Its fine contact pitch is allowed by the user's explicit microSD card-holder pitch exception; the 1.27 mm minimum remains for other connectors and components.
- Selection remains open. Confirm card retention style, whether card detect is needed, exact footprint/land pattern, and assembly process during architecture and circuit design.
