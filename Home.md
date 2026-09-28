# jqapi Wiki

**jqapi** is a Java 25 library and browser circuit editor (**jqapi studio**) for
building and simulating quantum circuits locally, without quantum hardware or a
cloud account.

The latest published release is [1.1.1](https://github.com/aitan75/jqapi/releases/tag/v1.1.1),
published September 24, 2026. It adds QFT builders, reproducible shot sampling,
classical measurement records with conditional gates (CircuitSpec v2), and moves
the core and TeaVM bridge to Java 25 / TeaVM 0.15.
[1.1.0](https://github.com/aitan75/jqapi/releases/tag/v1.1.0) (September 16, 2026)
introduced the browser editor, the TeaVM JavaScript bridge, `CircuitSpec` JSON,
ASCII diagrams, and in-place Grover search.

The wiki also describes current `main`; post-release features (OpenQASM 2,
Pauli observables, parameterized circuit templates, scientific reference tests)
are marked **Unreleased**. See the [changelog](https://github.com/aitan75/jqapi/blob/main/CHANGELOG.md).

This wiki provides an overview and quick starts. The detailed API reference and
user manual are versioned alongside the code under `docs/`.

## Where to go next

- **New to jqapi?** → [Getting Started](Getting-Started)
- **Drawing circuits in your browser?** → [Browser Editor](Browser-Editor)
- **Building against the library?** → [API Reference](API-Reference)
- **Learning the concepts?** → [User Manual](User-Manual)
- **Curious how it's built internally?** → [Architecture](Architecture)
- **Want to contribute?** → [Contributing](Contributing)
- **Wondering how CI/quality checks work?** → [CI and Quality](CI-and-Quality)
- **Have a quick question?** → [FAQ](FAQ)

## Project links

- [Source code](https://github.com/aitan75/jqapi)
- [Releases](https://github.com/aitan75/jqapi/releases)
- [Open issues](https://github.com/aitan75/jqapi/issues)
- [SonarCloud dashboard](https://sonarcloud.io/summary/new_code?id=aitan75_jqapi)
