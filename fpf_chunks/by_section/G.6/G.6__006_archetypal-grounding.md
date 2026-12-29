---
chunk_kind: "child"
pattern_id: "G.6"
pattern_title: "Evidence Graph and Provenance Ledger: Citable Evidence-Provenance Paths"
section_id: "G.6:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/G.6/G.6__006_archetypal-grounding.md"
commit_sha: "471664ac441f48c38a36064dddaed493e9ed5740"
heading_path:
  - "G.6 — Evidence Graph and Provenance Ledger: Citable Evidence-Provenance Paths"
  - "G.6:5 — Archetypal Grounding"
line_start: 157604
line_end: 157641
dependencies:
  - "A.10"
  - "A.10.1"
  - "A.13"
  - "A.15.1"
  - "A.15.PROD"
  - "A.2.1"
  - "A.2.4"
  - "A.6.1"
  - "B.1.6"
  - "B.3"
  - "B.3.4"
  - "C.16"
  - "C.2.1"
  - "C.28"
  - "C.29"
  - "C.3.3"
  - "E.17"
  - "E.18"
  - "E.18.2"
  - "E.24.PUB"
  - "F.10"
  - "F.6"
  - "F.9"
  - "G.11"
  - "G.4"
  - "G.5"
  - "G.7"
  - "G.9"
keywords:
  - "EvidenceGraph"
  - "NotCarried"
  - "PathCitationRecord"
  - "PathId"
  - "PathSliceId"
  - "actual-use relation"
  - "direct governors"
  - "downstream work"
  - "exact direct relations"
  - "exact represented objects"
  - "local refresh"
  - "obtaining claims"
  - "provenance ledger"
  - "representation correspondence"
  - "source/currentness"
  - "unresolved gaps"
---

### G.6:5 - Archetypal Grounding

**Which edition did the indexer check?** Suppose an archive needs to establish that an index takes readers to the intended passages of a translated catalogue. The translator approved the text of edition 2 and the indexer checked the references against edition 1. Both approvals can be traced. For joint use, recover what connects the indexed references to the passages the reader will see. An established correspondence covering those references may suffice across editions. If it covers only some of them, carry that scope into the citation. To answer the narrower question of which text the translator approved, the translator's record alone may suffice.

#### G.6:5.1 - Measurement, acceptance, and decision

How could another reader trace a decision back through an evaluation to the observation it relied on? Identify the work that supplied each result, the claim stating it and the relation by which the next piece of work used it. In this pressure example, a measurement team performs dated C.16 measurement Work with bindings for the pressure measurand, detector, calibration, model, input quantities and uncertainty propagation. A distinct C.2.1 episteme states the pressure measurement result.

The evaluation team binds that result episteme to the pressure input of a G.4 acceptance clause. The uncertainty interval straddles the limit and the evidence permits both an admissible pressure and a pressure above the stated upper limit. Under the declared rule this `EvaluationWork` returns `unknown`. Another C.2.1 episteme states the verdict.

Suppose postponement is the preferred eligible option under the decision rule. The decision maker performs C.11 decision Work, uses the verdict episteme as a premise and chooses to postpone. For all three Work occurrences, the performer and Work references are independently established under §4.1.

G.6 may give this chain one `PathId` only after the measurement, work, binding, result, episteme, clause-application, premise, and decision relations are independently established. Its nodes keep raw detector output, indication, actual pressure, measurement result, verdict, and decision distinct. Its edges cite the exact relations; none produces the work, verdict, or decision.

#### G.6:5.2 - Resource aggregation

To trace a total, find out which contributions the aggregation actually used and how its rule treated overlaps. For example, an engine programme has several C.16 resource measurements, dated test-run Work occurrences, exact phase and overlap relations, and a shared warm-up allocation rule. An aggregation team performs dated B.1.6 aggregation Work, applies `ProgrammeResourcePolicy-v3` and obtains a typed resource vector with propagated uncertainty; a distinct C.2.1 episteme states it. The path uses the independently established performer and Work refs.

Here two run totals include the same warm-up. The policy assigns each run its own subsequent consumption and adds the measured warm-up once. The G.6 path cites the component measurement results and the epistemes stating them, the work-set and overlap relations, the edition-pinned policy, aggregation work, aggregation result, sources, and representation refs. Epoch labels alone do not establish work-part relations. An emissions verdict remains separate.

#### G.6:5.3 - Produced model and benchmark use

When a published benchmark cites a trained model, what establishes how the model was produced and what the later test measured? In this case a training team performs dated training Work with identified application bindings. When the account asserts inception or completion, it also cites one local A.15.PROD claim. The test log identifies the model actually loaded. Match it to the training output or establish the transformation between them and which version the claim concerns. Recover the metric, test conditions and limitations. An evaluation team performs benchmark-evaluation Work using the declared method and dataset edition, with the result governed by the benchmark. A C.2.1 episteme states that result. The path cites independently established performer refs for both Work occurrences. E.17 governs the model card's source-backed face and return to the selected claims, E.24.PUB their actual audience availability, and C.29 any consumed representation correspondence. When later use depends on edition or freshness, check currentness under B.3.4 and use G.11 for refresh.

A G.6 `PathSliceId` may cite that dependency chain for replication. The graph does not infer training from the model's presence, participation from a roster, evaluation from the protocol, superiority from the score, or deployment permission from the model card.

#### G.6:5.4 - Dashboard status cue

For the `Ready` entry in F.10:5.4, a release auditor asks which inspection supported the status for lot L. Follow the displayed entry to the signed check for that lot and drawing revision. If the dashboard was rebuilt from an earlier export, check which edition the query actually read. An auditor who must be able to repeat the lookup can cite the established query, source and status relations together with one G.6 path identifier. The applicable release rule supplies the grounds for any shipping decision.

#### G.6:5.5 - One calibration basis, several receiving paths

In a constructed inspection account, `Path-P1` connects measurement result M1 to acceptance result V1, and `Path-P2` connects M2 to V2. Both measurements use the same calibration qualification K through independently established relations. A later selection S uses both acceptance results. `Path-P3`, stored in the same publication, uses a different calibration and supports an unrelated result.

A correction to K first appears in P1's projection. The ledger's indexes also locate P2, and the receiving-use relations lead from V1 and V2 to S. Reconsider both branches and S under their subject patterns. P3 stays outside this reach because it does not consume the changed qualification. P1 and P2 cite the same K. Counting both paths supplies no independent corroboration. If the index cannot cover another receiving store, state that discovery limit and use A.10.1 when the receiving question needs that search.

The resulting G.6 account identifies the affected paths and their exact dependencies. G.11:5 continues this case through different branch outcomes and selection of the needed work.

