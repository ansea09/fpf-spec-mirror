---
chunk_kind: "child"
pattern_id: "E.17.ID.CR"
pattern_title: "Compare Sources Within a Shared Review Frame (ComparativeReviewUnit)"
section_id: "E.17.ID.CR:5"
section_title: "Archetypal grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/E.17.ID.CR/E.17.ID.CR__006_archetypal-grounding.md"
commit_sha: "67094a75d46fb290a7b23d79f1748c6966346309"
heading_path:
  - "E.17.ID.CR — Compare Sources Within a Shared Review Frame (ComparativeReviewUnit)"
  - "E.17.ID.CR:5 — Archetypal grounding"
line_start: 117034
line_end: 117253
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
  - "E.14"
  - "E.17.AUD.LHR"
  - "E.17.AUD.OOTD"
  - "E.17.EFP"
  - "F.9"
  - "F.9.1"
keywords:
---

### E.17.ID.CR:5 - Archetypal grounding

**Worked-slice note.** The system case, episteme case and worked boundary examples cover different situations. Choose the example that fits the case; their order does not prescribe a progression.
They show different bounded outcomes for the same governing pattern: some comparisons stay small and stop, some also need a neighboring pattern, and others reopen or need another governing pattern when new observations from outside the review, environmental changes or downstream constraints change what the comparison can support.

Make the ordinary minimum recoverable for the current comparison unit; if the boundary trigger fires, stop here or apply the governing pattern for the crossed claim.

#### E.17.ID.CR:5.1 - One comparison unit

`ComparativeReviewUnit` applies when a team prepares one stated, bounded comparison over source epistemes or source publications with already declared references, while any stronger crossed claim remains outside until the governing pattern for that claim is named.
Keep the unit small enough for a reviewer to recover the shared review frame, the same `EntityOfConcernRef` when the compared sources describe the same entity, the declared comparison criterion, the blocked downstream claim or effect, and the boundary trigger that would end interpretation.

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

**Source slice.** Two pinned renderings draw on the same records of episode S-17. The `SourceLinkedExplanationReconstruction` on the `TechCard` gives the recorded effort for two recovery actions: one operator spent four minutes on isolation, a second spent six on restoration. The comparison sheet records that the isolation check finished before restoration began. The reviewer needs the combined operator effort on the two actions and their recorded order.

**Comparative review unit.** `The TechCard gives ten operator-minutes across these two actions. The sheet establishes that isolation preceded restoration.`

**Why this stays here.**
- the base-case governing patterns remain identifiable;
- the comparative lift is explicit and bounded to one reviewer task;
- explanation-face governance and same-entity transform discipline remain with their neighboring patterns;
- explanatory questions, action selection, and authority-bearing use remain governed by their respective neighboring patterns.

#### E.17.ID.CR:5.4 - Worked boundary examples

##### E.17.ID.CR:5.4.1 - Lower-boundary stance-note case

**Stance-note unit.** `F.9 already records an obtaining Bridge and a bounded-use claim for reading the local maintenance-pressure term alongside the partner continuity term. This separate note says that, for that use, the relation is best read as asymmetry-explicating rather than substitution-friendly.`

Why it stays under `F.9.1`:

- the Bridge and bounded-use claim already exist;
- the note only makes the claim easier to read; and
- no bounded comparative lift beyond that stance note is added.

##### E.17.ID.CR:5.4.2 - Mixed primary-pattern composition with `A.6.3.RT`

**Base-case rendering.** A same-entity comparison sheet retabulates one pinned incident note into columns for trigger, pressure, and recovery.

**Comparative review unit.** `In the retabulated view, the recovery column makes the operator-induced asymmetry easier to inspect than the trigger column, but the table is not treated as establishing a new causal hierarchy.`

Why the case uses both patterns:
- `A.6.3.RT` still governs the base representation shift;
- bounded comparison is secondary and adds only the bounded contrast;
- most restrictive forbidden-use constraint wins, so no new ontology or gate claim is licensed.

##### E.17.ID.CR:5.4.3 - Mixed primary-pattern composition with `E.17.EFP`

**Base-case rendering.** A `TechCard`-face explanation rendering is already classified as `SourceLinkedExplanationReconstruction` and publishes a bounded connective policy.

**Comparative review unit.** `For maintenance reviewers, this rendering foregrounds the difference between operator load and throughput pressure more than the original prose, but it is not treated as a design-level recommendation.`

Why the case uses both patterns:
- `E.17.EFP` still governs explanation class and face bounded use;
- bounded comparison adds only bounded comparative use for one reviewer task;
- `E.17.EFP` still governs explanation-face use; any authority-bearing use must name its governing pattern.

