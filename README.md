# Fault-Tolerant-Shor-9Qubit-QEC-Tomography

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ashura1410/Fault-Tolerant-Shor-9Qubit-QEC-Tomography/blob/main/Fault_Tolerant_Shor_9Qubit_QEC_Tomography.ipynb)

9-qubit **Shor Quantum Error Correction (QEC)** simulation in **Qiskit Aer** benchmarking simultaneous bit-flip (`X`) and phase-flip (`Z`) recovery under depolarizing noise, with multi-seed **density-matrix state fidelity (`mean ± std`)** and a **3D Bloch sphere** reference.

> **Scope Note:** Circuit-level recovery under simulated `AerSimulator` depolarizing noise (not a fault-tolerant ancilla syndrome decoder or real hardware calibration).

## Results & 3D Visual
![Shor 9-Qubit QEC Benchmark](Fault-Tolerant-Shor-9Qubit-QEC-Tomography%20img10.png)

## Benchmark Summary (Outputs)
| Metric | Value / Behavior |
|---|---|
| **Logical State** | `R_y(π/3), R_z(π/4)` mapped to 9 physical qubits |
| **Injected Error** | Simultaneous bit-flip (`X`) + phase-flip (`Z`) on qubit 4 |
| **Noise Sweep** | 1-qubit depolarizing error `p` from `0.2%` to `6.0%` (2Q CNOT `= 1.5p`) |
| **Evaluation** | Multi-seed `DensityMatrix` state fidelity (`mean ± std`) |
| **Baseline** | Unprotected 1-qubit physical state under identical noise |

