---
chunk_kind: "child"
pattern_id: "C.19"
pattern_title: "Explore-Exploit Live-Pool Governor"
section_id: "C.19:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.19/C.19__007_archetypal-grounding.md"
commit_sha: "471664ac441f48c38a36064dddaed493e9ed5740"
heading_path:
  - "C.19 — Explore-Exploit Live-Pool Governor"
  - "C.19:5 — Archetypal Grounding"
line_start: 69585
line_end: 69693
dependencies:
  - "A.10"
  - "A.19.CPM"
  - "A.19.SelectorMechanism"
  - "B.3"
  - "C.11"
  - "C.11.CRC"
  - "C.16"
  - "C.17"
  - "C.18"
  - "C.24"
  - "C.40"
  - "E.10.LRN"
  - "E.17"
  - "E.24.PUB"
  - "G.11"
  - "G.5"
  - "G.9"
keywords:
  - "already-live candidate pool"
  - "audience availability"
  - "change trigger"
  - "explore-exploit"
  - "governing lens"
  - "keep frontier"
  - "narrow to subset"
  - "pool-policy result"
  - "publication face"
  - "publication occurrence"
  - "selector-facing declaration"
  - "sunset line"
  - "widen"
---

### C.19:5 - Archetypal Grounding

#### C.19:5.1 - System grounding

A product-search or architecture-search team can keep several family regions alive even after one line looks best locally. `keep_frontier` under `frontier_sweeper_v3` is warranted while those regions' prospective contribution and commitments fit the pool policy. Graduation is reconsidered when `graduation_condition_v3` is satisfied; continued exploration or retention is reconsidered when its own basis changes. The team need not choose between premature exploitation and indefinite funded search.

#### C.19:5.2 - Episteme grounding

A source collection may retain one tradition for the range of its evidence and another because it makes a different family of questions accessible. Decide whether those contributions warrant their continuing cost under the current pool policy. To call a tradition nondominated, also establish under the declared comparator that no eligible rival dominates it. A line kept for later exploration may already have a dominating rival.

#### C.19:5.3 - Collective and contextual grounding

A regional or stakeholder-diverse pool may have to sunset one line while keeping others alive to preserve coverage, fairness quotas, or contextual fit. Use `C.19` to state and test that pool-treatment decision only while the question is still about the live set. Once the result must become one local choice, one enactment plan, or one declared selected set, apply the pattern that defines and tests that result.

#### C.19:5.4 - How would the governing lens change the allocation?

The following **lens profiles** are **illustrative heuristics, not norms**. Practitioners MAY reuse or modify them.
- **Frontier‑sweeper** — maintain attention on the full front; promote only when the direct graduation condition holds.
- **Barbell** — enforce `explore_share ≥ θ` with a `wild_bet_quota`; use the balance in the most trusted region eligible and qualified for that use (§4.1a), if any.
- **Spike‑first** — pick highest **Use‑Value** subject to `ConstraintFit=pass` and a small **Cost‑to‑Probe** cap.
- **Safety‑first** — minimize **SafetyRisk** subject to `Use‑Value ≥ θ` and `ConstraintFit=pass`.
- **Platform‑option** — maximize **Option‑Value** under probe cost bounds.
- **Pilot-then-scale** — optimize **Use-Value** in the pilot. Widen use only with the assurance required by this lens. Cite the B.3 result covering the wider use and state what would call it back into question. If assurance falls short, judge the continuation of the pilot separately.
- **Heterogeneity-first (illustrative profile).** Use only when the applicable policy already admits a heterogeneity constraint or sampler policy. The applicable policy may declare a `FamilyCoverage` or `MinInterFamilyDistance` gate, a family or subfamily quota, or a diversity-promoting sampler. Use that policy's thresholds, quotas and sampler rules, and record only the policy values and IDs used.

