# Configuration

NeoLint configuration is line-oriented (key = value), not TOML, YAML or JSON. Configuration applies to rule suppression and severity, preprocessing, include directories, target profiles, engine selection and the OSSL allowlist.

In v1.3.0, multi-script projects add a manifest-level configuration chain: defaults → project config → per-script config → invocation-wide --config overlay → command-line flags. Every script gets its own effective configuration.

For exact accepted settings, validation behavior and precedence, use the canonical [configuration guide](https://github.com/mindwork64/neolint/blob/main/docs/configuration.md) and [project model guide](https://github.com/mindwork64/neolint/blob/main/docs/project-model.md).
