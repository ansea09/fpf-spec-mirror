---
chunk_kind: "child"
pattern_id: "G.8"
pattern_title: "Package Method-Family Admissibility Rules and Evidence (SoS-LOG)"
section_id: "G.8:6"
section_title: "Archetypal Grounding (System / Episteme)"
source_path: "FPF-Spec.md"
output_path: "by_section/G.8/G.8__007_archetypal-grounding-system-episteme.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "G.8 — Package Method-Family Admissibility Rules and Evidence (SoS-LOG)"
  - "G.8:6 — Archetypal Grounding (System / Episteme)"
line_start: 162542
line_end: 162562
dependencies:
  - "A.10"
  - "A.21"
  - "B.3"
  - "C.18"
  - "C.19"
  - "C.22"
  - "C.23"
  - "E.10"
  - "E.17"
  - "E.18"
  - "E.5.2"
  - "F.17"
  - "F.8"
  - "F.9"
  - "G.10"
  - "G.11"
  - "G.4"
  - "G.5"
  - "G.6"
  - "G.7"
  - "G.Core"
keywords:
  - "SoS-LOG"
  - "admissibility ledger"
  - "evidence"
  - "rule ids"
  - "selector-facing bundle"
---

### G.8:6 - Archetypal Grounding (System / Episteme)

**Which alternatives survive when two criteria favour different choices?**
Suppose two admitted policy families pass the required safety test on the same workload. One misses four designated cases and runs in ten minutes; the other misses six and runs in five. Suppose these are the only eligible alternatives and the rule retains all non-dominated families on missed cases and running time, both to be minimized. Neither dominates the other. A receiving team that needs one family must add its actual decision criterion. A CG‑Frame carries multiple offline/robust decision families (for example, conservative offline RL and transformer-based policy models). The bundle cites `SoSLogRuleId[]` (SoS‑LOG semantics in `C.23`) and cites `AcceptanceClauseId[]` for any floors (governed by `G.4`). The run‑time `AdmissibilityLedger` cites `PathId` for an applicable whole path or `PathSliceId` for the relevant slice (for path-addressable evidence) for each `pass/degrade/abstain`. `G.5` uses the ledger to return a **selected set** under the declared partial order. A scalar winner would discard alternatives that order leaves unresolved.

**Which run qualifies, and what can the archives establish?**
A workshop admits a run if it produced at least one handle within the specified dimensions and capable of carrying the specified load. Suppose the workshop accepts a pass on each of its two tests as evidence of the corresponding property. Production records establish that run B produced a particular handle. Both passes concern that handle. Admit B. A’s archive fills more shape cells. An inherited entry could account for a cell. To admit A, establish both properties for at least one handle A produced. Look for the item identifier in each test and check how it was attached. A lot number alone may leave the question open. Check what each test covered. If every handle in the lot passed the load test, a confirmed dimensional pass on one member suffices to show that at least one handle in that lot passed both tests.

To compare the retained designs, use the archives. To compare what the runs produced, check the origin of the entries and recover discarded designs from the production records where possible. For the population you can establish, take a shape cell occupied in A. In another comparison A might have none. Then there is no occupied cell of A to look for in B. Use the same shape measurements and cell boundaries in B or establish which B entries would fall in that A cell. If a B cell straddles the boundary, inspect the measurements of its entries. Mere occupancy of that B cell can leave coverage of the A cell open. Report a gap only after excluding every B entry from the A cell. Repeat for the other occupied A cells.

To check for a particular shape, inspect the designs themselves. Identify how designs were assigned to shape cells and how entries were generated and retained. The bundle identifies `DescriptorMapRef.edition`, `DistanceDefRef.edition` and the insertion and emitter policies. Here the illumination metric describes the coverage of A and B. For run eligibility, check what the workshop accepts as evidence of the dimensions and load capacity of a single handle. Where passing both tests suffices, establish that some handle produced in the run passed both. Counts for that population can suffice (§4.5). To select a handle, show how to pick one that qualifies. For a claim about performance in use, check that the tests cover the conditions of that use. Use an illumination metric for dominance only when the CAL policy explicitly gives it that role and the admissibility trace identifies that policy.

**Which test result can be used on a changed task?**
A puzzle generator has supplied two evaluation mazes. Assume the fixed solver has been tested successfully on the doorless one; the new maze adds a locked door and has not been tested. For a demonstration on the tested layout, use the successful run if the demonstration rule permits it. For an order that specifies the locked-door layout, report the result for that layout as unevaluated. Offer the doorless demonstration if the narrower use is available under the order.

For an open-ended generator, including POET-style or PAIRED-style regimes, record the rule that would allow a result on one task to carry to another and the conditions in which that rule holds. Here the unresolved condition is the move from the doorless maze to the locked-door layout. The bundle identifies `TransferRulesRef.edition` and the applicable validity region. Use B4 to choose and check a permitted restriction for the demonstration. Without a justified branch, abstain.

If the evidence profile is missing at R0, report that missing prerequisite. Record the later Acceptance judgement as not reached; assigning it `false` would invent a result. Retain any previously established finding that is applicable and was actually reused. Coverage/regret telemetry remains report-only unless its governing policy promotes it into dominance.

Suppose the rule for using a tune-up method at press P4 requires trials on that press. Suppose the cited G.4 evidence profile accepts current signed records that identify P4, the settings tested, the measured results and the applicable tolerance limits. Tuesday’s signed sheet can supply those observations while current. If it is missing, an admissible trial log with the same required grounds can do so. If the profile itself cannot be resolved, abstain at R0 and report Acceptance as unassessed. If those prerequisites were met and the trials show an out-of-tolerance result at the proposed setting, the declared test can return a failure for that use. A supported setting within a narrower range is available for selection only if the rule permits the branch and the proposed use meets its combined limits, R0, any applicable R0.QD and the branch conditions.

