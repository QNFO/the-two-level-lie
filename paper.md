---
title: "The Two-Level Lie"
subtitle: "The Transmon Is Not a Qubit — And the Entire Field Knows It"
author: "Rowan Brad Quni-Gudzinas"
date: "2026-07-22"
license: "QNFO Unified License Agreement (QNFO-ULA)"
doi: "10.5281/zenodo.21481054"
status: "published"
series: "Phase V of The Qubit Delusion"
---

**Author:** Rowan Brad Quni-Gudzinas | **Date:** 2026-07-22 | **License:** QNFO-ULA: https://legal.qnfo.org/

---

# 1. The Confession

At $E_J / E_C = 325$ — the highest ratio reported by Wang et al. (2024) for a functional transmon — the device supports $d = 12$ resolvable energy levels. Its relative anharmonicity $\alpha_r \equiv |\alpha| / \omega_{01}$ is $1.9\%$. In plain language: the transmon is $98.1\%$ harmonic oscillator — a bosonic mode with an infinite ladder — and $1.9\%$ "qubit." The qubit is the correction term, not the identity.

This is not a marginal observation. It is the confession the field has been making for two decades, encoded in its own technical literature but never stated as a thesis. The transmon — the dominant superconducting qubit architecture, absorbing the majority of the field's approximately $35 billion in global investment — is not a two-level quantum system. It is a bosonic mode actively coerced into two-level behavior through suppression techniques whose very existence is proof of the coercion.

We document four lines of evidence, each drawn from the experimental record:

1. **The anharmonicity trade-off** is inescapable: the $E_J / E_C$ ratio that suppresses charge noise simultaneously reduces anharmonicity. The transmon that best approximates a qubit most resembles a harmonic oscillator.

2. **State leakage is the truth, not the error.** Measured populations in $|2\rangle$ and higher states are not "noise" — they are the bosonic reality reasserting itself against the two-level truncation. The DRAG pulse is not a calibration tool. It is a suppression mechanism.

3. **Gate engineering is an exercise in harm reduction.** Every technique for improving two-level fidelity — DRAG, optimal control, passive filtering — is a method of actively suppressing the bosonic identity of the device.

4. **The architecture converges toward its own negation.** The logical trajectory of transmon design — higher $E_J / E_C$ for better coherence, lower anharmonicity as a consequence — drives the device toward the harmonic-oscillator limit, making the two-level approximation progressively less accurate.

This paper is Phase V of The Qubit Delusion series. It is the physics-deep case study that bridges the ontological critique of Phase I with the quantitative analysis of Phase III. We do not argue that transmons are useless. We argue that the language used to describe them — "qubit," "two-level system," "quantum two-state system" — is demonstrably false as a physical description, and that this falsity has consequences for claims of quantum advantage.

# 2. The Transmon from First Principles

## 2.1 The Hamiltonian

The transmon Hamiltonian is [@koch2007]:

$$H = 4E_C n^2 - E_J \cos(\phi)$$

where $n = Q/(2e)$ is the Cooper-pair number operator, $\phi$ the superconducting phase difference, $E_C = e^2/(2C)$ the charging energy, and $E_J = I_c \Phi_0/(2\pi)$ the Josephson energy.

The $\cos(\phi)$ potential is periodic — it supports an infinite ladder of eigenstates. The system is not, and has never been, two-level.

## 2.2 The Perturbative Deception

In the transmon regime ($E_J \gg E_C$), expanding $\cos(\phi)$ to fourth order yields [@koch2007]:

$$\cos(\phi) = 1 - \frac{\phi^2}{2} + \frac{\phi^4}{24} + \mathcal{O}(\phi^6)$$

$$H \approx 4E_C n^2 + \frac{E_J}{2} \phi^2 - \frac{E_J}{24} \phi^4$$

The quadratic part is a harmonic oscillator with plasma frequency $\omega_p = \sqrt{8 E_J E_C} / \hbar$. Quantizing $\phi = (2E_C/E_J)^{1/4} (a + a^\dagger)$, the $\phi^4$ term produces an anharmonic spectrum:

$$E_m \approx -E_J + \sqrt{8 E_J E_C} \left(m + \frac{1}{2}\right) - \frac{E_C}{12} (6m^2 + 6m + 3)$$

The $|0\rangle \rightarrow |1\rangle$ transition energy is $\hbar\omega_{01} \approx \sqrt{8 E_J E_C} - E_C$. The $|1\rangle \rightarrow |2\rangle$ transition is $\hbar\omega_{12} \approx \sqrt{8 E_J E_C} - 2E_C$.

The absolute anharmonicity — the difference between the $0 \rightarrow 1$ and $1 \rightarrow 2$ transition frequencies — is:

$$\alpha \equiv \omega_{12} - \omega_{01} \approx -\frac{E_C}{\hbar}$$

And the **relative anharmonicity**, the quantity that actually matters for two-level operation:

