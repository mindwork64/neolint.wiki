# Getting started

NeoLint is a deterministic, offline-by-default linter for Linden Scripting Language. It is not a compiler and does not guarantee acceptance by the official compiler or simulator.

The current stable release is [v1.3.0](https://github.com/mindwork64/neolint/releases/tag/v1.3.0). Linux x86_64 and Windows x86_64 archives include both neolint and neolint-lsp. The same release provides neolint-vscode-0.2.0.vsix.

Follow the canonical [installation and getting-started guide](https://github.com/mindwork64/neolint/blob/main/docs/getting-started.md) for platform-specific extraction, PATH setup, checksum verification and VS Code installation.

## First lint run

~~~lsl
default
{
    state_entry()
    {
        llOwnerSay("Hello");
    }
}
~~~

~~~sh
neolint hello.lsl
neolint ./scripts/
neolint --format json hello.lsl
neolint --project neolint.project
~~~

Normal analysis uses vendored metadata and does not access the network. The AST engine is the default; --engine legacy selects the compatibility engine and --engine compare is intended for maintainers.
