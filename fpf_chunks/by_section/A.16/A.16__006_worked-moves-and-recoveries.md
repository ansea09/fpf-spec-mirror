---
chunk_kind: "child"
pattern_id: "A.16"
pattern_title: "Language-State Moves: Choose the Next Publication and Use of a Cue or Claim"
section_id: "A.16:5"
section_title: "Worked moves and recoveries"
source_path: "FPF-Spec.md"
output_path: "by_section/A.16/A.16__006_worked-moves-and-recoveries.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "A.16 — Language-State Moves: Choose the Next Publication and Use of a Cue or Claim"
  - "A.16:5 — Worked moves and recoveries"
line_start: 39408
line_end: 39445
dependencies:
  - "A.13"
  - "A.15.1"
  - "A.15.2"
  - "A.15.5"
  - "A.15.PROD"
  - "A.16"
  - "A.16.0"
  - "A.16.0-A.16.2"
  - "A.16.1"
  - "A.16.2"
  - "A.18"
  - "A.19"
  - "A.2"
  - "A.2.1"
  - "A.6.A"
  - "A.6.P"
  - "B.4.1"
  - "B.5.2.0"
  - "C.16.Q"
  - "C.2.1"
  - "C.2.2a"
  - "C.2.4"
  - "C.2.5"
  - "C.2.6"
  - "C.2.7"
  - "C.2.LS"
  - "C.25"
  - "E.10.MOVE"
  - "E.11.PUR"
  - "E.18"
  - "E.18.2"
  - "E.24.PUB"
  - "F.6"
keywords:
  - "language-state"
  - "move"
  - "reopen"
  - "respecify"
  - "retire"
  - "sketch-backoff"
---

### A.16:5 - Worked moves and recoveries

#### A.16:5.1 - Incident-control line

When putting a rule into use, check both which answers the new wording allows and how the operator can tell that the observations concern the right subject (§4.5). Suppose a vibration alarm on pump P reads 9 mm/s. The plant’s rule calls for a controlled stop when a second instrument at the same bearing confirms a reading above 8 mm/s. With `v` the speed reading in compatible units, `v > 8 mm/s` expresses “above 8 mm/s”. Writing `≥` would also admit exactly 8. Trace the alarm channel through the instrument assignment in force at that time to the bearing it monitored. Keep the reading, unit, time and bearing, with a way to recover which instrument produced it and the operating circumstances the rule needs. Before comparing values, verify that the second reading came from a different instrument on that bearing under the specified circumstances. If the second instrument reads 9 mm/s under the same conditions, the operator has the confirmation needed to start the controlled stop. If it reads 3 mm/s, pass both readings to the team investigating the discrepancy. To report that the pump stopped, consult the operating record.

#### A.16:5.2 - Inquiry and admissible retreat

When you withdraw an explanation, what evidence will readers still need? If they may ask whether a single run rules out several explanations, keep the observations linked to the runs that produced them (§4.7). Two spectra show a peak at 50 Hz. An analyst proposes that it occurs at the shaft rotation frequency. Use the simultaneous tachometer readings. Here measurement uncertainty is small enough to distinguish the predicted frequencies that differ from 50 Hz. At 25 revolutions per second the prediction fails. At 50 it fits. Withdraw the explanation for the pair, keep the spectra and speed records and investigate why the frequency stayed the same.

Now test the hypothesis that the peak occurs at twice the shaft frequency. Each hypothesis fails on one run. Did **both fail on the same run**? Neither run shows that. Suppose a third run at 40 revolutions per second now confirms the same peak. It rules out both hypotheses. The summary “each failed somewhere” would still be true.

For any subset of hypotheses, readers need one surviving run contradicting them all whenever one exists. In A.15.9 §4.3 take a run as a candidate and each hypothesis as a test. The run passes that test when it rules out the hypothesis. Its failure set lists the others. Set k to the total number of hypotheses. Without withdrawals the third run alone would suffice. Add the hypothesis that the peak occurs at 1.25 times shaft frequency. Only the third run fits this new hypothesis. Each run now uniquely rules out a different pair. Keep all three. For withdrawals, count how many runs could lose all their evidence together. The minimum in §4.3 assumes any losses up to that count are possible. Keep access to measurements needed for new hypotheses.

#### A.16:5.3 - Three identity cases in one line

A raw vibration trace and operator contrast may first be preserved as `PumpVibrationCuePack-1`; no fictional source episteme is required. Publishing the unchanged cue-pack episteme in a review card and a long-form note is a form-only case under E.24.PUB. If later analysis changes its ClaimGraph from “unexpected vibration” to a bounded bearing-fault proposition, C.2.1 identifies a successor episteme; its publication or an accompanying note states the changed claim, retained trace, discarded rival, and any `EpistemeEditionRelation` that obtains.

#### A.16:5.4 - Retired route or branch

A `RoutedCueSet` may keep evaluative and abductive routes live. If review later shows the evaluative route unsupported, record that route's retirement while the abductive route remains current. Do not rewrite the history as though only one route ever existed. A route inside one publication becomes a lineage branch only after a separate successor member is identified.

#### A.16:5.5 - Premature endpoint capture

`notice -> gate decision` is not admissible merely because the cue sounds urgent. Recover the contributions required by the applicable endpoint test; stabilize or publish a route when that test or the receiving use needs it. If someone has presented a proposed response as mandatory, look for a rule or commitment that would make it so. Where the evidence supports only the observation or proposal, reconsider the stronger claim and publish only what the evidence supports.

#### A.16:5.6 - Silent route drift into Work planning

If an evaluative note starts guiding Work planning, keep the same edition if the content and other discriminators are unchanged. Make the changed route or operational use explicit in the existing material or an accompanying note. Apply A.15.2 to the WorkPlan content. Name an acting system, Method, system-role assignment, or Work only when the claim depends on that distinction.

#### A.16:5.7 - Recover the content rules behind a face

“The move publishes a Tech face” identifies presentation rules but leaves the required route content unstated. “The move enters A.6.P” names a pattern without identifying its contribution. Name the typed content form and the object or claim that the cited pattern defines, constrains, or tests; identify the selected MVPK face when rendering or review depends on it.

#### A.16:5.8 - Short compound histories

`notice -> stabilize -> route -> projection` and `endpoint admission -> reopen -> sketchBackoff -> route` can be summarized only when each intermediate move, changed rule, loss, and independent status claim remains reconstructible. Retreat preserves the earlier endpoint result in the history. When comparing histories, do not treat `route -> projection` and an unsupported leap from a cue to a claim that someone requested or mandated a response as one “formalization speed”; compare the moves, forms, applicable rules, and independent status claims.

