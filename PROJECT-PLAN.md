# PROJECT PLAN — The Two-Level Lie

**Project slug:** `the-two-level-lie`
**Full title:** The Two-Level Lie: Transmon Anharmonicity as a Bosonic Confession
**Series:** Phase V of The Qubit Delusion
**Date:** 2026-07-21 (updated 2026-07-22)
**Status:** v2.0 Published — DOI 10.5281/zenodo.21484345

---

# §1 CHARTER

## §1.1 Motivation

The quantum computing industry has absorbed approximately $35 billion in global investment while the dominant superconducting qubit architecture — the transmon — is commonly described as a "two-level quantum system." This description is false. The transmon is a bosonic mode with an infinite ladder: a harmonic oscillator made anharmonic by the Josephson junction's cosine potential. The two-level approximation is a mathematical truncation, not a physical reality.

Previous QNFO publications have established the ontological critique at the conceptual level (The Qubit Delusion, Phase I; The Boson-Pauli Confusion in the Huang response, 2025). However, no QNFO paper has yet conducted a dedicated, physics-deep case study using the transmon's actual experimental parameters — EJ/EC trade-off curves, leakage measurements, anharmonicity limits, DRAG pulse requirements — as THE smoking gun.

This paper fills that gap. It bridges the ontological critique with quantitative physics evidence, using the transmon as the definitive case study in the failure of the two-level approximation. The core thesis is that the Josephson junction's anharmonicity is an engineering surrogate for Pauli exclusion — an imitation that is imperfect by construction, and whose imperfection is measurable, documented, and actively suppressed by the very techniques (DRAG pulsing) that the field treats as routine.

## §1.2 Core Claim Lock

**Primary Claim:** The transmon qubit is not a two-level quantum system. It is a bosonic mode with an infinite ladder, artificially truncated to two levels by the Josephson junction's cost-constrained anharmonicity. The two-level approximation is actively maintained by suppression techniques (DRAG pulses, optimal control, passive filtering) that are themselves evidence of the approximation's failure.

**Sub-Claims:**

1. **C1 — Anharmonicity as Surrogate:** The Josephson junction's cosine potential performs the functional role of Pauli exclusion (preventing occupation of the |2⟩ state) but does so at a finite, measurable cost. The EJ/EC ratio that protects against charge noise simultaneously reduces anharmonicity, creating an inescapable trade-off.

2. **C2 — Leakage as Truth:** Measurable state leakage to |2⟩ and higher states is not a "noise" or "error" to be corrected — it is the bosonic reality of the transmon reasserting itself against the artificial two-level truncation. Published leakage measurements are empirical evidence, not engineering bugs.

3. **C3 — DRAG as Confession:** The DRAG (Derivative Removal by Adiabatic Gate) pulse is an explicit admission that the two-level model fails under realistic operational conditions. The pulse is designed specifically to cancel the frequency component that would drive the |1⟩ → |2⟩ transition — a transition that would not exist if the transmon were genuinely a two-level system.

4. **C4 — Hard-Core/Soft-Core Vocabulary:** The external literature already uses the language of "hard-core bosons" (two-level approximation) vs. "soft-core bosons" (real physics with higher levels). This vocabulary acknowledges the truncation but avoids drawing the epistemic conclusion: that the "qubit" as a two-level entity does not exist physically — it is a regime of operation, not a physical object.

**Falsification Conditions (to be refined in Phase 5):**

- If a transmon can be operated at EJ/EC ratios that simultaneously provide >99.9999% two-level subspace fidelity AND practical charge noise protection, the primary claim is weakened.
- If DRAG pulses can be demonstrated to completely eliminate |2⟩ population under all operational conditions with zero cost in gate speed or fidelity, C3 is falsified.
- If a fundamental no-go theorem proves that bosonic systems can be made arbitrarily close to genuine two-level systems without unbounded resource cost, the entire thesis is undermined.

## §1.3 Relation to Existing QNFO Corpus

| Paper | Phase | Relationship |
|:------|:------|:-------------|
| The Qubit Delusion | I | Ontological framework; scaffold-invariant methodology |
| Beyond the Qubit | II | Alternative paradigms survey; this paper provides the physics case for why alternatives are needed |
| The Physics of Computation | III | Fundamental limits; this paper provides the per-physical-qubit cost analysis |
| The Problem-Substrate Mapping | IV | Investment portfolio; this paper strengthens the case against massive transmon investment |
| Huang response (v2.1+) | N/A | §3 "The Boson-Pauli Confusion" provides EJ/EC foundation this paper extends |

---

# §2 WORK BREAKDOWN STRUCTURE

## Phase 0 — Project Initialization (v0.1-phase0) ✓ CURRENT

