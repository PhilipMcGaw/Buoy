# WIZnet Ethernet references

Reference notes for evaluating the WIZnet WIZ820io module (RS Stock No. 758-1032). The module uses a W5200 controller; it is not a W5100 or W5100S module.

## Source documents

| Document | Source | Notes |
|---|---|---|
| [W5200 Datasheet v1.2.6.pdf](W5200%20Datasheet%20v1.2.6.pdf) | [RS Online PDF](https://docs.rs-online.com/b59d/0900766b810f305a.pdf) | Chip-level electrical, SPI, and TCP/IP controller details. |
| [WIZ820io User Manual v1.0.pdf](WIZ820io%20User%20Manual%20v1.0.pdf) | [RS Online PDF](https://docs.rs-online.com/5632/0900766b810f36ab.pdf) | Module pinout, dimensions, connector pitch, reset timing, and module-level functions. |
| RS product listing, stock 758-1032 | [WIZ820io Networking Module](https://uk.rs-online.com/web/p/networking-modules/7581032) | RS identifies the product as WIZ820io based on W5200, with integrated RJ45 MAG-JACK and 3.3 V supply. |
| WIZnet lifecycle and support notice | [WIZ820io product page](https://docs.wiznet.io/Product/Modules/Ethernet-Module/wiz820io) | WIZnet says the module is not recommended for new designs and technical support has ended. |
| WIZnet driver repository | [ioLibrary_Driver](https://github.com/Wiznet/ioLibrary_Driver) | Repository lists W5200 support; this conflicts with the WIZ820io product-page statement that W5200 is not supported by ioLibrary. Firmware is planned for later; retain this as a firmware bring-up note, not a hardware circuit-design gate. |

## Module facts relevant to this project

- The module includes W5200, Ethernet PHY, RJ45 connector with magnetics, and supporting components.
- Host interface is SPI, modes 0 or 3. SPI MOSI, SCLK, and MISO can be shared with compatible devices; nSS must be dedicated to this module.
- Other module signals are active-low nINT, active-high PWDN, and active-low nRESET. The manual specifies a reset assertion of at least 2 us and a 150 ms wait after reset release before the PLL is stable.
- The module uses two 1x6 headers at 2.54 mm pitch. The PCB is 23 mm x 25 mm.
- The module operates from 3.3 V and supports 10/100BASE-TX. The W5200 provides eight hardware sockets and 32 KB internal TX/RX buffers.
- The current provisional map assigns SPI to ESP32-S3 GPIO15/16/48, chip select to ESP32-S3 GPIO47, and active-low reset to an ATtiny1614/1616 GPIO. No microSD device shares the bus. Exact ATtiny1614/1616 pin assignment, reset and power-up circuitry, PWDN handling, and supply draw within the 250 mA system budget remain open. Firmware and driver-stack compatibility remain development work.

## Local file status

Both PDFs are stored in this folder under descriptive filenames. Their filenames were matched to the RS Online source URLs above.