##### E.17.ID.CR:5.4.4 - Guided review aid with bounded interaction mode

**Source slice.** A reviewer UI presents two pinned source notes side by side for the same described operational episode.

**Guided comparative review unit.** `Question: which note foregrounds variance introduced by operator timing rather than environmental drift? Bounded comparative use: bounded comparative triage only. Misuse risk: do not treat this aid as action selection or release guidance.`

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

**Comparative review unit.** For the repeat-request question, the reviewer can cite the bulletin’s test. For recovery of those three records, the checklist supplies an observation. If the agreement includes other record formats, check which of those the earlier release can read.



##### E.17.ID.CR:5.4.6.a - Research-review comparison case

**Source slice.** A researcher is preparing a replication of a study of musicians’ timing. Two syntheses discuss the same takes by the same players. The first reports a pooled spread in entry times and says its analysis did not separate differences between players from differences between takes by one player. The second gives the starting cue, tempo and rule for locating the first note on the common recording.

**Comparative review unit.** The researcher can use the first figure for the spread across all entries and the second synthesis to locate entries in the new takes. To estimate how much the players differ from one another, keep the repeated takes grouped by player so that variation within one player can be estimated separately.



##### E.17.ID.CR:5.4.6.b - Program and cultural-review comparison case

**Source slice.** Partners of a four-concert series want to know how many returning residents opened the invitation on opening night. Both briefs cover the same 60 enrolled residents. The attendance brief records that 24 attended at least two concerts. The publicity brief records that 48 opened the invitation. The briefs give group totals only.

**Comparative review unit.** At most 12 residents left the invitation unopened. Even if all 12 returned for another concert, at least 12 of the 24 returning residents opened it. As many as 24 could have opened it. The partners can already report that at least half of the returning group opened the invitation. An exact count would require matching the two groups.



##### E.17.ID.CR:5.4.6.c - Exogenous-change stop-and-reopen case

**Source slice.** An internal release-review comparison sheet already compares one control checklist and one vendor bulletin for the same declared release candidate and the same control scope.
Mid-review, an external incident bulletin arrives and changes the rollback assumptions governing use of that same candidate.

**Initial comparative review unit.** The pinned vendor bulletin foregrounds protocol conformance over rollback evidence. The pinned internal checklist gives rollback evidence greater prominence. The contrast helps a reviewer see what each account covers. A release decision requires its own applicable grounds.

**Working-boundary follow-through.** The new incident bulletin does not change what the two pinned texts foreground. Their contrast still answers the commissioned comparison. It can no longer establish whether an assumption about current rollback capability holds.

**What the new bulletin changes.**
- Retain the comparison of the two texts for its declared purpose.
- Reconsider any pending downstream judgement that relies on the changed rollback assumption. The bulletin may supply the answer to the existing question or leave further grounds to obtain.
- Make a new comparison when the commission now concerns other sources, another criterion or an answer the first comparison cannot supply. If a release decision is entrusted to another party, report the comparison and the affected grounds to the intended recipient.

##### E.17.ID.CR:5.4.6.d - Lighter comparison note with source-return discipline

**Source episteme and source publication set.** A release team already has the full internal rollback worksheet, vendor bulletin, and incident-note bundle for one release candidate. A short comparison note is then prepared for the daily review stand-up.

**Comparative review unit.** `For today's review, the vendor bulletin foregrounds protocol conformance more than rollback evidence, while the internal rollback worksheet foregrounds rollback evidence more than protocol conformance; this short note is only a review aid over the same release candidate, and the full source episteme or source publication set remains primary for any bridge, release, coarsening, or work or reliance claim.`

Why it still stays here:
- the comparison unit is still one bounded comparative review unit, not a replacement for the source episteme or source publication set;
- the note remains source-pinned through the already available source episteme or source publication set, and bridge, gate, or work or reliance use remains with the governing pattern for that claim;
- any attempt to treat the short note as enough for equivalence, release approval, execution claim or effect, or a reduced-use source substitute requires source-bearing return, `A.6.3.CSC Controlled Semantic Coarsening`, or another neighboring pattern.

##### E.17.ID.CR:5.4.6.e - Functional versus constructive-description comparison

**Source slice.** A functional description of a pumping skid specifies filtered flow to the outlet while either cartridge is being cleaned. The construction description lists two installed filter housings and their isolation valves. It gives no pipe connections.