**What do we pay for free choice within groups?** In [the warning and priority inquiry](https://fpf.tools/B.5.2.1:10.1), keep at least one account from each of the two groups. That protects disagreement about early warning. On priority alone, each group has one account predicting success and one predicting failure. With one place in each group, both selectors might keep only accounts predicting success. They might also keep only accounts predicting failure. Requiring two places in **either** group prevents both losses. That group must now keep both its accounts. Only the selector in the other group still has a choice. To guarantee both disagreements while allowing any selection that fills the quotas, we therefore need at least three places altogether. If we may specify the pair, the two accounts crediting different single advantages suffice. The extra place lets us leave that last choice open ([§4.0](https://fpf.tools/C.19:4.0)).

Suppose we narrowed the pool. What could bring an excluded member back? The policy requires both a free place under the quota and a C.17 result meeting `novelty_floor_policy_v2`. If a place opens, check whether the earlier novelty result still applies to this pool. If the measurement comes later, will the place still be open? The two events occurring at different times need never make the member eligible ([§4.1](https://fpf.tools/C.19:4.1)).

#### C.19:5.5 - What can the pool keep without promising wider use?

**Several family regions remain live.**
When the point is to keep several lines active under one declared lens, the pool-policy result must not imply that one local choice has already been made:

```text
livePool = frontier_F
governingLens = frontier_sweeper_v3
currentTreatment = keep_frontier
changeTrigger = one retained line satisfies graduation_condition_v3 or the cost or prospective contribution no longer warrants retention
whyNotLocalChoice = three family regions remain live
```

**A capability claim supports pool treatment.**
An A.2.2 statement about holder `diagnostic_agent_v4` supports its qualified ability in task region `alpha`; it does not establish transfer into region `beta`. In this constructed case, a declared curriculum-expansion policy warrants keeping both regions live while beta's prospective contribution and retention burden remain acceptable. That policy does not establish transfer. In this case, the curriculum review needs a replayable account of the capability statement's support and bounded use, so the record cites its A.10 reliance account:

```text
livePool = diagnosis_task_regions_{alpha,beta}
governingLens = curriculum_expansion_policy_v3
currentTreatment = keep_frontier
changeTrigger = beta obtains qualified transfer support, its opportunity window closes, or its continuation burden changes
capabilityHolderRef = diagnostic_agent_v4
capabilityStatementRef = capability_statement_CS-44
a10RelianceRef = A10_CS-44_keep-frontier_W8
goalSpaceExpansionPolicyRef = curriculum_expansion_policy_v3
whyNotLocalChoice = both regions remain live; no individual task or probe is selected
```

`capabilityHolderRef` identifies the holder System; `capabilityStatementRef` identifies the C.2.1 episteme asserting that System's bounded ability; and `a10RelianceRef` qualifies only the stated bounded reliance. None is renamed as a signal or cue, entered into the declared dominance set, or emitted as a `ChoiceResult`.

**The same missing beta qualification permits different continuation decisions.**

Hold the alpha-only capability evidence fixed in these three hypothetical policy conditions. None supports deployment in beta.

| Continuation basis | Pool-policy result | What that result supports |
| --- | --- | --- |
| An informative beta simulation fits the available qualified setup and this month's allocation; its prospective contribution warrants the work it displaces. | `keep_frontier`, with active exploration of beta. | Keep both regions live. Use C.11 for the particular probe choice and the relevant planning and authority rules for actual work. The simulation has not yet been performed. |
| No new beta probe now warrants its cost, but keeping the existing result and lineage costs little and preserves a named later reuse. | `keep_frontier`, with beta retained for reconsideration and no new beta probe. | Preserve the stepping stone under the existing retention basis. Reconsider when the reuse opportunity or maintenance burden changes; the retention decision creates no study assignment. |
| Further beta work would displace a better-supported line's use of the only available setup; its prospective contribution does not warrant that displacement, and no useful lower-burden live commitment remains. | `sunset_line` for beta. | End beta's live-pool commitment. Keep an archived result only if its separate C.18 retention remains useful. Reopen if a feasible route or changed contribution warrants the cost. |

A compatible Novelty floor or quota may affect these judgements when the policy justifies it for this continuation use. Its failure is not a universal retirement rule, and the unsatisfied transfer condition is unchanged across all three cases.

For the third condition, the record can state:

```text
livePool = family_region_beta
governingLens = curriculum_expansion_policy_v3
currentTreatment = sunset_line
changeTrigger = a feasible beta route or changed prospective contribution warrants its continuation cost
whyNotLocalChoice = other regions still remain live under the same pool policy
```

**Obtaining an initially missing beta basis.** Start with the alpha and beta configuration artifacts, their code and input definitions, a beta trial log, a saved input capture and one shared test window. Read the beta output and the receiving analysis: the output has elapsed time and scores, while the receiving analysis joins scores to equipment events by event identifier. The failed trial reports unmatched rows.

Following the producer code shows that its projection after sorting omits the identifier. This yields a question: can the identifier be preserved through that operation so the receiving analysis can use the scores? The capture still contains the identifiers, and the replay Method works on that saved capture. A small replay can examine the mapping before using the shared setup.

Ask the receiving team which comparison would consume the joined data and read the corresponding protocol. That use supplies the reason to investigate the mapping; the diagnostic value of beta's scores remains to be established by the comparison.

Recover the remaining replay work from its Method and compare its demands with the actual allocations. If replay fits available analysis time while the shared setup is committed to alpha, compare the limited beta inquiry with cheap retention; a full beta trial remains conditional on obtaining a suitable window. If no receiving comparison is yet established, retain that specific question and use the bounded examination in §4.0 when it is worth its burden.

The result may be a supported use for further comparison or a reason to end that attempt. These obtained facts and remaining conditions supply the pool-treatment comparison above; a changed allocation or receiving operation reopens the affected judgement.

**What if the qualification arrives before the simulation?** Return to the first row of the table. The setup, staff and time for the beta simulation are still available. The team wanted to know whether `diagnostic_agent_v4` could handle routine beta tasks. An independent assessment of this version now establishes that ability under the intended conditions and supplies the assurance the policy requires. The operator has authority to start that use. Update the grounds for beta directly. The earlier statement about alpha still covers alpha alone.

Suppose the team can release the simulation slot today. If that assessment settles the only question worth the simulation and nobody owes a separate run, give up the slot. An alpha team needs the same setup before a design decision. Can whoever controls the booking reassign it in time? If the staff can switch over and routine beta work needs none of that provision, the alpha trial can now go ahead. A late cancellation could save effort yet leave that decision unchanged.

Now suppose the simulation could also resolve a dispute about rare beta inputs outside the assessment. Compare the value of settling it with what the alpha team could gain. If the comparison still warrants the simulation, start the qualified use and keep the inquiry open together, provided both fit. If the run is owed independently, meet that commitment or obtain a change to it before offering the slot elsewhere ([§4.3a](https://fpf.tools/C.19:4.3a)).

**The pool has already been narrowed and the next question is selector-facing result declaration.**
When one internal retained subset is already explicit and the next question is to declare it for downstream use, close the pool-policy question by naming the applicable pattern instead of presenting that subset as though it were already one selector result:

```text
livePool = retained_subset_{option_B, option_C}
governingLens = selection_preparation_policy_v2
currentTreatment = narrow_to_subset
changeTrigger = a change in eligibility, comparisons or retention burden could alter the subset, including by restoring an excluded option
nextQuestionPatternLocator = G.5 because selector-facing result declaration is now current
whyNotLocalChoice = the next use needs declaration of the retained set, not a choice among its members
```

