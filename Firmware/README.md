# Firmware

Firmware projects for the Buoy controller.

Each microcontroller project is an Arduino IDE sketch. The sketch directory
and its primary `.ino` file MUST have the same name.

- [ESP32-S3](Buoy_ESP/README.md)
- [ATtiny1614/1616](Buoy_ATtiny/README.md)

The ATtiny1614 and ATtiny1616 share one sketch and one application codebase.
Select the fitted device using the Arduino IDE board configuration and
megaTinyCore. Do not create separate 1614 and 1616 firmware projects.
