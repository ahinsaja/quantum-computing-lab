# 01 — Superposition Lab: Single-Qubit Hadamard Experiment

## What I wanted to test
Does a Hadamard gate really put a qubit into superposition, where measuring it gives 0 and 1 with equal chance?

My prediction before running:
P(0) = 50%, P(1) = 50%

## Method
Circuit: 1 Qubit -> H Gate -> Measure
Simulator: Qiskit Aer (ideal, noiseless)
Shots: 1000

    qc = QuantumCircuit(1, 1)
    qc.h(0)
    qc.measure(0, 0)

I ran this in Google Colab. Qiskit version I used: check with !pip show qiskit in notebook.

## Results

| Outcome | Count | Observed | Predicted |
|---------|-------|----------|-----------|
| 0 | 507 | 50.7% | 50.0% |
| 1 | 493 | 49.3% | 50.0% |

![Result Histogram](./result.png)

## What I learned from the result
At first I thought 50.7% meant my experiment was wrong, because I expected exactly 50%.
Then I checked: with only 1000 shots, some random variation is normal.
Rough estimate: sigma = sqrt(0.5 * 0.5 / 1000) = 1.58%. My result is only 0.7% away from theory, so it is within 1 sigma. So it matches theory.

## What this does NOT prove
- This does not prove anything about real hardware. This was only an ideal simulator.
- This does not prove the qubit was in superposition before measurement in a philosophical sense. It only shows the measurement statistics match the superposition prediction.

## What went wrong / What confused me
- First run: I forgot qc.measure(), so I got no counts. Added it and re-ran.
- I was confused why it was not exactly 50/50 until I learned about shot noise.

## Limitations
- Ideal simulation only, no noise, no decoherence.
- Only 1000 shots, so precision is limited.

## Next step
Try the same circuit with a noise model in Aer, and see how the numbers change.

## How to run
Open superposition-lab.ipynb in Colab -> Run all cells.

## Tools
Python, Qiskit, Qiskit Aer, Google Colab
