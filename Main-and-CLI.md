# Main and CLI

`src/main.rs` owns process behavior only. It does not implement lexical, syntax, or semantic rules.

## Pipeline

```text
env::args -> parse options/inputs -> load LintConfig -> collect paths
-> read source (files/stdin) -> lex -> parse -> analyze -> config.apply
-> print human/JSON -> exit code
```

## Options

| Option | Behavior |
| --- | --- |
| `-h`, `--help` | Print usage; exit 0. |
| `-V`, `--version` | Print `neolint <CARGO_PKG_VERSION>`; exit 0. |
| `--format human` | Default human diagnostics. |
| `--format json` | JSON array output. |
| `--config FILE` | Parse a configuration file before CLI overrides. |
| `--disable RULES` | Comma-separated rule codes. |
| `--severity RULE=LEVEL` | `error`, `warning`, or `info`. |
| `--tokens` | Print lexer tokens before diagnostics; incompatible with JSON. |

## Inputs

* Explicit files are accepted regardless of extension.
* Directories are recursively scanned for `.lsl` files with case-insensitive extension matching.
* Directory entries are sorted by file name; symlinks are skipped.
* Duplicate displayed paths are removed.
* `-` reads stdin and may appear only once.
* No expanded inputs is an error (exit 2).

`collect_input_paths` resolves path/metadata failures before analysis. An unreadable file encountered later sets `input_failed`, while other files are still linted; the final exit is 2.

## Rendering and exit codes

Human output is `file:line:column: severity[code]: message`; clean files print `file: no diagnostics` unless `--tokens` is active. JSON is a single array with `file`, `code`, `severity`, `kind`, `message`, `line`, `column`, `end_line`, `end_column`, `start`, `end`.

Exit codes:

* `0` — no remaining error-severity diagnostics.
* `1` — at least one error remains after configuration.
* `2` — argument, configuration, input, or file-read error.

Warnings/info are non-failing by default. `--severity` can escalate them.

Source: [`src/main.rs`](https://github.com/mindwork64/neolint/blob/main/src/main.rs).
