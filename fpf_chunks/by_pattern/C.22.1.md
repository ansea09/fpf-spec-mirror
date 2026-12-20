---
chunk_kind: "parent"
pattern_id: "C.22.1"
pattern_title: "Task-family adaptation signature"
section_id: null
section_title: null
source_path: "FPF-Spec.md"
output_path: "by_pattern/C.22.1.md"
commit_sha: "ec1bd0cc4847a8e611ef8a69feb65b2bb674d0ec"
heading_path:
  - "C.22.1 — Task-family adaptation signature"
line_start: 67510
line_end: 67700
dependencies:
  - "A.15"
  - "C.19.1"
  - "C.22"
  - "C.22.1"
  - "C.24"
  - "E.10"
  - "E.16"
  - "E.23"
  - "G.11"
  - "G.5"
  - "G.9"
keywords:
  - "adaptation signature"
  - "budget-to-threshold"
  - "corridor entry"
  - "downside field"
  - "prior exposure"
  - "retention"
  - "stepping stone"
  - "task-family specialization"
  - "time-to-threshold"
  - "transfer"
---

## C.22.1 - Task-family adaptation signature

> **Status:** Stable

**Purpose.**
Compare how a holder, dyad or bounded specialist portfolio acquires usable specialization on a declared task family. An adaptation signature connects the threshold, acquisition time and cost, and prior exposure with any claimed transfer, retention, downside or entry into a new solution corridor. An explicit account in ordinary prose is sufficient when these distinctions and their grounds are recoverable; a shared record can support later selector or parity use.

**Keywords.** adaptation signature; task-family specialization; time-to-threshold; budget-to-threshold; prior exposure; corridor entry; stepping stone; transfer; retention; downside field.

### C.22.1:1 - Problem frame

Two teams reach the same score. Which could change the search if the customer changed the order? Use §7.1 when the successor must do that work. Section 9 shows how to distinguish the cost to the first observed pass from a change in what the team can do.

### C.22.1:2 - Problem

A comparison of specialization acquisition needs a common task family and work target, with enough acquisition history to distinguish equal final scores reached under different conditions.

### C.22.1:3 - Use this when

- you need to know what the holder or dyad learned to do, how soon and with whose help
- comparison must account for the work-measure threshold target, prior exposure, adaptation budget, transfer field, and reuse window
- movement into a new solution corridor or stepping-stone family is part of the novelty claim

### C.22.1:4 - What goes wrong if missed

Without a common threshold and cost history, prior exposure or a change of tools can look like faster learning. An unfamiliar solution, human or otherwise, may be novel or simply absent from the comparison.

### C.22.1:5 - What this buys

Compare speed and cost on one task family. G.5 and G.9 can use that comparison and the evidence for a new line of solutions or a stepping stone.

### C.22.1:6 - Forces

| Force | Tension |
| :--- | :--- |
| Threshold crossing vs final score | A static outcome can look similar even when one system specialized much faster or more cheaply than another. |
| Local novelty vs reproducible evidence | Corridor-entry claims matter, but they are easy to overstate when no baseline or entry evidence is published. |
| Task anchor vs adaptation-signature question | Task typing fixes what is being acquired; selector and parity rules govern subsequent comparisons. |
| Reuse upside vs specialization cost | Transfer, retention, and downside matter to the same claim even when the first threshold crossing looks impressive. |

### C.22.1:7 - Solution — one adaptation signature over the `C.22` anchor

- Start with the work. What must the holder produce, which decisions belong to them and what help may others give? Set a threshold that distinguishes doing that work. Delivery can settle a product order. For method construction look for choices about operations and how they work together. Which variations does the evidence cover?
- Bind the signature to the `TaskFamilyRef` or `TaskSignature` and work target. Name the holder, tools, references and help. During practice and again during assessment, who performed the decisive operation and what help did they actually receive? A joint performance can establish what the participants can do together. For one participant, use evidence of their work under the intended conditions. Reuse an existing account where it suffices.
- The signature should expose at least:
  - `thresholdTarget`
  - `timeToThreshold`
  - `budgetToThreshold`
  - `postThresholdEfficiency?`
  - `priorExposureDeclaration`
  - `transferTarget?`
  - `transferGain?`
  - `retentionWindow?`
  - `downsideEffect?`
  - `corridorEntryBaseline?`
  - `corridorEntryEvidence?`
  - `steppingStoneEvidence?`