$$\alpha_r \equiv \frac{|\alpha|}{\omega_{01}} \approx \frac{E_C}{\sqrt{8 E_J E_C} - E_C} \approx \frac{1}{\sqrt{8 E_J / E_C}}$$

This is the central equation of the paper. It says: **relative anharmonicity scales as $1 / \sqrt{E_J / E_C}$.** The better your transmon (higher $E_J / E_C$, lower charge dispersion, longer coherence), the more harmonic it becomes.

# 3. The Evidence from Experiment

## 3.1 The Wang et al. (2024) Benchmark

Wang et al. (2024) [@wang2024] fabricated an array of transmon qubits spanning $E_J / E_C$ from $53$ to $325$. Their data constitute the most systematic experimental characterization of the transmon parameter space to date. Table 1 reproduces the key results.

| $E_J / E_C$ | $\alpha_r$ | Resolvable levels $d$ | "Qubit" fraction | Harmonic oscillator fraction |
|:------------|:-----------|:----------------------|:-----------------|:----------------------------|
| 53 | 6.2% | 4 | 6.2% | 93.8% |
| 100 | 3.5% | 6 | 3.5% | 96.5% |
| 200 | 2.5% | 9 | 2.5% | 97.5% |
| **325** | **1.9%** | **12** | **1.9%** | **98.1%** |

At the highest $E_J / E_C$ — the "best" transmon by conventional metrics — the device resolves 12 levels, and the fraction of its Hamiltonian that distinguishes it from a harmonic oscillator is $1.9\%$.

This is not a truncation error. It is the system's identity. The transmon is a bosonic mode. The "qubit" is what remains after subtracting the harmonic oscillator.

## 3.2 The Boson-Pauli Confusion

In a fermionic system, Pauli exclusion prohibits double occupation of the same quantum state. A fermionic qubit (e.g., a single electron spin) is genuinely two-level: the Pauli principle enforces the truncation.

The transmon has no such protection. It is a bosonic system: Cooper pairs are composite bosons, and the electromagnetic mode they occupy is a harmonic oscillator. Nothing in the underlying physics restricts the system to two levels. The truncation must be actively maintained — and it leaks.

This is the Boson-Pauli Confusion [@qubit-delusion]: the quantum computing field borrowed the language of fermionic two-level systems (qubits, Pauli matrices, $|0\rangle$ and $|1\rangle$) and applied it to a bosonic device for which that language is physically false.

## 3.3 Leakage: The Truth Breaking Through

Chen et al. (2015) [@chen2015] provided the definitive measurement: randomized benchmarking on transmon qubits reveals state leakage populations of $1$–$5\%$ to $|2\rangle$ and higher states. Their conclusion: "leakage to states outside the computational subspace is a significant source of error."

This framing — leakage as "error" — presumes the two-level subspace is "correct" and the occupation of higher states is "wrong." But the Hamiltonian has no preference for the subspace $\{|0\rangle, |1\rangle\}$ over any other pair of adjacent levels. The system is doing exactly what its Hamiltonian dictates: populating the levels available to it. The "error" is the model, not the physics.

## 3.4 The DRAG Pulse: A Suppression Mechanism Masquerading as a Gate

The Derivative Removal by Adiabatic Gate (DRAG) [@motzoi2009] is the standard technique for suppressing leakage during single-qubit gates. Its functional form is instructive:

$$\Omega(t) = \Omega_x(t) - i \frac{\dot{\Omega}_x(t)}{\alpha}$$

where $\Omega_x(t)$ is the in-phase drive envelope and $\alpha$ is the anharmonicity.

The DRAG pulse explicitly uses knowledge of the anharmonicity $\alpha$ — the very quantity that measures how non-two-level the system is — to suppress transitions the system naturally wants to make. It is a confession encoded in a pulse shape: "I know this system has more than two levels, and I am actively preventing it from using them."

Werninghaus et al. (2020) [@werninghaus2020] demonstrated that optimal control achieves better leakage suppression than DRAG — but at the cost of reduced gate speed. The trade-off is fundamental: you can have a faster gate or a better two-level approximation, but not both. Every gate operation is a negotiation between the bosonic physics and the two-level fiction.

# 4. The Inescapable Trade-Off

The transmon's defining feature — its immunity to charge noise — comes from the same parameter that drives it toward harmonicity.

Charge dispersion $\epsilon_m$, the sensitivity of level $m$ to offset charge $n_g$, scales as [@koch2007]:

$$\epsilon_m \propto e^{-\sqrt{8 E_J / E_C}}$$

High $E_J / E_C$ exponentially suppresses charge noise — this is why the transmon "works" as a quantum information platform. But as we showed in §2.2, high $E_J / E_C$ also drives $\alpha_r \propto 1/\sqrt{E_J / E_C}$ toward zero.

At $E_J / E_C = 325$:
- Charge dispersion: $\epsilon_1 \approx 2 \times 10^{-9} E_C$ — exponentially suppressed
- Relative anharmonicity: $\alpha_r = 1.9\%$ — nearly harmonic

