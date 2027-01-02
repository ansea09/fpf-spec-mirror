---
chunk_kind: "child"
pattern_id: "B.1.6"
pattern_title: "Work-Resource Aggregation"
section_id: "B.1.6:5"
section_title: "Aggregation Rules"
source_path: "FPF-Spec.md"
output_path: "by_section/B.1.6/B.1.6__008_aggregation-rules.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "B.1.6 — Work-Resource Aggregation"
  - "B.1.6:5 — Aggregation Rules"
line_start: 49771
line_end: 49806
dependencies:
  - "A.1"
  - "A.10"
  - "A.14"
  - "A.15.1"
  - "A.15.2"
  - "A.15.5"
  - "A.3.1"
  - "A.3.2"
  - "A.3.4"
  - "A.6.1"
  - "B.1"
  - "B.1.4"
  - "B.1.6"
  - "B.2"
  - "B.2-family"
  - "B.2.P"
  - "C.13"
  - "C.16"
  - "C.2.1"
  - "C.27"
  - "C.29"
  - "E.17"
  - "E.24.PUB"
  - "G.11"
  - "G.6"
keywords:
---

### B.1.6:5 - Aggregation Rules

**Typed resource basis.** Aggregate only values whose resource Characteristic, Scale, applicable Unit, subject and accounting boundary are compatible under the operative rule. Joules, hours, kilograms, currency, bytes and attention do not become one scalar by co-location.

**Measurement before aggregation.** Use an accepted measurement result to the extent that its subject, scope and the accounting rule warrant its inclusion. Raw meter output, indication, stock, attributed value, aggregation input and later efficiency verdict remain distinct.

**What is shared?** For an additive total over two groups, subtract the value of their common contributions from the sum of the two totals. They entered the sum twice. With nonnegative contributions on the same basis, the union lies between the larger total and the sum. A ceiling at or above the sum holds even if the overlap is unknown. For shares, apply the assignment rule and reconcile the result to the amount distributed. If you must design that rule, first separate any use traceable to individual jobs. For the rest, check whether the agreement sets the shares. Where you can choose, trace how each job draws on the shared process. If use is proportional to a measurable quantity, multiply the shared amount by each job’s share of the total of that quantity, provided the total is positive. For a fixed shared cost, seek an agreed split or give the joint amount pending a choice. A total alone leaves that split open. Distinct uses of one person, tool or meter can each contribute.

