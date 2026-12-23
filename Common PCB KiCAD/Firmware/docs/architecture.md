# Firmware architecture

## Scope

This page records the architecture shared by the Buoy firmware projects.
Keep confirmed design decisions here; mark proposals and unresolved details
explicitly rather than presenting them as implemented behaviour.

## Firmware projects

| Project | Target | Source project |
|---|---|---|
| Buoy ESP | Heltec WiFi LoRa 32 V4 (ESP32-S3) | [Buoy_ESP](../Buoy_ESP/README.md) |
| Buoy ATtiny | ATtiny1614 or ATtiny1616 | [Buoy_ATtiny](../Buoy_ATtiny/README.md) |

The ATtiny1614 and ATtiny1616 use one shared Arduino IDE sketch. Device
selection is made through the Arduino IDE board configuration and
megaTinyCore.

## ESP hardware revision support

The Buoy ESP application shall use one Arduino IDE sketch for both the
Heltec WiFi LoRa 32 V4.2 and V4.3 hardware revisions.

The LoRa front-end module differs by revision, so the Arduino IDE board
configuration must select the matching LoRa FEM setting:

| Heltec revision | Required LoRa FEM setting |
|---|---|
| V4.2 | `USE_GC1109_PA` |
| V4.3 | `USE_KCT8103L_PA` |

This is a build-time hardware configuration, not an application-level
revision auto-detection feature. Do not assume that firmware can identify
the PCB revision automatically. A build must not silently use an unverified
FEM setting.

Heltec V4.3 R2/R8 memory variants are a separate consideration from the
V4.2/V4.3 FEM distinction. Code that depends on PSRAM or other memory
capabilities must be guarded by verified board configuration and available
memory, rather than assuming all V4.3 modules have the same capacity.

The application should expose the selected hardware revision/FEM
configuration in its build metadata and startup diagnostics once that
mechanism is implemented. This is a requirement; it is not yet implemented.

## Responsibilities and data flow

Record the agreed allocation of responsibilities between the ESP32-S3 and
ATtiny here as the firmware is implemented.

## Runtime and fault handling

Document startup, scheduling, watchdog policy, fault states, recovery
behaviour and any timing constraints here.

## Design decisions

Add dated entries or links to the authoritative project records when
architecture decisions are made.
