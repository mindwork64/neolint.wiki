# Release and installation

## Supported binary targets

Initial downloadable releases target:

| Platform | Rust target | Archive |
| --- | --- | --- |
| Linux x86_64 | `x86_64-unknown-linux-gnu` | `neolint-v<version>-x86_64-unknown-linux-gnu.tar.gz` |
| Windows x86_64 | `x86_64-pc-windows-msvc` | `neolint-v<version>-x86_64-pc-windows-msvc.zip` |

macOS, ARM, 32-bit, and other targets are not part of the initial binary release.

## Availability

The current package is the `1.0.0` release candidate, but no stable v1.0.0 release has been published. When a version-tagged GitHub Release is published, use:

<https://github.com/mindwork64/neolint/releases>

The release workflow is [.github/workflows/release.yml](https://github.com/mindwork64/neolint/blob/main/.github/workflows/release.yml). A manual `workflow_dispatch` builds and smoke-tests both native targets without publishing. Publishing requires a `v*` tag push and validates the tag against the Cargo package version.

## Install on Linux x86_64

```sh
tar -xzf neolint-v<version>-x86_64-unknown-linux-gnu.tar.gz
chmod +x neolint
./neolint --version
mkdir -p "$HOME/.local/bin"
install -m 755 neolint "$HOME/.local/bin/neolint"
```

Ensure `$HOME/.local/bin` is on `PATH`.

## Install on Windows x86_64

```powershell
Expand-Archive .\neolint-v<version>-x86_64-pc-windows-msvc.zip -DestinationPath .
.\neolint.exe --version
$env:Path += ";$PWD"
neolint --version
```

Persist the directory in the user `PATH` only if it is a stable installation location.

## Verify checksums

Each archive has a `.sha256` file generated after packaging.

Linux:

```sh
sha256sum -c neolint-v<version>-x86_64-unknown-linux-gnu.tar.gz.sha256
```

Windows:

```powershell
$expected = (Get-Content .\neolint-v<version>-x86_64-pc-windows-msvc.zip.sha256).Split()[0]
(Get-FileHash .\neolint-v<version>-x86_64-pc-windows-msvc.zip -Algorithm SHA256).Hash.ToLower() -eq $expected
```

## Build from source

With stable Rust:

```sh
cargo build --release
./target/release/neolint --version
```

Normal linting is offline and has no runtime dependencies.

## Detailed repository documentation

* [Getting started](https://github.com/mindwork64/neolint/blob/main/docs/getting-started.md)
* [CLI reference](https://github.com/mindwork64/neolint/blob/main/docs/cli-reference.md)
* [Configuration](https://github.com/mindwork64/neolint/blob/main/docs/configuration.md)
* [Diagnostics](https://github.com/mindwork64/neolint/blob/main/docs/diagnostics.md)
* [Troubleshooting](https://github.com/mindwork64/neolint/blob/main/docs/troubleshooting.md)
* [Release engineering](https://github.com/mindwork64/neolint/blob/main/docs/releasing.md)
