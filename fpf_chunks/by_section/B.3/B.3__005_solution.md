---
chunk_kind: "child"
pattern_id: "B.3"
pattern_title: "Is This Claim Supported for This Use? — Trust and Assurance Calculus"
section_id: "B.3:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/B.3/B.3__005_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "B.3 — Is This Claim Supported for This Use? — Trust and Assurance Calculus"
  - "B.3:4 — Solution"
line_start: 51480
line_end: 51632
dependencies:
  - "A.10"
  - "A.15.1"
  - "A.17"
  - "A.18"
  - "A.2.4"
  - "A.2.6"
  - "A.21"
  - "A.22"
  - "A.6.1"
  - "B.1.5"
  - "C.16"
  - "C.16.Q"
  - "C.2.1"
  - "C.28"
  - "C.29"
  - "E.17"
  - "E.24.PUB"
  - "F.10"
  - "G.11"
  - "G.5"
  - "G.6"
keywords:
---

### B.3:4 - Solution

*What claim must hold for this use? What would show that it does, and what could defeat the argument? Which grounds can stand together? If one changes, what can we still establish? What remains for the decision maker?*

#### B.3:4.1 - Start from one assurance question

State these three things before choosing measures or a record:

1. the target claim;
2. the named assurance use;
3. the conclusion that must be supported, narrowed, or refused for that use.

When a recipient relies on the assessor’s independence, establish who may frame the assessment, who supplies its material and who may decide on the result. Recover the target from the governing commission and subject evidence. For a test suggested by the producer, establish independently which part of the claim its result can settle. An interested party may control the question, the alternatives considered, access to evidence or who sees the finding. Identify the duty and the interest that could pull in different directions on this matter. Give the assessor access to the original terms and the evidence needed to challenge the selection, and a way to report a consequential omission to the entitled recipient. Where the requisite independence cannot be obtained, give the finding its supported scope and identify the unsettled reliance. The interest establishes a reason to examine that influence. A finding of interference needs evidence of what occurred.

When you must choose the argument, start from a difference that could matter to the recipient. If no test has been chosen, trace the claim to something that could go wrong, such as the loss of a supply it depends on. Follow how it could fail and look for an observable consequence or a calculation that would expose the failure. Could the evidence still look the same? If so, check what the test would miss. For an existing component test, hold its result fixed and vary the assembly in which the tested part is used. Hold the reported performance of the assembly fixed and vary which part supplied it. If the assurance judgement changes, trace the relevant part, its connection or its enclosing system until the evidence reaches the subject of the claim. Choose the extent of each other inquiry by the same test. The operations required by an assessment Method can differ from the work performed on one occasion. A report may identify the work that supplied a premise. Establish the relation on which the inference depends.

At each relevant scale, ask whether situations your model describes alike could require different assurance conclusions or explanations. Recover a missing distinction when it matters, or show that the available grounds suffice throughout the admitted range. For an assessment of future cases, use those differences to choose what to examine, how the assessor can obtain it in time and what follows from each relevant finding. An assessment designed under stated assumptions can be delivered before it is performed.

**Could all the reviewers miss the same fault?** Could the complete evidence be the same for a satisfactory submission and a faulty one? If so, another reading of that evidence alone cannot guarantee the distinction. Look for what could still reveal or prevent the fault, or make the decision safe either way.

