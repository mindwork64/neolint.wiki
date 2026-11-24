# Configuration

Project configuration is represented by LintConfig and can be loaded through the CLI --config option. It controls rule suppression, severity overrides, engine selection and preprocessing-related settings.

Example:

~~~ini
disable = SEM001, SEM003
severity.SEM004 = warning
engine = ast
~~~

CLI options can also specify rule suppression and severity for one invocation. The CLI reference and configuration guide define precedence and accepted syntax:

- [Configuration guide](https://github.com/mindwork64/neolint/blob/main/docs/configuration.md)
- [CLI reference](https://github.com/mindwork64/neolint/blob/main/docs/cli-reference.md)

Preprocessing uses the selected dialect and include directories. Include directories require preprocessing to be enabled. Firestorm switch and lazy-list parsing are separate gates; the Firestorm dialect selection does not silently enable every optional syntax extension.
