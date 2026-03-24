# Grover's Algorithm — Qiskit Implementation

**Student:** Himanshu Bharati
**Project:** Implementing Grover's Algorithm in Qiskit
**Reference:** https://quantum.cloud.ibm.com/learning/en/modules/computer-science/grovers

---

## Overview

This project implements Grover's quantum search algorithm from scratch using Qiskit.
It searches a **10-qubit space (1024 states)** for **two marked states**:

```
0110011010
1101010001
```

The circuit is built **manually** — no built-in `qiskit.algorithms.Grover` is used.
All four components are clearly separated in the code:

| Section            | Function                                      |
| ------------------ | --------------------------------------------- |
| Oracle             | `build_oracle(marked_states)`               |
| Diffusion Operator | `build_diffusion_operator(num_qubits)`      |
| Grover Iteration   | `build_grover_iteration(oracle, diffusion)` |
| Main Program       | `main()`                                    |

---

## Requirements

Install the required packages using pip:

```bash
pip install qiskit>=2.1.0 qiskit-aer>=0.17.0 qiskit-ibm-runtime>=0.40.1 pylatexenc matplotlib numpy
```

> The IBM Quantum Learning reference specifies: `qiskit>=2.1.0`, `qiskit-aer>=0.17.0`, `qiskit-ibm-runtime>=0.40.1`

---

## How to Run

```bash
grover_project.ipynb
```

The program will:

1. Print search space info and optimal iteration count to the terminal
2. Run Grover's circuit for **1, 3, 5, and 10 iterations** (as required by Task 4)
3. Print the top 5 measured states and their probabilities for each run

---

## Expected Output

In the histograms, the **two marked states should appear with the highest probability bars**.
Around the optimal iteration count (~25 iterations theoretically for N=1024, M=2),
running at 1, 3, 5, and 10 iterations allows you to observe how amplitude amplification builds up.

Example terminal output:

```
Search space      : 1024 states (10 qubits)
Marked states     : ['0110011010', '1101010001']
Optimal iterations: 25

Running Grover with 1 iteration(s)...
  Top 5 measured states:
    |0101001101> : 12 shots (1.2%)
    ...

Running Grover with 10 iteration(s)...
  Top 5 measured states:
    |0101001101> : 180 shots (17.6%)
    |1000101011> : 162 shots (15.8%)
    ...
```

> Note: Qiskit displays bitstrings in **little-endian** order (qubit 0 on the right),
> so the measured labels are the **reversed** representations of the target strings.

---

## Algorithm Design

### 1. Superposition (Task 1)

Hadamard gates applied to all 10 qubits create an equal superposition of all 1024 states.

### 2. Oracle (Task 2)

For each marked state:

- The bitstring is **reversed** to match Qiskit's little-endian qubit ordering
- X gates are applied to qubits where the (reversed) target has a `'0'` bit
- A **multi-controlled Z gate** (`MCMTGate`) flips the global phase of the `|1...1⟩` state
- X gates are re-applied to restore qubit values

This achieves a phase flip of `−1` on each marked state, leaving all others unchanged.

### 3. Diffusion Operator (Task 3)

Implements `H → U0 → H` where `U0` flips the phase of all states **except** `|000...0⟩`:

- `H` on all qubits
- `X` on all qubits (maps `|0...0⟩ → |1...1⟩`)
- Multi-controlled Z (phase flip of `|1...1⟩`)
- `X` on all qubits (undo)
- `H` on all qubits

This reflects amplitudes about the mean, amplifying marked state probabilities.

### 4. Grover Iterations (Task 4)

The circuit runs for 1, 3, 5, and 10 iterations to observe how the probability distribution evolves.

### 5. Execution (Task 5)

Uses `AerSimulator` (local Qiskit simulator) with ≥1024 shots. No IBM account required.

---

## File Structure

```
├── grover_proejct.ipynb   # Main implementation
├── README.md

```