If the combined evidence would settle the question, consider what each reviewer could use in time. Could one faulty submission give every reviewer evidence that obliges them to approve it? For each reviewer, try to find a submission that must pass and could show that reviewer the same thing. These submissions may differ. Where acceptance requires and follows from all the approvals, [work out what needs checking together](https://fpf.tools/C.32.MWA.PP:4.6.1). Can anyone check the connection and get an objection to someone able to act in time? If an independent assessment is due, [establish who could still give it](https://fpf.tools/C.32.CT:4.4) before inviting help with the design. For work already done, check how any earlier help bears on the assessment. Which decisions did the assessor influence, what responsibility did they take and what rule applies to this assessment?

Keep the following objects separate:

1. world-side facts and domain results;
2. the target-claim episteme;
3. evidence-use relations and source-provenance paths;
4. any assessment Work and the System that performed it;
5. formal, empirical, causal, measurement, conformance, or comparison input results;
6. the assurance-result episteme;
7. calculation traces, witnesses, and an optional note or publication that cites the result;
8. later reliance, status use, gate, permission, release, or action.

Evidence can support or challenge a claim. It does not make the target fact true. A favorable assurance result does not pass a gate, grant permission, or prove that later work relied on it.

#### B.3:4.2 - Use the smallest sufficient result

The compact result contains only facts every B.3 use needs:

```text
AssuranceResult:
  targetClaimRef:
  assuranceUse:
  basisRefs:
  disposition: supported-for-use | narrowed | abstain | evidence-needed | reopen | blocked
  limitationsAndNotCarried:
  reopenCondition:
```

`targetClaimRef` identifies the C.2.1 episteme or one C.2.1 `ClaimAddress` when the use concerns one addressed claim inside a larger episteme. `basisRefs` cite the results, evidence-use relations, provenance paths, argument claims, or domain rules used. A compact result is complete when these fields decide the named use and its basis and limits are recoverable.

Make the **assurance case** readable beside the result or through its references. Explain what the cited basis establishes for this use, including assumptions, limitations and contrary results. If reliance is blocked, say whether the claim itself has been refuted, a requirement for reliance has failed or the grounds remain insufficient. Revise the argument as you uncover faulty premises or inferences. A paragraph may suffice. Add detail as needed for review, transfer or reconsideration.

Use C.2.1 to identify the epistemes whose claims make up the case. A claim about a system retains that system as its subject. For an assurance-result episteme, the EntityOfConcern is the target claim content or episteme whose support is being judged; `targetClaimRef` locates that subject.

A case can bring several such epistemes together, preserving their identities and argument relations. The text or diagram expresses their claims; E.24.PUB governs the expression and its carrier. When the receiving decision depends on several judgements, establish how they fit together. Two results can each apply to a different configuration with no configuration in which both required conditions have been established. For a decision about one configuration, establish the required compatibility there. For a claim about every allowed configuration, cover that range and its shared conditions. A single argument can do so. Where the uses concern different configurations, explain how their separate results enter the decision. Evidence that a necessary condition for the decision fails can settle a refusal. When only one supporting argument fails, assess any other sufficient argument on its own grounds.

An unfinished argument remains useful working material: identify the missing support and return the appropriate unresolved disposition. A positive assurance result requires an argument sufficient for the named use under the applicable domain rules.

Give the scope, conditions, interpretation, audience and time window where they affect the conclusion. See §6.3 for a compact argument. Keep design and run conclusions separate when their inputs or conditions differ (§4.8). An optional note may cite the result and its basis. For assessment Work see §4.5.

#### B.3:4.3 - Name each characteristic by its bearer and scale

Include a characteristic result only when the assurance argument consumes it. State:

```text
AssuranceCharacteristicResult:
  bearerRef:
  characteristic:
  scaleAndUnit:
  valueOrInterval:
  interpretationForThisUse:
  basisRef:
```

One characteristic name must not silently change meaning between subjects. System reliability, replication quality, evidential support, proof inspectability, and relation congruence are different characteristics even when a local source labels several of them `R` or `CL`.

The letters `F`, `G`, `R`, and `CL` may appear inside a declared local scheme, but B.3 assigns them no universal cross-domain meaning:

- **Formality or inspectability.** Formal structure can make assumptions and inference steps easier to check. It raises assurance only when the named argument explains which uncertainty or verification need it closes. Making a wrong model proof-grade does not improve truth or empirical adequacy.
- **Claim scope.** `U.ClaimScope` stays an A.2.6 value. It is not a quality coordinate. Widening or narrowing scope changes the claim and its applicable use under the declared scope rules.
- **Reliability-like characteristics.** Use the domain definition, bearer and scale, with any applicable unit and the population or trials, conditions and qualification window required by that definition or the receiving use. A system reliability measure and an evidence-quality judgment are not interchangeable.
- **Relation congruence.** Characterize one mapping, calibration, interface, or other relation occurrence only under a declared scale and interpretation. The value neither changes the participants nor supplies a universal penalty.

An average of codes alone gives no measured amount on an ordinal scale. To compare two nonempty groups using only their ranks on the same finite, totally ordered scale, ask whether the ordering of coded means survives every strictly increasing recoding. Compare the proportions above each cut between successive ranks as in A.18 §4.2. Report the warranted order, if any. Do not subtract an ordinal value from a ratio quantity. Thresholds and order comparisons are valid only under the scale that defines them.

#### B.3:4.4 - Aggregate only under an applicable model

B.3 supplies no default fold. When the assurance argument combines quantitative or ordered inputs, cite:

1. the result claims being combined;
2. the dependency or alternative-path structure;
3. the domain aggregation rule or model;
4. the assumptions required by the rule or model, including any independence, dependence, calibration or unit assumptions;
5. the calculation or ordered comparison;
6. any rival rule that is plausible at comparable effort and could change the result or its warranted use.

**What does a necessary condition tell us about success?** Every success counts towards each necessary event on the same occasions. Its probability therefore cannot exceed the smallest of their probabilities. For two conditions [bound the overlap from their probabilities and any evidence of dependence](https://fpf.tools/B.1.3:4.3). To get the probability of success, subtract from that overlap the probability that both hold and the work still fails. An upper bound on this remaining loss and a lower bound on the overlap give a lower bound on success (§6.1). For a required minimum, an upper bound below it rules out meeting it. A lower bound at or above it establishes that part of the claim. To use the smallest upper bound as the value itself, establish a matching lower bound (§6.1).

When unlike quantities have no common aggregation rule, keep their meanings and apply the criterion for this decision. Trace any limit to the use, the rule or the agreement that makes it matter. For a proposed limit, compare what the recipient could do on either side of it and at the limit itself where attainable. Where success depends on meeting several limits together, check them for the same arrangement in the same use (§6.3). A direct observation, bound or qualitative argument can settle a question without assigning an overall score. State which part of the conclusion remains open when the available grounds run out.

Several independent evidence lines may strengthen an argument only through the rule that states how their dependence and coverage are handled. Claim-scope intersection or union follows A.2.6 and the evidence model; it is not an assurance arithmetic shortcut.

#### B.3:4.5 - Add the proof detail the assurance use needs

**Compact path.** Stop when the six fields in §4.2 decide the use and their basis and limits are recoverable.

**Calculated or model-bearing path.** Add the model and calculation under §§4.3–4.4 and 5.2.

**Replay path.** Add only what matters for competence, independence, timing, reproducibility, contest or redress (§5.3). For each assessment Work identify the performer under A.13 and establish the dated occurrence independently under A.15.1. Add F.6 only when the question also concerns which assignment the Work fulfilled. Keep the Work, performer, Method, application bindings, result, witnesses, note and publication distinct.

#### B.3:4.6 - Keep visible authority outside the result

What does the recipient have in hand? A dashboard tile or attestation may point to a source, supply evidence or display another party’s decision. For a question confined to that status, decision, permission, warning or source use its own pattern (§6.2).

For a question about past reliance, identify the result available to the decision maker at the time and the grounds used for that decision. A decision record can establish reliance directly. If asked whether that result changed the choice, establish what would have happened without it. A binding rule can establish what would have been permitted or required without that result. To infer what the decision maker would actually have chosen, establish that the rule controlled the choice under those conditions or use other causal grounds under C.28. A result can have been considered even if the same choice was already warranted.

If an assurance claim is current, cite the item only for the property it establishes. A valid signature or provenance chain can establish origin and integrity without establishing safety, truth, compliance, or readiness.

#### B.3:4.7 - Leave domain obligations with their patterns

Cite each governing rule as a premise or limitation. If it requires assurance, state the claim and assess it here. For a decision, permission, disclosure, contest, redress or allocation apply the governing rule. §7 identifies other duties that remain with their domains.

#### B.3:4.8 - Preserve time, currentness, and design/run distinctions

State the window only when time changes the assurance conclusion. Monitoring, drift, incidents, evidence refresh, version change, policy change, gate change, or a newly discovered defeater can narrow, reopen, or withdraw a result while the target fact and target-claim identity remain unchanged.

**Can we rely on the result without knowing which premise was lost?** Identify the possible changes consistent with what the recipient can establish. Check that at least one possibility remains. Apply all the changes in each possibility together, including any change in the scope of the evidence. For each possible loss, can we find at least one surviving argument? If so, a proof by cases can establish continued support. If even one possibility defeats every sufficient argument on the stated basis, that basis cannot guarantee continued support. Failure to find a surviving argument can leave the question open. If none leaves an argument, the stated grounds no longer suffice. If the recipient must name a valid argument now, can they identify one that survives every possible loss?

For a finite list of sufficient arguments under pure withdrawals, this is a test on their premises. Suppose the list is complete, the premises each argument needs and the rules for using them stay fixed and withdrawal only removes support. A loss defeats the claim’s support exactly when it removes at least one required premise from **each** argument. To find one argument that is safe to name now, collect all premises that could be lost and seek an argument needing none of them. That collection may itself be an impossible loss (§6.3). When designing a notice of withdrawals, check whether the recipient could name a surviving argument on the proposed information (B.1.3 §4.5). For changing time limits, [work out when each argument holds](https://fpf.tools/B.3.4:4.2). For changed rules or new contrary evidence, [reassess the affected inferences](https://fpf.tools/A.10.1:4.4).

An argument about a design can establish what follows if its assumptions hold. Evidence from an implementation can establish that specified assumptions held for a given run. Combine the two when the design, implementation and conditions match in the respects the receiving claim uses. A successful run can demonstrate an attainable result or bear on a wider claim to the extent its selection and the domain argument warrant. Preserve the conclusions supported for each scope.

**Can we check a warning after a change of plan?** Recover the proposal and the assumptions behind the [forecast used in planning](https://fpf.tools/C.43:4.1.1). To assess a claim that failure was unavoidable, derive what success would have required. Which of those necessary conditions could hold together under the original plan? A conflict between a necessary condition and the terms of the plan establishes failure under those terms. For a capacity warning, bound from below what the commitments jointly require in the same interval and from above what could be supplied there. If the first bound exceeds the second, the commitments cannot all be met. In the other direction a fit requires a feasible arrangement. Check which premises held and which were known at the decision. A prediction of risk calls for an estimate over the relevant possible outcomes instead.

Check which premise the revision changed. A result obtained under the new terms can still test a premise common to both plans. Success after revision alone tells us neither whether the old plan would have failed nor whether the warning made the difference. For that last question trace the response from the first effect of reporting, including any action before formal approval (§4.6). Compare the consequences with what would have happened without the warning (§4.9). See §6.4 for a change of order after a warning.

#### B.3:4.9 - Use causal-use and method-structure results

When an assurance argument depends on a causal-use claim, consume the `C.28` result and its stated supported and unsupported uses. B.3 does not re-run causal identification. An unsupported causal-use result narrows, blocks, or leaves the assurance claim unresolved; it does not become a low universal reliability coordinate.

When Method composition, fallback, selection or family organization matters to the assurance argument, first use B.1.5, G.5 or the predicate for the relied-on fact.

**Which descendants does a failure rule out?** Identify what makes a response unacceptable for the intended use. Trace a reported failure to the actual input, circumstances and response. To look for a failure, compare how the rule and the parent determine the response. Try an admissible input where their choices could diverge, such as a boundary value. Check what responses the rule allows there and which descendants it governs. Keep any separately prescribed test and its pass criterion. When relying on a test, trace how it was chosen, how the response and any reference answer were obtained and how they were compared. Identify who did each part. For a claim about a later decision, establish who made it and what part the result played (§4.6). Could the same error in code, data or interpretation affect both sides of the comparison? If so, work out independently what responses the rule allows (§6.4).

For a revised method, check what the applicable rule now allows, including any change in the conditions of use. Trace the parent’s unacceptable response to the parts that produced it. Establish whether retaining those parts forces the same response under the new conditions (B.1.5.CM §4.1). Rule out a family for this use if you can show that every member violates at least one condition necessary to qualify. The condition or the input can differ from one member to the next. A failed method may still serve as a parent. For two parents, which combinations of retained parts establish a failure? Look for an allowed combination that avoids all the failures identified so far. If none exists, show which failure each allowed combination inherits. For a surviving combination check whether permitted edits can reach it under the rules for intermediate results. Several parts may need changing together. Include any further grounds as they emerge. For failures inherited from either parent, C.40 §4.11.2 tests escape under its pair restrictions and edit limits, allowing failed intermediates. The child still needs grounds for acceptance.

Use A.22 only when a separately selected organization changes the assurance question; then recover its selection basis and all four identity discriminators. MethodRelationStructure is a local designator for that selected structure, not a universal kind or a required record for every composition claim.

#### B.3:4.10 - Use Working-Model declarations only for what they state

An E.14 Working-Model assertion may contribute its declared validation posture and grounding links. A postulate needs the empirical basis required by the assurance use; an inferential claim needs its reasoning basis; an axiomatic or constructive claim needs the construction and identity basis it relies on. The declaration, grounding link, assessment Work, assurance result, and publication remain different objects.