| Task | Deliverable | Status |
|:-----|:------------|:-------|
| 0.1 | Repository and infrastructure setup | in_progress |
| 0.2 | Directory scaffold | ✓ |
| 0.3 | PROJECT-PLAN.md (this file) | ✓ |
| 0.4 | README.md | ✓ |
| 0.5 | .gitignore | ✓ |
| 0.6 | Knowledge Graph / memory seed | pending |
| 0.7 | Phase closeout (commit, tag v0.1-phase0, push) | pending |

## Phase 1 — Due Diligence (v0.2-phase1-dd)

| Task | Deliverable |
|:-----|:------------|
| 1.1 | Deep-read external literature: Babu et al. (2021), Türkpençe & Çakmak (2026), Yan et al. (2023), Martín-Vázquez et al. (2025), Mansikkamäki (2023) |
| 1.2 | Deep-read Pita-Vidal et al. (2025) "Novel qubits in hybrid semiconductor-superconductor nanostructures" (arXiv:2512.23336) |
| 1.3 | Comprehensive arXiv + Semantic Scholar sweep for all transmon leakage/anharmonicity papers 2020–2026 |
| 1.4 | QNFO internal cross-reference: confirm no existing paper covers same ground |
| 1.5 | Due Diligence report with gap confirmation |

## Phase 2 — Literature Search & Triage (v0.3-phase2-lit)

| Task | Deliverable |
|:-----|:------------|
| 2.1 | Multi-source search (Semantic Scholar, arXiv, QNFO Vectorize, KG) |
| 2.2 | Deduplication and classification (core/supporting/background/reject) |
| 2.3 | Reading protocol for core papers |
| 2.4 | Literature review document |

## Phase 3 — Citation Management (v0.4-phase3-cite)

| Task | Deliverable |
|:-----|:------------|
| 3.1 | Citation extraction from paper draft |
| 3.2 | BibTeX verification and auto-generation |
| 3.3 | Citation audit report |

## Phase 4 — Deep Research (if triggered)

*Conditional on triggering the 9-stage Bayesian cascade. May skip if the literature is sufficiently conclusive.*

## Phase 5 — Publication (v1.0)

| Task | Deliverable |
|:-----|:------------|
| 5.1 | Paper.md (15–20 pages) |
| 5.2 | Physics-deep transmon analysis: EJ/EC trade-off plots, leakage rate tables, DRAG pulse analysis |
| 5.3 | External literature integration (Babu, Türkpençe, Yan, Pita-Vidal, et al.) |
| 5.4 | Publication Language Gate scan |
| 5.5 | Pandoc+XeLaTeX PDF build |
| 5.6 | PDF rendering verification |
| 5.7 | PROVENANCE-BUNDLE.zip creation |
| 5.8 | Zenodo deposit with DOI |
| 5.9 | DOI resolution verification |

## Phase 6 — Deployment (v1.1-deploy)

| Task | Deliverable |
|:-----|:------------|
| 6.1 | D1 living-paper insert |
| 6.2 | R2 archive upload |
| 6.3 | Papers-server Worker verification |
| 6.4 | Knowledge Graph node creation |

## Phase 7 — Dissemination (v1.2-disseminate)

| Task | Deliverable |
|:-----|:------------|
| 7.1 | SEO audit |
| 7.2 | Buffer social media posts |
| 7.3 | Internet Archive submission |

## Phase 8 — Core Distribution (v1.3-distribute)

| Task | Deliverable |
|:-----|:------------|
| 8.1 | GitHub push + tag v1.0 |
| 8.2 | Zenodo version chain update |
| 8.3 | R2 archive sync |
| 8.4 | D1/KG records update |
| 8.5 | DNSLink (optional) |

---

# §3 MILESTONES AND GATE CRITERIA

| Milestone | Version Tag | Gate Criteria |
|:----------|:------------|:--------------|
| M0 — Project Init | v0.1-phase0 | Repo created, scaffold populated, PROJECT-PLAN.md locked, core claim reformulated and locked, pushed to GitHub |
| M1 — Due Diligence Complete | v0.2-phase1-dd | Cross-reference with QNFO corpus + external literature + arXiv sweep complete. Gap confirmed. No duplicate warning. |
| M2 — Literature Triaged | v0.3-phase2-lit | ≥5 core, ≥10 supporting, ≥5 background papers classified. Reading protocol executed for all core. |
| M3 — Citations Verified | v0.4-phase3-cite | All citations traceable to real papers with DOIs. BibTeX audit: 0 missing, 0 malformed. |
| M4 — Publication | v1.0 | Paper.md passes Language Gate. PDF renders without errors. DOI resolves. All Zenodo cross-references present. |
| M5 — Deployed | v1.1-deploy | D1 entry exists. Papers-server returns HTTP 200. R2 archive confirmed. |
| M6 — Disseminated | v1.2-disseminate | Buffer posts confirmed. SEO audit passed. |
| M7 — Distributed | v1.3-distribute | All 4 core layers verified: GitHub, Zenodo, R2, D1/KG. |

