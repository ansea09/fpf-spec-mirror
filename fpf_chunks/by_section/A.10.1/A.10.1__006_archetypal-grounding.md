---
chunk_kind: "child"
pattern_id: "A.10.1"
pattern_title: "Revalidate Affected Uses When a Relied-on Source Changes"
section_id: "A.10.1:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.10.1/A.10.1__006_archetypal-grounding.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.10.1 — Revalidate Affected Uses When a Relied-on Source Changes"
  - "A.10.1:5 — Archetypal Grounding"
line_start: 32780
line_end: 32831
dependencies:
  - "A.10"
  - "A.10.1"
  - "A.11"
  - "B.3"
  - "C.2.1"
  - "E.15"
  - "G.11"
  - "G.6"
keywords:
---

### A.10.1:5 - Archetypal Grounding

A source change matters through a claim that a receiving use relied on. Search finds candidates; the practitioner applies the subject rule to determine whether a result or action can change. The following constructed cases use named subject patterns; their stated project facts and results are illustrative.

#### A.10.1:5.1 - Show: Sensor-Calibration Range

A pump controller uses a `TS-2` temperature sensor. The supplier’s calibration method in edition E2 supports an error bound of `0.8 °C` from `-20 °C` to `50 °C`. E3 retains the bound only from `-10 °C` to `50 °C`. It offers method C3 to qualify individual sensors for colder use. The project still needs a justified bound at `-15 °C`. What must the controller do there? On a start request from rest with the other interlocks clear, it must withhold the start signal and report a cold inhibit. At `-10 °C` on a fresh request under otherwise identical conditions, it must issue the start signal.

The search frame is the named pump-controller project, `TS-2` configurations, current service-release interval, and the model, test, safety, interface-architecture, and decision stores used for that release question. Other hardware configurations are excluded when they do not use `TS-2` under the changed condition.

The engineer follows exact E2 references and established traces. The engineer also inspects the stores for the old range and equivalent assumptions about cold operation, including uses without a reference to E2. The following uses emerge.

- the thermal-model parameter bound `depends`;
- the justification for using the reading in the cold-start test `depends`. The required responses and test temperatures stay the same.
- the safety claim `depends` on the evidence from that test. The release decision uses the safety claim.
- the interface description's bibliography entry `mentions only`.

