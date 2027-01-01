---
chunk_kind: "child"
pattern_id: "E.17.ID.CR"
pattern_title: "Compare Sources Within a Shared Review Frame (ComparativeReviewUnit)"
section_id: "E.17.ID.CR:5"
section_title: "Archetypal grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/E.17.ID.CR/E.17.ID.CR__006_archetypal-grounding.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "E.17.ID.CR — Compare Sources Within a Shared Review Frame (ComparativeReviewUnit)"
  - "E.17.ID.CR:5 — Archetypal grounding"
line_start: 136693
line_end: 136903
dependencies:
  - "A.15"
  - "A.15.2"
  - "A.15.4"
  - "A.16.0"
  - "A.20"
  - "A.21"
  - "A.6.3"
  - "A.6.3.CR"
  - "A.6.3.CSC"
  - "A.6.3.RT"
  - "A.6.4"
  - "A.6.9"
  - "A.6.P"
  - "B.5.2"
  - "B.5.2.0"
  - "C.11"
  - "C.2.2a"
  - "C.3.1"
  - "C.3.3"
  - "E.14"
  - "E.17.AUD.LHR"
  - "E.17.AUD.OOTD"
  - "E.17.EFP"
  - "F.0.2"
  - "F.9"
  - "F.9.1"
keywords:
---

### E.17.ID.CR:5 - Archetypal grounding

**Worked-slice note.** Locate the inference you need to check. Compare what the records establish about an episode (§§5.2–5.3) with what a comparison can establish about the accounts themselves (§§5.4.3 and 5.4.6.c). Use the boundary examples for the claim that goes beyond that contrast.
They show different bounded outcomes for the same governing pattern: some comparisons stay small and stop, some also need a neighboring pattern, and others reopen or need another governing pattern when new observations from outside the review, environmental changes or downstream constraints change what the comparison can support.

Make the ordinary minimum recoverable for the current comparison unit; if the boundary trigger fires, stop here or apply the governing pattern for the crossed claim.

#### E.17.ID.CR:5.1 - One comparison unit

`ComparativeReviewUnit` applies when you prepare one stated, bounded comparison over source epistemes or source publications with already declared references, while any stronger crossed claim remains outside until the governing pattern for that claim is named.
Keep the unit small enough for a reviewer to recover the shared review frame, the same `EntityOfConcernRef` when the compared sources describe the same entity, the criteria for each contrast, the blocked downstream claim or effect, and the boundary trigger that would end interpretation.

#### E.17.ID.CR:5.2 - Same service episode

**Source slice.** Two pinned notes concern service episode S-17 and use the same clock. The maintenance log M-17 records a manual reset at 09:05 and a restart at 09:08. The continuity note C-17 records 12 queued items at 09:05 and 20 at 09:08. The reviewer asks which note dates the intervention and which establishes the recorded change in the queue over that interval.

**Comparative review unit.** `M-17 dates the reset. C-17 supplies both readings, so it supports an increase of eight queued items over those three minutes. Reading the two notes together puts the reset at the start of that interval.`

**Why this stays here.**
- source relation and source references are explicit;
- the same `EntityOfConcernRef` remains preserved;
- one bounded comparative lift is added;
- no substitution licence is added;
- no rival action-selection question is yet being asked.

#### E.17.ID.CR:5.3 - Two analytic renderings

**Source slice.** Two pinned renderings draw on the same records of episode S-17. The `SourceLinkedExplanationReconstruction` on the `TechCard` gives the recorded effort for two recovery actions: one operator spent four minutes on isolation, a second spent six on restoration. The comparison sheet records that the isolation check finished before restoration began. The reviewer needs the combined operator effort on the two actions and the timing of the isolation check relative to restoration.

**Comparative review unit.** `The TechCard gives ten operator-minutes across these two actions. The sheet establishes that the isolation check finished before restoration began.`

The comparison uses one rendering for effort and another for order. Each keeps its own grounds and conditions. The result alone selects no recovery action.

#### E.17.ID.CR:5.4 - Worked boundary examples

##### E.17.ID.CR:5.4.1 - Lower-boundary stance-note case

**Stance-note unit.** `F.9 already records an obtaining Bridge and a bounded-use claim for reading the local maintenance-pressure term alongside the partner continuity term. This separate note says that, for that use, the relation is best read as asymmetry-explicating rather than substitution-friendly.`

Why it stays under `F.9.1`:

- the Bridge and bounded-use claim already exist;
- the note only makes the claim easier to read; and
- no bounded comparative lift beyond that stance note is added.

##### E.17.ID.CR:5.4.2 - Mixed primary-pattern composition with `A.6.3.RT`

