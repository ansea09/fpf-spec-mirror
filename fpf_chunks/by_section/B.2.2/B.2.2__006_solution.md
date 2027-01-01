---
chunk_kind: "child"
pattern_id: "B.2.2"
pattern_title: "Test the Proposed New Whole as a System"
section_id: "B.2.2:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/B.2.2/B.2.2__006_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "B.2.2 — Test the Proposed New Whole as a System"
  - "B.2.2:4 — Solution"
line_start: 50406
line_end: 50482
dependencies:
  - "A.1"
  - "A.10"
  - "A.12"
  - "A.14"
  - "A.15"
  - "A.15.1"
  - "A.2.1"
  - "A.2.2"
  - "A.22"
  - "A.3.4"
  - "A.6.F"
  - "B.1.2"
  - "B.2"
  - "B.2.4"
  - "B.2.5"
  - "B.3"
  - "B.3.5"
  - "C.13"
  - "C.16"
  - "C.27"
  - "C.30"
  - "C.30.ASV"
  - "C.30.TFS-REL"
  - "E.24.UK"
keywords:
---

### B.2.2:4 - Solution

After B.2 leaves a whole-reidentification question open, continue with the candidate new whole and its facts.

#### B.2.2:4.1 - Reuse The B.2 Candidate And Complete System Recognition

Start with B.2's candidate designated as a `U.Entity`, proposed for the already admitted `U.System` kind.

When the task is to propose the system, trace the result required at its interface to what must be organized together to deliver it. Which component changes can the surrounding system accommodate? Which relations must the proposed assembly itself preserve? Compare an internal component with access to the same service from an independent provider. They may yield the same output today and different answers about who can control a later change. Include the provider as a constituent only on the grounds for that parthood. Relate any required Method and its operations, or Work and its performances, to the system through what it can enact or actually performed. Return a proposed boundary, the relations on which delivery depends and the limits of that conclusion. Apply the following tests to each candidate whose recognition matters.

After the recognition tests below establish the result, use B.2's one `resultHolonRef` for that individual and its one `resultHolonKindRef` resolving to `U.System`. The references may appear in B.2's optional `HolonReidentificationRecord` when a receiving use needs a durable account. Preliminary, failed, and unresolved evaluations follow B.2:4.4.

Before calling the candidate a system result:

1. execute the A.1 criterion over the candidate's constituents, obtaining constructive relations, governed assembly, reidentification rule, and composition-grounded whole characteristic;
2. show that its boundary, required connections (including any required interfaces), relevant characteristics, and identity-preservation conditions satisfy at least one applicable governed larger-assembly construction method or rule under which it can remain a constituent;
3. apply the `U.System` criterion to that individual: establish that it is physically embodied and that its organization makes it eligible to act causally in work or transformation while preserving its identity;
4. recover only the additional system facts used by the case—including any delimitation, objective, commitments, coordination, capability, system-role kind or assignment, method, work, transformation, functioning, architecture, evidence, assurance, or temporal claim—and state each through the pattern that defines its object or relation; and
5. keep the classification judgment, evidence or assurance, currentness, and receiving reliance separate from those world-side facts.

If a required A.1 component or the acting-eligibility criterion fails, do not identify the candidate as the system result. If an additional system fact needed for another claim is absent, withhold that claim rather than treating its absence as failure of the `U.System` criterion. If missing evidence or an unavailable dependency prevents a determination, report `unknown`; neither a filled reference nor an optional record changes that result.

#### B.2.2:4.2 - Carry Result-System Claims Through Subject Patterns

When the candidate is recognized as `U.System`, state each additional result-system fact or claim needed by the use under the pattern that defines or tests it:

- system-role assignments through `A.2.1`, relations among system-role kinds through `A.2.7`, and other relations through the patterns that define them;
- capabilities through `A.2.2` and their measured-characteristic claims through `C.16`;
- methods through `A.3.1`, their descriptions through `A.3.2`, and mechanisms through `A.6.1`; use `A.15` when their alignment with roles and work is the question;
- transformations through `A.3.4`;
- work occurrences through `A.15.1`;
- functioning claims through their subject patterns; use `A.6.F` for unresolved function-like wording, `E.18` for a selected transformation-flow structure, and `C.30.TFS-REL` for its bounded architecture use;
- architecture through `C.30` and its selected `A.22` structure; use `C.30.ASV` when a structural description must also be assessed as a `U.View`;
- evidence under its subject pattern; use `A.10` when a replayable source-to-use account is needed, `B.3` for a named assurance use or binding requirement, and `B.3.5` only when its additional relation-assurance profile is elected;
- temporal claims under their patterns, with `C.27.TA` for temporal properties, `C.27` for what they support, `A.3.3` for a dynamics model and `A.19` for a characteristic-space claim.

**Who answers for the joint result?** Recover the rule or undertaking that assigns that responsibility. For individual duties, test each party’s terms under A.2.8. Apply the terms to the same possible conduct of the assembly. Could every participant fulfil those duties and the assembly still fail? Trace the gap to the interaction, decision or external contribution the duties leave open. Check who, if anyone, has an obligation covering that gap and who can secure the missing contribution. To design the arrangement, take any proposed change back to the parties entitled to make it. An ability to intervene alone establishes no duty.

