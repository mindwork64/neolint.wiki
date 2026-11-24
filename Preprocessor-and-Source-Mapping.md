# Preprocessor and source mapping

## Modes

The preparation layer has two modes:

- **Identity** — byte-identical source copy with a direct source map. It creates source identity for AST/prepared analysis but does not process directives.
- **Full** — macro expansion, conditional directives, include loading and dialect-specific behavior.

PreprocessSettings also carries the selected dialect, ordered include directories and optional Firestorm syntax gates.

## Dialects and gates

- LSL is the default dialect.
- Firestorm selects the Firestorm preprocessing profile and enables full preprocessing.
- Switch statements and lazy-list syntax are separate parser gates. The Firestorm profile alone does not implicitly enable every optional syntax extension; gates may be enabled through the supported options/macros.

## Source identity

Each root file becomes an AnalysisUnit with a unit-owned SourceManager. Included files receive their own source IDs and line indexes. Include and macro state is scoped to the unit; it is not shared across unrelated root inputs.

## Source maps

Prepared spans are UTF-8 byte ranges in the transformed buffer. The SourceMap maps them back to original source files. This allows diagnostics from macro expansions and include content to point to their original locations.

Preprocessor diagnostics already carry original-file spans. They do not pass through the prepared-source mapping step. Related locations can identify earlier macro definitions, include sites, conditional openings and other source context.

## Include behavior

- Local includes are resolved relative to the including file and configured include directories.
- Remote/network includes are not fetched.
- Include cycles and depth are bounded and diagnosed.
- The preprocessing layer owns include loading and pragma-once handling.

## Important limits

Current documented limits include an 8 MiB root source, 4 MiB per included file, 256 files per analysis unit, include depth 64, macro expansion depth 64, conditional nesting depth 64, 8 MiB expanded output, 1,000,000 expanded tokens and a 1,000-diagnostic preprocessor cap. The AST parser has its own 256-level recursion bound.

The exact constants, enforcement sites and boundary tests are documented in [preprocessor-ast.md](https://github.com/mindwork64/neolint/blob/main/docs/architecture/preprocessor-ast.md).

See [Firestorm preprocessor](https://github.com/mindwork64/neolint/blob/main/docs/firestorm-preprocessor.md), [Execution pipeline](Execution-Pipeline) and [Diagnostic model](Diagnostic-Model).
