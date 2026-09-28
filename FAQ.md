# FAQ

**Why is `QuantumRegister.forSimulation(...)` deprecated?**
`Circuit` and `QuantumRegister` now both accept a `JQAPIConfig` directly via their constructors, so config injection works identically for both. The `forSimulation(...)` static factories are kept as thin, working wrappers for backward compatibility, but new code should use `new QuantumRegister(size, config)` instead. See [issue #16](https://github.com/aitan75/jqapi/issues/16).

**Is there an enforced code-coverage threshold?**
Yes, since 1.1.1: `mvn verify` fails if JaCoCo instruction, branch, or line coverage drops below 80%. Coverage is also visible via the badge and SonarCloud dashboard. See [CI and Quality](CI-and-Quality).

**Does Grover search still build a dense oracle matrix?**
No. Since 1.1.0 it applies phase flips and diffusion in place with `O(2^n)`
memory. The default search limit remains 12 qubits; older dense-oracle benchmark
numbers are historical. See [Architecture](Architecture).

**Do I need Java to run the browser editor?**
No. The committed simulator runs in the browser. Use Node.js 20.19+ or 22.12+
and npm for development/builds. Java is needed only for JVM usage or rebuilding
the engine; TeaVM 0.15 requires JDK 25 exactly (JDK 21/22 are not supported).

**Is the browser engine WebAssembly?**
The module is named `jqapi-wasm`, but the configured TeaVM target is currently
JavaScript, packaged as an ES2015 module.

**Why do sampled counts differ from displayed probabilities?**
Repeated shots (released in 1.1.1) are statistical samples, so counts fluctuate.
In Java, `CircuitSampler` accepts a seed for reproducible counts. For circuits containing measurement/reset, the amplitude panel
also describes one execution's branch, while sampling re-executes the entire
circuit independently. See [Browser Editor](Browser-Editor).

**Can I edit every Java circuit in the browser?**
The UI supports 1–8 qubits, custom 2×2 matrices, and multi-controlled X with one
target. Java supports more general custom operators. Preserve original specs
when working outside the editor subset or when editable gate metadata matters.

**Why does the checkout still say 1.1.1 when it has newer features?**
`main` has post-release changes (OpenQASM 2, observables, parameterized
circuits) under the same Maven version until the next version bump. Use
`v1.1.1` for published behavior and the
[changelog](https://github.com/aitan75/jqapi/blob/main/CHANGELOG.md) for Unreleased changes.

**How do I report a bug or request a feature?**
Open an issue following the guidelines on the [Contributing](Contributing) page — every issue needs a matching type, title prefix, and label.

**Where do I find runnable examples?**
The [User Manual's worked examples](https://github.com/aitan75/jqapi/blob/main/docs/manual/examples.md) page, and the tests under `src/test/java/org/aitan/jqapi/test/` in the repository.
