# ⚛️ Quantum Gate Simulation & Visualization

This project demonstrates the mathematical behavior of quantum gates using Python and NumPy.  
It simulates how **single-qubit and two-qubit gates** transform qubit states and visualizes these transformations through amplitude plots, measurement probabilities, and Bloch sphere analysis.

---

## 🧠 What This Project Demonstrates

✔ Implementation of common quantum gates using matrix representation  
✔ Simulation of qubit evolution starting from initial state \|0⟩  
✔ Measurement probability comparison across gates  
✔ Real vs imaginary amplitude visualization  
✔ Bloch vector calculation to represent quantum state on the Bloch sphere  
✔ Includes both **single-qubit** and **two-qubit** gates

---

## 📦 Dependencies

Install the required libraries:

```bash
pip install numpy matplotlib
````

Optional for Bloch visualization:

```bash
pip install mpl_toolkits
```

---

## 🧮 Included Gates

### **Single-Qubit Gates**

| Gate                | Purpose                     |
| ------------------- | --------------------------- |
| Pauli-X             | Bit flip (quantum NOT gate) |
| Pauli-Y             | Rotates around Y-axis       |
| Pauli-Z             | Phase flip                  |
| Hadamard (H)        | Creates superposition       |
| Phase S             | π/2 phase shift             |
| Phase T (π/8 Gate)  | π/4 phase shift             |
| RX(θ), RY(θ), RZ(ϕ) | Rotation gates              |

### **Two-Qubit Gates**

| Gate | Purpose               |
| ---- | --------------------- |
| CNOT | Controlled NOT        |
| CZ   | Controlled phase flip |
| SWAP | Exchange qubit states |

---

## ▶️ Running the Simulation

The code performs the following steps:

1. Defines quantum gates as matrices
2. Applies each gate to the initial qubit state:

```python
|0⟩ = [[1],
       [0]]
```

3. Computes:

   * Final qubit state
   * Measurement probabilities
   * Real/imaginary amplitudes
   * Bloch vectors

4. Plots results using `matplotlib`.

---

## 🚀 Future Enhancements

🔹 3D Bloch sphere full visualization
🔹 Add multi-qubit state simulation (Tensor products)
🔹 Support for circuit-based execution
🔹 Add measurement collapse simulation

---

## 🧑‍💻 Purpose

This project serves as a **learning tool for quantum computing fundamentals**, showcasing how gates manipulate quantum states beyond classical logic.
