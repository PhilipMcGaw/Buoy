# Buoy firmware documentation

This documentation covers the firmware projects in this directory:

- **Buoy ESP32-S3** — Arduino IDE sketch in [Buoy_ESP](../Buoy_ESP/README.md).
- **Buoy ATtiny1614/1616** — shared Arduino IDE sketch in [Buoy_ATtiny](../Buoy_ATtiny/README.md).

The generated API reference is built from the firmware source using Doxygen.
It is not a substitute for the design records below; it provides a navigable
reference to the implementation.

## Design documentation

- [Architecture](architecture.md)
- [Hardware interfaces](interfaces.md)
- [Communications protocols](protocols.md)

Keep design rationale and confirmed system behaviour in these Markdown
documents. Keep source-level API comments with the declarations and
implementations they describe.

## Generate the API reference locally

Install Doxygen and Graphviz, then run this command from the Firmware
directory:

```sh
doxygen docs/doxygen/Doxyfile
```

The HTML output is written to `build/doxygen/html/`. The generated files are
build output and are not committed to the repository.

GitHub Actions also builds the reference when relevant firmware or
documentation files are pushed or a pull request is opened. The generated
HTML is uploaded as a workflow artifact.
