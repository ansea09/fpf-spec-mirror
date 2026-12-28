---
chunk_kind: "child"
pattern_id: "C.18"
pattern_title: "Open-Ended Search Archive and Front Stewardship"
section_id: "C.18:6"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.18/C.18__008_archetypal-grounding.md"
commit_sha: "e63a5140c4c2a88a604bbf739677adb742bd0ecc"
heading_path:
  - "C.18 — Open-Ended Search Archive and Front Stewardship"
  - "C.18:6 — Archetypal Grounding"
line_start: 68830
line_end: 68967
dependencies:
  - "A.15"
  - "A.19"
  - "A.19.CPM"
  - "A.19.SelectorMechanism"
  - "C.16"
  - "C.19"
  - "C.30"
  - "C.36"
  - "C.40"
  - "E.18"
  - "E.18.1"
  - "E.23"
  - "G.11"
  - "G.5"
  - "G.9"
keywords:
  - "currentness"
  - "descriptors"
  - "exploration archive"
  - "generation history"
  - "lineage"
  - "non-dominated front"
  - "open-ended search"
  - "refresh"
  - "retained exploration value"
  - "telemetry"
---

### C.18:6 - Archetypal Grounding

**System-facing case.** A robotics team uses gait variants to distinguish the speed–energy trade-off from the range of movement patterns retained for further search. Suppose two gaits run equally fast and use equal energy but coordinate their legs differently on the new terrain. Compare the leg movements under the archive’s descriptor rule. If they occupy different cells, retaining both represents both coordination patterns within that archive. The front records non-dominated speed and energy relations under declared measures. To justify a gait as a stepping stone, identify a change for the new terrain that depends on its coordination. What else could supply that starting point?

**Cultural case.** Two dance labs submit variants under different style names. In an archive organised by steps and timing the variants may occupy the same cell. An archive organised by lines of transmission can distinguish two lineages of the same sequence. Which difference must survive for the next search? Establish the local senses before matching names (F.17, F.9). To tell whether dancers have adopted a variant, investigate its use (C.36).

**Architecture case. How does the archive differ from the front?** Suppose three eligible cooling-module candidates have comparable readings for energy per operating cycle and time for the same service operation. Both quantities are minimized under the declared comparator.

| Candidate | Energy per cycle | Service-operation time |
| --- | --- | --- |
| A | 8 kWh | 20 min |
| B | 10 kWh | 25 min |
| C | 12 kWh | 15 min |

A dominates B because both readings are lower. A and C are incomparable: A uses less energy, while C takes less service time. The front is therefore `{A, C}`. The project's archive policy also retains one representative of every admitted connector family for later recombination. B is the only available representative of family J, so the archive retains B even though B is absent from the front. That retention is a coverage decision under the stated policy, not evidence that B performs better or will produce a successful later design.

Suppose a fourth eligible module matches A on both comparison coordinates. For these four modules the two nondominated objective vectors stay (8 kWh, 20 min) and (12 kWh, 15 min). A purchaser seeking one design per vector can use A and C. A request for the identities of every efficient module also requires the fourth identity. This conclusion extends to a larger eligible population only when the remaining designs are accounted for under the same comparison.

For the original three modules, return front `{A, C}` and retain B for recombination. Another member of J would reopen that retention decision. A change of measurement basis calls for rechecking the affected comparisons. To decide on a change to the cooling system, identify the structure and characteristic it affects (§4.5, C.30).

**Why retain comparisons after rejecting B?** Withdraw A and keep the other readings. B consumes less energy than C and takes longer to service. Both are now on the front.

Could we infer this from the old front and A’s dominance over B? At 13 kWh and 25 minutes B would have left both facts unchanged. Yet only C would remain after losing A. We need the comparison between B and C.

Restore B to 10 kWh and add A’s match. Losing A alone still leaves B off the front. Losing the common supplier of A and its match can remove both together. If B and C remain, B joins C (§4.4.1).

**Which records do we need?** Suppose B and C always qualify. Either A or its match qualifies, never both, and we do not know which. Pool all four (§4.4.2). A, its match and C form the pooled front. Only C is sure to be on the front. Comparing just B and C would wrongly include B. Either A or its match excludes it. We know both efficient vectors, (8 kWh, 20 min) and (12 kWh, 15 min). To name every efficient module we still need to learn whether A or its match qualifies. Now allow A and its match to drop out together. The same *I* and *U* still guarantee only C, but B can now join it.

#### C.18:6.1 - Which parts of the search can the next developer recover?

