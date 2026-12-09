# WIZnet Ethernet references

Reference notes for evaluating the WIZnet WIZ820io module (RS Stock No. 758-1032). The module uses a W5200 controller; it is not a W5100 or W5100S module.

## Source documents

| Document | Source | Notes |
|---|---|---|
| W5200 Datasheet v1.2.6 | [RS Online PDF](https://docs.rs-online.com/b59d/0900766b810f305a.pdf) | Chip-level electrical, SPI, and TCP/IP controller details. |
| WIZ820io User Manual v1.0 | [RS Online PDF](https://docs.rs-online.com/5632/0900766b810f36ab.pdf) | Module pinout, dimensions, connector pitch, reset timing, and module-level functions. |
| RS product listing, stock 758-1032 | [WIZ820io Networking Module](https://uk.rs-online.com/web/p/networking-modules/7581032) | RS identifies the product as WIZ820io based on W5200, with integrated RJ45 MAG-JACK and 3.3 V supply. |
| WIZnet lifecycle and support notice | [WIZ820io product page](https://docs.wiznet.io/Product/Modules/Ethernet-Module/wiz820io) | WIZnet says the module is not recommended for new designs and technical support has ended. |
| WIZnet driver repository | [ioLibrary_Driver](https://github.com/Wiznet/ioLibrary_Driver) | Repository lists W5200 support; this conflicts with the WIZ820io product-page statement that W5200 is not supported by ioLibrary. Verify against the selected firmware stack. |

## Module facts relevant to this project

- The module includes W5200, Ethernet PHY, RJ45 connector with magnetics, and supporting components.
- Host interface is SPI, modes 0 or 3. SPI MOSI, SCLK, and MISO can be shared with compatible devices; nSS must be dedicated to this module.
- Other module signals are active-low nINT, active-high PWDN, and active-low nRESET. The manual specifies a reset assertion of at least 2 us and a 150 ms wait after reset release before the PLL is stable.
- The module uses two 1x6 headers at 2.54 mm pitch. The PCB is 23 mm x 25 mm.
- The module operates from 3.3 V and supports 10/100BASE-TX. The W5200 provides eight hardware sockets and 32 KB internal TX/RX buffers.
- No module GPIO allocation is frozen. SPI sharing with microSD, reset handling, PWDN strapping, supply draw within the 500 mA system budget, and software compatibility remain to be verified.

## Local file status

The RS Online PDFs are linked above but were not downloaded into this folder. Direct HTTPS downloads from the execution environment failed because Windows could not complete the certificate revocation check. Certificate validation was not disabled. The source links and extracted reference details are retained here pending a verified local copy.
