---
chunk_kind: "child"
pattern_id: "C.19.2"
pattern_title: "Use-Bounded Apparatus Application"
section_id: "C.19.2:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.19.2/C.19.2__006_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.19.2 — Use-Bounded Apparatus Application"
  - "C.19.2:4 — Solution"
line_start: 71285
line_end: 71350
dependencies:
  - "A.15.1"
  - "A.15.2"
  - "A.7.1"
  - "C.11"
  - "C.18"
  - "C.19"
  - "C.19.1"
  - "C.22.1"
  - "C.31.ASAP"
  - "C.39"
  - "C.40"
  - "E.23"
keywords:
  - "configuration or adaptation work"
  - "declared result and guarantee"
  - "one selected apparatus"
  - "reuse horizon"
  - "setup cost"
  - "use-bounded apparatus application"
---

### C.19.2:4 - Solution

#### C.19.2:4.1 - Identify the use, apparatus, method, performer and result

Before choosing how to proceed, identify what the application involves.

1. **Declared use:** the practical question, direct result kind, claimed guarantee, non-negotiable constraints, and horizon.
2. **Selected or candidate direct-kind object:** the method description, model, ontology module, formal technique, or other governed object being considered.
3. **Application guidance and Method:** use this pattern’s instructions to guide the application. When identifying a particular Method, apply A.3.1. Treat a claim-bearing episteme as its `U.MethodDescription` only when A.3.2 establishes that the already admitted Method is its EntityOfConcern and it makes substantive claims about that way of doing. Using the guidance does not itself require that classification.
4. **Performer and work:** when a claim identifies particular dated configuration or application `U.Work`, recover the admitted performing `U.System` through A.13 and independently admit the Work under A.15.1, including its enacted Method under A.3.1. Add F.6 afterward only when the present use needs precise assignment-bound attribution. In a short account, expose assignment identity, species, participants, or attribution detail only when the use relies on them, attribution is ambiguous, or source wording must be repaired.
5. **Problem-facing result:** the domain, engineering, assurance, architecture, or other subject-pattern result inspected after the work.

Who used the instructions? Who did the work? The same agent can do both. If the work was shared, establish what each participant did and how the contributions combined.

#### C.19.2:4.2 - Select the application branch

**One current apparatus.** For a selected model, tool or technique, identify the method of applying it. Identify its operations, the inputs and settings it accepts, the result it supplies and the guarantee it supports. No `OptionSet` or `ChoiceResult` is needed for this path.

**Decide what earlier work can supply.** Identify the result needed now. For a conclusion, trace it back to the quantities, observations or assumptions that support it. Which of them could have changed since the earlier application? Use the method to determine how the change could affect the conclusion. For a decision at a threshold, for example, current bounds may place all the values on the same side of the threshold even when the earlier estimate is out of date. That can settle the decision. A request for a new estimate would still call for a value with the stated precision.

When only part of the result is known, vary what the evidence leaves open. For example, try changing who approved a record while keeping its submitter fixed (§5). If incompatible answers still fit, changing the display cannot settle the question. Trace the difference to the input, assumption or act it depends on. Look for evidence or a timely observation that distinguishes the cases at the available precision (C.16.IR §4). To guarantee an exact answer, check that the available evidence together separates all cases requiring different answers. To guarantee a usable response, find one acceptable response for each entire group the recipient still cannot distinguish. Pairwise agreement can fall short. If the required distinction is already recorded, expose it through the existing apparatus. Show how to recover it from what reaches the recipient in time and how to use it in the next step, given their preparation and available help. For a claim about that recipient’s actual performance see §4.4, step 8.

**Check what was commissioned.** An agreement can specify a result, an operation or both. An independent repeat, for example, can supply evidence about reproducibility. Use the earlier result for comparison and perform the repeat as agreed. Where a different procedure would serve the purpose, check whether the terms allow it and who can agree to a change (A.11.OP §4.4).

