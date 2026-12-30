---
chunk_kind: "child"
pattern_id: "A.2.4"
pattern_title: "Episteme Evidence-Use and Status-Use Relations"
section_id: "A.2.4:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.2.4/A.2.4__006_archetypal-grounding.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "A.2.4 — Episteme Evidence-Use and Status-Use Relations"
  - "A.2.4:5 — Archetypal Grounding"
line_start: 7371
line_end: 7392
dependencies:
  - "A.10"
  - "A.2"
  - "A.2.1"
  - "A.6.5"
  - "A.6.RSIR"
  - "B.3"
  - "C.2.1"
  - "E.10.ROLE"
  - "U.SystemRoleAssignment"
keywords:
  - "claim"
  - "episteme"
  - "evidence-use relation"
  - "first-use classification"
  - "provenance"
  - "role-shaped source phrase"
  - "source-use wording"
  - "status-use relation"
---

### A.2.4:5 - Archetypal Grounding

#### A.2.4:5.1 - Proof result used as evidence

`ProofResult-12` is a C.2.1 episteme stating an entailment under `GraphTheory_v3.1`. Dated checker work, its method, theory and proof bindings, and the formal entailment result are recovered under their subject patterns. A.2.4 classifies the episteme as supporting `Theorem-12` inside the theory-version fence. A.10 records source/provenance; in later review work, a reviewer uses the episteme through a premise relation. Timeout or checker failure would remain distinct from refutation.

#### A.2.4:5.2 - Measurement result used in acceptance

`PressureResult-E` is the C.16 measurement-result episteme for gas pressure at port P. It states the measurand, Characteristic, Scale, value, uncertainty, model, calibration basis, time stance, and dated measurement work. A.2.4 classifies it as evidence used for the pressure-limit claim.

Suppose the measurement bounds the port pressure between 99 and 101 kPa, and the acceptance limit is 100 kPa. The governing clause accepts when the entire range is at or below the limit and rejects when the entire range is above it. Otherwise it requires `unknown`. The reported interval extends to both sides of the limit. The rule concerns that interval, so we need no further claim about which pressures can actually occur. The evaluator therefore returns `unknown` under that clause and records the verdict in a separate episteme. A.10/G.6 preserve provenance, G.11 currentness, and in later C.11 decision work, a decision-maker relies on the verdict episteme. Raw detector output, indication, pressure state, measurement result, verdict, and decision remain distinct.

#### A.2.4:5.3 - Dashboard status cell

A release dashboard displays `Ready`. Suppose its current register issues that status for a build only after successful compilation of that build. The engineer checks that the entry comes from that register and identifies this build, including any replacement since the display was last updated. On those grounds the engineer can count compilation as complete for that build and continue with the checks the release rule still requires. The cell displays the register’s claim. The source register, scope, window, status value, G.11 currentness, and provenance must be recoverable.

A.21 governs any gate decision, C.11 a choice among available release options, A.2.8.PER any permission, A.15.1 any performed Work, and B.3 any assurance claim. The cell's presence alone establishes none of them; its content may contribute to the argument under the applicable rule.

#### A.2.4:5.4 - Simulation-only output

A simulation-output episteme can answer a bounded C.28 question. For example, a modeller increases the commanded speed in the pump model and compares predicted outlet pressures at the same demand, starting state and other external inputs. Let internal responses to the command vary. Their difference estimates the effect in that model under the stated demand. C.28 retains `simulationResultRef`, model assumptions, validation, the causal-use support result, supported use, and unsupported use. A.2.4 cannot relabel the episteme as realized-counterfactual or interventional evidence; simulation Work, simulator result, result episteme, provenance, and later reliance remain separate.

