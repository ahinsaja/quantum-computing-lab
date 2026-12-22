# 02 — Bell State: Entanglement with H + CNOT

## What I wanted to test
Does H + CNOT really create an entangled state, where the two qubits are always the same when measured?

My prediction before running:
P(00) = 50%, P(11) = 50%, P(01) = 0%, P(10) = 0%

If the qubits were independent, I would expect all 4 outcomes: 00, 01, 10, 11.
If they are entangled, I should only ever get 00 or 11.

## Method
Circuit: 2 Qubits -> H on q0 -> CNOT (q0 -> q1) -> Measure both
Simulator: Qiskit Aer (ideal, noiseless)
Shots: 1000

    qc = QuantumCircuit(2, 2)
    qc.h(0)
    qc.cx(0, 1)
    qc.measure([0, 1], [0, 1])

I ran this in Google Colab. Qiskit version I used: 2.6.3, Qiskit Aer version: 0.18.4. Check with !pip show qiskit in notebook.

State created: (|00> + |11>) / sqrt(2)

## Results

| Outcome | Count | Observed | Predicted |
|---------|-------|----------|-----------|
| 00 | 497 | 49.7% | 50.0% |
| 11 | 503 | 50.3% | 50.0% |
| 01 | 0 | 0.0% | 0.0% |
| 10 | 0 | 0.0% | 0.0% |

![Result Histogram](./result.png)

## What I learned from the result
At first I thought 49.7% vs 50.3% meant my experiment was wrong, because I expected exactly 50/50.
Then I checked: with only 1000 shots, some random variation is normal.
Rough estimate: sigma = sqrt(0.5 * 0.5 / 1000) = 1.58%. My result is only 0.3% away from theory, so it is within 1 sigma. So it matches theory.

The important part is not 49.7% vs 50.3%. The important part is that 01 and 10 are exactly 0.
If the qubits were not entangled, 01 and 10 should appear about 250 times each. They appeared 0 times. That is the proof of entanglement.

Measuring q0 = 0 always gave q1 = 0. Measuring q0 = 1 always gave q1 = 1.

## What this does NOT prove
- This does not prove anything about real hardware. This was only an ideal simulator.
- This does not prove faster-than-light communication. Entanglement gives correlation, not a way to send a message.
- This does not prove the qubits were entangled before measurement in a philosophical sense. It only shows the measurement statistics match the entangled-state prediction.

## What went wrong / What confused me
- First run: I got ModuleNotFoundError: No module named 'qiskit'. I forgot to run !pip install qiskit qiskit-aer matplotlib first. Installed it and restarted the kernel, then it worked.
- I was confused why it was not exactly 50/50 until I learned about shot noise, same as Project 1.
- I was also confused why 01 and 10 were 0. Then I understood: CNOT flips q1 only if q0 is 1, so they can never be different in this state.

## Limitations
- Ideal simulation only, no noise, no decoherence.
- Only 1000 shots, so precision is limited.
- Only tested one Bell state: (|00> + |11>) / sqrt(2). Did not test the other 3 Bell states.

## Next step
Try the other Bell states, for example (|01> + |10>) / sqrt(2), by adding an X gate before CNOT. Then try the same circuit with a noise model in Aer, and see if 01 and 10 start to appear because of errors.

## How to run
Open bell-state-entanglement.ipynb in Colab -> Run all cells.

## Tools
Python, Qiskit, Qiskit Aer, Google Colab
