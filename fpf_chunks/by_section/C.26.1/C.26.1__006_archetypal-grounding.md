---
chunk_kind: "child"
pattern_id: "C.26.1"
pattern_title: "Probe-Coupled Boundary Interaction"
section_id: "C.26.1:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.26.1/C.26.1__006_archetypal-grounding.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.26.1 — Probe-Coupled Boundary Interaction"
  - "C.26.1:5 — Archetypal Grounding"
line_start: 75086
line_end: 75137
dependencies:
  - "A.1.1"
  - "A.10"
  - "A.15"
  - "A.6"
  - "A.6.B"
  - "A.6.P"
  - "B.3"
  - "C.16"
  - "C.16.MR"
  - "C.25"
  - "C.26"
  - "C.26.2"
  - "C.26.3"
  - "F.9"
keywords:
  - "API read"
  - "bridge result"
  - "dashboard as instrument"
  - "evidence window"
  - "export loss"
  - "passive read"
  - "probe-coupled boundary"
  - "survey"
  - "workshop as state-changing interaction"
---

### C.26.1:5 - Archetypal Grounding

A team runs a service-boundary workshop after a series of incidents. The first map says “Payments is separate from Checkout.” During the meeting, participants agree that failure to update a customer's payment status will enter checkout incident triage. The signed decision records the new triage rule. The next week's incident log cites it when two such incidents are redirected.

The meeting record establishes the new agreement. The later log shows two applications. To decide whether earlier incidents of the same kind already went to checkout triage, examine earlier routing records for failures to update payment status. Check when the labels were applied. If old entries were reclassified, look for the original dispatches and acknowledgements before the workshop. Payments can be a separate service while Checkout handles those incidents. Establish the service boundary from the relevant interfaces and responsibilities if the decision requires it. The records leave open whether a different question order would have changed the agreement.

Use the recorded rule for the handoff it governs. If another team will apply it, compare which incidents each team calls a failure to update payment status and whether a difference changes routing. Use `F.9` for a cross-context correspondence when needed.

**Recover what the map omits (§4.3).** In this workshop suppose that comparing recovery paths leads the teams to adopt a new escalation rule. What can a participant infer about their earlier practice?

| Question | Workshop evidence and use |
| --- | --- |
| Case | A product organization considers splitting payment handling out of a checkout bounded context after repeated payment-failure incidents. |
| Ordinary DDD finding | Checkout and Payment use different local meanings for `Order.status`, `PaymentFailure` and `Retryable`. Test the correspondence needed to carry the rule across these meanings under `F.9`. |
| Probe / intervention | The event-storming workshop starts from payment-failure dashboards and asks teams to place incidents by owner, customer impact, and recovery path. |
| Post-probe reading | Product, Support, and Payment start treating payment failure as a customer-risk gate, not only a technical retry condition. |
| Subsequent observations | After agreement, incident labels are reclassified, escalation changes, backlog priority changes, and the dashboard query is rewritten. |
| Export loss | Copying `PaymentFailure = customer risk` into both contexts loses the difference between retryable technical failure, promise breach, and support escalation trigger. |
| Decision output | The agreement supports the new rule. Earlier agreement and the cause of later changes need separate grounds. Recover the separate local senses and their `F.9` correspondence/loss before export. Assess the proposed split and escalation promise under their ordinary design and authority grounds. The probe effect alone does not select or authorize them. |

#### C.26.1:5.1 - Which reading survives the intervention?

Suppose an API request measures a cold-cache response and then fills the cache. The first response time can still support a cold-cache claim. A later response time cannot be used as that same cold-cache observation without further grounds. Recover the cache initialization, write point and measured interval from the procedure or trace. When those are unavailable, the unresolved point is which cache regime the timing represents. If the trace shows the sample was taken before the write and passed unchanged into the response, the response preserves the earlier value (§4.4).

These cases stipulate the effects.

