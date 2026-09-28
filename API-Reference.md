# API Reference

The full class-by-class API reference lives in the repository, versioned alongside the code it documents:

- [API Reference index](https://github.com/aitan75/jqapi/blob/main/docs/api/README.md)
  - [Quantum](https://github.com/aitan75/jqapi/blob/main/docs/api/quantum.md) — `Circuit`, `QuantumRegister`, `Qubit`, `Qft`
  - [Gates](https://github.com/aitan75/jqapi/blob/main/docs/api/gates.md)
  - [Simulator](https://github.com/aitan75/jqapi/blob/main/docs/api/simulator.md) — `LocalSimulator`, `CircuitSampler`, browser bridge exports
  - [Math](https://github.com/aitan75/jqapi/blob/main/docs/api/math.md)
  - [Visualization and JSON](https://github.com/aitan75/jqapi/blob/main/docs/api/visualization.md) — `CircuitSpec` (v1/v2), `CircuitSpecJson`, conversion, and ASCII rendering
  - **Unreleased:** [Observables](https://github.com/aitan75/jqapi/blob/main/docs/api/observables.md) — `PauliString`, `PauliSum`, `Expectation`, `ExpectationSampler`
  - **Unreleased:** [Parameterized circuits](https://github.com/aitan75/jqapi/blob/main/docs/api/109-param-circuit.md) — `ParametricCircuit` templates and binding
  - **Unreleased:** [OpenQASM 2](https://github.com/aitan75/jqapi/blob/main/docs/api/openqasm.md) — supported subset and limits

Links above follow `main`, including Unreleased changes. For the published
version, browse the [1.1.1 reference](https://github.com/aitan75/jqapi/tree/v1.1.1/docs/api).
Java coordinates are `org.aitan:jqapi:1.1.1`; install locally before consuming.

This page is intentionally a pointer, not a copy — the reference evolves with the code and is reviewed in the same pull requests, so keeping a single source of truth avoids the two drifting apart.
