# Buoy ESP32-S3 firmware

Open `Buoy_ESP.ino` in Arduino IDE.

Keep the primary sketch file named exactly as its containing directory.
Supporting project source files can be added under `src/` when needed.

## Supported hardware

The same application sketch is intended to support both revisions of the
Heltec WiFi LoRa 32 V4:

- V4.2
- V4.3

The hardware revision must be selected correctly in the Arduino IDE build
configuration. In particular, the LoRa front-end module (FEM) selection is
revision-dependent.

### Arduino IDE configuration

Install and select the Heltec ESP32 board package, then select
**Heltec WiFi LoRa 32 V4** as the board.

Under **Tools → LoRa FEM**, select the setting matching the physical board:

| Board revision | LoRa FEM setting |
|---|---|
| V4.2 | `USE_GC1109_PA` |
| V4.3 | `USE_KCT8103L_PA` |

Do not rely on a default FEM setting when building firmware. Record the
selected board revision and FEM setting with the build, and ensure the
selection is checked before flashing a unit.

The firmware must not assume that it can automatically detect the PCB
revision. No reliable software revision-detection mechanism has yet been
established.

### V4.3 memory variants

Heltec also supplies V4.3 boards with different ESP32-S3 memory variants
(including R2 and R8). Treat this as a separate memory/build consideration;
do not confuse the memory variant with the V4.2/V4.3 LoRa FEM selection.
Avoid relying on a particular PSRAM capacity unless it is explicitly
confirmed by the selected board configuration and physical module.

## Implementation status

Support for both revisions is a firmware requirement. The actual board/FEM
configuration must be verified against the installed Heltec board package
and its current examples before LoRa initialisation is implemented.