**Base-case rendering.** A same-entity comparison sheet retabulates one pinned incident note into columns for trigger, pressure and recovery. Trigger entries give alarm codes without times. Recovery entries give elapsed times to reset measured from comparable triggers on one time basis.

**Comparative review unit.** `The recovery column permits a direct comparison of these reset intervals. The trigger codes alone leave them open. The operator’s contribution to the delays remains unresolved.`

Why the case uses both patterns:
- `A.6.3.RT` still governs the base representation shift;
- bounded comparison is secondary and adds only the bounded contrast;
- retain each restriction for the claims that depend on the corresponding representation or comparison. A conclusion using both must satisfy both sets of conditions. Neither supplies a new ontology or gate decision.

##### E.17.ID.CR:5.4.3 - Mixed primary-pattern composition with `E.17.EFP`

**Base-case rendering.** A `TechCard`-face explanation rendering is already classified as `SourceLinkedExplanationReconstruction` and publishes a bounded connective policy. The source paragraph gives arrival rates, queue growth and operator effort in that order. The card places arrival rate and queue growth alongside operator effort.

**Comparative review unit.** `The card juxtaposes the three figures. The prose presents them in sequence. Whether the card helps maintenance reviewers find a difference faster remains open.`

`E.17.EFP` governs the explanation. The comparison concerns the placement of the figures. Any authority to act needs separate grounds.

##### E.17.ID.CR:5.4.4 - Guided review aid with bounded interaction mode

**Source slice.** A reviewer UI presents two pinned source notes side by side for the same described operational episode. A groups the delays by operator response time and B by ambient temperature.

**Guided comparative review unit.** `Choose the grouping you need. For operator timing inspect A, for temperature inspect B. Neither grouping establishes the cause of delay or selects an intervention.`

Why it stays here:
- the interaction mode is explicit but still bounded;
- the review unit answers one contrastive question without initiating work on an explanatory prompt or action choice;
- bounded use and overread risk are stated in the aid instead of being implied by its tone.

##### E.17.ID.CR:5.4.5 - Product and design-review comparison case

**Source slice.** Two available design-review notes concern the same integration boundary and planned release. The release meeting needs to know what each note establishes about rollback and implementation effort.
Note A states: `Rollback uses the existing adapter, which must first be modified. No implementation-effort estimate is available.` Note B states: `Implementation uses one interface and is estimated at two engineer-days. Rollback has not been assessed.`

**Comparative review unit.** `For release review, A describes a rollback path conditional on modifying the adapter, while B leaves rollback unassessed. B supplies a two-engineer-day implementation estimate; A supplies no estimate. These source statements do not establish which option has lower total effort or risk. If the next decision needs that comparison, obtain the missing estimates and rollback assessment on a compatible basis.`



##### E.17.ID.CR:5.4.6 - Compliance and release-review comparison case

**Source slice.** The release reviewer needs two answers about the same candidate. Does it return the agreed status when the sender repeats a request? Can the previous release read the records this candidate wrote? The vendor bulletin quotes a test in which a repeated request returned that status. The internal checklist records a rehearsal in which the previous release read three records written by the candidate.

**Comparative review unit.** For the repeat-request question, the reviewer can cite the status observed under the tested conditions. For a guarantee, establish coverage of the permitted repetitions and failure conditions. The three successful reads establish those cases. For a read guarantee cover all permitted records, including values and versions within a format.



##### E.17.ID.CR:5.4.6.a - Research-review comparison case

**Source slice.** A researcher is preparing a replication of a study of musicians’ timing. Two syntheses discuss the same takes by the same players. The first reports a pooled spread in entry times and says its analysis did not separate differences between players from differences between takes by one player. The second gives the starting cue, tempo and rule for locating the first note on the common recording.

**Comparative review unit.** The first figure describes spread across all entries. The second synthesis supplies the timing convention, which the researcher can use where the new takes support the same cue and onset rule. Neither account as given separates differences between players from variation within one player. For that estimate, group repeated takes by player under comparable cue and tempo conditions. Compare entries within each player separately from differences between players. Use an existing analysis that preserves this distinction when it suffices.



##### E.17.ID.CR:5.4.6.b - Program and cultural-review comparison case

**Source slice.** Partners of a four-concert series want to know how many returning residents opened the invitation on opening night. Both briefs cover the same 60 enrolled residents. The attendance brief records that 24 attended at least two concerts. The publicity brief records that 48 opened the invitation on opening night. The briefs give group totals only.

**Comparative review unit.** On opening night 12 residents left the invitation unopened. Even if all 12 returned for another concert, at least 12 of the 24 returning residents opened it. As many as 24 could have opened it. The partners can already report that at least half of the returning group opened the invitation. A joint count for these two conditions would settle the exact number without disclosing individual matches.



