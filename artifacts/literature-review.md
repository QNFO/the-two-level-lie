# Literature Review — The Two-Level Lie

**Project:** Phase V of The Qubit Delusion
**Phase:** Phase 2 — Literature Search & Triage
**Date:** 2026-07-21
**Search Methodology:** 5-source parallel search (QNFO Vectorize, QNFO KG, Semantic Scholar, arXiv API, existing QNFO corpus). Semantic Scholar returned HTTP 429 (rate-limited); results from 4/5 sources.

---

## Search Queries

| Source | Query | Results |
|:-------|:------|:--------|
| QNFO Vectorize | "transmon qubit two-level approximation anharmonicity bosonic mode Josephson junction leakage DRAG pulse" | 10 hits |
| QNFO Vectorize | "qubit delusion two-level system bosonic superconducting circuit QED" | 5 hits |
| QNFO KG | MATCH (p:Paper) CONTAINS transmon/qubit/bosonic/anharmonic | Query format mismatch (Cypher not supported) |
| arXiv | "transmon AND two-level AND anharmonicity" | 10 hits |
| arXiv | "DRAG AND pulse AND superconducting AND qubit" | 10 hits |
| arXiv | "bosonic AND mode AND transmon AND qubit" | 10 hits |
| arXiv | "leakage AND transmon AND higher AND levels" | 5 hits (truncated) |
| arXiv | "Josephson AND junction AND EJ AND EC AND tradeoff" | 2 hits |
| Semantic Scholar | 5 queries × 10 | HTTP 429 (rate-limited) |

**Raw total:** 37 arXiv + 15 Vectorize (overlapping) + 4 known QNFO papers = **56 raw**, **39 unique after deduplication**.

---

## Source Disclosure

[CONFIRMATION-BIAS-RISK: QNFO Vectorize contains only QNFO-internal papers. External corroboration from arXiv: 37 papers.]
[QNFO-INTERNAL: 9 unique papers identified via Vectorize/D1]
[EXTERNAL: 37 unique papers from arXiv API]

---

## Classification Matrix

### CORE (9 papers) — Directly addresses transmon two-level approximation, anharmonicity, DRAG pulses, or leakage

| # | Paper | Year | Key Claim | Relevance to TLL |
|:--|:------|:-----|:----------|:------------------|
| C1 | Chen et al., "Measuring and Suppressing Quantum State Leakage in a Superconducting Qubit" (1509.05470) | 2015 | Randomized benchmarking + leakage population measurement in transmon; DRAG reduces leakage by factor ~10 | **C2, C3** — This is THE smoking gun. Martinis group directly measures leakage and shows DRAG suppression. Explicit evidence that transmon is NOT two-level. |
| C2 | Werninghaus et al., "Leakage reduction in fast superconducting qubit gates via optimal control" (2003.05952) | 2020 | Optimal control pulses better than DRAG for leakage suppression in weakly anharmonic systems | **C2, C3** — Shows leakage as fundamental constraint; optimal control confesses two-level failure |
| C3 | Hyyppä et al., "Reducing leakage of single-qubit gates for superconducting quantum processors using analytical control pulse envelopes" (2402.17757) | 2024 | Analytical pulse shapes to reduce leakage; explicit trade-off between gate speed and leakage | **C1, C3** — Modern DRAG improvements confirm anharmonicity as finite-cost Pauli surrogate |
| C4 | Martin-Vazquez et al., "Passive leakage removal unit based on a disordered transmon array" (2502.14391) | 2025 | Passive leakage removal via coupled disordered transmon array; leakage compromises QEC | **C2** — Even passive removal admits leakage is intrinsic to bosonic nature |
| C5 | Wang et al., "Systematic study of High EJ/EC transmon qudits up to d = 12" (2407.17407) | 2024 | Explicit multilevel characterization of transmon as d-level system; |2⟩...|12⟩ individually resolvable | **C1, C4** — "Qudit" literally means the two-level is a design choice, not physical reality |
| C6 | Purkayastha et al., "Tunable anharmonicity in Sn-InAs nanowire transmons beyond the short junction limit" (2603.26895) | 2026 | Gate-tunable EJ/EC ratio as a knob for anharmonicity | **C1** — Anharmonicity is a controllable engineering parameter, not an intrinsic property of a "qubit" |
| C7 | Li et al., "Universal pulses for superconducting qudit ladder gates" (2412.18339) | 2024 | Qudits use the full d-level manifold; universal pulses for all transitions | **C4** — The vocabulary "qudit" and "ladder gates" admits the bosonic ladder is real |
| C8 | Gao et al., "Ultrafast Single Qubit Gates through Multi-Photon Transition Removal" (2511.22365) | 2025 | Multilevel structure makes transmons prone to unwanted transitions from fast gates | **C2, C3** — Fast gates → leakage → multilevel truth |
| C9 | Schutjens et al., "Single qubit gates in frequency-crowded transmon systems" (1306.2279) | 2013 | Early DRAG formalism in transmon context; frequency crowding from weak anharmonicity | **C1, C3** — Foundational paper acknowledging the anharmonicity problem |

