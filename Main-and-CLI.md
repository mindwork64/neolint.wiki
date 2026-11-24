# Main and CLI

The binary entry point is src/main.rs. It is intentionally a thin process boundary around the library pipeline.

## Responsibilities

- Parse command-line arguments and validate combinations.
- Load optional project configuration.
- Select AST, Legacy or Compare.
- Select identity or full preprocessing and the dialect.
- Add root files/directories or stdin as independent inputs.
- Apply rule suppression, severity overrides and invocation-level diagnostic caps.
- Render human output or JSON v1 and choose the exit code.

## Current command-line contract

The default engine is AST. Available engines are ast, legacy and compare. Preprocessing is enabled by --preprocess or by choosing --dialect firestorm. Include directories are repeatable with -I or --include-dir; -IDIR and --include-dir=DIR are accepted.

The CLI recursively discovers .lsl files in directories. JSON output retains the established fields and adds optional origin and related fields for source provenance.

## Exit codes

| Code | Meaning |
| --- | --- |
| 0 | No error-severity diagnostics remain |
| 1 | At least one error-severity diagnostic remains |
| 2 | Input, configuration, argument, read or preparation failure |
| 3 | Compare reports unmatched semantic findings (unless code 2 takes precedence) |

## Detailed reference

The full option table and JSON schema are in [docs/cli-reference.md](https://github.com/mindwork64/neolint/blob/main/docs/cli-reference.md). Configuration is described in [docs/configuration.md](https://github.com/mindwork64/neolint/blob/main/docs/configuration.md).

See also [Configuration](Configuration).
