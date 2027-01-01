---
chunk_kind: "child"
pattern_id: "D.1"
pattern_title: "Clarify an Ethical Claim's Value Basis (Value Plurality)"
section_id: "D.1:2"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/D.1/D.1__005_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "D.1 — Clarify an Ethical Claim's Value Basis (Value Plurality)"
  - "D.1:2 — Solution"
line_start: 115543
line_end: 115640
dependencies:
  - "A.1"
  - "A.1.CSD"
  - "A.10"
  - "A.7"
  - "B.3"
  - "B.5.RA"
  - "B.5.RR"
  - "C.11"
  - "C.11.DUA"
  - "C.28"
  - "C.30.ILC"
  - "D.1"
  - "D.2"
  - "D.3"
  - "D.4"
  - "D.5"
  - "D.6"
  - "E.2"
keywords:
---

### D.1:2 - Solution

Start with a proposed action, a judgement someone has offered or an ethical question. If you already have a stated value premise, you can consider its implications directly. To uncover a concern in a technical proposal, follow it into the work it would change. Trace one gain, burden or change in who may decide. Include people who might never use the proposed system. Compare what would be possible for them with and without the change. Use the difference to propose what might matter and why (§2.1). State the ethical claim or question, the affected EntityOfConcern, the value concern and the present use of the answer. Name evidence and material uncertainty when the answer relies on them. If asked only to recognize the concern, state what matters and what question it raises. Use `D.2` to trace who could benefit or suffer harm. Use `D.3` to explain a tension between claims.

To judge a use ethically admissible, explain how the value premises and available evidence support that judgement and where it remains limited. When the judgement depends on expected benefits or harms, identify the period over which they count and what the evidence supports over that period. Recognizing a concern supplies neither that judgement nor permission to act.

Use an `EthicalValueFrame@Context` when the present reasoning or a later reader needs to compare value premises, distinguish the uses a judgement supports, or revisit a premise that can change it. This content can remain in the answer or an existing decision record. The following form groups the applicable content:

```text
EthicalValueFrame@Context:
  ethicalClaimRef
  affectedEntityOfConcernRef
  intendedEthicalUse
  claimScopeRef?: U.ClaimScope
  qualificationWindowRef?
  valueConcernRefs
  valueFrameEditionRefs?
  ethicalTheoryOrTraditionRefs?
  affectedHolonRefs?
  affectedSystemRefs?
  affectedEpistemeRefs?
  directResponsibilityRelationRefs?
  systemRoleAssignmentRefs?: FinSet(U.RelationRef constrained to U.SystemRoleAssignment)
  methodOrWorkRefs?
  transformationRefs?
  evidenceRefs?
  uncertaintyOrCurrentnessCondition?
  admissibleUse
  inadmissibleOverread?
  strongerSourceReturnCondition?
```

Include a source-return condition when a stronger claim or changed use needs it. Use `C.11.DUA` when the contribution or burden of a proposed frame, report, or evidence request is unresolved. The form creates no obligation to invent a further check or explain an inactive one.

This frame makes the value premises inspectable; the ethical judgement needs reasoning. A utilitarian consequence claim, a deontic constraint, a virtue or character claim, a care-ethics concern, a rights claim, a professional-duty claim, and a project-specific value trade-off may all be admissible starting points, but they must not be presented as the same claim merely because the same word "ethical" appears.

#### D.1:2.1 - Make the value premise do explanatory work

A value label identifies a concern; a reason explains why that concern supports the proposed judgement. Which judgement needs explaining? Suppose the proposal delivers its promised benefit. What reasons bear on the end, the means, the power to decide or someone’s participation (§2.2, D.6 §4.6)? Follow one reason to what the proposal would give someone or require of them. Try changing that part while keeping the benefit. Would the reason still apply? What would make that consideration count for or against the action? State that value premise, including whom it concerns and when it applies. Show which facts meet its conditions and what the premise then warrants for this action. A reason to seek someone’s help can leave the right to require it unsettled. Where the conclusion depends on giving one claim priority, give the grounds for that priority or leave the conclusion conditional. When the criterion looks purely technical, look at the reasons given for proposing or adopting it. Whose benefit or burden did the authors take into account? Distinguish what they said from any purpose you infer. To see what it might miss, try a way of meeting it that shifts work or loss to someone else. Start with a step the proposed change would save. Who, if anyone, would still have to do it? A demand to save staff time could be met by making customers do the entry work. The staff time saved would count in favour of the change under a rule giving that saving priority. A concern with everyone’s time would require counting the new work too. Compare the reasons people give for valuing one result or objecting to the change. Check any reconstruction against their own account before attributing it to them. For example, a prediction of greater aggregate benefit can support a recommendation only under a premise giving that benefit the relevant priority. A right can constrain the recommendation under a different premise even when the prediction is correct. Use `B.5.RA` when the argument must be recovered from a source, including a rhetorical question or an analogy.