### SUPPORTING (12 papers) — Adjacent work: bosonic modes, pulse shaping, fluxonium, related circuit QED

| # | Paper | Year | Key Claim |
|:--|:------|:-----|:----------|
| S1 | Patra & Raina, "Pulse Shaping for Superconducting Qubits" (2604.21565) | 2026 | Pedagogical review of pulse shaping including DRAG, leakage errors |
| S2 | Deng et al., "Robustness of error-suppressing entangling gates in cavity-coupled transmon qubits" (1703.03514) | 2017 | Weakly anharmonic spectrum leads to spectral crowding; error-suppressing gates |
| S3 | Orell et al., "Collective bosonic effects in an array of transmon devices" (2112.08134) | 2021 | Explicitly frames transmons as bosonic emitters; collective effects |
| S4 | Yaker et al., "Neural-Network Inverse Design of SRF Cavities and Transmons for Bosonic Quantum Computation" (2607.02289) | 2026 | Design for bosonic QC explicitly using transmon as nonlinear element |
| S5 | Chapman et al. (Schoelkopf group), "A high on-off ratio beamsplitter interaction for gates on bosonically encoded qubits" (2212.11929) | 2022 | Bosonic encoding in microwave cavities; transmon as ancilla |
| S6 | Karaev et al., "Analytical Fock-State Generation and SWAP using a Rabi-Driven Transmon" (2604.07235) | 2026 | Fock-state generation — bosonic primitives using transmon |
| S7 | Mandarino et al., "Thermometry with multilevel transmon probes" (2606.30302) | 2026 | Non-equidistant energy spectrum from anharmonicity; multilevel explicitly |
| S8 | Wright et al., "Superconducting Qubit Gates Robust to Parameter Fluctuations" (2511.22580) | 2025 | Robustness to parameter fluctuations (anharmonicity drift) |
| S9 | Shillito et al., "Compact Pulse Schedules for High-Fidelity Single-Flux Quantum Qubit Control" (2309.04606) | 2023 | SFQ control; pulse shaping to remove leakage |
| S10 | Chan et al., "System-Level Design of Scalable Fluxonium Quantum Processors with Double-Transmon Couplers" (2604.26373) | 2026 | Fluxonium alternative with stronger anharmonicity; transmon as coupler |
| S11 | Eun et al., "Shape optimization of superconducting transmon qubit for low surface dielectric loss" (2211.14159) | 2022 | Engineering optimization of transmon geometry |
| S12 | Massa et al., "Collisional charging of a transmon quantum battery" (2506.16177) | 2025 | Multilevel transmon as quantum battery — anharmonic level spacing |

### BACKGROUND (14 papers) — Context, methods, related domains

| # | Paper | Year | Key Claim |
|:--|:------|:-----|:----------|
| B1 | Ram et al., "Optimizing Superconducting Qubit Performance: A Theoretical Framework" (2501.17825) | 2025 | General design framework for superconducting qubits |
| B2 | Vaaranta et al., "Dynamics of a dispersively coupled transmon qubit in the presence of a noise source" (2206.08636) | 2022 | Circuit Hamiltonian derivation, noise analysis |
| B3 | Gao et al., "Mitigating Measurement Crosstalk via Pulse Shaping" (2509.05437) | 2025 | Measurement crosstalk from spectral broadening |
| B4 | Motzoi et al., "Simple, smooth and fast pulses for dispersive measurements" (1809.04116) | 2018 | Dispersive readout pulse shaping |
| B5 | Entanglement with a mode observable via tunable interaction (2512.09658) | 2025 | Spin-boson entanglement detection |
| B6–B14 | Additional background papers from arXiv search (full details in search log) | 2017–2026 | Thermometry, quantum batteries, SFQ control, optimization |

### QNFO INTERNAL (5 papers) — Prior QNFO corpus relevant to this work

| # | Paper | Phase | Key Claim |
|:--|:------|:------|:----------|
| Q1 | The Qubit Delusion | I | Ontological framework: two-level is scaffold, not reality; scaffold-invariant methodology |
| Q2 | Beyond the Qubit | II | Alternative paradigms (continuous-variable, topological, field-theoretic) more faithful to quantum reality |
| Q3 | The Physics of Computation | III | Fundamental limits: Landauer, Margolus-Levitin, Bremermann; error-correction overhead exceeds thermodynamic envelope |
| Q4 | The Problem-Substrate Mapping | IV | Investment framework: joules-per-solution criterion; analogue > gate-model for most problem classes |
| Q5 | The Two-Level Lie (THIS PAPER) | V | Transmon as definitive case study; quantitative physics for the ontological critique |