##### E.17.ID.CR:5.4.6.c - Exogenous-change stop-and-reopen case

**Source slice.** An internal release-review comparison sheet already compares one control checklist and one vendor bulletin for the same declared release candidate and the same control scope. The bulletin details each protocol check and merely names rollback. The checklist details each rollback step and cites the protocol.
Mid-review, an external incident bulletin arrives and changes the rollback assumptions governing use of that same candidate.

**Initial comparative review unit.** The pinned vendor bulletin foregrounds protocol conformance over rollback steps. The pinned internal checklist gives rollback steps greater prominence. The contrast helps a reviewer see what each account covers. A release decision requires its own applicable grounds.

**Working-boundary follow-through.** The new incident bulletin does not change what the two pinned texts foreground. Their contrast still answers the commissioned comparison. The contrast alone never established actual rollback capability. Revisit the independent grounds that relied on the earlier assumption.

**What the new bulletin changes.**
- Retain the comparison of the two texts for its declared purpose.
- Reconsider any pending downstream judgement that relies on the changed rollback assumption. The bulletin may supply the answer to the existing question or leave further grounds to obtain.
- Make a new comparison when the commission now concerns other sources, another criterion or an answer the first comparison cannot supply. If a release decision is entrusted to another party, report the comparison and the affected grounds to the intended recipient.

##### E.17.ID.CR:5.4.6.d - Lighter comparison note with source-return discipline

**Source episteme and source publication set.** A release team already has the full internal rollback worksheet, vendor bulletin, and incident-note bundle for one release candidate. As above, the bulletin details protocol checks and the worksheet details rollback. A short comparison note is then prepared for the daily review stand-up.

**Comparative review unit.** `For protocol checks open the vendor bulletin. For rollback steps open the internal worksheet. Read both with the current incident notes before judging this release.`

This note helps the reader find the grounds for review. Return to the sources for any claim about equivalence, approval or execution. Treat a deliberate reduction of use under `A.6.3.CSC`.

##### E.17.ID.CR:5.4.6.e - Functional versus constructive-description comparison

**Source slice.** A functional description of a pumping skid specifies filtered flow to the outlet while either cartridge is being cleaned. The construction description lists two installed filter housings and their isolation valves. It gives no pipe connections.

**Comparative review unit.** The functional account calls for filtered flow while either cartridge is being cleaned. The construction account lists housings and valves. The list fits both parallel paths that can be isolated separately and a single path through both cartridges in series. Isolating one can leave another filtered path open in the first arrangement and cut the only path in the second. The two accounts leave the delivery claim open. To pursue it, identify the installed cartridges and trace the connections that can carry filtered flow with each one isolated. Try a permitted valve sequence, allowing for parallel paths. Check for bypasses and compare the filtered flow available under the stated loads with what is due, including during switches (E.17.2 §§4.3, 4.6). Use the drawing or installed connections and the relevant calculations or observations. Report any missing minimum or timing condition that could change the answer. Choosing a switching rule that works with the indications available in time is a further task (C.43 §4.3).

Why it stays here:
- both source publications keep source references and remain inspectable;
- the same pumping skid remains the `EntityOfConcernRef`;
- the bounded comparative lift is the function-versus-construction contrast for one review task;
- module equivalence, work occurrence, evidence, and gate claims remain blocked downstream uses.

##### E.17.ID.CR:5.4.6.f - Method-option comparison without method choice

**Source slice.** The reviewer has two descriptions for the same bore-finishing task. M-1 quotes a setup cost of EUR 60 per lot. M-2 specifies a final measurement with a justified error bound of ±0.02 mm under the stated conditions. M-1 gives no final measurement rule and M-2 gives no setup price.

**Comparative review unit.** To quote the setup cost, the estimator can use M-1’s figure for its stated lot. To check the dimensional requirement of 10.00 ±0.05 mm, the inspector can use M-2’s rule under its stated conditions. A reading of 10.00 mm then places the diameter in [9.98, 10.02] mm, wholly within tolerance. At 10.04 mm the same bound spans the upper limit, leaving compliance open. For a choice based on both cost and inspection, obtain M-2’s setup price and M-1’s way of establishing the finished diameter.

Why it stays here:
- the reviewed source epistemes are pinned;
- the comparison criterion is explicit;
- no selected-method, work-plan, performed-work, evidence, or engineering-justification claim is added;
- if the team chooses a method or prepares a work plan, record the selected method as project `U.Method`, record the work plan as `U.WorkPlan` under `A.15.2`, and use `A.15.1` only when a dated `U.Work` occurrence is the governed occurrence claim.