**Comparative review unit.** For the maintenance review, take the required cleaning duty from the first document and the identities of the installed filters and valves from the second. Can the operator isolate one housing while water still flows through the other to the outlet? Trace the permitted valve settings and connected pipework on the applicable installation. Two filters in the equipment list are compatible with several connections. The review note can identify the missing flow path for the designer to establish.

Why it stays here:
- both source publications keep source references and remain inspectable;
- the same pumping skid remains the `EntityOfConcernRef`;
- the bounded comparative lift is the function-versus-construction contrast for one review task;
- module equivalence, work occurrence, evidence, and gate claims remain blocked downstream uses.

##### E.17.ID.CR:5.4.6.f - Method-option comparison without method choice

**Source slice.** The reviewer has two descriptions for the same bore-finishing task. M-1 quotes a setup cost of EUR 60 per lot. M-2 specifies a final measurement with a justified error bound of ±0.02 mm under the stated conditions. M-1 gives no final measurement rule and M-2 gives no setup price.

**Comparative review unit.** To quote the setup cost, the estimator can use M-1’s figure for its stated lot. To check the dimensional requirement of 10.00 ±0.05 mm, the inspector can use M-2’s rule under its stated conditions. A reading of 10.00 mm then places the diameter in [9.98, 10.02] mm, wholly within tolerance. For a choice based on both cost and inspection, obtain M-2’s setup price and M-1’s way of establishing the finished diameter.

Why it stays here:
- the reviewed source epistemes are pinned;
- the comparison criterion is explicit;
- no selected-method, work-plan, performed-work, evidence, or engineering-justification claim is added;
- if the team chooses a method or prepares a work plan, record the selected method as project `U.Method`, record the work plan as `U.WorkPlan` under `A.15.2`, and use `A.15.1` only when a dated `U.Work` occurrence is the governed occurrence claim.

**Nearest neighboring-work examples.** Use the next four cases to recognize prompt pressure, same-entity viewing, ontology shift, and gate or authority misuse when the boundary rows near the beginning point beyond the comparison.

##### E.17.ID.CR:5.4.7 - Upper-boundary prompt-bearing case

**Prompt-bearing review unit.** "This contrast raises the question whether both systems are being constrained by the same hidden gating variable, so we normally publish a U.AbductivePrompt around that shared control possibility."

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

Why `ComparativeReviewUnit` no longer governs:
- the case is now asking for a same-referent interpretation with continuity-witness demand or retargeted-EntityOfConcernRef interpretation;
- continuity witnesses would now be needed;
- bounded comparative interpretation is no longer enough, so the case applies `OntologicalReframing`.

##### E.17.ID.CR:5.4.10 - Authority and gate misuse anti-case

**Authority-pressuring review unit.** `Because this comparison consistently foregrounds the safer operating condition, reviewers can use the review unit as a release gate and do not need the underlying source episteme or source publication during triage.`

Why `ComparativeReviewUnit` no longer governs:
- the review unit is being overread as gate-facing authority;
- the bounded comparison has become a substitute for the source episteme or source publication;
- the release-gate claim is governed by `A.21` and the applicable release policy; use `A.20` only for an internal-constraint check that meets its transformation-flow conditions.

##### E.17.ID.CR:5.4.11 - Invalid publication and repair example

**Source slice.** Source note SN-12 and receiving note RN-12 use maintenance terms from different local semantic contexts.

**Invalid review unit.** `These two views describe the same entity for current operations, so the team can use whichever wording is easier.`

Why it is invalid here:
- no source references are visible;
- bridge-mediated comparison is being implied without identifying an obtaining Bridge and its bounded-use claim;
- the invitation to use either wording implies substitution and authority that the comparison does not establish.

**Minimal repair.** `Under Bridge B-12 between the local senses pinned by SN-12 and RN-12, bounded-use claim UC-12 has B-12 as its EntityOfConcern and says, with affirmative polarity, that the SN-12-to-RN-12 direction is suitable for comparing only the operator-timing concern in this review task; the remaining source distinctions are tolerated loss, not substitution. A current A.10 result supports relying on UC-12 for that use. Both notes foreground the concern, but they are not substitution-equivalent and the source episteme or source publication set remains primary. The pattern for the proposed review decides authorization, and evidence of the review Work says whether it occurred. Card BC-12 may be cited when that optional package is useful.`

What the repair does:
- restores the source references and verifies `bridgeOccurrenceRef`, the bounded-use claim's `EntityOfConcern`, its use/direction/rule/loss/polarity tuple, and current A.10 reliance for that positive use, while keeping any `bridgeCardRef` optional;
- narrows the claim back to bounded comparison and leaves authorization and the occurrence of comparative-review Work to their own patterns and evidence;
- reasserts the blocked downstream claim or effect.