Keep the grounds of acceptance distinct. Evidence can support a claim about consequences or the conditions in which a person agreed. A normative premise states what ought to count, what may be required or which treatment is permissible. Explaining a tradition's history can help interpret its premise; neither that history nor a model of a system establishes the premise's moral authority. When the premise is contested, preserve the conditional conclusion and identify what accepting another premise would change.

Who holds this view, who adopted it as a rule and whom does it bind? Give the grounds for each attribution you make. A member can report their own objection. To say that an organization adopted a rule, identify the decision that gave the rule force and the matters it covers. That decision may bind members who disagree. A claim that all members endorse it needs evidence about their views. An analyst can identify an unreported risk to a member and give the reasons for considering it, while leaving that member’s assessment open.

The following argument develops one such conditional basis for decisions about people's participation. It supplies reasons that can be examined and applied; FPF does not select this basis as its final ethical doctrine.

#### D.1:2.2 - Personal authority, voluntary participation and reciprocal limits

Use this reasoning when a proposal treats a person's body, work or participation as available because a planner can describe a useful larger system. The question is who may decide that person's contribution, on what grounds and within what limits.

##### D.1:2.2.1 - State the normative starting point

One possible starting point gives each person presumptive moral authority over the use of their own body and participation. On this view, another person's valuable plan creates a reason to request cooperation, but the value of that plan alone does not authorize the required personal contribution. This is a claim about how people should be treated, not a claim that they always control their circumstances.

Some accounts develop this position through **self-ownership**. The working claim here is the stated personal authority; a stronger ownership theory needs its further premises. Whether rights can be transferred, which rights cannot be waived, and which obligations qualify them are substantive ethical questions.

A person's moral standing is also distinct from their present ability to decide or act. Children and people temporarily unable to decide do not become resources available to a planner; a protective or representative arrangement needs its basis and limits.

For this argument, accept a second premise: comparable persons have the same presumptive standing, and a difference in treatment needs a relevant reason. Equal standing does not mean equal knowledge, skill, resources or preferences. Those differences can change who can perform work or give useful advice without establishing a right to command another person.

##### D.1:2.2.2 - Use reciprocity to expose a missing justification

Suppose a designer claims that knowing how to improve a project permits imposing its work on another person, while denying that the other person may impose work on the designer under comparable conditions. With the equal-standing premise, the designer's identity cannot justify this asymmetry. A relevant difference must do the work: for example, an applicable commitment or a justified authority limited to that decision. If no such difference is established, withdraw the claim to special permission or explain why you reject equal standing and defend the alternative premise.

This is the force of the reciprocal question: what would justify the same rule when the positions are exchanged? Imagine different people in the same positions. Give each the mandate and obligations of that position and check whether the relevant vulnerability and effects on others would be the same. If the change of person also changes one of these facts, examine its bearing on the rule before attributing the difference in treatment to identity alone.

Asking only whether the proposer personally likes the treatment is weaker: people have different preferences, and someone willing to endure a burden may still lack permission to impose it on others. Reciprocity examines the consistency and grounds of the proposed rule; it does not independently prove the starting premises or settle every conflict.

Combined with the personal-authority premise, the result is a reason to seek an authorized contribution rather than count the person as already available. When no applicable prior commitment or other justified authority covers the move, a plan requires the person's valid agreement or a different way of obtaining the result. Reusing an adequate existing commitment within its limits does not require asking for permission again.

##### D.1:2.2.3 - Explain what consent can authorize

Consent matters under this value basis because it lets the person exercise the authority the premise assigns to them. It must concern the proposed act or a sufficiently clear class of acts. A signature, silence or presence in a group cannot establish its scope and validity without the circumstances that give that response its meaning.