---

# §4 DELIVERABLE REGISTRY

| ID | Deliverable | Path | Archival Target | Status |
|:---|:------------|:-----|:----------------|:-------|
| D-00.1 | Repository scaffold | repo root | GitHub | ✓ |
| D-00.2 | PROJECT-PLAN.md | repo root | GitHub, PROVENANCE-BUNDLE | ✓ |
| D-00.3 | README.md | repo root | GitHub | ✓ |
| D-01.1 | Due Diligence report | artifacts/due-diligence-report.md | GitHub, PROVENANCE-BUNDLE | pending |
| D-02.1 | Literature review | artifacts/literature-review.md | GitHub, PROVENANCE-BUNDLE | pending |
| D-03.1 | Citation audit report | artifacts/citation-audit.md | GitHub | pending |
| D-03.2 | refs.bib | repo root | GitHub, PROVENANCE-BUNDLE, Zenodo | pending |
| D-05.1 | paper.md | repo root | GitHub, Zenodo, R2, D1 | pending |
| D-05.2 | paper.pdf | releases/ | Zenodo, R2 | pending |
| D-05.3 | PROVENANCE-BUNDLE.zip | releases/ | Zenodo, R2 | pending |
| D-06.1 | D1 living-paper record | D1: living-paper.papers | D1 | pending |
| D-06.2 | KG Paper node | QNFO Knowledge Graph | KG | pending |

---

# §5 RISK REGISTER

| ID | Risk | Probability | Impact | Mitigation |
|:---|:-----|:-----------|:-------|:-----------|
| R1 | External literature does not contain sufficient quantitative leakage/DRAG data to ground the argument beyond concept level | Medium | High | Supplement with calculated/theoretical bounds from known EJ/EC parameters; mark any gaps in experimental data explicitly |
| R2 | Core argument already covered by "The Boson-Pauli Confusion" (§3 of Huang response v2.1) — perceived as redundant | Low | High | This paper goes deeper: dedicated full-length analysis vs. 3-page section; adds external literature, experimental data, DRAG pulse analysis |
| R3 | arXiv/Semantic Scholar API rate limiting blocks comprehensive external search | Medium | Medium | Stagger requests; use cached Google Scholar results from Phase 1 Due Diligence; browser-based fallback |
| R4 | Pandoc+XeLaTeX PDF build fails on Unicode/LaTeX conflicts | Medium | Low | Use `scripts/unicode-latex-preprocess.py` before build; `scripts/check-pdf.py` for verification |
| R5 | Argument perceived as "merely semantic" — distinction between operational two-level and ontological two-level dismissed by physicists | Medium | Medium | Ground argument in specific quantitative evidence (leakage rates, gate infidelity from |2⟩ populations, anharmonicity-limited gate speeds); anticipate and preempt the "operationally sufficient" counterargument |
| R6 | Pita-Vidal et al. (2025) reference raises "mainstream already knows this / alternatives already exist" objection | Low | Low | Frame explicitly: the existence of the hybrid qubit review paper *strengthens* the argument — the mainstream is already searching for alternatives to the transmon because they know about the bosonic leakage problem |
| R7 | Reconstructing leakage/DRAG data from literature requires math that exceeds session tooling | Low | High | If exact reproduction is infeasible, cite published figures and tables directly; the paper's strength is the epistemic reframing, not original experimental data |

---

# §6 SUCCESS CRITERIA

1. **Quantitative grounding:** Every section of the physical argument cites specific experimental parameters (EJ/EC ratios, anharmonicity values α in MHz, leakage rates, gate infidelities) from the published literature.
2. **External literature integration:** ≥5 external papers (not QNFO) cited as evidence for the physical claims.
3. **Falsifiability:** §5 specifies conditions under which each core claim would be falsified.
4. **Publication Language Gate:** Zero internal language hits in paper.md.
5. **PDF:** Pandoc+XeLaTeX PDF renders without Unicode errors, verified by check-pdf.py.
6. **DOI:** Zenodo record resolves at https://doi.org/10.5281/zenodo.{id}.
7. **Deployment:** papers.qnfo.org/papers/the-two-level-lie returns HTTP 200.

---

# §7 VERSION HISTORY

| Version | Date | Description |
|:--------|:-----|:------------|
| v0.1-phase0 | 2026-07-21 | Project initialization: repo, scaffold, charter, WBS, risk register, core claim lock |
| v1.0 | 2026-07-22 | Phase 5 Publication — v1.0 published, DOI 10.5281/zenodo.21481054 |
| v2.0 | TBD | Part II: "The Approximation Entropy" — meta-mathematical extension |

