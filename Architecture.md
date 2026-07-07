# Architecture

A short internal-design overview. For usage, see the [API Reference](API-Reference).

## Core types

- **`Circuit`** — a sequence of `CircuitLevel`s, each holding one or more gates. Accepts a `JQAPIConfig` to bound the maximum number of qubits.
- **`QuantumRegister`** — holds the `2^n`-amplitude state vector for `n` qubits. Also accepts a `JQAPIConfig`, mirroring `Circuit`.
- **`LocalSimulator`** (`QuantumSimulator` implementation) — executes a `Circuit` against a `QuantumRegister` by applying each gate's operator directly to the state vector, level by level.
- **`JQAPIConfig`** — bounds resource usage (`maxQubits`, `maxSearchQubits`) to protect against the exponential (`2^n`) memory growth of state vectors. Configurable per-instance or via JVM system properties; out-of-range configuration throws `JQApiLimitException`.

## Why gates apply directly to the state vector

Building the full `2^n x 2^n` operator matrix for a circuit level would itself cost `O(4^n)` memory, defeating the purpose of bounding `n`. Instead, `LocalSimulator` applies each gate's effect directly to the `2^n`-sized state vector, so a 20-qubit circuit runs in a few seconds instead of exhausting memory. This also means gates can act on arbitrary, non-adjacent qubits without materializing a larger matrix.

## Where the exception is: Grover search

`Algorithm.search` (Grover search) currently *does* build a dense `2^n x 2^n` oracle matrix, so its practical qubit ceiling is much lower than a plain register's (see the [measured ceilings](https://github.com/aitan75/jqapi/blob/main/README.md#measured-ceilings-benchmark) in the README). This is tracked in [issue #15](https://github.com/aitan75/jqapi/issues/15).

## Conventions

- Qubit `0` is the most significant bit of the state index.
- In multi-qubit gates, the first declared qubit is the most significant (e.g. the control in `ControlledNot(control, target)`).

See the [API Reference](API-Reference) for the full class-by-class detail behind this overview.
