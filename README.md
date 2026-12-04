# Quantum Gate Simulation and Visualization

A Python-based project that explores the mathematical foundations of quantum computing through quantum gate simulation.

The project uses NumPy to represent and apply quantum gates to qubit states, while Matplotlib is used to visualize state transformations through amplitude plots, measurement probabilities, and Bloch vector representations.

## Key Features

- Matrix-based implementation of commonly used quantum gates
- Simulation of single-qubit and two-qubit state transformations
- Qubit state evolution from the initial state |0⟩
- Calculation and comparison of measurement probabilities
- Visualization of real and imaginary probability amplitudes
- Bloch vector calculations for representing quantum states

## Dependencies

Install the required libraries:

```bash
pip install numpy matplotlib
```

## Implemented Quantum Gates

### Single-Qubit Gates

| Gate | Description |
|---|---|
| Pauli-X | Bit flip (quantum NOT gate) |
| Pauli-Y | Rotation around the Y-axis |
| Pauli-Z | Phase flip |
| Hadamard (H) | Creates superposition |
| Phase S | π/2 phase shift |
| Phase T (π/8 Gate) | π/4 phase shift |
| RX(θ), RY(θ), RZ(ϕ) | Rotation gates |

### Two-Qubit Gates

| Gate | Description |
|---|---|
| CNOT | Controlled NOT operation |
| CZ | Controlled phase flip |
| SWAP | Exchanges qubit states |

## Simulation Workflow

The simulation follows these steps:

1. Defines quantum gates using matrix representations.
2. Initializes the qubit in the computational basis state:

```python
|0⟩ = [[1],
       [0]]
```

3. Applies quantum gates to transform the initial state.
4. Calculates the resulting state, measurement probabilities, amplitude components, and Bloch vectors.
5. Visualizes the results using Matplotlib.

## Future Improvements

- Interactive 3D Bloch sphere visualization
- Extended multi-qubit simulation using tensor products
- Quantum circuit-based execution
- Simulation of measurement-induced state collapse

## Project Objective

The project provides a practical introduction to quantum computing concepts by demonstrating how quantum gates manipulate qubit states and how these transformations can be represented mathematically and visually.
