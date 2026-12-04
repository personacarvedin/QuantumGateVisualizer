# Quantum Gate Simulation and Visualization

This project demonstrates the mathematical behavior of quantum gates using Python and NumPy.

It simulates how single-qubit and two-qubit gates transform qubit states and visualizes these transformations through amplitude plots, measurement probabilities, and Bloch sphere analysis.

## What This Project Demonstrates

- Implementation of common quantum gates using matrix representation
- Simulation of qubit evolution starting from the initial state \|0⟩
- Measurement probability comparison across gates
- Real and imaginary amplitude visualization
- Bloch vector calculation to represent quantum states on the Bloch sphere
- Support for both single-qubit and two-qubit gates

## Dependencies

Install the required libraries:

```bash
pip install numpy matplotlib
```

Optional for Bloch sphere visualization:

```bash
pip install mpl_toolkits
```

## Included Gates

### Single-Qubit Gates

| Gate | Purpose |
|---|---|
| Pauli-X | Bit flip (quantum NOT gate) |
| Pauli-Y | Rotation around the Y-axis |
| Pauli-Z | Phase flip |
| Hadamard (H) | Creates superposition |
| Phase S | π/2 phase shift |
| Phase T (π/8 Gate) | π/4 phase shift |
| RX(θ), RY(θ), RZ(ϕ) | Rotation gates |

### Two-Qubit Gates

| Gate | Purpose |
|---|---|
| CNOT | Controlled NOT |
| CZ | Controlled phase flip |
| SWAP | Exchanges qubit states |

## Running the Simulation

The code performs the following steps:

1. Defines quantum gates as matrices.
2. Applies each gate to the initial qubit state:

```python
|0⟩ = [[1],
       [0]]
```

3. Computes:
   - Final qubit state
   - Measurement probabilities
   - Real and imaginary amplitudes
   - Bloch vectors

4. Plots the results using Matplotlib.

## Future Enhancements

- Full 3D Bloch sphere visualization
- Multi-qubit state simulation using tensor products
- Support for circuit-based execution
- Measurement collapse simulation

## Purpose

This project serves
