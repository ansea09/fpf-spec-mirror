---
chunk_kind: "child"
pattern_id: "E.23.CAE"
pattern_title: "Capability Access and Expression Differential Probe"
section_id: "E.23.CAE:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/E.23.CAE/E.23.CAE__005_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "E.23.CAE — Capability Access and Expression Differential Probe"
  - "E.23.CAE:4 — Solution"
line_start: 145521
line_end: 145631
dependencies:
  - "A.15.7"
  - "A.15.8"
  - "A.2.2"
  - "C.11"
  - "C.36"
  - "E.10.LRN"
  - "E.23"
  - "E.23.CDI"
keywords:
---

### E.23.CAE:4 - Solution

#### E.23.CAE:4.1 - Bind the claim before probing

Name only the values that can change the probe or its later use:

1. the holder System;
2. the named Work family or current demand;
3. the capability envelope, measures, evidence, and qualification window currently relied upon;
4. the prior qualified result or reference condition;
5. the present failure or unstable expression;
6. the relevant performer and support configuration;
7. any development, rehearsal, procedure change, parameter update, model update, calibration, or other change that must be held fixed where safe;
8. what the probe must preserve for the holder and others who depend on the work, and how far the available means, applicable rules and permissions let the investigator vary the work or its setting; and
9. the receiving question that a differential observation could change.

If the holder or Work family is unclear, return to `A.2.2`. If the current demand is outside the claimed envelope, return `outsideClaimedEnvelope` and stop the loss diagnosis. If a known configuration failure fully explains the case, use `A.15.8` and stop here.

Use this compact record only when another use needs it:

```text
CapabilityAccessExpressionProbe@Use:
  holderRef:
  workFamilyOrDemand:
  claimedEnvelopeAndWindow:
  priorReferenceCondition:
  presentObservation:
  controlledChangeCondition:
  protectedConditions:
  disposition:
  strongestSurvivingRival: <leading rival and grounds, unranked, or none within the tested scope>
  unsupportedUse?: <only a materially unsupported use at issue>
  candidateRoutes:
```

Use the optional form with the observations and the alternatives still open. In `strongestSurvivingRival` report a preference only when the evidence and comparison criterion warrant one. With several outstanding possibilities give them together or point to their comparison. The form introduces no new FPF kind.

#### E.23.CAE:4.2 - Run the differential probe

1. **Check the demand against the claim.** Confirm that the current task belongs to the Work family and capability envelope being relied upon. Compare measures and qualification windows before calling a difference loss or transfer failure.
2. **Recover the relevant configuration.** Name actual or intended performers, roles, tools, records, interfaces, authority, environmental conditions, state, and other supports only where their direct rules apply. Use `A.15.8` when the question concerns one Work or WorkPlan configuration.

   Select the scale of the observation from the demand that failed. If it concerns one performer's action, a record of that action may suffice. If it concerns a joint result, ask whether all the observed actions could succeed separately while their timing, handover or use defeats the result. Compare the arrangements that differ in the relevant relation. Keep the conditions in which each observation was made.