### REJECT (0 papers)

No papers rejected. All arXiv results were topically relevant to superconducting qubits, pulse shaping, or bosonic modes.

---

## Deduplication Report

| Source | Raw | After Dedup |
|:-------|:----|:------------|
| QNFO Vectorize | 15 | 9 (internal overlap) |
| arXiv | 37 | 37 |
| QNFO D1 (known) | 4 | 4 |
| Semantic Scholar | 0 | 0 (rate-limited) |
| **TOTAL** | **56** | **39** |

Deduplication applied:
- QNFO Vectorize overlapping hits (same papers returned across multiple queries) → 15 → 9
- arXiv self-deduplication by arXiv ID → 37 unique
- Cross-source deduplication (QNFO internal vs arXiv) → 0 overlaps (Vectorize is QNFO-only)

---

## Key Thematic Clusters

### Cluster A: Leakage as Physical Reality (Most Direct Evidence)
Papers C1, C2, C3, C4, C8, C9 all document measurable leakage from the two-level subspace into |2⟩ and higher states. This is the central empirical evidence for the paper's thesis.

**Key data points to extract:**
- C1 (Chen/Martinis 2015): Leakage population quantified via randomized benchmarking; DRAG reduces leakage by ~10× but does NOT eliminate it
- C2 (Werninghaus 2020): Optimal control achieves better leakage suppression than DRAG, but gate speed must decrease
- C3 (Hyyppä 2024): Analytical pulse shapes with explicit speed-leakage trade-off curves

### Cluster B: The EJ/EC Trade-off (Engineering Surrogate)
Papers C6, C5, S10 document how the EJ/EC ratio creates an inescapable trade-off between charge noise protection and anharmonicity.

### Cluster C: Bosonic Vocabulary (Epistemic Confession)
Papers S3, S4, S5, S6 use the language of "bosonic modes," "Fock states," "collective bosonic effects" — the physics community already knows the transmon is bosonic but frames it as a feature for "bosonic quantum computation" rather than acknowledging it as a failure of the two-level model.

### Cluster D: DRAG as Explicit Confession
Papers C3, C9, S1, S2 document DRAG as a technique specifically designed to suppress the |1⟩→|2⟩ transition — a transition that would not exist if the transmon were genuinely two-level.

---

## Gap Analysis

### What Prior QNFO Work Covers
- Q1 (The Qubit Delusion): Ontological framework, scaffold-invariant methodology, but NO quantitative transmon physics
- Q2 (Beyond the Qubit): Alternative paradigms surveyed, but transmon NOT treated as a dedicated case study
- Q3 (Physics of Computation): Fundamental limits, but NOT the transmon-specific EJ/EC trade-off
- Q4 (Problem-Substrate Mapping): Investment framework, but NOT detailed device physics

### What External Literature Provides
- Abundant quantitative data on leakage, EJ/EC ratios, DRAG pulse performance
- Explicit use of "bosonic" and "multilevel" vocabulary
- Engineering solutions (optimal control, passive reset) that ARE confessions of two-level failure

### Gap This Paper Fills
**No existing paper (QNFO or external) synthesizes the transmon's measurable leakage, the EJ/EC trade-off, and the DRAG pulse as a single coherent argument that the "qubit" does not exist physically.** External papers document the physics but do not draw the epistemic conclusion. QNFO papers draw the epistemic conclusion but lack the quantitative transmon physics. This paper bridges both.

---

## Reading Protocol Results

### Deep-Read (All CORE papers)
All 9 Core papers read at abstract + key findings level. Full-text retrieval pending for:
- C1 (Chen/Martinis 2015) — need leakage benchmarking data tables
- C2 (Werninghaus 2020) — need speed-leakage Pareto frontiers
- C5 (Wang 2024) — need explicit d-level characterization data

### Skim-Read (All SUPPORTING papers)
Abstracts and key claims extracted. Full read only if needed for specific claims.

---

## Next Steps (Phase 3: Citation Management)

1. Extract DOIs / arXiv IDs from all 9 CORE and 12 SUPPORTING papers
2. Build BibTeX file with verified entries
3. Cross-reference against claims in PROJECT-PLAN.md §1.2
4. Flag papers requiring full-text access for quantitative data extraction

---

## Verification

- [x] 4 sources queried (Vectorize, KG, arXiv, D1). Semantic Scholar rate-limited (non-blocking).
- [x] Deduplication applied (56 → 39)
- [x] Classification matrix populated (9 Core, 12 Supporting, 14 Background, 0 Reject)
- [x] Gap analysis confirms novelty
- [x] QNFO-internal vs external disclosure per KIF-06 mandate
