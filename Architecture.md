# Architecture

A short internal-design overview. For usage, see the [API Reference](API-Reference).

## Three layers in 1.1.1

| Layer | Responsibility |
|-------|----------------|
| `org.aitan:jqapi` | Java 25 simulator, native complex math, gates, algorithms (Grover, QFT), sampling, `CircuitSpec`, JSON, and ASCII rendering. No runtime dependencies. |
| `jqapi-wasm` | TeaVM 0.15 bridge compiled under JDK 25 exactly. Its current output is an ES2015 JavaScript module, not a `.wasm` binary. |
| `jqapi-web` | jqapi studio: React/TypeScript/Vite/Konva circuit editor with a bundled simulator; no backend. |

## Core types

- **`Circuit`** — a sequence of `CircuitLevel`s, each holding one or more gates. Accepts a `JQAPIConfig` to bound the maximum number of qubits.
- **`QuantumRegister`** — holds the `2^n`-amplitude state vector for `n` qubits. Also accepts a `JQAPIConfig`, mirroring `Circuit`.
- **`LocalSimulator`** (`QuantumSimulator` implementation) — executes a `Circuit` against a `QuantumRegister` by applying each gate's operator directly to the state vector, level by level. Measurements write classical records that later gates can be conditioned on.
- **`CircuitSampler`** — runs many independent shots, optionally with a seed so counts are reproducible.
- **`JQAPIConfig`** — bounds resource usage (defaults: 24 circuit/register qubits, 12 search qubits; hard cap 30) and configures parallel gate updates. Explicit invalid limits throw `JQApiLimitException`; invalid numeric JVM properties fall back to defaults. The browser editor separately limits circuits to 8 qubits.
- **`CircuitSpec`** — immutable circuit metadata shared by JSON, the renderer, and the editor. Current format version is `2` (classical bits, measurement targets, and conditions); version `1` specs are still accepted. `CircuitSpecs.toCircuit` reconstructs runtime gates; `toSpec` reflects runtime circuits with some metadata loss for parametric and multi-controlled gates. Preserve the original spec for editable save/load.
- **Unreleased:** `ParametricCircuit` (reusable templates bound to parameter values), `PauliSum`/`Expectation` (observables evaluated without dense operators), and OpenQASM 2 import/export on top of `CircuitSpec`.

## Why gates apply directly to the state vector

Building the full `2^n x 2^n` operator matrix for a circuit level would itself cost `O(4^n)` memory, defeating the purpose of bounding `n`. Instead, `LocalSimulator` applies each gate's effect directly to the `2^n`-sized state vector, so a 20-qubit circuit runs in a few seconds instead of exhausting memory. This also means gates can act on arbitrary, non-adjacent qubits without materializing a larger matrix.

## Grover search

Since 1.1.0, `Algorithm.search` marks matching indexes in a boolean array and
applies phase flips and diffusion directly to the state vector, using `O(2^n)`
memory. The default 12-qubit search limit remains; older dense-oracle benchmark
results are historical, not current ceilings. Since 1.1.1 the iteration count is
chosen from the marked-state ratio, so searches with multiple matches converge
correctly. Search verifies measured candidates and retries up to 10 times.
Multiple matches do not guarantee the first item in list order.

## Execution and interchange

Java gate updates may parallelize independent amplitude groups, while gate and
level order remains sequential. The TeaVM bridge uses
`JQAPIConfig.sequential(JQAPIConfig.DEFAULT_MAX_QUBITS)` (24 qubits) to exclude
parallel streams and `ForkJoinPool` from compilation.

`run(specJson)` returns amplitudes from one execution. `sample(specJson, shots)`
returns a histogram from 1–10,000 independently initialized executions;
measurement/reset run afresh for every shot. **Unreleased:**
`expectation(specJson, observableJson)` and
`sampleExpectation(specJson, observableJson, shots)` return exact and shot-based
⟨H⟩ for a Pauli-sum observable. All exports use stable error codes translated by
the editor. Shot count is an execution setting, not part of `CircuitSpec`.

## Conventions

- Qubit `0` is the most significant bit of the state index.
- In multi-qubit gates, the first declared qubit is the most significant (e.g. the control in `ControlledNot(control, target)`).

See the [API Reference](API-Reference) for the full class-by-class detail behind this overview.
