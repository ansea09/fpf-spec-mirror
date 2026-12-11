---
chunk_kind: "child"
pattern_id: "B.2.2"
pattern_title: "Test the Proposed New Whole as a System"
section_id: "B.2.2:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/B.2.2/B.2.2__006_solution.md"
commit_sha: "0ddb71c2e35f03633dfeccb6be32635bbc7c81ad"
heading_path:
  - "B.2.2 — Test the Proposed New Whole as a System"
  - "B.2.2:4 — Solution"
line_start: 46005
line_end: 46084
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
2. show that its boundary, interfaces, relevant characteristics, and identity-preservation conditions satisfy at least one applicable governed larger-assembly construction method or rule under which it can remain a constituent;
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
- temporal claims under their patterns, with `C.27` for a dynamics question and `A.19` for a characteristic-space claim.

Do not reuse old component evidence as if it automatically covered the proposed new whole after recognition under `U.System`. Carry an unchanged component claim only through its continuing relation; establish each changed result-system fact under its subject pattern.

Where evidence is relied on, recover its relation to the result claim. Apply B.3 for a named assurance use or binding requirement as in B.2:4.3; reuse existing support when it is adequate for that claim and use.

#### B.2.2:4.3 - System Trigger Interpretation

When a receiving use has materialized B.2's optional `MHTTriggerProfile`, read its cues for a system case as follows:

| Cue recorded in `MHTTriggerProfile` | System-case reading | Subject pattern kept visible |
| --- | --- | --- |
| Delimitation change | The operating whole now has an external delimitation and crossing relations that differ from the old aggregate. | `A.1`, `B.1.2`, `A.14`, `C.13` |
| Objective or evaluation change | Recover the objective, mission or SLO of the proposed system used as an evaluation criterion; distinguish any safety case or viability claim from that criterion. | `C.16`, `E.13`, decision or assurance patterns; `A.10` for a needed replayable source-to-use account |
| Supervision or coordination change | Recover how constituent behavior is regulated for the result whole, including controller or distributed-coordination facts; name any protocol or governance claim separately. | `B.2.5` only for supervisor-subholon feedback; `A.12`, `A.3.4`, `A.15.1` for their separately current claims |
| Capability or closure claim | Recover the capability envelope and closure relations of the proposed new whole after recognition under `U.System`; keep supporting evidence separate. | `A.2.2`, `C.16`, `B.2.4` when whole reidentification is current; `A.10` for a needed replayable source-to-use account |
| Agency threshold | The result whole crosses a concern-specific agency threshold in characteristic space. | `A.13`, `A.19`, `C.16` |
| Temporal consolidation | A commissioning, phase, release, or operating-time consolidation changes the system identity claim. | `C.27`, `A.15.1`, temporal patterns |
| Context reframe | A changed question or selected model-use structure changes which whole is under concern; it does not itself change that whole's identity. | `A.1.1`, `A.22`, `B.2`, and the whole's identity pattern |

Use the cues to locate the facts that decide the question. One such fact can refute recognition if it contradicts a necessary condition. A single adequate engineering account can also supply all the grounds for a positive recognition. In either case, return the consequence for the commission. Whether the prior whole is sufficient is decided by B.2's comparison.

#### B.2.2:4.4 - Delimitation and External Acting Systems

For system-result MHT, distinguish:

- a part of the result system;
- an external acting system that changes the result system or a constituent;
- an environment or resource that participates in work;
- a description, dashboard, twin, model, diagram, or publication about the result system.

A lathe making a workpiece, a controller steering a plant, or a teacher changing a learner does not thereby become a part of the changed holon or the larger whole containing it. Use `A.12`, `A.3.4`, and `A.15.1` for acting side, transformation, and work. Use part-whole patterns only when parthood is admitted.

#### B.2.2:4.5 - Assurance Re-Basing

When a receiving use or binding requirement needs assurance about the recognized `U.System`, test whether existing support applies to that system and claim. Reuse an applicability assessment when its claim, use and conditions match.

Ask:

- Which component evidence applies unchanged?
- Which evidence applies only through explicit correspondence or source-use relation?
- Which assurance claims must be rewritten for the result system?
- Which architecture, capability, functioning, work, temporal, or evidence claims now have different subject patterns?

A claim about the recognized result system may reuse component evidence where its evidence or source-use relation supports that claim and applicability is established for the receiving use. Reuse a matching judgment; reassess when the claim, basis or relevant conditions change. That system does not inherit safety, reliability, responsibility, or performance claims by label.

