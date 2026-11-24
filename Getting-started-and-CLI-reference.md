# Getting started and CLI reference

The current stable release is v1.1.0.

## Install

Download the matching archive from the [v1.1.0 release](https://github.com/mindwork64/neolint/releases/tag/v1.1.0):

- Linux x86_64: neolint-v1.1.0-x86_64-unknown-linux-gnu.tar.gz
- Windows x86_64: neolint-v1.1.0-x86_64-pc-windows-msvc.zip

Verify the archive with its adjacent SHA-256 file. Follow the [getting-started guide](https://github.com/mindwork64/neolint/blob/main/docs/getting-started.md).

## Common commands

~~~sh
neolint script.lsl
neolint ./scripts/
neolint --format json script.lsl
neolint --engine legacy script.lsl
neolint --engine compare script.lsl
neolint --preprocess -I include script.lsl
neolint --dialect firestorm -I include script.lsl
~~~

The default engine is AST. Legacy is selected explicitly; Compare is primarily for maintainers.

## Full reference

The complete options, config format, JSON v1 shape, include behavior and exit codes are maintained in:

- [CLI reference](https://github.com/mindwork64/neolint/blob/main/docs/cli-reference.md)
- [Configuration guide](https://github.com/mindwork64/neolint/blob/main/docs/configuration.md)
- [Troubleshooting](https://github.com/mindwork64/neolint/blob/main/docs/troubleshooting.md)
