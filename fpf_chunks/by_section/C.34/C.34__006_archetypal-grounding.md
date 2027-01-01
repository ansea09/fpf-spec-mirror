---
chunk_kind: "child"
pattern_id: "C.34"
pattern_title: "Assess Structural Correspondence for Architecture Use (Equivalence and Morphisms)"
section_id: "C.34:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.34/C.34__006_archetypal-grounding.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.34 — Assess Structural Correspondence for Architecture Use (Equivalence and Morphisms)"
  - "C.34:5 — Archetypal Grounding"
line_start: 94732
line_end: 94761
dependencies:
  - "A.22"
  - "A.6.3.NAR"
  - "A.6.M"
  - "C.16"
  - "C.25"
  - "C.29"
  - "C.30"
  - "C.30.AD"
  - "C.30.ASV"
  - "C.30.STRAT"
  - "C.30.TFS-REL"
  - "C.31"
  - "C.31.ASAP"
  - "C.32"
  - "C.32.ACE"
  - "C.32.ADR"
  - "C.32.PAD"
  - "E.18"
  - "F.15"
  - "F.9"
keywords:
  - "directionality"
  - "equivalence"
  - "lost structure"
  - "mapping mode"
  - "morphism"
  - "preserved structure"
  - "scope"
  - "structural correspondence"
---

### C.34:5 - Archetypal Grounding

C.34 is the pattern for a declared architecture preservation claim. It is used when a practitioner says that one description, view, model, generated output, or realized observation is same enough as another for a specific architecture use. The account identifies a sufficient warranted mapping, preserved structure, direction, scope and supported use, together with any material loss or uncertainty and the rule needed by further reliance.

**What a pair of diagrams preserves.** Two diagrams show all three stations A, B and C, with links A–B and B–C. In one, a link records data dependency. In the other, it records control authority. For the question “which stations are joined by some path when link direction and meaning are ignored?”, both give the same answer. Matching all the stations and links preserves connected components under that definition.

A planner now needs the crew responsible for each station. One crew could have A and B and another C, or one crew could have all three, with exactly the links shown. Connectivity leaves both crew assignments possible. The current allocation record can identify the responsible crew, as can a rule assigning stations by connected component together with the current assignment of each component to a crew. To dispatch a crew, use the duty rule for this shift. If it sends the responsible crew, the assignment settles whom to send. If it provides cover for an unavailable crew, also check who is on duty. If the decision concerns who may authorize a control action, inspect the control relation with its direction and meaning intact. Use `C.30.ASV` or `C.30.LCA` when that relation needs recovery.

Source model and generated graph case. A code-agent dependency graph matches module names in the model used as the source, but marks several edges inferred and several regions unexplored. C.34 records the observation class and directionality, the supported dependency correspondence, and the dynamic wiring whose preservation is still unestablished.

For a proposed change, could the unresolved wiring affect a dependency the change relies on? Resolve that uncertainty, justify the change for all arrangements still possible or limit the conclusion. Check any separate assurance requirements for release.

**Which service can we change independently?** A service split preserves interface signatures. The two services share storage. Under the actual migration procedure a schema change for one service requires stopping the other. That defeats a promise to migrate independently under that procedure even though the signatures still match. Review the procedure and coupling before relying on that promise. Check substitutability against the rest of the interface contract as well.

Use `A.6.M` for substitutability, `A.6.F` for a function or bearer question, `C.31` for changed coupling, `C.30` for the changed structure and `C.32.PAD` for the affected decision as each question requires.

Neural substitution case. A candidate replaces an attention block with a state space model (SSM) block. Start with the operation the receiving block must perform. Trace which earlier inputs can affect it, how it gets the relevant information and when it must have it. Compare the routes, the information passed across the interface and access to stored state under both designs. Matching tensor shapes alone settles none of these questions. Where timing or capacity matters, check latency and resource use under the workloads at issue. Distinguish running the model from training it. A higher benchmark score may accompany a change in any of them.

Selected source structure and narrative structure case. An architecture narrative uses the order “pressure, alternative, trade-off, decision, residual.” To recover the grounds for a decision, match the option, condition and reason in the narrative to the source. Suppose the source records that B was selected because it met the custody condition and also gives the evaluations of the alternatives. The brief narrative preserves B and its reason and omits those evaluations. The resulting account includes the following.

| Aspect | Value |
| --- | --- |
| Mapping mode | `correspondence` |
| Preserved structure | The selected alternative and its connection to the custody condition in the source. |
| Lost structure | The evaluations of the alternatives that were present in the source. Recover them from that source if comparison among alternatives is commissioned. |
| Directionality | The source supports the narrative’s account of the choice and stated reason. From this faithful account one can recover those two facts about the source, but the same account fits different evaluations of the alternatives. |
| Admissible use | Recall the selected option and its stated reason. The headings on their own establish only presentation order. |

The narrative order is not exact equivalence and does not license implementation, evidence, or assurance use without the rule that defines or tests that downstream claim.