**Candidate generation or reframing.** If no current candidate suffices, trace the intended use to the first operation you cannot perform. Work back from its required effect to what the available means can produce ([C.39.INV §§4.1–4.3](https://fpf.tools/C.39.INV:4.1)). Use `C.40` to vary usable material and examine the difference. Use `C.18` when generation-account or archive/front claims are needed. The declared use and eligibility basis can guide that work.

**Local choice.** Only when two or more already-available eligible alternatives, or another genuine local-choice question over a live set, are current, use `C.11` for `OptionSet`, `ChoiceRule`, probing, and `ChoiceResult`.

**Post-choice enactment.** For a singular selected direct-kind object, use `A.15.2` to plan its application when a plan is needed and `A.15.1` for the dated application Work. `C.24` is the pattern for sequencing, budgeting, checkpointing, and replanning when the action is fixed and tool or service calls must be planned.

#### C.19.2:4.3 - Admit candidates by one use-bounded predicate

`UseBoundedApparatusCandidateEligibilityPredicate@Context` is a local eligibility predicate, not a U-kind, relation kind, or candidate-generation method. A candidate is eligible only when it has a credible adaptation path to the same declared use, direct result kind, claimed guarantee, scope and horizon, and non-negotiable constraints. A candidate that cannot meet one of those values stays outside the current option set rather than becoming a “weaker” member of it.

When a participant questions an existing or proposed guarantee or a restriction on how to obtain it, identify who relies on it and what could go wrong without it. Use `C.11.DUA` to appraise its contribution, burden and current force. Evaluate candidates under the terms in effect for this use. You can estimate the effect of a proposed change now. Use the revised terms for actual selection once the governing parties or authority put them into effect.

**When does repeated use repay the setup?** Compare eligible ways of supplying the same results. Starting at the present decision, include any switching work in the setup still needed on each path. From the setup effort with the change subtract the setup effort without it. Call the difference `F`. Count the work of everyone affected, shared work once. For each further use subtract the effort with the change from that without it. The sum of these savings less `F` is the net effort saved in the chosen horizon. Compare other consequences separately. Can you afford the initial effort when it falls due?

For `F > 0` and constant saving `s > 0` per use, the first number of uses covering the extra effort is the least integer at least `F/s`, since `n` uses save `n × s`. Equality recovers the investment. With no positive saving, repetition cannot recover a positive setup cost. For an expected-effort decision with fixed `F`, fixed `s` and the same uncertain number of uses on either path, the expected saving is `s` times the expected count less `F`. If the change affects demand, learning, maintenance or which work is completed, compare the whole continuations (C.11.CRC). To reconsider after setup, start again with what remains to be done and what the current configuration now makes possible (C.42).

Use the comparison directly if that is all the recipient needs. Apply `C.11` for a local choice (§4.2). If the evidence or the holder’s priorities leave a requested choice open, return the supported comparison, the outstanding question and who can settle it. A completed `ChoiceResult` has one of four forms:

- `choose now` names the selected option or a set the task accepts, distinguishing a tie, incomparability and uncertainty about either.
- `reject current set` gives the reason each option fails. If work continues, identify the next question (C.11 §4.2.4).
- `probe again` identifies a feasible inquiry within budget, what it could settle and why the gain warrants its cost, risk and delay under the applicable rule (C.11 §4.2.2).
- `reroute` applies when the comparison shows that the choice as framed no longer answers the question the work requires. Give the new question, the result needed, how to obtain it, which grounds still apply and when to reconsider. Keep a settled decision if only its implementation remains. If the comparison could not start, identify what was missing (C.11 §4.4).

These four dispositions cover the current `C.11` results. “Configure the rich basis”, “adapt again” and “use a lighter method” describe options or plans. When several ways remain, establish which one to use before relying on a particular application.

#### C.19.2:4.4 - Perform the bounded application

1. State the practical use, direct result kind, claimed guarantee, constraints, horizon, and current apparatus state.
2. For an already selected apparatus, check its configuration and conditions of use (§4.2). Under `A.3.1`, determine whether the original Method admits the proposed inputs, parameters, operations, required participants, result and acceptance conditions. If a defining condition changes, identify the revised way of doing the work or state what remains unresolved. Use the subject method to establish what guarantee the revised procedure supports. For a missing candidate use §4.2.
3. When alternatives are current, identify them by their direct kinds and apply the shared eligibility predicate.
4. For each way of applying the apparatus under consideration, establish what has already been learned, supplied, integrated or checked and what still has to be done to obtain the stated guarantee. Estimate the remaining effort. An existing configuration that suffices needs no further setup.
5. Compare the dimensions required for the declared use and horizon, including any that could change the conclusion, the choice or its grounds. These may include time and budget, prior exposure, post-threshold efficiency, transfer, retention, interoperability, downside and reversibility; use their subject-pattern values when needed. Do not compress them into an undeclared scalar.
6. Use the current comparison at the strength it supports (§4.3). If the choice remains open, give the holder the supported alternatives and the premise or priority needed to decide. A completed `C.11 ChoiceResult` may identify a worthwhile probe or another decision. A rejected set leaves no selected application. When a set is accepted, distinguish ties from incomparability and establish who may choose a member for use.
7. If the result is already supported, check whether you can deliver it now or have to complete an agreed operation first. Deliver the result on those terms and perform any remaining work, including a separately commissioned application. If you cannot carry it out, identify what is missing and which part remains open. Use A.15.2 when a plan is needed and C.24 to plan tool or service calls for a fixed action. A precise claim about dated Work uses the performer and admission conditions in §4.1.
8. Inspect the result against the criterion for this use. For another application, check that the accepted method, inputs and assumptions cover its conditions. To establish that the recipient can apply the method with a stated degree of help, examine that recipient’s own performance under those conditions. Keep an application or configuration note when reuse, dispute, automation or consequence makes it useful.

#### C.19.2:4.5 - Stop and reopen

Stop when the result is good enough for the stated use and guarantee, the agreed work is complete and further setup offers too little benefit to justify its cost. Apply any agreed changes to the work, including a waiver, when they take effect. A different use or period of use may justify a different configuration.

Reopen when a consequential counterexample, failed result, changed use or guarantee, changed recurrence horizon, new candidate path, automation need, or changed adaptation cost could change what the result supports, the work due or the way to proceed. Reopen only the affected application, candidate, choice, plan, or work question under its subject pattern.