[SYSE.19 §§5.2–3](https://fpf.tools/SYSE.19:5.2) shows how the engineers choose C3 for the three available controllers with verified installations. C3 gives sensor bounds of `0.8`, `0.9` and `0.8 °C` for `S006`–`S008`. For two, the number is unchanged. A later correction to C3 could now affect all three. Separate chamber trials establish the two responses. Release still relies on wider test coverage. `S005` is unavailable in this window and the installations on `S009` and `S010` are unconfirmed. All three lack the current evidence needed for cold use. The last affected decision here is [release for the specified service](https://fpf.tools/SYSE.14).

The release coordinator also needs one overview across the unit groups. That common account cites the engineering result, preserves the bibliography-only use and unaffected configurations, and summarizes the affected release branches. The engineering result could otherwise finish its direct receiving use without a second account.

**A different notice.** Suppose instead that each of S006–S008 has one qualifying calibration record from each of the same two laboratories. Either suffices for its unit. The notice reports that each laboratory withdrew exactly one of its three records. The same two withdrawals by count could remove both results for S006 or leave at least one for each unit. We cannot decide coverage. Ask how many records were withdrawn for each unit. If every unit retains one, coverage stands, even though we may still need the record identities to supply the evidence or establish what the release reviewer actually used (§4.4). In a different round, suppose a notice gives just the count per unit and reports one withdrawal for each. Each unit still has support. For any named record, its withdrawal remains possible. The notice cannot tell us which record to present.

#### A.10.1:5.2 - Show: Financial Model and Data Refresh

A supplier corrects a yield curve for a stated period. A valuation model discounts payments using the curve. A cash forecast uses it to estimate a floating-rate payment. A finance memo merely cites the report.

The search frame fixes the corporation and portfolio, jurisdiction, decision date, currency and instrument families, model and dataset inventory, finance-account stores, and the desks and periods explicitly excluded from the current question. Data lineage and source identifiers provide the source-outward route. A receiver-side scan checks model inputs, forecast assumptions, liquidity-account premises, and exposure calculations for the same or an equivalent claim.

The valuation input and forecast assumption are `depends`. The nearby memo is `mentions only`. One local workbook cannot be accessed, so that workbook is a discovery-coverage gap; it is not called unaffected. Trace both uses of the curve through FIN.17 §4.3. Check separately whether the correction changes the payment estimate and whether it changes the discount factor. Follow the payment into the cash forecast (FIN.4). Discounting a fixed payment can change its valuation with the payment unchanged. The practitioner applies `FIN.17` to the resolved discovery-and-reach statements, retaining finance-specific model, data, jurisdiction, accounting, reconciliation, evidence, and authority judgments within that application. The independently governed finance result goes as revision feedback directly to `FIN.4`.

The portfolio receiver needs an overview of the resolved models and the inaccessible workbook. That account cites the finance result and retains the workbook's coverage limit. It adds no exclusion record for each vendor-report mention.

#### A.10.1:5.3 - Show: A Changed Research Estimate Is Only One Kind of Strategic Signal

An industry-research edition corrects an adoption estimate used as a premise for one strategic assumption and option. Nearby scenario prose cites the report without using the estimate.

The search frame fixes the named strategic decision, assumption and option registers, current scenario set, decision horizon, and source store. Trace the estimate through the assumption to the choice it supported. Check whether the earlier estimate also kept an option out of consideration. If it did, recover the grounds for exclusion. If the estimate was one of several sufficient objections, check which still stand together (STR.2 §4.2). Source references and a receiver-side assumption scan identify the relied-on assumption branch as `depends` and the nearby citation as `mentions only`. An inaccessible business-unit assumption store remains a coverage gap.

The practitioner applies `STR.2` to the discovery-and-reach statement. That application keeps signal qualification, uncertainty, the affected strategic assumption, option or commitment consequences, horizon, and the assumption-impact result within `STR.2`'s governing scope. The independently governed impact judgment supplies the supported disposition or scoped limit for the affected strategic choice. The nearby scenario prose remains a `mentions only` use. A market or competitor change with no changed source claim goes straight to `STR.2`; it is not forced through A.10.1. If the correction changes the problem the team should address, return to `STR.3`. If it calls for new scenarios, use `STR.4`. In §5.1 the release authority needs the result to decide on service use (`SYSE.14`). In §5.2 the forecaster needs it to revise a calculation (`FIN.4`).

#### A.10.1:5.4 - Reduced Boundary Cases

| Case | A.10.1 response | Direct continuation |
| --- | --- | --- |
| The same source appears at a new URL in a new layout. | The claim, applicability, access, integrity and permission to use it remain unchanged. If no further action is due, correct the reference and finish. | When the agreement requires notice and confirmation of access, [complete both](https://fpf.tools/SYSE.19:5.4) even if every conclusion stands. |
| A bibliography or catalogue mentions the changed source but uses none of its claims. The change affects neither the reference itself nor any condition for using it. | `mentions only`; no affected reach. Group equivalent mentions and retain a short reason only when the existing result's receiver needs it. | No subject revalidation follows from mention alone. |
| A revised service study widens its estimate of weekly demand from 40–60 hours to 35–65. A maintained report gives the estimate for current planning, and a planning brief uses that range. | Reassess the current range in both documents. Both uses count as `depends`. The staffing rule adds capacity whenever even the lower estimate exceeds 30 hours. Both ranges meet it. | Update the report and brief for current planning. Preserve the earlier report edition with its original basis. Retain the staffing decision on its revised basis. |
| Candidate content appears to use the claim, but the premise or applicability cannot be recovered. | `unresolved` with the missing fact. | Return the gap now. Complete any agreed inquiry or obtain an authorized change. Seek additional evidence when a needed stronger conclusion warrants the work. |
| An included repository has a stale index. | Inspect the missing material directly if needed and possible. A complete inspection can settle the question. | If the repository is inaccessible and no other evidence covers it, report the gap. Finish independent branches and leave any effect on unseen uses open. |
| The source is unchanged but the represented world changed. | Outside this pattern's selected branch. | Use the direct configuration, currentness, change, or decision pattern. |

