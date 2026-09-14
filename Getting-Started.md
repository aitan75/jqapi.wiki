# Getting Started

## Requirements

- Java 21+
- Maven 3.9+

(See the [repository README](https://github.com/aitan75/jqapi#requirements) for the up-to-date list.)

## Clone and build

```bash
git clone https://github.com/aitan75/jqapi.git
cd jqapi
mvn clean package
```

The build produces `target/jqapi-1.0.0.jar`.

## Run the test suite

```bash
mvn verify
```

This also generates a JaCoCo coverage report at `target/site/jacoco/index.html`.

## Visual editor demo

This 20-second walkthrough creates a Bell state in the browser editor: it adds
`H` to qubit 0, connects a `CNOT` to qubit 1, runs the circuit, then shows the
equal `|00⟩` and `|11⟩` outcome probabilities produced by the local WASM
simulator.

![Animated walkthrough of the visual editor: it adds H to qubit 0, connects a CNOT to qubit 1, runs the circuit, and shows 50 percent probability for the 00 and 11 outcomes.](assets/visual-editor-bell-demo.gif)

## Your first program

```java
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
