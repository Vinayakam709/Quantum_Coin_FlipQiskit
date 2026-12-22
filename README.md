# Quantum_Coin_FlipQiskit
A beginner-level quantum computing project using Python and Qiskit to simulate quantum coin flips and random number generation.
Quantum Coin Flip and Random Number Generator Using Qiskit

Project Overview

This project demonstrates basic quantum computing concepts through a Quantum Coin Flip and Random Number Generator using Python and Qiskit.

The project uses quantum circuits, Hadamard gates, superposition and measurement to generate probabilistic outcomes. It also includes a three-qubit random number generator and a six-sided quantum dice simulation.

Problem Statement

Traditional random number generation uses classical computational methods. This project explores how quantum circuit simulation can demonstrate probabilistic measurement outcomes and quantum-based random number generation.

Objectives

- Understand the fundamentals of quantum computing.
- Demonstrate qubit superposition.
- Implement Hadamard gates using Qiskit.
- Simulate quantum measurements.
- Generate random binary numbers.
- Convert binary outcomes into decimal numbers.
- Develop a six-sided quantum dice generator.
- Analyse results using graphs and probability.

Technologies Used

- Python
- Qiskit
- Qiskit Aer
- Google Colab
- Matplotlib

Project Modules

1. Quantum Coin Flip

A one-qubit circuit uses a Hadamard gate to create an equal superposition and measures the qubit to obtain 0 or 1.

2. Quantum Random Number Generator

A three-qubit circuit generates eight possible binary outcomes, ranging from 000 to 111.

3. Binary-to-Decimal Conversion

The generated binary outcomes are converted into decimal numbers from 0 to 7.

4. Six-Sided Quantum Dice

The dice generator accepts outcomes from 1 to 6 and rejects 0 and 7 using rejection sampling.

Simulation Results

Quantum Coin Flip (1,000 shots)

- Outcome 0: 512
- Outcome 1: 488

Three-Qubit Random Number Generator (1,000 shots)

- 000: 100
- 001: 122
- 010: 119
- 011: 134
- 100: 140
- 101: 125
- 110: 122
- 111: 138

Six-Sided Quantum Dice

- Face 1: 104
- Face 2: 142
- Face 3: 128
- Face 4: 124
- Face 5: 143
- Face 6: 125

The dice simulation accepted 766 outcomes and rejected 234 outcomes.

Installation

Install the required libraries:

pip install qiskit qiskit-aer matplotlib

How to Run

1. Open the project notebook in Google Colab.
2. Install the required libraries.
3. Execute the notebook cells in sequence.
4. Run the quantum coin flip simulation.
5. Run the three-qubit random number generator.
6. Execute the quantum dice simulation.
7. Observe the generated results and graphs.

Concepts Covered

- Quantum Computing
- Qubits
- Superposition
- Hadamard Gate
- Quantum Measurement
- Quantum Circuits
- Probability and Statistics
- Binary Number System
- Quantum Simulation
- Data Visualization

Limitations

This project uses a classical quantum circuit simulator rather than a physical quantum computer. The results demonstrate simulated quantum measurement probabilities and may vary between executions.

Future Scope

- Explore more quantum gates.
- Increase the number of qubits.
- Compare simulator results with quantum hardware.
- Develop additional quantum random number applications.

Conclusion

This project provides a beginner-friendly introduction to quantum computing using Python and Qiskit. It demonstrates how quantum superposition and measurement can be used to generate probabilistic binary outcomes and random numbers through simulation.

Developed as part of the IBM SkillsBuild 1M1B Internship Project.