| Case | Supported C.26.1 use | Near miss and neighboring-pattern handoff |
| --- | --- | --- |
| Readiness dashboard | The readiness score changes team behavior: teams stop surfacing borderline failures because the dashboard is watched by release management. The score is probe-coupled evidence, not a passive readiness copy. | If the dashboard only reports a well-defined measure with no behavior-changing or frame-changing effect, use `C.16` and the direct pattern for any evidence claim that is current. |
| API consistency check | The first request warms the cache. A later warm response alone cannot establish the first latency. | If the interface and measured interval already settle that question, use the adequate API and measurement account directly. |
| Survey order | Asking "who owns incidents?" before "which context owns payment failure?" changes the resulting context map and escalation plan. | If different answers merely reveal unresolved meanings, use `F.9` / `A.6.P` first. |
| Event-storming workshop | The workshop produces a map and also changes team alignment, local vocabulary, and backlog priority. | If it only documents known differences, use ordinary DDD and bridge fields. |
| Service split | To learn how Checkout normally handles failures, the team separates Checkout and Payment during a trial. Its routing log then records recovery under the split. To apply that reading to the original service, establish which recovery paths the trial preserved or use evidence from the original arrangement. | A prediction of how a proposed split would affect support load can be assessed under the boundary and quality patterns. |
| Incident metric | Publishing "cache failover is the primary risk" shifts attention, staffing, and reproduction work. | If the metric is only a report of already-carried evidence, use `A.10` for any source-recovery or bounded-reliance question, and `B.3` only for a named assurance claim. |

Establish any effect in your own work from the interaction (§4.4). Use an adequate ordinary explanation directly. Retain QL only for a contextual-model obstruction that survives the ordinary explanation and changes what can be inferred or done (C.26 §4).

**Would a stable score be the best choice (§4.8)?** A course can publish one of two forecasts for the chance that a study group will form. People are more likely to enrol when they expect a group. Suppose on comparable offerings a forecast of 0.3 leads to group formation in 40% of cases and 0.7 in 90%. Score the forecast by its mean squared error against outcomes of zero or one. For this comparison suppose retraining picks a forecast with the least loss at the given frequencies.

* At the current forecast of 0.3 the loss is 0.4 × 0.7² + 0.6 × 0.3² = 0.25. Applying the forecast of 0.7 to these same outcomes gives 0.4 × 0.3² + 0.6 × 0.7² = 0.33. Retraining on these outcomes selects 0.3 again. With formation in half the cases instead, both losses would be 0.29. We would need the tie rule.
* Publishing 0.7 changes the outcomes. Its loss is 0.9 × 0.3² + 0.1 × 0.7² = 0.13. If deployment loss is the criterion, choose 0.7. This conclusion needs the response to publishing 0.7. Rescoring the old records cannot establish it.

#### C.26.1:5.2 - Can the checks change places?

**Selection (§4.4.1).** Of four cases, one passes both tests, one only A and two only B. Under fixed answers and stopping at the first failure, the second station passes one out of two with A first, one out of three with B first. **Compare B with itself.** It passes three out of four when first and one out of two when second. Either order admits one out of four. With B first the second station has to do one more check.

**Could we have promised the switch?** Before trying BA we know only the AB counts. Of two A passes, one passed B. The two A failures might both pass B or both fail it. Reversal could send one to three cases to A. If A has only two places in its new window and tests are harmless, look for a B failure among the two previously untested cases. One such failure settles that the load fits. Finding two passes rules out the move. The stipulated intake gives two passes.

**Was selection the whole story?** Return to the four cases yielding one in four. The totals also fit two cases initially able to pass both, one passing only B and one passing neither, if for one of the first two cases either first test spoils the second. Two cases now pass both *first* tests, against one under the original assignment of fixed answers. If you can link first results only before removing identifiers, count that intersection while you can. One number distinguishes these accounts. Identifying a particular case for retesting needs more. If the linked records show the larger intersection, fixed answers cannot explain the observed double passes. Even without links, some totals would suffice. For instance, with four cases and three first passes each way, one double pass each way is too few. At least two must belong to both sets. Equal totals alone miss this contradiction.

**Change the stopping rule.** Suppose A fails when first. In reverse order B passes and A then fails. Every observed result fits fixed answers. If you now continue after A fails, what will B do? It could still pass, or the failed A could have damaged what B tests. The missing result is B *after that failure*. Obtain it under those conditions or establish it from the mechanism before relying on it. If it is the probability of an answer on fresh starts that matters, [try a comparison that could disprove a particular update](https://fpf.tools/C.26:5.2).