Examine the information and understanding needed for this choice, the person's decision capacity, the pressure involved and the practical ability to refuse. Where a person's agreement is obtained through a threat of a penalty that the adopted ethical basis does not justify, that compliance does not supply voluntary consent. Dependence or limited alternatives can make voluntariness doubtful; their presence calls for a judgement under the applicable ethical and domain standards, rather than an automatic inference either of valid consent or of its absence.

An agreement to contribute gives the recipient only the authorization it supplies. Agreeing to a defined task need not authorize a new purpose, wider disclosure or another person's participation. The applicable basis must also establish the conditions for changing or ending a commitment; permission to begin does not by itself answer every question about withdrawal. Some protections may remain non-waivable under that basis. Consent between two parties cannot by itself dispose of a third party's rights or settle harm imposed on that party.

When consent is absent or insufficient, identify which part of the proposed work the person has not authorised. Where their consent is necessary, do not count on that contribution or disclosure without it. A narrower task, different terms, supported voluntary participation or another provider can sometimes meet the project's purpose. If ethical claims conflict, use `D.3` to describe the tension and `D.4` to compare responses. For a question about which aim or means to support or whether to take part, use `D.6`. Compare the alternatives by following the task under each proposed arrangement. At each choice, check what the participant could know and do in time with the access and help available. Identify the arrangements that could achieve the intended result on those terms. For a guarantee, check the proposed choices together. Each participant needs a way to choose on what they can tell in time. Would those choices still work in every situation covered, including any exercise of a right to decline or withdraw under the terms (§2.2, C.45 §4.2)? Before any trial, establish which permissions and safeguards apply and obtain the consent the trial calls for.

##### D.1:2.2.4 - Keep system structure and rights separate

A person can participate in an organization or be a physical component of a working arrangement while retaining moral claims against what that arrangement demands. Describing the organization's useful function does not establish a duty to serve it. Conversely, a person's refusal does not establish that every obligation they previously undertook has disappeared. Identify the proposed act and the relation that could authorize it.

Ownership of a tool, authority over work, membership in a group and physical part-whole relations answer different questions. Treating possessions as an extension of a person may express a moral argument for protecting them, but extending the personal-authority premise to property requires an account of legitimate possession and its limits. It does not make every owned object a physical part of its owner. Likewise, a sponsor's control of funds or equipment does not confer control over every person the project affects.

Dissolving an organization and killing its members have different consequences. A model that calls both entities living systems cannot supply the missing ethical comparison. Investigate the consequences for people, including dependence on the organization and the costs of transition, instead of deriving either unconditional preservation or harmless dissolution from the metaphor. To work back from what must remain possible for those affected to a different form of cooperation or to separation, use D.6:4.4.

##### D.1:2.2.5 - Identify the premise that changes the conclusion

A consent-based account can recognize duties to others and limited powers that do not depend on consent to each individual act. Their justification must be supplied rather than hidden in the word "system". A valid employment commitment may authorize a bounded assignment. A protective duty or public authority may be offered as another basis; its source, scope, safeguards and application need the relevant ethical and domain reasoning. Calling compliance consent would conceal the difference.

Other value frames can give different reasons for the same decision. A consequence-based account asks whether the proposed intervention produces better supported outcomes than feasible alternatives, with its chosen treatment of distribution and rights. A public-justification account asks whether the governing rule and its unequal powers can be justified to those subject to it, including a basis for binding dissenters. A care-based account may give special weight to dependence and responsibilities arising from a relationship. These lines can support or oppose a use of authority; none follows merely from system scale or the number of supporters.

Try the two arguments with the same forecast, first one side’s and then the other’s, where each fits the remaining premises. What changes within each argument, and where do the judgements still differ? For any remaining disagreement, or when there is no common forecast, compare the standing assigned to persons, the priority of a duty, the validity of an authorization and the interpretation of the rule. A change in several linked premises may matter even when no single change would. Where both accounts support the same action, keep their reasons distinct. A conditional argument for voluntary cooperation establishes neither that all public projects fail nor that every collective decision needs unanimous consent. Whether an artificial system has moral standing is also a separate question from whether it can pursue goals or perform a task.

The practical result is an explained boundary on a proposed action: which contribution may be requested or required under which premises, which agreement or authority supports it, and what remains unresolved. If a value conflict arises, use `D.3` to describe it and `D.4` to develop and compare responses.

