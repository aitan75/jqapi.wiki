# FAQ

**Why is `QuantumRegister.forSimulation(...)` deprecated?**
`Circuit` and `QuantumRegister` now both accept a `JQAPIConfig` directly via their constructors, so config injection works identically for both. The `forSimulation(...)` static factories are kept as thin, working wrappers for backward compatibility, but new code should use `new QuantumRegister(size, config)` instead. See [issue #16](https://github.com/aitan75/jqapi/issues/16).

**Why isn't there an enforced code-coverage threshold?**
Coverage is tracked and visible (badge + SonarCloud dashboard) but not gating, so it doesn't block contributions while the test suite is still maturing. See [CI and Quality](CI-and-Quality).

**Why does Grover search have a much lower qubit ceiling than a plain register?**
`Algorithm.search` builds a dense `2^n x 2^n` oracle matrix, unlike the rest of the simulator, which applies gates directly to the state vector. This is tracked in [issue #15](https://github.com/aitan75/jqapi/issues/15). See [Architecture](Architecture).

**How do I report a bug or request a feature?**
Open an issue following the guidelines on the [Contributing](Contributing) page — every issue needs a matching type, title prefix, and label.

**Where do I find runnable examples?**
The [User Manual's worked examples](https://github.com/aitan75/jqapi/blob/main/docs/manual/examples.md) page, and the tests under `src/test/java/org/aitan/jqapi/test/` in the repository.
