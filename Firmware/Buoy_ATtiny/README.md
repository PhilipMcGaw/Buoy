# Buoy ATtiny1614/1616 firmware

Open `Buoy_ATtiny.ino` in Arduino IDE.

This is one shared firmware project for the mutually exclusive ATtiny1614
and ATtiny1616 population options. Select the device in Arduino IDE using
megaTinyCore. Use compile-time conditionals only where the hardware differs.

Keep the primary sketch file named exactly as its containing directory.
Supporting project source files can be added under `src/` when needed.
