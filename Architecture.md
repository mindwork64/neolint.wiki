# Architecture

## Components

```mermaid
flowchart TB
    CLI[main.rs / CLI] --> CFG[LintConfig]
    CLI --> READ[Input collection]
    READ --> LEX[lexer.rs]
    LEX --> PAR[parser.rs]
    LEX --> SEM[semantic.rs]
    PAR --> DIAG[Diagnostic model]
    SEM --> DIAG
    BUILTINS[builtins.rs + data/] --> SEM
    CFG --> DIAG
    DIAG --> OUT[human / JSON]
```

The library has one-way dependencies: `main` depends on library modules; parser/semantic depend on lexer and diagnostics; semantic depends on built-ins. No analysis module invokes the CLI or performs network I/O.

## LSL file pipeline

```mermaid
flowchart LR
    S[Source text] --> L[Lexer]
    L --> T[Token stream + LEX diagnostics]
    T --> P[Parser]
    T --> A[Semantic passes]
    P --> D[PAR diagnostics]
    A --> E[SEM diagnostics]
    D --> M[Merge]
    E --> M
    M --> C[Config apply]
    C --> H[Human/JSON]
```

## CLI sequence

```mermaid
sequenceDiagram
    participant U as User
    participant CLI as main
    participant FS as Files/stdin
    participant L as lex
    participant P as parse
    participant A as analyze
    U->>CLI: options + inputs
    CLI->>CLI: load/validate config
    CLI->>FS: collect/read
    FS-->>CLI: source
    CLI->>L: source
    L-->>CLI: tokens + LEX
    CLI->>P: tokens
    P-->>CLI: PAR
    CLI->>A: tokens
    A-->>CLI: SEM/lint
    CLI->>CLI: apply config, render
    CLI-->>U: output + exit 0/1/2
```

## Lexer/parser/semantic interaction

```mermaid
flowchart TD
    TOK[Token stream] --> SYN[Syntax validation]
    TOK --> SCOPE[ScopeModel / symbols]
    TOK --> TYPES[Partial type inference]
    TOK --> CFG[Token CFG for SEM011]
    TOK --> TOPO[State/event topology]
    BUILTINS[Canonical metadata] --> TYPES
    BUILTINS --> CALLS[Call checks]
    SCOPE --> TYPES
    TYPES --> DIAG[SEM diagnostics]
    CFG --> DIAG
    TOPO --> DIAG
```

Parser and semantic analysis are independent consumers of tokens. The semantic layer does not rely on an AST; it reconstructs only the structures it needs (scopes, token ranges, state/event topology, and a bounded CFG).

## Error boundaries

* Lexer/parser/semantic problems become `Diagnostic` values.
* CLI/input/config failures become exit code 2.
* Unknown semantic facts become `None`, not errors.
* Resource overflows skip the affected analysis rather than emitting partial cascades.
