# Buoy communications protocol

Last reviewed: 2026-12-23

## Purpose and architecture

Use one restricted, **SCPI-like ASCII command language** for device commands and queries across the buoy's communications interfaces. This is a project-defined command set inspired by SCPI conventions; it is not a claim of full SCPI compliance.

Keep the command vocabulary and application semantics independent of the physical transport:

- **RS-485** carries addressed commands and responses over the external half-duplex multidrop bus.
- **I²C** carries commands and responses between the ESP32-S3 and the ATtiny1614/ATtiny1616 co-processor.
- The transport supplies device selection and transaction handling. Do not introduce Modbus RTU or a separate I²C register-map API.

The ESP32-S3 is the controller/initiator on both links. RS-485 nodes reply when polled; the ATtiny is an I²C target and does not initiate transactions.

## Command grammar

Use explicit, hierarchical command names. A colon separates command levels and a question mark marks a query.

Examples:

```text
@07 TEMP?        -> @07 23.4
@07 TEMP:SET 25.0
                 -> @07 OK
@07 OUT:1?       -> @07 ON
@07 SYS:ID?      -> @07 LIGHT-01
```

Conventions:

- Use ASCII text and decimal numeric values.
- Use explicit command names; do not use command abbreviations.
- Do not support command chaining or binary data blocks.
- A successful write returns `OK`.
- An error returns `ERR,nn`; the error-number allocation and catalogue remain to be defined.
- Use 64 bytes as the current RS-485 request/response and fixed-buffer design target, including the address, payload, optional integrity field and LF terminator. Treat this as a working limit for implementation and bus-load assessment, pending validation.
- Define units, valid ranges, enumerations, access direction and error behaviour for each command before implementation.

The examples illustrate the grammar, not a final command catalogue. Names such as `TEMP`, `OUT`, and `SYS:ID` are illustrative until assigned to actual device functions.

## RS-485 transport

- Physical interface: two-wire, half-duplex, multidrop RS-485.
- The ESP32-S3 is the bus master and polls addressed nodes; nodes do not transmit unsolicited messages.
- Selectable baud rates: 9,600, 19,200, 38,400, 57,600 and 115,200 baud. The default and maximum is 115,200 baud.
- Include the two-character hexadecimal node address prefix, for example `@07`, in requests and responses.
- Use LF as the line terminator.
- CRC-8/ATM is the selected checksum algorithm, but inclusion of the checksum field is optional. Parameters: width 8; polynomial `0x07`; initial value `0x00`; input/output reflection disabled; final XOR `0x00`; check value for ASCII `123456789` is `F4`.
- When present, append `*HH` using two uppercase hexadecimal checksum characters. Calculate over the message content beginning with the two-character address and continuing through the command and arguments; exclude the leading `@`, `*`, checksum characters and LF terminator. Preserve transmitted bytes exactly.
- Checksum use is transaction-symmetric: an unchecksummed request requires an unchecksummed response; a valid checksummed request requires a checksummed response. A present but malformed or incorrect checksum invalidates the request and the node must not execute it or send a normal response.
- Define response timeout, retry policy, duplicate-command behaviour, address assignment and bus-fault handling during protocol implementation.

Example request/response:

```text
@07 TEMP?
@07 23.4
```

The RS-485 transceiver's maximum data rate is component capability, not the intended bus rate. The baud-rate ceiling above governs the buoy and compatible UPDI-interface diagnostic link.

## I²C transport

- The ESP32-S3 is the sole I²C controller; the ATtiny1614/ATtiny1616 is an I²C target.
- The processor link shares the Heltec OLED bus: ESP32-S3 GPIO17/SDA and GPIO18/SCL, with the ATtiny using PA1/PA2 via the alternate TWI0 route.
- The maximum intended physical I²C bus length is **100 mm**.
- The ATtiny 7-bit address is `0x30` when PB2 is LOW or `0x31` when PB2 is HIGH. The onboard OLED uses `0x3C`.
- Use the same command names, hierarchy, query marker, parameter conventions, response values and error semantics as the shared command language.
- Do not include the RS-485 `@nn` node-address prefix in I²C command text; the I²C target address selects the device.
- Do not use Modbus framing or create a separate register-map command API.
- **Do not add an application-level checksum/CRC to I²C messages in the current design.** The short, on-PCB connection (maximum 100 mm) does not justify duplicating the RS-485 CRC mechanism. Check I²C ACK/NACK results and validate complete commands, lengths, parameters and responses in firmware.
- I²C transaction framing, command write/read sequencing, payload termination, bus speed, pull-up values, timeout/recovery and error reporting remain to be specified and verified. I²C ACK/NACK is byte-level acknowledgement, not proof that an entire command was correctly interpreted.

The 100 mm limit is a physical design constraint, not a statement that I²C is suitable for arbitrary off-board cabling.

## Integrity and error handling summary

| Feature | RS-485 | I²C |
|---|---|---|
| Command language | Shared SCPI-like ASCII | Shared SCPI-like ASCII |
| Device selection | `@nn` address in message | I²C 7-bit target address |
| Message framing | LF-terminated line | I²C transaction; exact payload framing TBD |
| Integrity check | Optional CRC-8/ATM, transaction-symmetric | No application-level checksum/CRC |
| Link acknowledgement | Defined by transport/response handling | I²C ACK/NACK |
| Error response | `ERR,nn` | Same command-level error semantics |
| Maximum physical length | Field-bus cable envelope TBD | 100 mm maximum |

## Outstanding protocol work

1. Define the complete command catalogue, including ownership, units, ranges, enumerations and read/write permissions.
2. Allocate error numbers and define error responses.
3. Implement and verify optional CRC-8/ATM handling on RS-485, including transaction-symmetric request/response behaviour.
4. Specify I²C transaction framing and request/response sequencing without introducing a second command API.
5. Define timeouts, retries, stale-data handling and recovery for both transports.
6. Define the battery-low command/state exchanged from ESP32-S3 to ATtiny, including freshness and fail-safe behaviour.
7. Define command and protocol version reporting.
8. Verify electrical I²C timing, pull-ups and bus capacitance on the shared OLED/ATtiny bus.

## Related design records

- [Phase 2 - Architecture and Resource Allocation](Phase%202%20-%20Architecture%20and%20Resource%20Allocation.md)
- [Phase 3 - Circuit Design](Phase%203%20-%20Circuit%20Design.md)
- [ATtiny1614 and ATtiny1616 Coprocessor Architecture](ATtiny1614%20and%20ATtiny1616%20Coprocessor%20Architecture.md)
- [Project Status](Project%20Status.md)
- [Design notes](Design%20notes.md)