**Nearby cases.** For prompt pressure, same-entity viewing, a change of subject or a claim of authority, choose the case where the corresponding boundary matters.

##### E.17.ID.CR:5.4.7 - Upper-boundary prompt-bearing case

**Prompt-bearing review unit.** “What accounts for the delays in the two systems?” The reviewer publishes a `U.AbductivePrompt`. A shared gating condition is one proposed explanation.

Why `ComparativeReviewUnit` no longer governs:
- an explanatory question with rival explanations still open governs the next action;
- the review unit is now prompt-bearing rather than only interpretive;
- the selected governing pattern is `B.5.2.0` or `B.5.2` through explicit `U.AbductivePrompt` publication.

##### E.17.ID.CR:5.4.8 - Same-entity viewing boundary case

**Viewing rendering.** `The source note is retabulated into a compact comparison sheet that preserves the same claims and entity but makes pressure, trigger, and recovery fields easier to inspect.`

Why it does not enter interpretation:
- the main question is representational reshaping rather than bounded comparison;
- no bounded asymmetry or interpretive claim is added;
- the more precise governing pattern is `A.6.3.RT`.

##### E.17.ID.CR:5.4.9 - Ontology-boundary anti-case

**Ontology-pressuring review unit.** `The older maintenance note and the new field-observation note are best treated as two observational cuts over the same latent failure mode, so we normally recast both under a new operational kind and treat the source labels as legacy labels.`

What would warrant the proposed change?

- The two notes can agree about a symptom even if it has different causes. Establish which equipment and episodes each describes. What did each observer actually record?
- To propose a common failure mode, derive what each observation would look like under it. Could rival modes also produce these observations? Look for an inspection result on which they differ (`B.5.2`). If the evidence still fits different causes, retain the findings they support in common. Neither the comparison nor a change of label establishes a shared cause.
- Compare the old and proposed membership criteria (`C.3.1`). For distinct kinds check any correspondence needed to reuse the former classifications (`C.3.3`). Retain the observations, their original classifications and any distinctions the new account loses. If a finding on one subject is to warrant a conclusion about another, check that use separately (`A.6.4`).

##### E.17.ID.CR:5.4.10 - Authority and gate misuse anti-case

**Authority-pressuring review unit.** `Because this comparison consistently foregrounds the safer operating condition, reviewers can use the review unit as a release gate and do not need the underlying source episteme or source publication during triage.`

Why `ComparativeReviewUnit` no longer governs:
- the review unit is being overread as gate-facing authority;
- the bounded comparison has become a substitute for the source episteme or source publication;
- the release-gate claim is governed by `A.21` and the applicable release policy; use `A.20` only for an internal-constraint check that meets its transformation-flow conditions.

##### E.17.ID.CR:5.4.11 - Invalid publication and repair example

**Source slice.** Source note SN-12 and receiving note RN-12 use maintenance terms from different local semantic contexts. For a maintenance intervention both notes give the time from alarm to the operator’s first response on the same clock. Only SN-12 also reports completion.

**Invalid review unit.** `These two views describe the same entity for current operations, so the team can use whichever wording is easier.`

Why it is invalid here:
- no source references are visible;
- bridge-mediated comparison is being implied without identifying an obtaining Bridge and its bounded-use claim;
- the invitation to use either wording implies substitution and authority that the comparison does not establish.

**Minimal repair.** Check where the two sources start and stop the clock. For example, does *first response* mean acknowledging the alarm in both, or beginning the intervention in one? For this example suppose the definitions and records support the same endpoints, and the reviewer has verified the following correspondence, use claim and reliance finding under F.9 and A.10. `Bridge B-12 relates the pinned local senses in SN-12 and RN-12. UC-12 concerns B-12 as its EntityOfConcern and affirms that B-12 suits comparison from SN-12 to RN-12 for operator timing here. Compare elapsed time from alarm to first response. Loss of completion time is acceptable for that question. A current A.10 reliance finding supports reliance on UC-12 for this use. Keep SN-12 for completion. This correspondence leaves substitution unproved. Check authorization and any actual review Work separately. Card BC-12 is optional.`

What the repair does:
- restores the source references and verifies `bridgeOccurrenceRef`, the bounded-use claim's `EntityOfConcern`, its use/direction/rule/loss/polarity tuple, and current A.10 reliance for that positive use, while keeping any `bridgeCardRef` optional;
- narrows the claim back to bounded comparison and leaves authorization and the occurrence of comparative-review Work to their own patterns and evidence;
- reasserts the blocked downstream claim or effect.

