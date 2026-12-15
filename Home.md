# DataBuildra

Free, open-source SQL-first ELT engine for .NET 10, distributed under Apache-2.0.

## Start here

- [Repository README](https://github.com/gventurasistemas/Buildra/blob/main/README.md)
- [Quickstart](https://github.com/gventurasistemas/Buildra/blob/main/docs/quickstart.md)
- [CLI reference](https://github.com/gventurasistemas/Buildra/blob/main/docs/cli-reference.md)
- [Compatibility matrix](https://github.com/gventurasistemas/Buildra/blob/main/docs/compatibility.md)
- [Release audit](https://github.com/gventurasistemas/Buildra/blob/main/docs/RELEASE_AUDIT.md)

## Current status

DataBuildra 0.1.0-alpha.1 is an engineering preview. Build and local packaging are validated, but the release audit is **NO-GO** for public production release. The full test suite still requires the fixed dbt OSS reference environment and a disposable PostgreSQL connection for all integration scenarios.

## Principles

- Free software: no mandatory subscription or paid runtime feature.
- Native .NET runtime: Python, Rust, dbt, and cloud services are not required.
- Explicit compatibility: unsupported behavior fails with diagnostics and is not presented as dbt parity.
- Safe operations: use disposable databases, least privilege, externalized secrets, and review generated SQL.

## Contributing

Open an [Issue](https://github.com/gventurasistemas/Buildra/issues) for reproducible bugs or CI gaps, and read CONTRIBUTING.md before opening a pull request. Security reports belong in SECURITY.md, not in public issues.