# Quantum-BCI-Neuro-Security-BB84
# Quantum Key Distribution (BB84) for Brain-Computer Interface (BCI) Security

### Vision & Problem Statement
In a future powered by **Full-Dive Virtual Reality** and **Brain-Computer Interfaces (such as Neuralink)**, the data transmitted between the human brain and the virtual environment consists of raw neural intentions, sensory feedback, and cognitive states. Protecting this neural stream against quantum-era cyber threats is critical to human autonomy and safety.

Classical encryption relies on mathematical complexity that future quantum computers could break. This project implements a **Quantum Key Distribution (QKD) protocol (BB84)** using PennyLane to secure neural data channels using the fundamental laws of quantum mechanics (the No-Cloning Theorem and wavefunction collapse).

---

### Simulation Results (200 Qubits Transmitted)
Using quantum superposition (`Hadamard` gates) and basis reconciliation between the Neural Interface (Alice) and the Full-Dive VR Server (Bob), the protocol monitors the **Quantum Bit Error Rate (QBER)** in real time:

| Transmission Scenario | Sifted Key Length | Quantum Bit Error Rate (QBER) | System Status |
| :--- | :---: | :---: | :--- |
| **Secure Neural Link (No Eavesdropper)** | ~106 bits | **0.00%** | **VERIFIED** (Encrypted Neural Stream Active) |
| **Intercept-Resend Attack (Eavesdropper Present)** | ~106 bits | **21.70%** | **ALERT TRIGGERED** (QBER > 11% Threshold — Link Terminated) |

### Key Scientific Takeaway
When an eavesdropper attempts to measure the neural qubits in transit, quantum superposition collapses, introducing an unmistakable **21.70% error rate** into the sifted cryptographic key. This allows the Full-Dive VR architecture to detect intrusions instantaneously and sever the neural link before any cognitive data is compromised.

### Tech Stack
* **Quantum Simulation:** PennyLane (`default.qubit` with single-shot measurement)
* **Scientific Computing:** Python, NumPy

---

### About the Author
**2.07m (6'9") Basketball Athlete (Targeting NCAA D1 / Stanford & NBA) | Aspiring Quantum Computer Scientist**

Building the foundational software architectures—from quantum neural decoding to quantum cryptographic security—that will power safe, immersive Full-Dive VR experiences for the next generations.
