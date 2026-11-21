# Execution pipeline

## Data flow

```mermaid
flowchart LR
    A[CLI arguments] --> B[LintConfig]
    A --> C[Input paths]
    C --> D[Source text]
    D --> E[lex]
    E --> F[parse]
    E --> G[analyze]
    F --> H[diagnostics]
    G --> H
    B --> I[config.apply]
    H --> I
    I --> J[human or JSON output]
    J --> K[exit 0/1/2]
```

`parse` and `analyze` both consume the token stream; they are independent passes. Parser diagnostics report syntax, while semantic diagnostics assume a best-effort token stream and remain conservative when syntax is malformed.

## Stages

1. **Arguments** — options and inputs are parsed by `src/main.rs`.
2. **Configuration** — `LintConfig::parse` loads file settings; CLI disable/severity settings apply later.
3. **Input collection** — explicit files and recursive `.lsl` discovery are expanded deterministically, deduplicated, and stdin is limited to one occurrence.
4. **Source reading** — readable files are analyzed; read failures set exit code 2 while other files may still produce output.
5. **Lexing** — `lex` returns tokens plus `LEX` diagnostics; recovered tokens are retained.
6. **Parsing** — `parse` returns `PAR` diagnostics and synchronizes at delimiter-aware boundaries.
7. **Semantic analysis** — `analyze` runs scope, type, built-in, CFG, and state/event passes.
8. **Configuration application** — disabled diagnostics are removed and severity overrides applied.
9. **Rendering** — human `path:line:column` output or a JSON array.
10. **Exit policy** — any remaining error diagnostic means 1; input/config errors mean 2; otherwise 0.

## Error model

Language problems are data, not Rust errors: lexer/parser/semantic diagnostics are returned and rendered. Process-level errors (bad option, unreadable config, missing input) are printed to stderr and return 2. Internal invariants are the only justified panic sites.
