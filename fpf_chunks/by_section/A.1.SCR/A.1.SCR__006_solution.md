---
chunk_kind: "child"
pattern_id: "A.1.SCR"
pattern_title: "Finding the Acting or Changed System"
section_id: "A.1.SCR:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/A.1.SCR/A.1.SCR__006_solution.md"
commit_sha: "760d0c01aff92ffc95d8926d197f55f120b5b4d2"
heading_path:
  - "A.1.SCR — Finding the Acting or Changed System"
  - "A.1.SCR:4 — Solution"
line_start: 4086
line_end: 4191
dependencies:
  - "A.1"
  - "A.1.CSD"
  - "A.1.STM"
  - "A.15.6"
  - "A.6.P"
  - "A.6.RCD"
  - "E.10"
  - "F.18"
keywords:
---

### A.1.SCR:4 - Solution

#### A.1.SCR:4.1 - State the system-dependent decision

Start with four plain statements:

1. the claim you are trying to use;
2. the entity proposed as actor, change bearer, capability holder, persistent subject, or project system-of-interest;
3. the decision or action that would differ if this entity were or were not a system; and
4. the observation, boundary fact, or construction fact that would settle that difference.

Keep a proposed system reading of a phrase separate from the entity being evaluated under `U.System`. Name the entity as soon as it is recovered. When a named project plan or decision compares possible referents for designation as the project system-of-interest, state that proposed designation separately from system recognition.

#### A.1.SCR:4.2 - Take the subject-pattern exit first

Before testing systemhood, ask whether the current decision already concerns one of these objects:

| Current object | Subject pattern or exit |
| --- | --- |
| Holder-dependent capability | A.2.2 |
| Local system-role kind or obtaining system-role assignment | A.2 and A.2.1 |
| Reusable way of doing or its description | A.3.1 and A.3.2 |
| Intended work | A.15.2 `U.WorkPlan` |
| Dated performed occurrence | A.15.1 `U.Work` |
| Actual bounded change | A.3.4 and the exact transformation pattern |
| Claim-bearing model, rule, report, code, or other episteme | C.2.1 |
| Selected structure or transformation-flow structure | A.22 or E.18 |
| Promise, commitment, speech act, or permission result | A.2.3, A.2.8, A.2.9, or A.2.8.PER |
| Service/access referent, status, evidence, evaluation, delivery, acceptance, or other relation | A.6.P §4.11a and then the exact subject pattern |

If this result answers the decision, stop here. Name the object, its subject pattern, and what you can now do. Do not apply A.1 as a recurring project ritual. This is a local stop: it neither supplies nor removes the shared SoI and use hypothesis required for a systemic project account. Use A.1.STM when that common basis or the local result's connection to it is the question.

Once you know the participants, state the claim you need about them. Follow A.6.P.WMR for a claim about work or the use of a result. If a direct predicate is missing, use A.6.RCD to see whether you can establish it from facts about these participants. A diagram edge or the word `relatedTo` leaves that work undone. Report `missing-governor` when the governing rule itself is missing.

#### A.1.SCR:4.3 - Apply A.1 only when systemhood remains load-bearing

When the decision still depends on systemhood, A.1 requires the following six components together with acting eligibility. Establish them all for recognition. Reject the proposed reading as soon as a necessary condition fails or the conditions cannot hold together. If the evidence permits both answers, identify what remains unresolved.

| A.1 component | Practical recovery question |
| --- | --- |
| Entity | Which one entity is being tested, and what identity rule distinguishes it from its name, description, parts, environment, and successor? |
| Constituents | Which entities actually constitute it rather than merely being nearby, listed, sampled, or described with it? |
| Constructive part relations and assembly | Which obtaining part relations and assembly make these constituents this whole? |
| Reidentification rule | Which changes preserve it, and which replacement, disassembly, completion, or termination ends it? |
| Composition-grounded characteristic of the whole | Which characteristic follows from the actual assembly rather than from a label, plan, measurement, or one constituent? |
| Possible participation in a larger constructive assembly | Can the candidate meet at least one governed construction rule while retaining identity? Check the boundary, interfaces and relevant characteristics. One failed installation leaves other assemblies open (A.1 §5.1). |

Then apply the already admitted `U.System` condition: the whole is physically embodied and has an organization of constituents and interactions through which it can causally participate in Work or transformation while preserving identity.

#### A.1.SCR:4.4 - Return one decision-bearing result

| Disposition | Required first result |
| --- | --- |
| Subject-pattern result | Object or relation, the claim needed for the decision, the cited subject pattern's concrete contribution, and the action now possible; no A.1 test. |
| System recognized | System, identity and boundary, decisive construction facts, acting-eligibility basis, and the system-dependent next use. |
| Proposed system reading rejected | What defeats joint satisfaction for this entity, what subject the decision can still concern, and how to proceed under its subject pattern. |
| Evaluation unresolved | `U.Entity`, unresolved condition or combination, information needed and the decision that stays blocked. |

`SubjectPatternLocator` locates the cited pattern; in ordinary prose, cite its PatternID. Add exact predicate or defining-content references, including a defining episteme edition or `ClaimGraph`, only when the governing claim or a named receiving use requires them (C.2.1 §4.2.4).