---

# §8 — V2.0 CHARTER: Part II — The Approximation Entropy

## §8.1 Motivation

v1.0 established that the transmon is a bosonic mode actively coerced into two-level behavior. It made the *physics case*: leakage, DRAG, the anharmonicity trade-off, and the Boson-Pauli Confusion.

v1.0 did NOT explain *why* the two-level approximation can never be made exact — not just "the field hasn't achieved it yet", but "it is mathematically impossible at any finite resource cost." That is the gap Part II fills.

## §8.2 Core Claim Lock (v2.0)

**Primary Claim (v2.0):** The translation from continuous bosonic physics to discrete digital computation is a non-exact functor. The cost of this translation — the Approximation Entropy $S_A$ — is irreducible, scales as $\ln(1/\alpha_r)$, and constitutes a new fundamental bound on digital quantum computation with bosonic hardware.

**Sub-Claims (v2.0):**

1. **C5 — Categorical Non-Exactness:** The translation functor $F: \mathbf{P} \to \mathbf{C}$ mapping continuous physical dynamics to discrete computational logic is not exact for bosonic systems. The invariant preserved in $\mathbf{P}$ but destroyed in $\mathbf{C}$ is the symplectic structure of the continuous phase space.

2. **C6 — Algebraization Impossibility:** The transmon's $\cos(\phi)$ potential is transcendentally non-algebraizable — any finite-order polynomial truncation introduces an irreducible error scaling as $e^{-\sqrt{8E_J/E_C}}$, the same exponential that suppresses charge noise. Nature enforces a strict trade-off: exponential noise protection OR exponential algebraic convergence, but not both.

3. **C7 — Approximation Entropy (Rosetta's Constant):** The thermodynamic cost of translating a continuous bosonic state to a discrete digital register is $S_A = k_B T \ln(1/\alpha_r)$. For state-of-the-art transmons ($\alpha_r = 1.9\%$), this is $\approx 4$ bits of irreversible entropy per gate operation — a fundamental heat load from translation, independent of decoherence.

4. **C8 — The Trotter Wall:** Every "logical gate" on a transmon requires $n \propto \omega_p/\alpha_r$ Trotter steps to keep the decomposition error below fault-tolerance thresholds. For $\omega_p/\alpha_r \approx 50$, the effective gate count of any transmon algorithm is $50\times$ the advertised count, pushing circuits beyond coherence limits.

5. **C9 — The Fractal Wall:** The set of physical Hamiltonians is a fractal manifold in mathematical-structure space. The "digital" subset is measure-zero. Almost all physical systems cannot be efficiently translated to digital circuits — the transmon sits at the boundary where translation is possible but exponentially costly.

## §8.3 Falsification Conditions (v2.0)

- If a transmon architecture is demonstrated with $\alpha_r > 5\%$ at $E_J/E_C > 500$, simultaneously violating the $\alpha_r \propto 1/\sqrt{E_J/E_C}$ scaling and the algebraization impossibility bound, C5 and C6 are falsified.
- If a calorimetry experiment (Part II §12.2) measures zero excess heat from DRAG-pulsed gate sequences vs. free evolution, C7 is falsified.
- If a Trotterization scheme is discovered that achieves $n \leq 5$ Trotter steps per logical gate for transmons at $\alpha_r = 1.9\%$ with error $< 10^{-4}$, C8 is weakened.

## §8.4 Part II WBS

| Task | Deliverable | Status |
|:-----|:------------|:-------|
| **DD** | KG + D1 + 5-source literature sweep: categorical functors, Trotter error bounds, geometric quantization, approximation theory | completed |
| **Draft §9** | The Translation Gap: categorical incompatibility + algebraization impossibility | completed |
| **Draft §10** | Approximation Entropy: formal definition, Rosetta's Constant derivation | completed |
| **Draft §11** | The Trotter Wall: Trotter decomposition, effective gate count formula | completed |
| **Draft §12** | Implications: Fractal Wall theorem, calorimetry experimental protocol | completed |
| **Refs** | Update refs.bib with Part II citations | completed (5 new: Gong 2023, Mehendale 2023, Yang 2025 + others) |
| **Publish** | Rebuild paper.pdf, Zenodo v2.0, redeploy | completed — DOI 10.5281/zenodo.21484345, papers.qnfo.org HTTP 200, R2 synced |

## §8.5 Success Criteria (v2.0)

1. Part II adds ≥4 new sections to paper.md (target: 8K–12K new chars, total paper 23K–27K)
2. ≥5 new external citations specific to Part II claims
3. C5–C9 each have explicit falsification conditions
4. Rosetta's Constant $S_A$ derived with explicit formula and computed value for $\alpha_r = 1.9\%$
5. Zenodo v2.0 published under same concept DOI as v1.0
