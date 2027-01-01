---
chunk_kind: "child"
pattern_id: "C.2"
pattern_title: "Epistemic holon composition (KD-CAL)"
section_id: "C.2:intro"
section_title: "Intro"
source_path: "FPF-Spec.md"
output_path: "by_section/C.2/C.2__001_intro.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.2 — Epistemic holon composition (KD-CAL)"
  - "C.2:intro — Intro"
line_start: 58543
line_end: 58562
dependencies:
  - "A.1"
  - "A.10"
  - "A.6.3.RT"
  - "A.6.3.RT.OE"
  - "B.3"
  - "C.2.1"
  - "C.29"
  - "E.17"
  - "E.17.0"
  - "E.24.PUB"
  - "U.Episteme"
  - "U.View"
keywords:
  - "ClaimScope"
  - "Congruence Level"
  - "F-G-R"
  - "Formality"
  - "KD-CAL"
  - "Reliability"
  - "assurance"
  - "epistemic holon composition"
  - "evidence"
  - "knowledge"
  - "provenance"
  - "trust"
---

## C.2 - Epistemic holon composition (KD-CAL)

> **Status:** Stable

**Use this when** you need to combine epistemes for a claim and intended use, or determine what an epistemic change or proposed substitution preserves.

**First useful result.** Start with the conclusion the recipient needs. Work back to the premises and connections that could warrant it (B.1.3 §§4.3–4.4). Must the recipient also produce a particular kind of evidence (§4.3)? A claim about what parts do together can need grounds missing from every separate account. If you must choose the parts or models, use C.39.SA:4. For a change, compare the source and proposed result. What must the change preserve? Return the conclusion, its scope, support and unresolved conditions. Use F–G–R or the CL substitution test where the receiving operation needs it. Identification alone may stop at C.2.1.

**Scope & exports.** A substrate-neutral calculus for composing **epistemic holons** (`U.Episteme`) and reasoning about their change and equivalence.

Exports:

1. Three distinct **assessment aspects**—**Formality F**, **ClaimScope G**, **Reliability R**—for one claim-bearing episteme and stated use.
2. A **pairwise ladder** of **Congruence Levels (CL 0…3)**.
3. Four **Δ-moves** (*Formalise, Change the claim scope, Calibrate/Validate, Congrue*).
4. **Composition rules** (Γ_epist) for aggregates.
5. Propagation laws for CL through mappings and notation relations.

For each F–G–R computation name the claim and its `U.ClaimScope`. Along a path, identify each relation traversed and apply only the loss it warrants (§4.3).