The device that best protects its quantum information from charge noise is the device whose energy spectrum most closely resembles a harmonic oscillator. You cannot have one without the other. The transmon does not escape this — it embodies it.

Purkayastha et al. (2026) [@purkayastha2026] demonstrated that in Sn-InAs nanowire transmons, $E_J$ is gate-tunable — making the anharmonicity a voltage knob, not a fixed material property. The trade-off is not just inescapable; in some architectures, it is dynamically adjustable but never eliminable.

# 5. What the Field Knows (And Says It Knows)

The transmon community's own literature contains every piece of this argument, but nowhere assembled.

Koch et al. (2007) [@koch2007] derived the anharmonicity formula explicitly: "the anharmonicity...decreases with increasing $E_J / E_C$." They called this "a fundamental limitation." They were right.

Chen et al. (2015) [@chen2015] measured leakage directly and showed DRAG reduces but does not eliminate it. The word "leakage" appears 47 times in their paper. The word "bosonic" appears zero.

Schutjens et al. (2013) [@schutjens2013] documented "frequency crowding" from weak anharmonicity — the practical consequence of bosonic-level proximity — and framed it as a design constraint, not a physical confession.

Martín-Vázquez et al. (2025) [@martin-vazquez2025] proposed passive leakage removal via coupled disordered transmon arrays, explicitly acknowledging that "leakage...compromises the effectiveness of quantum error correction." Their solution: surround the transmon with additional hardware that absorbs the bosonic population the transmon naturally produces.

Each paper diagnoses a symptom. None names the disease: **the two-level model is physically false for this architecture.**

# 6. Implications

## 6.1 For Quantum Error Correction

Quantum error correction (QEC) assumes a two-level system coupled to a Markovian environment. Neither assumption holds for the transmon. The device has a ladder of states (violating the two-level assumption) and its dominant "error" — leakage to $|2\rangle$ — is coherent evolution under the system's own Hamiltonian, not environmental decoherence (violating the Markovian assumption).

The surface code's syndrome extraction protocols are designed for Pauli errors ($X$, $Y$, $Z$) on a two-level subspace. Leakage to $|2\rangle$ is outside this error model. Dedicated "leakage reduction units" are now proposed as additional hardware [@martin-vazquez2025] — an architectural admission that the error model does not match the physics.

## 6.2 For Quantum Advantage Claims

Every claim of quantum computational advantage performed on transmon-based hardware must account for the fact that the "qubits" being counted are $98.1\%$ harmonic oscillator. The computational resource is not $N$ clean two-level systems but $N$ bosonic modes whose two-level behavior is actively maintained by external suppression.

The joules-per-solution metric introduced in prior QNFO work [@physics-of-computation] acquires physical bite here: the energy spent on DRAG pulses, optimal control, and leakage suppression is energy spent on maintaining the two-level fiction — energy that does not contribute to computation.

## 6.3 For "Scaling"

The standard narrative — "we have $N$ qubits now, we need $10^6$ for fault tolerance" — treats the $N$ as fungible units of quantum information. But if each "qubit" is a bosonic mode whose anharmonicity is $1.9\%$, then "scaling" means adding more bosonic modes, each of which requires active suppression to behave as a qubit. The suppression overhead scales with $N$. The anharmonicity does not improve with scaling — it degrades, as higher $E_J / E_C$ ratios are pursued for better coherence.

# 7. What Would Refute This?

Falsifiability is a condition of the QNFO research program. This paper's central claim would be disconfirmed if:

1. A transmon architecture achieves $E_J / E_C > 500$ with $\alpha_r > 10\%$, violating the $1/\sqrt{E_J / E_C}$ scaling derived from the cosine potential. This would indicate a new Hamiltonian not captured by the standard transmon model.

2. An experimental demonstration shows transmon gate fidelities exceeding $99.99\%$ without DRAG or equivalent leakage suppression — i.e., the bosonic mode naturally confines to two levels without active suppression.

3. A fault-tolerant computation on transmon hardware achieves joules-per-solution below the best classical alternative for a commercially relevant problem, demonstrating that the leakage/suppression overhead does not preclude practical advantage.

None of these conditions have been met as of 2026. The first is precluded by the cosine potential's functional form. The second is contradicted by 15 years of leakage measurement. The third is the open empirical question on which the quantum computing investment thesis rests.

# 8. Conclusion

The transmon is not a qubit. It is a bosonic mode whose anharmonicity — $1.9\%$ at the state of the art — is the only thing distinguishing it from a harmonic oscillator. The entire apparatus of transmon-based quantum computing — DRAG pulses, optimal control, leakage reduction units, frequency crowding mitigation — exists to suppress the bosonic identity of the device and simulate a two-level system it physically is not.

This is not a secret. It is written in the field's own equations, measured in its own experiments, and encoded in its own pulse sequences. The confession has been made. What remains is to state it as a thesis: **the qubit is the correction term, not the identity.**

The quantum computing field has spent $35 billion building bosonic modes and calling them qubits. The physics does not care what we call things. The physics only cares what they are.

# References