- Anchor these fields to the same work target and work-measure threshold semantics declared by `C.22`. State the time origin, budget boundary and threshold-observation rule. If the threshold was not reached or the available history cannot establish its first crossing, say so and retain the observed limit; do not invent a crossing time or cost.
- Use these field meanings when passing the comparison to G.5 or G.9. C.22 supplies the task description.

#### C.22.1:7.1 - Can one preparation cover all the changes?

The supplier still gets the right answer. What could the customer change after preparation that would require the successor to do some of the design? Find the first choice that would have to change. Who made it, on what grounds, and where did it take effect? A supplier may have built a restriction into generation, checked proposals later, or done both. Replaying the winner leaves those possibilities open.

**What choice has to return?** Suppose a restriction is lifted. If any satisfactory answer will do, try the old generator first. You can test whether the successor notices that the old method suffices. To force a change, find a permitted task on which every answer it can produce fails. Give the reason each fails. An unsuccessful search alone leaves that question open.

If the successor must be able to choose a previously excluded way, **keep an old answer working** where possible. Can the successor also build the newly permitted alternative? Try to obtain it without having the supplier pick it. If a choice is missing, find where it disappeared (§9, [C.40:4.2](https://fpf.tools/C.40:4.2)). When testing recognition, keep your diagnosis out of the task.

**Who recognized the need to change?** Give the successor the new commission with the help promised for the job. If the successor must spot the restriction, keep their first attempt before pointing it out or suggesting a replacement. Follow a newly possible proposal from its construction through evaluation to use. Who located the exclusion? What had to change in generation, evaluation or both? Who made and justified each change? If the supplier did a necessary part, check access and authority before prescribing training. Would securing the service meet the promise? Would teaching the operation? To choose what to supply and which groups to teach, see [C.39.SMS §4.6.1](https://fpf.tools/C.39.SMS:4.6.1). After teaching, try a different change without the temporary cue. If the filter hides future reasons to revise it, arrange another way for the successor to find out ([B.4:4.4](https://fpf.tools/B.4:4.4)).

**What had to be ready beforehand?** If the customer may later choose any one of several changes, find one affordable preparation covering the whole offer. Can the same holder handle every allowed choice, however that preparation turns out? Work back from the first move that must differ. What must the holder know, have, learn or obtain by then? Can they start before they know which job is theirs? Where demands still look alike, find a common move that allows every required continuation. Check each later choice all the way to completion. Base each move on the distinctions the holder can make then, including what they can tell about the outcome of preparation ([C.39:4.3.4](https://fpf.tools/C.39:4.3.4)). If that fails, what would earlier notice, another generator or an assured service let you offer? Which decisions would the holder still make?

**Can I combine the earlier successes?** Follow the same holder from the same preparation. For each change, go back to the point in the earlier attempt where that choice was made. Did a service know the order and select the preparation? Did the holder see the solution? If so, what shows they could make that choice when it falls to them? For each operation you carry over, establish why its inputs, means and effect would still be available. At the first gap, look for a record of the missing choice, derive a way to make it or arrange a trial that leaves it open.

To test one step, restore the state just before it. To test what one preparation makes possible, start each trial from that preparation, before the task is revealed to anyone who could tailor the setup. To test the choice of preparation itself, start before that choice. For a program you may be able to restore the same prepared version, data and settings. What covers the other possible outcomes of preparation? One trial may teach the next. If you cannot restore the starting conditions, report what the sequence shows and leave untried first choices open.

With separate pass totals for the same holders, [C.2.2:4.3.1](https://fpf.tools/C.2.2:4.3.1) bounds how many met the criterion. If every change is required, count only holders passing all tests. A change nobody tested remains open unless another argument covers it. Even a full set of passes records performances under their test conditions. A guarantee for future work needs grounds covering the relevant variation (C.23:4.3).

### C.22.1:8 - Corridor, transfer, and durability discipline

- If the adaptation claim depends on entering a new solution corridor, publish the `corridorEntryBaseline` first: the prior repertoire, baseline set, or comparison family relative to which corridor entry is being claimed.
- State `corridorEntryEvidence` that supports the claimed difference from that baseline, such as a reproducible solution class, a stable descriptor shift or a supported stepping-stone sequence. Name what distinguishes the corridor; an unfamiliar sample alone does not establish entry.
- If a stepping stone mattered, publish the stepping-stone evidence as part of the adaptation signature.
- Corridor or stepping-stone notes do not replace the work-measure threshold account; they explain why the adaptation path matters, not whether the threshold was reached.
- A fast threshold result is not yet enough to claim durable specialization.
- For transfer, identify the target task family, baseline and observed change there. To attribute that change to the earlier practice, give grounds that distinguish its effect from repeat testing, practice on the target or changed assistance when those explanations are plausible (C.28). State how far the evidence reaches across the target family.
- For retention, report when and under what support conditions performance was demonstrated again. Use a comparable criterion over the stated delay. An unobserved interval can remain open.
- If specialization harms neighboring task families, narrows reusable competence, or creates de-specialization cost, publish that in `downsideEffect?`.
- If post-threshold performance matters to later exploitation, publish `postThresholdEfficiency?` to show performance after threshold crossing.

### C.22.1:9 - Worked moment

**Changing the search itself.** Suppose a customer chooses a pair of materials. Exactly one material in stock is bad. Any material could be bad on any order. The customer sends one reliable message determined solely by the pair. Before choosing the test the technician knows only the agreed procedure, the list of possible orders and that message. The technician can then reliably test a separate sample of one material. The customer discloses the pair after the test. Knowing the pair, test and result, the technician must supply a good member of the pair.

To guarantee this, the test must concern a member of the pair. If a material outside the pair tests good, either member could be bad. With a member of the pair, supply it if good and the other if bad. All pairs sharing a message must therefore have a material in common.

For orders AB, AC and BC the early reply can be yes or no. Ask whether the pair contains A. Test A if it does and B otherwise. A service that generates only yes-or-no questions can find this solution.

**Now allow three replies.** The old question still works. Suppose the technician wants to test A for AB, C for AC and B for BC. Can the successor design the question? Before the pair is disclosed, each reply must lead to one test. Two replies cannot select three different tests.

Work backwards. Choose a member to test for each pair. Group the pairs by the test chosen and send its name. This generates every deterministic test assignment possible here, up to how the replies are worded. The minimum number of replies for an assignment equals the number of distinct tests it uses. If the generator can propose only yes-or-no questions, change how it forms questions or use another generator. An evaluator that still rejects three replies must change too.

**When must even the old solution change?** Return to supplying any good member of the pair. The technician is free to choose the tests again. Add DE. Keeping the three assignments just requested would require a fourth reply. The three original pairs share no material, so they need at least two tests to choose from. DE needs a third. The customer can send the first member of the list A, B, D that belongs to the pair. The technician still makes one test. Can they receive all three replies and perform the indicated test?

**Could the same technician cover all four orders?** Suppose each material requires its own test fixture. In earlier trials the supplier knew the order and fitted two fixtures, including the one needed for that order. The technician succeeded every time. Now suppose the fixtures must be fixed in place before anyone knows the order. Two cannot suffice, even with the right question. Fit A, B and D if the bench permits it. Otherwise try changing the terms. Could the technician obtain and fit the indicated fixture after the message in time for the test?

**Which restriction matters?** Change what the customer can report in the four-order problem. Suppose the customer knows which material is bad and can say whether the first member of the pair in alphabetical order is good. One bit now suffices. Once the pair is disclosed, supply the first member if the answer was yes and the other otherwise. This works even without the test result.

**Whose choices must the code allow?** Return to messages determined by the pair alone. One specialist per pair chooses either test independently. Agree on the code **after** seeing their choices, before the order. Count distinct tests for that design. How many replies suffice for **every** design? Mark both materials in each pair’s row ([C.39.SMS §4.6.1](https://fpf.tools/C.39.SMS:4.6.1)). For AB, AC, BC and DE four replies naming the tests suffice. A, C, B, D require four.

**Keep every mark.** Now a lead sets one strict ranking. Everyone picks the higher member. A, C, B would put A above B above C above A.

How many replies cover **all rankings** if we can adapt the code to each? In any finite list join materials paired together. In each connected component the lowest never wins. Rank any one lowest there, then repeatedly add a neighbour of those ranked, above them. Every addition wins a pair. Subtract the number of components from the number of materials. Here ABC and DE give three replies. Under either rule, fixing **fixtures** before anyone chooses still takes all five. Each could win.

**Back to the acquisition claim.** Supplying the assignment of a test to each pair would test use of instructions. If the successor must invent it, preserve the first attempt before suggesting how to group the orders. Did they change the proposals, the evaluation or both? What could they do before preparation with comparable help?

**Comparing costs of adaptation.** In a different example, two research setups, A and B, adapt to the same catalyst-search family. The declared threshold is at least 80 accepted predictions out of the same 100 held-out cases under a fixed validation rule. Both start with the same training corpus and no prior exposure to those held-out cases. Time starts when adaptation begins; the budget counts all adaptation and evaluation calls. The rule checks threshold attainment at the end of each round.

A first passes a scheduled check after 2 hours and 120 calls, B after 6 hours and 480 calls. Both finish at 85/100. The histories show what each setup spent by its first observed pass. The records alone give neither the least cost nor a budget that guarantees another pass. Suppose the supplier chose the starting configuration for A to suit this task. Could A reach the threshold in 120 calls without that help? Start before that choice and count the calls needed to make it as well. Apply the same budget boundary to B before comparing them. To conclude that either acquired the capability during adaptation, establish how it performed beforehand under comparable conditions. A failed check followed by a pass brackets the observed change at the declared checkpoints.

Now test both setups on an adjacent family, using the same 100 cases from that family before and after adaptation. A goes from 60 passes to 70. Between 10 and 40 cases now pass that previously failed. At least ten are needed for the gain, and only forty previously failed. Both limits are possible from these totals alone. Keep all sixty previous passes or only thirty. B stays at 60, consistent with gaining and losing as many as forty. To find which cases changed, match the individual results ([C.2.2:4.3](https://fpf.tools/C.2.2:4.3)). To assess what caused the change, account for repeat testing, other training and assistance (§8). Retention beyond the run and a repeatable new solution class remain untested.

If A’s prior exposure proves different, reopen the equal-exposure comparison. Keep the observed histories. Choosing a setup requires the selector’s rule.

### C.22.1:10 - Consequences

- Acquisition time and cost can be compared with prior exposure and any claimed post-threshold efficiency on one recoverable basis.
- Selector and parity pattern applications can consume a stable upstream adaptation signature without silently redefining its fields.
- Claimed corridor entry and known downside remain visible alongside the specialization gain.

### C.22.1:11 - Rationale

The reader needs one place where the adaptation claim stays whole. `C.22` keeps the task family and work target explicit.

`A.15` distinguishes probe plans from performed Work. A claim about a particular dated Work occurrence needs A.13 and independent A.15.1 admission; precise assignment-bound attribution additionally uses F.6. `C.24` defines call-planning `CheckpointReturn` records after an action or option is fixed; `E.16` governs budget, guard, and ledger enforcement for autonomy claims. Probe results, checkpoint records, and budget records may supply evidence for the adaptation claim.

`G.5` and `G.9` later compare several candidates or parity runs. `C.22.1` keeps the specialization story readable across those neighbouring pattern applications by connecting threshold timing to the claimed reuse, downside and corridor-entry evidence.

### C.22.1:12 - SoTA-Echoing

**Claim 1.** Two systems passing the first monthly check could have acquired the capability weeks apart. Preserve what was observed and when (§7).

**Practice source, local alignment, and adoption decision.** [FactorMiner v1 (2026-02-16)](https://arxiv.org/html/2602.14670v1), §§4.1–4.4, separates factor quality and redundancy, the effect of experience memory on screening yield, and factor-evaluation computation time. [SkillOpt v2 (2026-05-25)](https://arxiv.org/html/2605.23904v2), §§3.1, 3.4–3.5 and 4.3–4.4, changes an external skill text while holding the task-execution model fixed, selects text revisions through held-out validation, and evaluates transfer and training tokens per test-score gain. This pattern **adopts** these distinctions among the changed object, attained result, evaluation or training cost, and tested reuse.

**The shared field set is an original FPF construction.** Section 7 adapts these comparisons to one task family and work threshold. Recording the history costs extra. A final score, faster evaluation or lower cost per point gained can leave the time and cost to threshold unresolved.

Reopen the comparison if a rival protocol supports the same specialization judgement with less observation, or exposes a consequential difference that these fields cannot express.

**Claim 2.** A corridor-entry claim needs a baseline and evidence for the claimed difference.

C.17 separates novelty and diversity relative to a declared comparison basis; C.18 distinguishes generated candidates, retained archives and fronts. Here that distinction supplies a conditional question: when acquisition includes a claimed new corridor, which prior repertoire and observations establish it? The fields in §8 make that evidence recoverable without treating one unfamiliar sample as reproducible entry.

**Claim 3.** Selector and parity comparisons depend on compatible interpretations of the fields they consume.

G.5 and G.9 consume this shared field set. Their users must retain its threshold, prior-exposure and conditional reuse meanings when comparing candidates; a silent downstream redefinition would change the comparison basis.

**Evidence of acquisition.** Ask whose capability changed when a tool, external text or test protocol changed. For a claim about the holder, check which operations the holder could perform before and after under comparable support (§7.1).

| Source-bound anchor family | Source-use relation/currentness | What it disciplines in this pattern |
| --- | --- | --- |
| Novelty and search accounts | C.17 and C.18 provide the internal distinctions used above. | Corridor baseline, descriptor shift, stepping-stone evidence, and whether novelty is reproducible rather than one unfamiliar sample. |
| Agentic adaptation studies | FactorMiner v1 and SkillOpt v2: versioned preprints, used for the bounded comparisons above. | FactorMiner distinguishes factor quality, memory-guided yield, and evaluation cost; SkillOpt distinguishes text revision, validation, transfer, and training cost. The common acquisition field set is constructed in §§7–11. |
| Transfer / retention evaluation | The applying comparison must name its observations, task family and evaluation conditions. | Transfer target, retention window, downside and reuse evidence remain separate from first threshold attainment. |
### C.22.1:13 - Relations

**C.27.** For a trend alone use Dyn1. For a claim that a holder, dyad, team, bounded specialist portfolio or agent learns faster, specify the family and compare threshold histories (§7). Durability, transfer, downside and corridor entry need their own evidence (§8). Use C.24 for planning calls once the action or option is fixed.

**Builds on:** `C.22` TaskSignature anchoring, `C.19.1` `BLP` compatibility, `A.15` system-role-kind and assignment, Method, WorkPlan, and Work-occurrence separation, `C.24` call planning and `CheckpointReturn` semantics after the action or option is fixed, `E.16` budget enforcement.

**Coordinates with:** `G.5` selector specialization profiles, `G.9` adaptation parity, `G.11` later telemetry/refresh reuse.

**Coordinates with:** `E.23` when repeated object improvement includes a claim of durable task-family specialization. C.22.1 supplies the adaptation account for that claim; E.23 governs the improvement loop.

**Constrained by:** `E.10` lexical discipline.

### C.22.1:14 - Not this pattern when

- the claim only needs to name the task family and work-measure threshold target, with no adaptation-speed or transfer claim; ordinary `C.22` anchoring is enough
- the question under repair is already selector or parity law across candidate selected sets; that belongs to `G.5 / G.9`
- the threshold or prior-exposure basis cannot yet be established: retain a narrower observation or an unresolved adaptation claim. Missing corridor evidence leaves that corridor claim unresolved; it need not prevent a separately supported threshold account

### C.22.1:15 - Conformance checklist

- `CC-C22.1-1` An adaptation signature **SHALL** bind to one declared `TaskFamily` or `TaskSignature`, one work target, and one work-measure threshold target.
- `CC-C22.1-2` An adaptation signature **SHALL** report prior exposure and the observed time and budget to threshold, or the supported limits on each. Distinguish a known crossing, a threshold met by the check with the first crossing undetermined, and a threshold known to have remained unmet. If the observations establish none of these, report what remains unknown.
- `CC-C22.1-3` Any declared transfer, retention, post-threshold-efficiency, downside, corridor-entry, or stepping-stone claim **SHALL** identify what is claimed and for which target. Give the grounds for that claim under §8, including the baseline or observation window when the claim depends on it.
- `CC-C22.1-4` This pattern may refine specialization timing and reuse claims over the declared `C.22` anchor, but it **SHALL NOT** redefine acceptance-gate thresholds, task-family attachment, or selector/parity law governed by another FPF pattern.
- `CC-C22.1-5` Downstream selector/parity pattern applications **SHALL** cite or consume the same published adaptation-signature field set rather than silently redefining threshold, prior-exposure, transfer, retention, downside, or corridor-entry terms.

### C.22.1:End

