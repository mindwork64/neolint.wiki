# Diagnostic model

Neolint diagnostics carry a stable code, severity, kind, message and source span. Rendered diagnostics preserve source provenance so transformed input can still identify the original file.

## Coordinate spaces

- Lexer/parser/semantic findings on prepared input initially use UTF-8 byte offsets in the prepared buffer.
- The owning SourceMap resolves prepared spans to original SourceManager file IDs and original source ranges.
- Preprocessor findings already use original-file SourceSpans and bypass prepared-span mapping.
- Related locations are original-file spans belonging to the same AnalysisUnit.

A span must never be resolved against a different unit's source map.

## Internal sentinels

PAR999 and SEM999 are defensive internal sentinel codes used by parser/engine tests and invalid-span resolution paths. They are not public lint rules and are intentionally absent from the user-facing diagnostic catalog. PRE016 is the opposite case: it remains documented as an intentionally unused public preprocessor code.

## Kinds and compatibility

Preprocessor diagnostics retain kind syntax for JSON v1 compatibility. Genuine PRE findings additionally expose origin = preprocessor. The CLI-generated PRE039 aggregate cap diagnostic does not carry that origin field.

SEM diagnostics use semantic or lint kinds according to their rule category. Severity is configurable; the diagnostic catalog documents defaults.

## JSON v1

JSON preserves the established fields and adds optional origin and related properties. Related entries include the originating file, label, byte range and line/column information. Existing consumers that ignore unknown optional fields remain compatible.

See the canonical [JSON output contract](https://github.com/mindwork64/neolint/blob/main/docs/cli-reference.md#json-output) and [diagnostic catalog](Diagnostic-Reference).
