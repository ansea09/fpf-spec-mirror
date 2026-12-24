---
chunk_kind: "child"
pattern_id: "D.4"
pattern_title: "Ethical Mediation and Decision Use"
section_id: "D.4:2"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/D.4/D.4__005_solution.md"
commit_sha: "23799eb0e8ff25ae71cddc2e0b5101f2f05235d8"
heading_path:
  - "D.4 — Ethical Mediation and Decision Use"
  - "D.4:2 — Solution"
line_start: 103153
line_end: 103233
dependencies:
  - "A.1.CSD"
  - "A.10"
  - "A.20"
  - "A.21"
  - "B.3"
  - "B.5.QD.CF"
  - "C.11"
  - "C.11.DUA"
  - "C.28"
  - "C.29"
  - "C.30.ILC"
  - "C.39"
  - "D.1"
  - "D.2"
  - "D.3"
  - "D.5"
keywords:
---

### D.4:2 - Solution

**Find out what creates the conflict.** For each affected party ask what they stand to gain or lose and which part of the proposal produces that effect. If the benefit and the harm arise from different features, try keeping the first and changing the second. If they depend on the same act, examine who can choose whether, when and to what extent it occurs. Follow the costs and risks to anyone who would take over the work. A change that moves the harm to someone else calls for a new comparison.

Compare feasible alternatives under the stated value premises. What can the parties do on the terms in force? Which alternatives depend on a change to those terms? Give the warranted recommendation or decision and say which concerns it leaves unresolved. A short answer can complete this work.

#### D.4:2.1 - Develop and compare a continuation

1. **Recover the decision and the affected concerns.** Use the D.3 account to identify who or what may gain or lose, over which horizon, and why those consequences matter. Check whether the proposed chooser can make the decision in question. Paying for a project, being represented in a survey, being affected by its result and having authority to decide are different relations. Return a consequential missing party to A.1.CSD; return an unresolved value premise to D.1.
2. **Separate the end from the proposed means.** A valued result can be pursued through means that create another objection. Ask which feature, condition or operation produces that objection and what could supply the valued result without it. B.5.QD.CF develops that question when an assumed necessary means creates the conflict; C.39 supplies construction of another way. Consider continuing the present work, narrowing the change, changing its conditions or refusing it when those are feasible alternatives. Identify what makes each alternative feasible. Adoption depends on the act or standing rule that gives the alternative effect. Carrying out an adopted change requires the contributions to be available when they are needed.
3. **Compare the same alternatives under the value premises.** For each side ask who benefits, who bears a loss, which constraints apply and what is still uncertain. A gain for an encompassing system alone gives no priority over a constituent’s loss. Keep the different rankings in view. Compare two options at a time. Under which value judgements would the change improve the outcome? Under which would it make things worse? If at least one favours the change and each of the others favours it or rates the options equally, this comparison needs no trade-off. Keep a missing judgement open. Compare the remaining alternatives on the same basis. Where a trade-off remains, state the priority, compromise or other reason proposed for making it. Explain how the views of those affected bear on the choice. Identify separately who may decide.
4. **Resolve only the uncertainty that changes this use.** Separate disagreement about consequences from disagreement about which consequences or duties should govern. A causal inquiry can improve the former; it does not by itself settle the latter. Use available support and qualified uncertainty. Where an intended use requires a stronger claim, C.28 or the corresponding subject method supplies its basis; C.11.DUA compares an attainable inquiry with a narrower recommendation, a different option or a stop. Include delay, burden shifted to other parties and displaced work. Identify any rule or agreement in force, what it protects and who can change it. You can recommend a revision while the parties remain bound by the existing terms.
5. **Return the supported recommendation or decision.** If the comparison basis and available options are settled, C.11 supplies the local choice. If the value conflict remains unresolved, give the conditional alternatives, the missing agreement or authority, or a refusal or impasse. Do not manufacture a common scalar to force a winner. State a residual consequence and a reconsideration condition when they matter to this use. A recommendation does not establish consent, permission or performed work.

Use the same reasoning when the option is advice, publication, a technical change or a change to a method. Identify how its possible use can affect other participants; describing one's contribution as analysis leaves that question open. The relevant causal and responsibility relations need their basis.

