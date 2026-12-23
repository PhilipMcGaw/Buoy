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

## Responsibilities and data flow

Record the agreed allocation of responsibilities between the ESP32-S3 and
ATtiny here as the firmware is implemented.

## Runtime and fault handling

Document startup, scheduling, watchdog policy, fault states, recovery
behaviour and any timing constraints here.

## Design decisions

Add dated entries or links to the authoritative project records when
architecture decisions are made.
