---
chunk_kind: "child"
pattern_id: "C.16.Q"
pattern_title: "Quality-Term Precision Restoration"
section_id: "C.16.Q:8"
section_title: "Common Anti-Patterns and How to Avoid Them"
source_path: "FPF-Spec.md"
output_path: "by_section/C.16.Q/C.16.Q__010_common-anti-patterns-and-how-to-avoid-them.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.16.Q — Quality-Term Precision Restoration"
  - "C.16.Q:8 — Common Anti-Patterns and How to Avoid Them"
line_start: 69244
line_end: 69259
dependencies:
  - "A.10"
  - "A.16"
  - "A.17"
  - "A.18"
  - "A.19"
  - "A.2.6"
  - "A.6.A"
  - "A.6.P"
  - "A.7"
  - "B.3"
  - "B.4.1"
  - "B.5.2.0"
  - "C.16"
  - "C.16.P"
  - "C.2.1"
  - "C.25"
  - "E.10"
  - "E.10.ARCH"
  - "E.21"
  - "E.8"
  - "F.18"
  - "F.9"
  - "F.9.1"
keywords:
---

### C.16.Q:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Symptom | Why it fails | How to avoid or repair |
| --- | --- | --- | --- |
| **Magic scalar quality** | one number silently stands for several evaluative families | conflates senses and bearers and ignores scoring legality | separate what each assessment concerns. Keep a joint score only if the scales, scoring rule and intended comparison justify it (§11). Use the known endpoint or, for unresolved readings that need inspection, a transitional ascription for each (§4.1) |
| **Preconceptual-as-metric** | felt fit is presented as if it were already a measured characteristic | erases articulation stage and overstates evidence | report the felt fit or mismatch when that answers the question. For a measurement, derive the criterion from the intended use (§4.7) and obtain the observation (C.16 §5). Justify any use of the indicator as a proxy |
| **Engineering adjective drift** | an engineering quality family such as reliability or maintainability is assessed without an explicit Characteristic or Bundle | hides measurement shape and scope | state the `U.Characteristic` or `Bundle` under §4.5 |
| **Selector ambiguity** | *quality in QD and NQD* is left undefined | confuses candidate value with claims about the search | check what was evaluated. For the selector’s Q head use `QS.UseValue` unless another sense is declared. For the search or archive, recover what the run produced or the collection covers and compare that with what was sought (§5.4) |
| **Model-quality collapse** | latent fit, explanatory merit, and control adequacy are merged under one phrase | destroys bearer and frame distinctions | state the distinct claims under their endpoints; use separate transitional ascriptions only while the meanings remain unresolved |
| **Architecture-vs-description collapse** | *architecture quality* leaves its bearer unclear | conflates a system with its description, carrier or publication | identify the bearer and apply its own criterion (§4.9). Use §5.3a for system and description readings |
| **Action-invitation-as-quality** | action invitations are narrated as if they were evaluations | the rewrite hides action semantics instead of clarifying them | stop the Q-rewrite and use the subject rule for the recovered claim or question; use `A.6.A` only while the action meaning remains unclear; state the claim or question and the participants and conditions its use needs; retain the cited source meaning of `affordance` when that source-local term is used |
| **Generic-frame collapse** | one `evaluationFrame` or context label is expected to supply probe, model, comparison, scope, and scheme semantics | hides independently governed choices and makes a changed comparison look like the same claim | name the effective ReferenceScheme, probe/model frame, A.19.CPM frame if used, and ClaimScope separately |
| **Embedded viewpoint** | the record stores a viewpoint-looking value as evaluator or generic context | collapses reference, viewpoint episteme, evaluator, and result | store one governed `U.ViewpointRef` or `none`; resolve it under E.17.0 and keep evaluator separate |
| **Witness-is-grounding** | a test report, trace, score, or filled record is cited as empirical grounding | presence of a carrier or result label establishes no direct relation | name witness refs and A.10 path separately; cite an exact obtaining `EpistemeEmpiricalGroundingRelation` or `none` |
| **Bridge-by-label or stance note** | shared *quality* wording or an F.9.1 stance word is treated as the cross-local relation or use authority | creates false identity, silent loss, and unauthorized substitution | resolve exact F.17 cells, test and cite the F.9 Bridge, then state the separate bounded-use claim; add a Card only as optional packaging and a stance note only when its `EntityOfConcern` is that claim |

