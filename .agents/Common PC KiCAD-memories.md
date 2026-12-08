# Common PC KiCAD - Project memories

## Current context

- The active project folder is `Common PC KiCAD/`.
- Work is in Phase 1 - Requirements and Source Review. No architecture, individual GPIO allocation, detailed circuit, or schematic is frozen.
- Follow the phase gates and evidence rules in [Common PC KiCAD project rules](Common%20PC%20KiCAD.md) and the user-supplied KiCad generation prompt. The live records are [Phase 1 - Requirements and Source Review](../Common%20PC%20KiCAD/Phase%201%20-%20Requirements%20and%20Source%20Review.md), [GPIO conflicts and assignments](../Common%20PC%20KiCAD/GPIO%20conflicts%20and%20assignments.md), and [Heltec reference index](../Common%20PC%20KiCAD/References/Heltec%20WiFi%20LoRa%2032%20V4/README.md).

## Dated decisions and context

### 2026-12-08

- **Controller support scope:** the user has confirmed support for WiFi LoRa 32 V3, V4 R2 and V4 R8. The supplied image depicts the V4 R2 OLED/GNSS form; the three boards have different MCU/memory, connector and GPIO-control details. Keep their reference material separate and do not assume pin compatibility.
- **GNSS:** Use a Heltec-supplied receiver through the SH1.25-8Pin interface; the exact receiver model is not fixed. V4 R2/R8 have native interfaces with different control-pin maps. The carrier must provide the same interface for V3, which has no native socket. Connector placement, orientation, pin order and host signal mapping remain open.
- **GPIO constraints:** A GPIO is usable only if availability is guaranteed across V3, V4 R2, V4 R8 and every in-scope hardware revision; otherwise treat it as unavailable. GPIO46 is unavailable by user direction. Reserve GPIO5 because its role changes. GPIO4, GPIO6, GPIO26, GPIO47 and GPIO48 are screened across published pin maps but not allocated pending the complete source comparison. V4 R8 moves several onboard control roles; see the GPIO record.
- **Power sources:** bench supply is 5 V DC; nominal installed supply uses Li-ion cells and solar. The gateway field input is a Poka-Yoke, non-polarised terminal intended to accept 5-24 V DC or 24 V AC at 50-60 Hz irrespective of wire orientation. Input conditioning includes bridge rectification, smoothing, and hold-up. Input voltage/current tolerances, transient envelope, hold-up target, source interaction, battery configuration/charging, and solar envelope remain open.
- **External-device rail:** provide 5.2 V DC for external RS-485 devices. Boost the cell supply as needed and condition the external PSU input to this rail, including when the input is 5 V DC. Combined RS-485 external-device load is currently estimated as unlikely to exceed 500 mA; this is not a guaranteed maximum. Required current limit and hold-up duration remain open.
- **Addressable status LEDs:** PCB-mounted, chained NeoPixel-compatible LEDs, up to 8, are required for visible buoy status and are to be fitted on other board variants for status indication. Exact pixel type/count, brightness, power budget, and control interface remain open. Budget their current separately from the RS-485 load estimate.
- **Deferred functions:** bridge loads/stages, auxiliary digital/analogue field I/O, and CAN are deferred from the initial design; do not allocate pins or select circuits for them now.
- **Reference files:** Heltec and Espressif documents are indexed in the [V3 references](../Common%20PC%20KiCAD/References/Heltec%20WiFi%20LoRa%2032%20V3/README.md), [V4 R2 references](../Common%20PC%20KiCAD/References/Heltec%20WiFi%20LoRa%2032%20V4/README.md), and [V4 R8 references](../Common%20PC%20KiCAD/References/Heltec%20WiFi%20LoRa%2032%20V4%20R8/README.md).
