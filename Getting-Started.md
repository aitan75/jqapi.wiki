# Getting Started

## Requirements

- Java 25+
- Maven 3.9+

For the browser editor alone, use Node.js 20.19+ or 22.12+ and npm; no Java is
needed. Rebuilding the engine requires JDK **25 exactly** (TeaVM 0.15), Maven, and Node.js for
the bridge cross-check tests.

(See the [repository README](https://github.com/aitan75/jqapi#requirements) for the up-to-date list.)

## Clone and build

```bash
git clone --branch v1.1.1 https://github.com/aitan75/jqapi.git
cd jqapi
mvn clean install
```

This installs the published release into your local Maven repository and produces
`target/jqapi-1.1.1.jar`. Omit `--branch v1.1.1` to use current `main`, including
Unreleased changes. Both currently use the same Maven coordinates; installing
`main` replaces your locally installed release artifact.

```xml
<dependency>
    <groupId>org.aitan</groupId>
    <artifactId>jqapi</artifactId>
    <version>1.1.1</version>
</dependency>
```

jqapi is not published to Maven Central; install locally before consuming it.

## Start the browser editor

From the cloned repository:

```bash
cd jqapi-web
npm ci --ignore-scripts
npm run dev
```

Open the URL printed by Vite (normally `http://localhost:5173`). The simulator is
already bundled. `npm run build` creates static files in `dist/`.
See [Browser Editor](Browser-Editor) for the gate palette, save/load, and results.

## Run the test suite

```bash
mvn verify
```

This also generates a JaCoCo coverage report at `target/site/jacoco/index.html`
and fails if instruction, branch, or line coverage drops below 80%.

## Visual editor demo

This 20-second walkthrough creates a Bell state in the browser editor: it adds
`H` to qubit 0, connects a `CNOT` to qubit 1, sets 1,000 shots, runs the circuit,
then shows the equal `|00⟩` and `|11⟩` probabilities next to the observed counts.

![Animated walkthrough of jqapi studio: it places H on qubit 0 and a CNOT from qubit 0 to qubit 1, sets 1000 shots, runs the circuit, and shows 50 percent probability for 00 and 11 alongside observed counts of about 500 each.](assets/visual-editor-bell-demo.gif)

## Your first program

```java
import org.aitan.jqapi.quantum.*;
import org.aitan.jqapi.quantum.gates.Hadamard;
import org.aitan.jqapi.quantum.simulator.*;

Circuit circuit = new Circuit(1);
CircuitLevel level = new CircuitLevel();
level.addGate(new Hadamard(0));
circuit.addLevel(level);

QuantumSimulator simulator = new LocalSimulator(circuit);
simulator.execute();
QuantumRegister qreg = simulator.getQuantumRegister();
qreg.measure();
System.out.println(qreg.getResult()[0]);
```

This builds a single-qubit circuit, applies a Hadamard gate, runs it on the local simulator, and measures the result — each run randomly yields `|0>` or `|1>` with roughly equal probability.

## Next steps

- Work through the [User Manual](User-Manual) for a task-oriented introduction to qubits, gates, circuits and measurement.
- Browse the [API Reference](API-Reference) once you know what you're looking for.