**What remains available?** For an interchangeable stock, start with the opening quantity. Add usable receipts and deduct withdrawals and losses as they occur. How much of the stock on hand could you commit now? If the only restriction is a set of exclusive reservations, subtract the total still reserved from the usable quantity. A negative balance shows a shortfall. When a withdrawal fulfils a reservation, reduce both quantities by the amount used against it. Their difference stays the same. Charge any excess against the unreserved balance. For a promise, check all uses due together, including earlier commitments without reservations. Track what has to remain available over the whole period. Check whenever the balance or the protected amount can change, including losses between withdrawals. How much extra stock could you give away now? Suppose the later receipts, commitments, losses and required reserves are fixed, with finitely many changes and no other constraints. After allowing for each change in the prescribed order, how much stock would be free? Include the present balance. The smallest free amount over the period limits the extra withdrawal. If negative, it shows an existing shortfall. Otherwise you can withdraw that amount, since doing so lowers each balance by just that amount. Count a reservation and its fulfilment only once ([A.15.5 §4.2](https://fpf.tools/A.15.5:4.2)). Release unused stock only when the applicable terms allow it. A forecast of a receipt can support a conditional plan. To count on that receipt, establish what secures it by the time of use.

For capacity that becomes available again after use, compare simultaneous demands with usable capacity in each relevant interval. For fixed demands on freely divisible capacity with no other constraints, the comparison suffices. In each interval allocate each use its demand. The sum fits, and capacity is available again in the next interval. When the uses can move, a conflict in one schedule can disappear in another. If each request needs one eligible slot to itself, look for a group whose requests outnumber the distinct slots open to them (C.39.SA §4.2). Any such shortage survives rescheduling. If assignment must start before demand is known, check what the allocator can still guarantee with the information then available (C.43 §4.3).

**What would we pay for again?** For a decision now, start from what is still usable. Which preparation, execution, assessment, transition and recovery work remains under each option? Count a common setup once if it actually serves the selected trials together. Include any repeat a change of version, state or timing requires. To compare creating the alternatives from a common start, put back their respective preparation costs (C.31.ASAP §4.3, C.42 §§4.5 and 5.1).

For a repeat, establish which preparation remains usable and whether another job can share it (§6).

**Return to the choice.** For additive costs, include a shared setup once if the chosen tests still require it. Count unavoidable future commitments under both options, even with no tests. Equal charges cancel in the difference but still count against each option’s limit. Compare with the cost of recovering earlier observations and establishing what they still warrant (B.1.5.CM §4.1). When choosing a combination of methods, C.40 §4.11.2 counts each new trial once even when several changes call for it.

**Apply the agreed rule.** Give the resulting value and qualifications (§5.1). A claim about who performed the aggregation needs its own grounds.

**Uncertainty and provenance.** Propagate measurement, model and conversion uncertainty under the rule where it affects the result or use. Use jointly possible inputs. A bound covering even more combinations can establish compliance. Its excess alone cannot establish a violation. For a common calibration error, vary the same error across all affected readings in each calculation. An equal additive error can cancel in a difference and accumulate in a sum. Keep the necessary sources and derivations recoverable (§5.1). A planned amount retains its planning basis. Keep resource readiness under A.15.5.

**Efficiency and yield.** Establish the quantities, direction of comparison and scope of the ratio. For total output per unit of resource, combine the outputs and the inputs separately on their respective bases. Divide only for a positive input total. For disjoint activities with additive quantities and positive inputs, each output equals its input times its own yield. Hence the combined yield weights each yield by its share of the input. If several activities serve the same output or share inputs, establish their joint totals first. A change in the mix alone can move the combined yield. Use B.2 for a remaining question of whole identity.

#### B.1.6:5.1 - Aggregation obligations

| Obligation | What must be named |
| --- | --- |
| Resource input | Characteristic, Scale, applicable Unit, subject, time basis, attribution grounds, calibration and uncertainty relevant to the use. A claimed performed measurement retains its C.16 Work/result; an estimate or derived value retains its sources, model and conditions. |
| Included subjects | Grounded coverage of the accounting subjects, and the identity of every individual occurrence whose attribution the conclusion uses or supplies; every Work-part, temporal-overlap, resource-use or stock relation used by this aggregation; and the identity and `PhaseOf` grounds for any included non-Work carrier phase. |
| Policy | State inclusion and output kind. Include the relevant conversion, normalization, imputation, weighting, missing-value, allocation, uncertainty, overlap and deduplication rules. Identify the edition if it affects the result or use. |
| Dated aggregation Work, when asserted or required | Performer identified through A.13; dated `U.Work` independently admitted through A.15.1; a separate F.6 check when assignment-bound attribution is needed; separate grounds for Method, resources, temporal extent and direct/A.6.1 bindings. |
| Aggregation result | For an application, the typed result, included subjects, rule, boundary, time basis and qualifications. For a design, the input selection and rule that will supply the required output under the stated conditions. When the receiving claim or use needs a result episteme, identify it through C.2.1 by claim content, EntityOfConcern and effective ReferenceScheme. |
| Source basis and currentness | Recoverable sources, operative rules and derivations; A.10 when source-to-use reliance must be replayable, G.6 when that chain needs a stable address for citation, replay, audit or refresh, and G.11 when currentness affects use. |
| Later use | The receiving claim, action or judgement and any premise, reference, argument or decision-use relation it requires. State what the result warrants and when to stop relying on it or reassess it. |

