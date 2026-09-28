# Browser Editor

**jqapi studio** shipped in 1.1.0 and gained repeated shots and a QFT macro in
**1.1.1**. It runs locally in the browser with a bundled TeaVM JavaScript
simulator. Start it with Node.js 20.19+ or 22.12+ and npm:

```bash
git clone https://github.com/aitan75/jqapi.git
cd jqapi/jqapi-web
npm ci --ignore-scripts
npm run dev
```

This clones current `main`. To use the published release, clone with
`--branch v1.1.1`. Open the URL printed by Vite, normally `http://localhost:5173`.

## Editing

- Choose 1–8 qubits, then add/remove columns as needed.
- Place fixed gates, rotations (`RX`, `RY`, `RZ`, `PHASE`, `U3`), controlled
  gates, swaps, Toffoli, multi-controlled X, measurement/reset, and custom 2×2
  oracle/generic matrices. Angles are in radians.
- Insert an exact forward QFT: pick a contiguous register width and drop the
  macro on that register's most-significant wire. The editor expands it into
  Hadamard, controlled-phase, and swap gates and shifts later gates.
- Place controls and targets of one gate in the same column. Dragging a complete
  multi-qubit gate moves its components together; dropping outside removes it.
- Use undo/redo, zoom/pan, and presets such as Bell, GHZ, interference,
  superdense coding, and Deutsch's algorithm.
- Save/load JSON, restore local circuit state, or share a `#circuit=…` link.
  The circuit data is embedded in that link. Select English/Italian in the header.

The editor supports a subset of Java circuits: custom matrices have one target,
and its multi-controlled operation is X with one target. Keep original JSON for
circuits outside that subset; do not assume arbitrary Java specs round-trip
through the visual editor with all metadata intact.
In particular, its `MULTI_CONTROLLED` import/export uses an X target matrix;
retain original JSON when U is another operator.

Imported JSON and shared fragments are structurally validated before model
construction. Checks include version, qubit bounds, unique/disjoint indexes,
per-kind arity, finite parameters, matrix sizes, and 100,000-gate/level limits.
Invalid files produce an error; invalid shared fragments are ignored.

## Results

For a Bell circuit, put H on qubit 0 followed by CNOT from qubit 0 to qubit 1.
Run it to see 50% probabilities for `00` and `11`. Results include complex
amplitudes and magnitude/phase/Bloch details. Basis labels put qubit 0 first,
as the most significant bit.

Select 1–10,000 shots (default 1,000). Each shot creates a fresh simulator,
executes the circuit, and measures the final register. Counts sum to the
selected shots, and empirical probability is `count / shots`. Bell counts
approach an even split with normal statistical fluctuations. For
measurement/reset circuits, the amplitude panel shows one execution's branch
while the histogram represents independent executions. Shots are not saved in
circuit JSON.

**Unreleased — current `main`:** the **Observable ⟨H⟩** panel evaluates a
Pauli-sum Hamiltonian during Run. Enter one term per line as
`[coefficient] LABEL` with one Pauli letter per qubit, q0 first (e.g.
`0.5 ZZ`), up to 1024 terms. It shows the exact value, the sampled value ±
standard error, and a per-term table; circuits with measurement or reset have no
exact value. See the [web README](https://github.com/aitan75/jqapi/blob/main/jqapi-web/README.md).

## Development

`npm run build` creates static files in `dist/`. Run `npm run lint`,
`npm run test`, and `npm run test:e2e` for checks; install Chromium once with
`npx playwright install chromium` for end-to-end tests.

To rebuild the engine, run these from the repository root (TeaVM 0.15 requires
JDK 25 exactly; JDK 21 and 22 are not supported):

```bash
export JAVA_HOME=/absolute/path/to/jdk-25
export PATH="$JAVA_HOME/bin:$PATH"
mvn -B -DskipTests install
mvn -f jqapi-wasm/pom.xml -B clean package
cp jqapi-wasm/target/js/jqapi.js jqapi-web/src/wasm/jqapi.js
```

Never hand-edit the generated JavaScript. See the
[web README](https://github.com/aitan75/jqapi/blob/main/jqapi-web/README.md) and
[visualization API](https://github.com/aitan75/jqapi/blob/main/docs/api/visualization.md).
