# Library API

The Rust library is the reusable analysis core. The CLI is only one consumer of it.

## Crate surface

src/lib.rs exports public modules and re-exports the primary entry points for:

- Lexer and tokens.
- Legacy parser and semantic analyzer.
- Typed AST parser and AST semantic analyzer.
- AnalysisRun and per-unit pipeline types.
- AnalysisEngine, Compare fingerprints and reports.
- PreprocessSettings, PreprocessDialect, PreparedSource and related locations.
- SourceManager, SourceMap, AnalysisUnit and line indexes.
- RenderedDiagnostic and source-resolution adapters.

## Pipeline usage model

AnalysisRun supports adding legacy, prepared and preprocessed input from files, text or readers. The analysis call is selected explicitly:

- analyze() — historical Legacy analysis.
- analyze_with_engine() — selected AST, Legacy or Compare engine.
- analyze_with_engine_options() — engine selection plus display/suppression options.

Prepared and preprocessed methods preserve the paired source map and unit identity. AST and Compare require prepared-source analysis; the direct plain Legacy path remains available.

## Configuration

LintConfig holds the engine, preprocessing selection, dialect, include directories, disabled rules and severity overrides. PreprocessSettings carries lower-level preprocessing mode and optional Firestorm gates.

## API boundaries

The library does not expose the CLI's JSON renderer as the primary analysis API. Consumers should use structured diagnostics and source resolution rather than shelling out and scraping human output.

The text APIs represent supplied text as an analysis source; callers that need filesystem-relative include resolution should use file/path-aware input methods. The current API does not provide a general unsaved-file overlay for replacing arbitrary included files.

For exact signatures, inspect [src/lib.rs](https://github.com/mindwork64/neolint/blob/main/src/lib.rs), [pipeline.rs](https://github.com/mindwork64/neolint/blob/main/src/pipeline.rs) and the generated [Rust API documentation](https://docs.rs/neolint).