3. **Hold development and updating fixed.** During the contrast, avoid new teaching, rehearsal, procedure rewrite, fine-tuning, parameter update, recalibration, or other development where safe and feasible. If the probe necessarily changes the holder, mark the affected distinction unresolved or narrow the claim.
4. **Return to a qualified reference condition.** Use matching observations for the diagnosis. For a fresh attempt or independent observation specified in the commission, establish who carried it out and under what conditions. When a return would distinguish live explanations or establish availability under the reference condition, and the evidence is still insufficient, safely recreate a previously successful or separately qualified condition without further development. A return such as `A → B → A` can show whether the response reappears on return to the reference setting. If the receiving question concerns independent choice in B, the preceding A attempt may itself suggest the choice. Obtain an observation of B before that reminder, or use an earlier qualified observation under the intended conditions. Reappearance supports availability under the conditions actually tested.
5. **Construct a contrast from the different consequences.** What would you expect to observe under each explanation? What, if anything, would you change next? Take a contribution one explanation requires and another can do without. Trace where its presence would first change the observable response. Try to vary its availability while preserving the other conditions. For rival explanations that both require it, look for the conditions under which each predicts it will be used. Work out what the observer could obtain under each explanation, including what the intervention itself would reveal. Which results of the probe would leave the same decision open? If both explanations permit the same outcomes, check whether they predict different rates or sequences and whether the available evidence can resolve the difference. If there is no informative contrast or the first useful difference would come too late, seek an earlier trace or [change the probe](https://fpf.tools/C.39.INV:4.3.1). A change of label need not change the effective context. When a proposed explanation uses earlier cues to select a response, compare it with a rule that uses only the present inputs you specify. Look for two possible histories ending with those same inputs for which the first explanation predicts different responses or response probabilities. The second has to predict the same response or distribution for both. Check what the performer can still observe, including any record of earlier cues. An established difference in the response laws would rule out that restriction. Two different outcomes alone need not imply different distributions. The mechanism of any dependence on the past still needs its own grounds.

   **What needs restoring?** Start from the work that has to become possible again. Trace each way of doing it to the contributions it requires together. Keep alternative ways separate. Where additional supports leave earlier ways available, find [which combinations would suffice](https://fpf.tools/B.5.RR:4.3.1) under the established rules. A support can be omitted if a sufficient combination without it remains available in time. Two omissions can each spare a different combination and jointly destroy them all. To call a support indispensable, rule out every admissible way without it.

   If restoring a support changes what the holder will notice, attempt or learn, derive the alternatives again under those conditions. A successful return with all supports restored establishes what happened with that combination. It leaves open what would have happened with fewer. Seek a further contrast only for the question still open.

   Choose among contrasts permitted by the work. Cues, their reliability, the previous decision, records, tools, authority, feedback, task order and frequency of transitions can each change a response. Preserve the opportunity to observe a choice before any cue that would supply it.
6. **Observe applicability separately.** Ask whether the relevant Method, response, routine, policy, or prior case is selected as applicable before judging execution. For a person this may involve recognition or choice; for an organization it may involve routing, role, record, or authorization; for AI or robotics it may involve task/context identification, policy routing, or function activation. These are different mechanisms occupying one observational position.

   In particular, observe what was chosen before a cue. If the cue supplies the missing operation, a later success shows what was achieved with that help available. To establish use of the operation, find what the holder did with the cue. Could another route have produced the same result? If the cue merely makes an already available relation recognizable, the contrast can support a difficulty in recognizing applicability under the original conditions. A prior observation that distinguishes these explanations may suffice. Compare what could be inferred before and after the cue, given the holder’s established preparation. If both explanations still fit and the difference matters, vary what the cue supplies only where the resulting observations could distinguish them.
7. **Separate availability, adaptation, enactment, and result.** Where the case permits, observe whether the response can be accessed or activated, whether it can be transformed for the changed demand, whether the actual performer arrangement can enact it, and whether the required result obtains. A later failure does not by itself establish an earlier one.
8. **Compare live rivals.** Retain every explanation still compatible with the observations. Ordinary cue effects, interference, envelope mismatch, configuration loss, applicability failure, access or activation failure, adaptation failure, enactment failure, and actual holder change are not synonyms.
9. **Return a disposition and candidate routes.** State what the contrast distinguishes and under which conditions. Identify the earliest established failure when the evidence gives an order. When failure depends on how several contributions fit together, describe the relation the observations support. Give the evidence, the alternatives still compatible with it and what would differ between them, any materially unsupported use at issue, and patterns or domain Methods that could receive the result. If no rival remains among those tested, state that bounded result. Do not choose a route on the strength of the disposition alone.

These steps organize observations, not a universal cognitive pipeline. A holder may implement them through simultaneous, recurrent, distributed, or structurally different processes.

#### E.23.CAE:4.3 - Qualify the disposition

| Differential disposition | Minimum useful observation | Candidate route | What the observation does not establish |
| --- | --- | --- | --- |
| `outsideClaimedEnvelope` | The current demand differs on an envelope coordinate excluded from or unsupported by the current capability claim. | Reframe the claim through `A.2.2`. For development outside the old envelope, apply a governing instruction that covers the new demand or obtain a decision on the proposed change. | Loss or forgetting inside the old envelope. |
| `configurationOrSupportUnavailable` | A required support was missing or failed when needed. A controlled contrast alone shows sensitivity. | `A.15.8` and the direct owner of the failed relation. | Changed holder capability or a human-like memory in a collective. |
| `responseAvailableUnderReferenceCondition` | The prior response or result reappears in a qualified reference condition without new development or update. | Investigate the applicability, transfer, adaptation or enactment that the receiving question depends on. Follow the applicable instruction when it settles the next action. Use steering or choice for a decision still open. | Whole-envelope capability, a particular retrieval mechanism, or sufficient transfer. |
| `applicabilitySelectionFailureSupported` | The target demand fell within the envelope. Evidence distinguishes a response already available for that demand from an operation first supplied by a prompt, and shows that applicability was missed in the original condition. | Holder-specific HCD, organization, AI/robotics, or domain inquiry; `A.15.7` or `C.11` only under their own entry conditions. | A shared recognition mechanism, unassisted use after a cue that supplied the answer, or the intervention to choose. |
| `accessOrActivationFailureSupported` | The response was available and its applicability recognised. Establish that access or activation then failed and was restored without supplying the response or selecting it for the holder. | Holder-specific access, retrieval, activation, or routing inquiry. | Erased content, a universal latent context, or a sufficient repair. |
| `contextDependentExpressionOrInterferenceSupported` | Expression changes systematically with a qualified context, cue-reliability, or transition-statistics contrast and can reappear without development. | Holder-specific explanation and development Method when separately selected. | The hidden context representation or memory architecture that caused the observation. |
| `adaptationFailureSupported` | The response is selected and available, but cannot be transformed to the changed demand while enactment supports are adequate. | Direct adaptation or domain Method inquiry. | Loss of the original response or the correct adaptation Method. |
| `enactmentFailureSupported` | The response or adapted Method is selected and available, but performer assignment, coordination, authority, body, actuator, interface, tool, or another condition prevents actual Work or its result. | `A.15.8`, performer/authority owners, and the direct domain Method. | Capability change when the necessary performer arrangement did not obtain. |
| `capabilityClaimRevisionWarranted` | Comparable evidence supports changed ability within a previously qualified part of the envelope. Address configuration and support rivals. Other parts can retain their qualification. | Reassess the `A.2.2` capability claim. For development, apply a governing instruction that covers this finding or obtain a decision where the choice remains open. | A specific human, organizational, model, or controller memory mechanism. |
| `unresolvedDifferential` | Safety, missing reference evidence, concurrent updating, coupled changes, insufficient measures, or surviving rivals prevent a safe, adequately supported distinction among the remaining explanations. | Obtain the missing evidence, use a protected test, narrow the claim, or stop. | Permission to choose the most familiar explanation. |

One case may support several dispositions, ordered where the observations support that order. Keep each observation and its limits visible. No disposition is a `ChoiceResult`, authorization, selected next Work, or performed Work.

#### E.23.CAE:4.4 - Keep recognition and assurance separate

**Recognition.** Consider a quick return probe when the practitioner hears “it worked before,” “the model forgot,” “the team knows the routine,” “the dancer can do it only in class,” or another apparent-loss phrase and distinguishing at least two live explanations matters to the requested finding or the next Work. First compare the predictions with existing evidence. Check what a return could still settle and what it might suggest to the holder (§4.2, steps 3–5).

**Assurance.** Stronger reliance needs proportionate evidence:

- a qualified reference basis rather than a nostalgic recollection or one cherry-picked success;
- commensurable measures, envelopes, configurations, and windows;
- protection against probe-induced learning, fatigue, priming, adaptation, or update;
- enough order, cue-reliability, and transition variation to address the live rival;
- replay, simulation, staged testing, or specialist assurance when live probing would be unsafe; and
- holder-specific evidence before claiming a memory mechanism, causal explanation, or actual capability change.

A cheap reversible probe can support a narrow disposition. A high-stakes capability-loss, safety, medical, employment, deployment, or public-performance decision may require a direct domain evaluation and assurance account before anyone relies on the result.

#### E.23.CAE:4.5 - Route without choosing

Keep the first result compact; one useful shape is:

> **Claim tested:** [holder, Work family, envelope, window].
>
> **Controlled contrast:** [reference, changed condition, and what was held fixed].
>
> **Observation:** [what changed under which conditions, including any order or interaction the observations establish].
>
> **Disposition:** [qualified differential result].
>
> **Surviving rival and limit:** [what remains plausible and what is not established].
>
> **Candidate routes:** [patterns or domain Methods that could receive the result].

During ongoing Work, `A.15.7` can use the disposition as current information while recovering a next action. Use `C.11` only when a current chooser and `OptionSet` already exist and comparison or another probe can change the choice. `E.23.CAE` supplies neither pattern's result. Use `E.23.CDI` when a governing instruction already selects development for this finding or the empowered participant now chooses it.

