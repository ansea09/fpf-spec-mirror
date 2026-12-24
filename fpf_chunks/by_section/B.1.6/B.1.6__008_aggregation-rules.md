---
chunk_kind: "child"
pattern_id: "B.1.6"
pattern_title: "Work-Resource Aggregation"
section_id: "B.1.6:5"
section_title: "Aggregation Rules"
source_path: "FPF-Spec.md"
output_path: "by_section/B.1.6/B.1.6__008_aggregation-rules.md"
commit_sha: "891e266e252832781c8ffc078cddff0eb0a77958"
heading_path:
  - "B.1.6 — Work-Resource Aggregation"
  - "B.1.6:5 — Aggregation Rules"
line_start: 46272
line_end: 46303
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

**What is shared?** For an exact total, establish disjoint contributions or justify how any overlap is handled. For a bound, establish the direction in which overlap can affect the requested quantity. For example, the sum of the hours in two complete groups is an upper bound on the hours in their union if repeated contributions have nonnegative values and are measured on the same basis. That bound can settle a ceiling without identifying every shared contribution. For allocation among works, use the assignment rule for the resources in question. Reuse of one person, tool or meter across distinct resource contributions does not by itself duplicate those contributions.

**What would we pay for again?** For a decision now, start from what is still usable. Which preparation, execution, assessment, transition and recovery work remains under each option? Count a common setup once if it actually serves the selected trials together. Include any repeat a change of version, state or timing requires. To compare creating the alternatives from a common start, put back their respective preparation costs (C.31.ASAP §4.3, C.42 §5.1).

For example, selection and acceptance each use the same trial. The test consumes six machine-hours, including two for setup. The two reviews use no further machine time. Count six machine-hours. A required repeat with the same setup adds four, or six if the rig must be reset. Allocating some of that charge to acceptance leaves the total unchanged.

**Return to the choice.** For additive costs, include a shared setup once if the chosen tests still require it. Count unavoidable future commitments under both options, even with no tests. Compare with the cost of recovering earlier observations and establishing what they still warrant (B.1.5.CM §4.1). When choosing a combination of methods, C.40 §4.11.2 counts each new trial once even when several changes call for it.

**Apply the agreed rule.** Give the resulting value and qualifications (§5.1). A claim about who performed the aggregation needs its own grounds.

**Uncertainty and provenance.** Propagate measurement, model and conversion uncertainty under the rule where it affects the result or use. Use jointly possible inputs. A bound covering even more combinations can establish compliance. Its excess alone cannot establish a violation. Propagate a shared calibration error across the readings it affects. Keep the necessary sources and derivations recoverable (§5.1). A planned amount retains its planning basis. Keep resource readiness under A.15.5.

**Efficiency and yield.** A ratio or yield claim names its input resource results, output or domain result, attribution bases and applicable comparison rule. Explain a claimed gain through the measurement, accounting and domain-result grounds on which it depends. Use B.2 for a remaining question of whole identity.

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

