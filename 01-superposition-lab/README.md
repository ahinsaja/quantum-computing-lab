# 01 — Superposition Lab: Single-Qubit Hadamard Experiment

## Abstract
This experiment verifies the probabilistic behavior of a single qubit prepared in a superposition state. A Hadamard gate is applied to a qubit initialized in the $|0\rangle$ state, and the resulting state is measured over 1,000 independent shots using the Qiskit Aer simulator.

## 1. Objective
To demonstrate that a Hadamard gate transforms a deterministic classical state into a quantum superposition state with equal measurement probabilities for $|0\rangle$ and $|1\rangle$.

## 2. Theoretical Background
A qubit initialized in $|0\rangle$ is transformed by the Hadamard gate as:

H|0> = (|0> + |1>) / √2

The theoretical measurement probabilities are:

- P(0) = 0.50
- P(1) = 0.50

## 3. Method

Circuit: 1 Qubit → H Gate → Measurement

Simulator: Qiskit Aer Simulator  
Shots: 1,000  
Backend: Ideal, noiseless simulation

```python
qc = QuantumCircuit(1, 1)
qc.h(0)
qc.measure(0, 0)