**Whose decision settles what?** For a decision on behalf of a group, establish which procedure gives it force, whose work or rights it covers and who can carry it out. If an option leaves someone exposed to harm, identify who bears it and how the proposal would protect them. Ask who can authorize proceeding with the remaining exposure. Before recording acceptance, find out what that party decided and on what terms. A standing decision can cover a class of cases. Check whether it covers this exposure, these parties and this use. A decision on behalf of a group can coexist with dissent. Record dissent when it matters, and establish individual consent separately where the action depends on it.

For a standing rule, examine whom it would serve, turn away or keep waiting. Could it prevent every improper disclosure yet deny someone a service they are owed? If exceptions protect those users, establish who will recognise them in time. A change in exposure, access, authority or available means can reverse the comparison. Where the same premises support the recommendation throughout the proposed use, the existing reasoning can cover those cases.

#### D.4:2.2 - Retain the decision basis when the work needs it

Use an `EthicalMediationDecisionUse` account when another participant needs to inspect, compare, authorize or later revise the result. The necessary content can remain in the existing answer or decision record. The following form groups that content; use only the optional detail needed for this decision:

```text
EthicalMediationDecisionUse:
  conflictDescriptionRef: exact C.2.1 U.Episteme identified through D.3
  affectedEntityOfConcernRef
  affectedSystemRefs?
  valuePremises
  valueFrameEditionRefs?
  decisionQuestionRef?
  intendedDecisionUse?
  intendedWorkUse?
  claimScopeRef?: U.ClaimScope
  qualificationWindowRef?
  optionRefs
  proposedMediationRefs?
  refusalOrStopCondition?
  evidenceDemandRefs?
  causalReturnRefs?
  assuranceReturnRefs?
  architectureResidualReturnRefs?
  acceptedResidualRefs?: remaining harm or risk, who bears it and the basis for reporting acceptance for this use
  decisionRecordRefs?
  decisionOrRepairSystemRefs?: independently admitted U.System refs
  localSystemRoleKindRefs?: exact local U.Kind refs
  systemRoleClassificationAssertionRefs?: FinSet(U.EpistemeRef)
  intendedWorkPlanRefs?: proposed or adopted plans for the work, with their status and conditions
  proposedCommitmentRefs?: undertakings still under discussion
  plannedAssignmentRefs?: terms for assigning the work and any proposed performer, scope and timing
  performedWorkRows?:
    - performerSystemRef: exact U.System
      workOccurrenceRef: exact dated U.Work
      assignmentSpeciesRef?: exact directly declared species under U.SystemRoleAssignment, when assignment-bound attribution is claimed
      assignmentOccurrenceRef?: obtaining occurrence of that species with participant values, applicability, and extent covering the Work
      f6AttributionRef?: exact performedUnderAssignment occurrence, for that attribution
      holderEquality?: performerSystemRef = assignmentOccurrenceRef.HolderSystemSlot, for that attribution
      methodRef:
      workExtentRef:
      containingSystemRef:
  responsibilityRelationRefs?: direct predicate, participants, applicability, and occurrence identity
  responsibilityMissingGovernorRefs?: A.6.RCD results
  authorityRelationRefs?: direct relation refs
  authorityMissingGovernorRefs?: A.6.RCD results
  permissionRelationRefs?: direct relation refs
  permissionMissingGovernorRefs?: A.6.RCD results
  commitmentRelationRefs?: direct relation refs
  commitmentMissingGovernorRefs?: A.6.RCD results
  admissibleUse
  inadmissibleOverread?
  strongerSourceReturnCondition?
```


Name the affected EntityOfConcern and any affected Systems, the value premises and any frame editions used, the decision question and options, and the intended decision or Work use. Add ClaimScope and a qualification window when they delimit that use. State the proposed mediation or refusal and any accepted residuals. If evidence, causal adequacy, assurance, architecture residuals, responsibility, permission, or actual Work remains unresolved, return only that question to the pattern that defines it.

In older records, follow `intendedWorkPlanOrCommitmentRefs` to the source. Keep the plan and its status in `intendedWorkPlanRefs`, an undertaking under discussion in `proposedCommitmentRefs` and an established commitment in `commitmentRelationRefs` with its effective date and conditions. An adopted plan may rely on an undertaking that another party has yet to accept. Check which terms already bind each party and which will apply later.

For `intendedAssignmentRequirementRefs`, carry the terms of any proposed assignment into `plannedAssignmentRefs`. A rule may settle who qualifies while leaving the choice of performer open. Check separately which assignment took effect. Use the assignment fields in `performedWorkRows` when you also attribute performed Work to that assignment.