To decide how far evidence about components supports a claim about the new system, use §4.5. Establish each changed result-system fact under its subject pattern.

#### B.2.2:4.3 - System Trigger Interpretation

B.2’s optional `MHTTriggerProfile` describes the existing whole. Use its cues to ask what holds for the proposed system. Establish the answers separately.

| Cue recorded in `MHTTriggerProfile` | System-case reading | Subject pattern kept visible |
| --- | --- | --- |
| Delimitation change | Which boundaries and crossings, if any, would differ from those of the existing whole? | `A.1`, `B.1.2`, `A.14`, `C.13` |
| Objective or evaluation change | Recover the objective, mission or SLO of the proposed system used as an evaluation criterion; distinguish any safety case or viability claim from that criterion. | `C.16`, `E.13`, decision or assurance patterns; `A.10` for a needed replayable source-to-use account |
| Supervision or coordination change | Recover how constituent behavior is regulated for the result whole, including controller or distributed-coordination facts; name any protocol or governance claim separately. | `B.2.5` only for supervisor-subholon feedback; `A.12`, `A.3.4`, `A.15.1` for their separately current claims |
| Capability or closure claim | Recover the capability envelope and closure relations of the proposed new whole after recognition under `U.System`; keep supporting evidence separate. | `A.2.2`, `C.16`, `B.2.4` when whole reidentification is current; `A.10` for a needed replayable source-to-use account |
| Agency threshold | Determine whether the proposed system crosses the agency threshold for this concern. | `A.13`, `A.19`, `C.16` |
| Temporal consolidation | Does commissioning, a new phase or a release affect the identity claim under the rule in force? | `C.27.TA`, `C.27`, `A.15.1` |
| Context reframe | Does the new question or model use concern another whole? A change of focus alone leaves identity intact. | `A.1.1`, `A.22`, `B.2`, and the whole's identity pattern |

Use the cues to locate the facts that decide the question. One such fact can refute recognition if it contradicts a necessary condition. A single adequate engineering account can also supply all the grounds for a positive recognition. In either case, return the consequence for the commission. Whether the prior whole is sufficient is decided by B.2's comparison.

#### B.2.2:4.4 - Delimitation and External Acting Systems

For system-result MHT, distinguish:

- a part of the result system;
- an external acting system that changes the result system or a constituent;
- an environment or resource that participates in work;
- a description, dashboard, twin, model, diagram, or publication about the result system.

A lathe making a workpiece, a controller steering a plant, or a teacher changing a learner does not thereby become a part of the changed holon or the larger whole containing it. Use `A.12`, `A.3.4`, and `A.15.1` for acting side, transformation, and work. To decide whether it also belongs to the whole, test that relation separately (B.1.2, A.14).

#### B.2.2:4.5 - Assurance Re-Basing

When the intended use, an applicable rule or an agreement calls for assurance (B.2:4.3, B.3), first test whether existing evidence settles this claim about this System. If you rely on component claims, establish the relations needed to use them together. Trace a component finding to what it covers. For a test, check the item, conditions and work actually tested. For a proof or certificate, recover its subject, premises and limits. Compare these grounds with how the parts interact in the proposed or actual assembly and what the assembly must achieve. For any difference, justify the transfer or identify what remains to be checked. Establish any correspondence or source-use relation the inference needs. Reuse a matching applicability judgment. Reassess it if the claim, basis or conditions change.

**What remains to establish about the assembly?** Keep all the supported claims about the components true. Vary how the components work together within the established constraints. Can the whole now miss the result? A claim that every member meets a condition follows from complete membership and support for that condition for each member. To tell whether the assembly can deliver the result, check what the parts can do together. For each required contribution, establish where it will come from and whether those contributions can be supplied together. Overlap can leave a gap even when the sum of individual capacities is ample ([B.1.2 §4.4](https://fpf.tools/B.1.2:4.4)). A failure allowed by the evidence reveals a missing ground. Establish whether it is possible in the actual assembly before requiring a redesign.

**When a service changes, who can still do what?** Recover the input and conditions of its test. Can the assembly still produce and submit the input, and can it use the result in time? For an input that has not arrived, check whether the producer can represent it, whether the available operations can generate it and whether it can be submitted. If selection acts only on finished inputs, changing it can help only with inputs that can reach that choice. When earlier selections determine which candidates undergo further work, trace a required input back through its predecessors. Could retaining a different predecessor enable the existing process to produce that input? Where the input never reaches the service, find out what the service would do from its rule, a trace or a separate submission under matching conditions ([C.40 §4.2.1](https://fpf.tools/C.40:4.2.1)). This can settle the response to that input while leaving production of the input open.

For each proposed remedy follow what it can change. A refusal that survives the remedy and still blocks every route rules it out. If the service can influence what is submitted, include that return before treating production and acceptance as independent. Check whether the input was produced and reached the service. For a refusal by the service, trace it to what was submitted and the rule the service applied. Find out what each party could change and has authority to change. Where the cause lies beyond their control, try another way to obtain the result. Identify any change that would require a new agreement with the provider. [What can the team itself change under the same supplier rules?](https://fpf.tools/B.2.4:4.3)

