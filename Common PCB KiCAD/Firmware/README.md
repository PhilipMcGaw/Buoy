# Firmware

Firmware projects for the Buoy controller. Firmware design notes and the generated API reference configuration are maintained in [docs](docs/index.md).

Each microcontroller project is an Arduino IDE sketch. The sketch directory
and its primary `.ino` file MUST have the same name.

- [ESP32-S3](Buoy_ESP/README.md)
- [ATtiny1614/1616](Buoy_ATtiny/README.md)

The ATtiny1614 and ATtiny1616 share one sketch and one application codebase.
Select the fitted device using the Arduino IDE board configuration and
megaTinyCore. Do not create separate 1614 and 1616 firmware projects.

## Documentation

The firmware API reference is generated with Doxygen. See [the documentation landing page](docs/index.md) for the local build command and documentation structure. GitHub Actions builds the HTML reference and publishes it as a workflow artifact; generated HTML is not committed.

## Software engineering requirements

All new and materially changed firmware MUST follow the repository's
[Embedded and Robotic Software Engineering Standard (ERSES)](../../.agents/engineering_software_standard.md).
Apply the Power of 10 principles in proportion to the software assurance
class, with particular attention to bounded loops and buffers, predictable
resource use, explicit interface validation, checked return values, and
defined fault behaviour.

Existing firmware is grandfathered. Do not refactor untouched legacy code
solely for compliance.