[Fill the archive and front accounts](https://fpf.tools/C.18:4.2a) for two different uses. In the dance lab the question is which material the next teacher can build on. Which variant won the jury vote would leave this open. Suppose a rehearsal recording shows two rare, teachable ways of passing the lead at the same tempo. The teacher can use the pair to practise recognising the handover. Did other groups adopt either way?

```text
ExplorationArchiveRecord@Context:
  archiveRef: dance-lab-variant-archive-2026
  variantSetRef: retained festival lab variants, including the two recorded handovers
  descriptorMapRef: timing, body vocabulary, risk, teachability, audience recognizability
  characteristicSpaceRef: festival style-engineering characteristic space
  distanceDefinitionRef: difference in timing and body-vocabulary descriptors
  retentionPolicyRef: keep rare but teachable variants and variants that open later combination work
  retainedExplorationValue: contrast the handovers at fixed tempo using the rehearsal recording
  steppingStoneUse: none claimed for this teaching use
  lineageOrEditionPins: lab session, teacher edit, platform-publication edition
  telemetryRefs: replay counts, class adoption counts, jury notes
  currentnessAsOf: lab records and platform-publication edition reviewed through 2026-07-31
  currentStatus: active for retained exploration and teaching use
  stopOrRefreshReason: reopen through G.11 if the teaching-use judgement, retention policy, lineage, or platform edition changes
  nextGoverningRelation: C.36
```

Use `C.36` for the question about adoption. The recording can supply the contrast for teaching even if adoption is unknown. If one of the stated changes makes refresh current, `G.11` becomes the next applicable pattern instead.

For the cooling modules, try recovering the trade-off in §6. Obtain the actual readings and the rule from the cited material. An entry recording the existence of the front alone would leave the comparison open.

```text
FrontRecord@Context:
  frontRef: cooling-module-maintainability-energy-front
  candidateSetRef: all three eligible cooling modules A, B and C in §6
  comparatorOrDominanceSetRef: minimise energy per cycle and service time by Pareto comparison
  admissibilityRef: safety and manufacturing constraints already admitted by project policy
  descriptorMapRef: thermal performance, service access, part count, manufacturing tolerance
  characteristicSpaceRef: product-family architecture characteristic space
  relationTokenSetRef: comparisons in §6 (A dominates B, C trades energy for time against each)
  excludedTelemetryRefs: tests outside the current temperature envelope
  currentnessAsOf: comparator, safety constraints, and test evidence reviewed through 2026-07-31
  currentStatus: active non-dominated front for the declared comparator
  stopOrRefreshReason: reopen if eligibility, comparator, dominance grounds, or evidence edition changes
  nextGoverningRelation: C.30
```

For this example's current question, the field names `C.30` as the next applicable pattern. Omit `selectedSetResultRef?` until an exact G.5 result exists. If declaring a selector outcome later becomes current, start a separate `G.5` use; if the front's basis changes, start `G.11` refresh.

For example, a completed harness-generation run may state:

```text
projectLocality:
  generationWorkOccurrenceRef: HarnessVariantGenerationRun-2026-07-31 : U.Work
  compositeProjectWorkOccurrenceRef: AgentHarnessProjectWork-2026 : U.Work
  governingRelationPatternRef: A.15.1
  exactGenerationToProjectRelationRef: OperationalPartOf_work(HarnessVariantGenerationRun-2026-07-31, AgentHarnessProjectWork-2026)
```

What places this run in the project? Under [§4.3](https://fpf.tools/C.18:4.3) recover the run and the project work, then establish that the run actually contributed as a part. If a later project merely used the variants from an independent run, citing that use would leave the claim of parthood unproved.

**Which setting did the generator use?** The developer asked to raise the sampling temperature. The same harness could be drawn at either temperature. Even an exact copy of that harness leaves the change unconfirmed. A record of the setting actually applied to this draw can answer the question in [§4.3](https://fpf.tools/C.18:4.3). A copy of the request alone cannot.

**Did a new design change the space?** [Compare the operations and criteria](https://fpf.tools/C.18:4.3a) before and after the change. Take rectangular cooling layouts with the same connection operators and a fixed comparison of thermal performance and maintainability. A novel layout within those rules is exploratory. A validated curved channel and its operator expand the space if they enable previously impossible layouts under a comparable regime. A proposed operator supports a conditional claim. To use it, obtain, compose or develop it. C.39.RO helps make a working construction reusable. For a new adaptive retention rule to count as transformational, show by matching rules and examining reachability how it changes which successors qualify.

#### C.18:6.2 - A verdict, a repair and a change of test

Two requests have separate time limits. Times of six and ten milliseconds meet respective limits of eight and ten. In reverse order they fail with the same maximum. Under [§4.1](https://fpf.tools/C.18:4.1) the maximum settles a common limit, yet swapping the readings shows what we lose when we separate the limits.

For the same requests, suppose the times repeat at six and ten milliseconds in some order. There is time to shorten just one by two milliseconds without affecting the other and none to measure again. To meet the common limit of eight, shorten the slower one. The maximum leaves open which request that is. Recording its identity suffices. If both take ten, even full timings leave no successful single change.

**Can we settle the change of test while membership stays open?** A disputed design and its only dominating rival share a supplier. When supplied, only one test admits the design and both admit the rival. Otherwise both designs leave. With no other dispute the tests agree either way, though the front changes. To name its members apply [§4.4.2, steps 1–3](https://fpf.tools/C.18:4.4.2) across situations.

#### C.18:6.3 - What did the slower test leave ready?

[Compare the completed plans](https://fpf.tools/C.18:4.4.3). Run two tests back to back, one per property. For the first, A takes five minutes and B six. For the second, C takes six. Within each property, shorter dominates longer. Tests for different properties are incomparable. Compare plans by total time. Picking the fastest tests gives AC in eleven minutes. Five of C’s six minutes go to setup. Which test would leave that setup ready? Only B. With no other interaction, BC takes seven minutes. If sharing saved just one minute, dropping B would preserve the best time but lose a fastest plan. No pair exposes either loss. AB cannot cover both properties. Each other pair needs both tests.

**May we keep either test at a tie?** Restore the five-minute saving above and let B also take five minutes. A and B tie, yet with C the plan AC takes eleven minutes and BC only six.

Return to the original times (A takes five minutes and B six), keep the five-minute saving and add D, a one-minute alternative to C with no shared setup. With all four available and either second test acceptable, AD wins in six minutes. If the customer requires C and you keep it, B still wins (B.1.5.RS §4.3).

**When will the customer tell us which second test to run?** The customer will require C or D. We learn which after ordering, before starting. The fastest plans BC and AD require all four tests on hand. With three places you need C and D. Adding A costs four extra minutes with C. Adding B costs one with D. Choose BCD to minimize the worst delay. With notice before ordering, two tests suffice. If you must start the first test before notice, even four cannot guarantee both best times. BC and AD start differently.

#### C.18:6.4 - Where should we measure the cost of a cut?

Choose a procedure, then verify its result. Procedures X and Z each take two minutes on either workload. Y takes three. Verification takes six minutes, including five for setup if it has not already been done. X leaves that setup ready only on the first workload, Z only on the second, Y on both. Each complete method requires its own procedure. The time pairs in minutes including verification are `(3, 8)` with X, `(8, 3)` with Z and `(4, 4)` with Y. Dropping Y loses nothing at either extreme. At equal weights it raises the best score from 4 to 5.5 minutes. Even the full list of best **procedures** by their time before verification for every weight would omit Y.

[Try the quick guarantee in §4.4.4](https://fpf.tools/C.18:4.4.4). For X and Z, use the endpoint minima of 3 minutes. A tolerance of 2.5 lets X cover through `p = 1/2` and Z take over there. At 2 minutes they leave a gap from 0.4 to 0.6, excluding the endpoints. **The gap calls for better evidence.** The actual Y costs 4. A missing method costing 3 throughout would fit the same endpoint data and make the loss at the middle 2.5.

The remaining lines cross at `p = 1/2`. The original minimum changes lines at `1/5` and `4/5`. Checking only those two changes and the ends would report zero loss. The largest loss is 1.5 minutes at the crossing of the remaining lines.

What if the promise covers every optimum? With just `(3, 8)` and `(3, 10)` both win at `p = 0`, although the first dominates the second. Giving only the first at that endpoint conceals a choice the customer could still make.

#### C.18:6.5 - Can the same withdrawals change two choices?

A team must pick a method from A and B. Another must pick from B and C. Both minimize the longest time, in seconds, over the remaining test sources. Each column gives the longest time among the tests from that source.

| Method | X | Y | Z |
| --- | --- | --- | --- |
| A | 90 | 30 | 5 |
| B | 80 | 70 | 10 |
| C | 85 | 60 | 40 |

Could they choose A and B respectively? By [§4.4.5](https://fpf.tools/C.18:4.4.5), A loses to B, forcing loss of X. Now A beats B but B loses to C, forcing loss of Y. On Z both choices hold. Each choice alone is possible with at most one loss. Together they require two.

What changes if one winner supplies the parent for the next attempt? [Run the search from the first changed decision](https://fpf.tools/C.40:5.34). A time for a candidate we would no longer generate might still answer a question about the original trials.

#### C.18:6.6 - Which arrivals should start recovery?

Two archived programs could each run a requested comparison. A request comes after an announcement. A new program capable of the same comparison can arrive independently at any point. We must be ready to run the comparison on request. Fetching both archived programs takes one further arrival, with completion in time to use them on that arrival. We can keep either program ready or watch for the announcement.

What could we lack when the request arrives? Without the new program we fail only if **both** old ones are missing. In [§4.4.6](https://fpf.tools/C.18:4.4.6) that pair is the minimal loss. Keeping either ready suffices. Keeping neither ready and watching only for the request would give just one mark. Watching for the announcement marks it and the request, so the programs are back in time even if the request comes next.

Now suppose the announcement itself always supplies the new program. Every possible collection with a request already has the means to run the comparison. We can dispense with both the reserve and the warning for this purpose. Testing a request without its prerequisite would have imposed a needless cost. If we also promised to reproduce the old programs’ results, ask again which programs and evidence that promise requires.

