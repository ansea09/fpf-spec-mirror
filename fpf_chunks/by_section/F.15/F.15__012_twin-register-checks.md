---
chunk_kind: "child"
pattern_id: "F.15"
pattern_title: "Static and Regression Conformance Harness for Naming and Semantic Unification"
section_id: "F.15:10"
section_title: "Twin-register checks"
source_path: "FPF-Spec.md"
output_path: "by_section/F.15/F.15__012_twin-register-checks.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "F.15 — Static and Regression Conformance Harness for Naming and Semantic Unification"
  - "F.15:10 — Twin-register checks"
line_start: 153095
line_end: 153113
dependencies:
  - "A.1.1"
  - "A.10"
  - "A.13"
  - "A.15.1"
  - "A.2"
  - "A.2.1"
  - "A.2.5"
  - "A.2.6"
  - "A.2.7"
  - "A.22"
  - "A.6.1"
  - "A.6.5"
  - "B.3"
  - "B.3.4"
  - "C.2.1"
  - "E.10.D2"
  - "E.17"
  - "E.24.PUB"
  - "F.10"
  - "F.13"
  - "F.14"
  - "F.17"
  - "F.18"
  - "F.19"
  - "F.4"
  - "F.6"
  - "F.8"
  - "F.9"
  - "G.11"
keywords:
  - "Bridge"
  - "NameCard"
  - "RSCR"
  - "SCR"
  - "SchemeSenseCell"
  - "UnifiedTermRow"
  - "exact versions"
  - "finite naming slice"
  - "regression"
  - "result reuse"
  - "static conformance"
---

### F.15:10 - Twin-register checks

Use these checks when the F.18 naming result records both a Tech and a Plain designation.

**SCR-F15-T1 (Same exact settlement).**
Both expressions resolve through the same current NameCard to the same governed value, effective scheme, local-sense claim, and admitted naming use. The NameCard, expressions, value, and any F.17 cell remain distinct.

**SCR-F15-T2 (Same governed kind).**
Try the Plain expression with the wording readers will encounter, including any instruction, heading or display and the gloss available there. Apply the conventions available there. Compare the subjects and inferences supported by the two wordings in both directions. Look for a case included under one and excluded under the other, or a claim justified under only one. It must not suggest a different kind, relation truth, system-role kind or assignment, status, work, evidence or permission from the Tech expression’s exact governed object (F.18 §4.3.1).

**SCR-F15-T3 (Ambiguous head guarded).**
At first use in a document or screen, check the Plain twin, its Tech designation and local gloss together (E.10 §6.2.2). Require the explicit head wherever that rule calls for it. The gloss explains the selected name.

**SCR-F15-T4 (No normative displacement).**
Reader-facing Plain wording does not silently replace the selected Tech designation in normative Core claims; both remain expressions, not the governed value.

**SCR-F15-T5 (Projection-aware reuse).**
Same-projection reuse is a designation/alias question. A direct semantic reuse between different `<ReferenceScheme, LocalSenseClaim>` projections cites an obtaining F.9 Bridge, a separate affirmative bounded-use claim, and current A.10 or B.3 reliance. For reuse through a chain check each link and their combined effect and establish current reliance on the composite claim (F.9:14.7).

