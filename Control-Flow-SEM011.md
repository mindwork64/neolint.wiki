# Control flow and SEM011

This page documents the historical SEM011 control-flow rule and its relationship to the AST engine.

SEM011 reports a value-returning function that may reach its closing brace without returning a value. It is intentionally conservative: it reasons about supported statement structures and does not claim complete compiler-grade control-flow analysis.

The Legacy implementation uses its token/control-flow helpers. The AST engine has an independent flow analysis over typed statements. The common diagnostic code is part of the SEM001–SEM023 Compare parity contract.

The AST engine also contains bounded jump/return analysis. Malformed or unsupported control-flow shapes are handled conservatively rather than producing speculative findings.

See [AST semantic analyzer](AST-Semantic-Analyzer), [Legacy semantic analyzer](Semantic-Analyzer) and [Diagnostic reference](Diagnostic-Reference).