After one candidate bearer is recognized, rejected, or left unresolved, use `A.1.CSD` only when the current question is which other Systems may undergo relevant changes and that discovery can change a named decision or investigation. A.1.SCR does not generate the bearer set or qualify consequence paths; it supplies only the load-bearing recognition result or blocker.


 Persist a classification assertion or evaluation-result episteme only when another use must inspect or cite it; C.2.1 is then the pattern for that episteme. `true | false | unknown` describes an evaluation and changes no kind extent.

#### A.1.SCR:4.5 - Add only the neighbors used now

After the first result, add only claims consumed by the decision. Shared extent, one carrier, a common label, or co-occurrence establishes none of their identities or relations.

#### A.1.SCR:4.6 - Keep service/access recovery independent

When the wording leaves the meaning of service or access open, begin with A.6.P §4.11a. Identify what is offered, who participates, what is done or which entity is in question. Return here for a claim that depends on whether the bearer or the arrangement providing access is a System.

For example, “My service stopped” might report that work ceased, equipment failed or a provider missed an availability target. The customer might want to know whether an access arrangement still works after a change of equipment. A test of one device may locate the equipment failure while leaving the availability claim open.

**Which system must now perform the operation?** Locate the choice or change on which the result depends. Could the same System continue to exist while another participant takes over that operation? In the dispatch example in §5.1, a reconnect can preserve the running instance. Suppose an external provider matched each reply to a request. Its replacement forwards replies for the running instance to match. To find out who made a match, trace the work on that request (A.15 §4). To decide whether the instance can take over, specify what it will receive in time and check that ability under the changed conditions (A.2.2 §2.1).

#### A.1.SCR:4.7 - Connect recognition to the project SoI

The **system-of-interest (SoI)** is the product System that a particular extended enterprise is organized to create, change, sustain in use or retire. A.1.STM:4.1 distinguishes it from the **system-in-hand**, the system locally being investigated or changed. An organization can be that engineering subject while its product or products remain the SoI. A machine or component supplied as a usable product can be the SoI of its own product undertaking under the receiving-use and fitness obligations explained there.

Recognition under A.1 establishes the System; the extended enterprise, agents' objectives, agreements and designation need their own basis. One project can concern several systems and other results, while this recognition question tests the entity on which the current claim relies.

A plan or decision can designate the project SoI or select a local subject. Recover which claim is current and keep these questions separate:

1. identify the actual System, or keep an intended future holder as a designator in plan, decision or description content;
2. recover the grounds for the choice: for a SoI designation, identify the extended enterprise, intended use or withdrawal from use, participants' working agreement and agents who established or accepted the objectives; for a local-subject choice, identify the inquiry or engineering purpose;
3. admit composite project Work only after A.15.1 and A.15.6 qualifications hold;
4. state each actual work-to-referent, transformation, production, evaluation, delivery, acceptance or later-use fact under its own governor;
5. test any technical system-role classification and A.2.1 assignment separately; a local `SystemOfInterestSystemRole` criterion using this Library meaning must express the product's role in the named extended enterprise and its agreed undertaking, rather than select any system being investigated or engineered; and
6. use A.1.STM when the recognized System or a local result must be connected to the common SoI's intended use. If that basis is already supported, its section 4.4 retains the narrower route: locate the first unsupported dependency, use its subject pattern, and return the answer or a named stop.

For example, a production team can recognize the factory as the actual System whose layout and capabilities it is changing. That recognition supports organizational engineering without making the factory the SoI of those works. The machines that its extended enterprise is organized to supply remain the product SoIs. The project can close when sufficient evidence supports the factory's agreed capability under A.1.STM:4.1.1. A prospective factory design still describes an intended system, and recognition remains open until its actual identity grounds hold.

A future SoI or a series of intended instances can likewise be described before any actual holder exists. Agreement about the SoI role and required kind of holder is not recognition of an individual System. A.1.STM:4.2 keeps these prospective and actual claims distinct.

For a claim about a particular dated Work occurrence, first identify every actual performing System and recover its A.13 core. Independently admit that occurrence under A.15.1 from its performance history, at least one Method actually followed, temporal extent, and at least one locally declared containing-System relation. Apply this branch to the occurrence being asserted, whether it is Work represented on the map or a separately asserted Work of using the map.

After admission, add F.6 only when the receiving claim also needs precise assignment-bound attribution through that performer's same obtaining assignment. A Work-only claim may stop after admission.

Infer no project designation from system recognition, affectedness, familiar wording, a system-role label, or shared realization. When a decision needs one compound claim connecting the project designation with independently established Work, change or use facts, apply A.15.6:4.1a. Return `missing-substrate[project-selection-conjunction]` only when the needed operator semantics are unavailable; preserve the designation and direct facts.

#### A.1.SCR:4.8 - Use physical grounding without cross-kind identity

Ask how the proposed whole is physically realized, how its constituents interact, where its boundary lies, and what preserves or ends its identity. This pressure helps test a proposed system reading and reject description-only substitutes.

