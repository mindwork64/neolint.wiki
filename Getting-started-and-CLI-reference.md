# Getting started and CLI reference

## Build from source

Prerequisites:

* Rust stable toolchain (Cargo).
* Rust version declared by Cargo.toml: 1.75 or newer.

From the repository root:

```sh
cargo build --release
```

The binary is:

* Linux/macOS: `target/release/neolint`
* Windows: `target/release/neolint.exe`

No stable release has been published yet. See [Release and installation](Release-and-installation) for the supported Linux/Windows artifacts, installation, checksums and current workflow status. Repository-level detailed references are also available in `docs/getting-started.md`, `docs/cli-reference.md` and `docs/diagnostics.md`.

## Basic usage

Check one script:

```sh
neolint script.lsl
```

Check multiple explicit files:

```sh
neolint first.lsl second.lsl
```

Recursively check a directory:

```sh
neolint ./scripts/
```

Read source from stdin:

```sh
cat script.lsl | neolint -
```

JSON output:

```sh
neolint --format json script.lsl
```

Load a configuration:

```sh
neolint --config .neolint.conf ./scripts/
```

Disable selected rules:

```sh
neolint --disable SEM001,SEM004 script.lsl
```

Override severity:

```sh
neolint --severity SEM004=warning script.lsl
```

Inspect lexer tokens:

```sh
neolint --tokens script.lsl
```

`--tokens` cannot be combined with `--format json`.

Help and version:

```sh
neolint --help
neolint --version
```

## Input behavior

* Explicit file paths are checked as supplied, regardless of extension.
* Directories are searched recursively for .lsl files, case-insensitively.
* Directory traversal is deterministic and skips encountered symbolic links.
* Multiple explicit inputs are supported.
* Stdin ('-') may be specified only once.
* A directory with no matching LSL files is an input error.

## Configuration

Example `.neolint.conf`:

```ini
# Disable rules that do not fit this project
disable = SEM001, SEM003

# Change one rule's severity
severity.SEM004 = warning
```

Blank lines and lines starting with # are ignored. Supported settings:

* disable = comma-separated uppercase rule codes
* severity.RULE = error|warning|info

CLI settings are applied after the config file and take precedence for the same rule. Unknown settings, invalid rule codes and invalid severities are configuration errors.

## Output

Human output includes file path, line, column, severity, rule code and message.

JSON output is an array of diagnostics. Each diagnostic currently includes:

* file
* code
* severity
* kind
* message
* line / column
* end_line / end_column
* start / end (zero-based byte offsets)

The JSON output is intended for tooling integrations. Its schema should be treated as a public interface only after the v1.0 release gate approves it.

## Exit codes

* 0 — no error-severity diagnostics.
* 1 — at least one error-severity diagnostic.
* 2 — input, configuration or command-line error.

Warnings and informational diagnostics do not fail by default. A severity override can change this behavior.

## Important limitation

No diagnostics does not mean the official LSL compiler will accept the script. Neolint is a conservative static analyzer with a documented partial language/semantic model.
