# Getting started and CLI reference

The current stable release is **v1.3.0**. Download the matching Linux or Windows archive from the [release page](https://github.com/mindwork64/neolint/releases/tag/v1.3.0); both contain the CLI and language server. Verify the adjacent SHA-256 sidecar before extraction. VS Code users can also install neolint-vscode-0.2.0.vsix from the same release.

## Common commands

~~~sh
neolint script.lsl
neolint ./scripts/
neolint --project neolint.project
neolint --format json script.lsl
neolint --engine legacy script.lsl
neolint --engine compare script.lsl
neolint --preprocess -I include script.lsl
neolint --dialect firestorm -I include script.lsl
~~~

AST is the default analysis engine. Legacy remains available explicitly; Compare is primarily for maintainers. Project mode analyzes each manifest-listed script as an independent compilation unit.

## Canonical references

- [Getting started and installation](https://github.com/mindwork64/neolint/blob/main/docs/getting-started.md)
- [Complete CLI reference](https://github.com/mindwork64/neolint/blob/main/docs/cli-reference.md)
- [Configuration guide](https://github.com/mindwork64/neolint/blob/main/docs/configuration.md)
- [Multi-script project model](https://github.com/mindwork64/neolint/blob/main/docs/project-model.md)
- [Troubleshooting](https://github.com/mindwork64/neolint/blob/main/docs/troubleshooting.md)
