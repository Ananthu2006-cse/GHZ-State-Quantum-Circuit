The project implements a three-qubit GHZ state using Python and Qiskit. Three qubits are initialized in the |000⟩ state. A Hadamard gate is applied to the first qubit to create an equal superposition. Two Controlled-NOT (CNOT) gates are subsequently applied to entangle the three qubits.

This produces the GHZ state:

(|000⟩ + |111⟩) / √2

The circuit is executed using the Qiskit Aer quantum simulator with 1,024 measurement shots. The measurement results are collected and visualized using a histogram. The expected outcomes in an ideal simulation are 000 and 111, each with approximately 50% probability.

The project demonstrates qubits, superposition, Hadamard gates, CNOT gates, quantum entanglement and quantum measurement.
