---
chunk_kind: "child"
pattern_id: "F.4"
pattern_title: "SystemRoleKindDescription — Describing an Exact System-Role Kind"
section_id: "F.4:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/F.4/F.4__006_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "F.4 — SystemRoleKindDescription — Describing an Exact System-Role Kind"
  - "F.4:4 — Solution"
line_start: 148711
line_end: 148786
dependencies:
  - "A.15"
  - "A.15.1"
  - "A.15.2"
  - "A.2"
  - "A.2.1"
  - "A.2.2"
  - "A.2.5"
  - "A.2.7"
  - "A.6.5"
  - "A.6.RSIR"
  - "A.7"
  - "C.2.1"
  - "C.3"
  - "C.3.2"
  - "E.10.D2"
  - "E.10.ROLE"
  - "E.24"
  - "F.10"
  - "F.14"
  - "F.15"
  - "F.18"
  - "F.5"
  - "F.9"
keywords:
  - "classification criterion"
  - "description episteme"
  - "effective scheme"
  - "local kind"
  - "non-inference boundary"
  - "system-role-kind description"
---

### F.4:4 - Solution

Constitute one `SystemRoleKindDescription` through C.2.1. Its ClaimGraph describes one exact local system-role kind, and that kind is its EntityOfConcern. It makes the kind's candidate domain, operative membership condition, intended member/non-member boundary and continuity rule recoverable, together with its current `KindSignature`. State the description's effective reference scheme for interpreting those claims.

The description may record source or practice provenance so readers can find and compare definitions, but provenance is not a kind-identity key. The description gives readers enough to recognize and check the kind while routing neighboring claims to their direct rules.

The following is a content checklist, not a relation signature or mandatory record.

**Always make recoverable:**

- the described local system-role kind;
- the candidate domain, operative membership condition, intended member/non-member boundary, and continuity rule;
- the current `KindSignature` edition and effective reference scheme;
- a short recognition explanation;
- the candidate-system range, clarifying the broad A.1 meaning of System where the entry and the assumed vocabulary leave room for a narrower candidate domain;
- direct criteria or invariants sufficient to distinguish members in the stated domain; and
- the boundaries needed to distinguish this description from neighboring claims in the current use.

**Add only when the current use depends on them:**

- a `SystemRoleAssignmentStatePredicate` or state-relation reference under A.2.5;
- capability-condition references under A.2.2;
- Method or MethodDescription references under A.3 and A.15;
- durable-name or lineage references under F.18;
- C.3.3 or F.9 Bridge references; and
- a selected `BoundedModelUseStructure` only when that structure changes the described interpretation or receiving use.

These are claims or references in an episteme. They are not `SlotSpec` declarations and add no participant to `U.SystemRoleAssignment` or another relation. A card, table row, Method appendix, or pattern section may express the description. When availability matters, a separate E.24.PUB occurrence makes the exact description edition available through its publication form and carrier.

#### F.4:4.1 - Content Meanings

| Content element | Meaning |
| --- | --- |
| Described system-role kind | The exact local `U.Kind` that is the episteme's EntityOfConcern. |
| Kind recovery basis | The candidate domain, operative membership condition, intended member/non-member boundary, and continuity rule that distinguish this kind. Source or practice provenance may locate the definition but does not decide identity. |
| Kind criterion | The operative condition stated by the applicable `KindSignature` edition. Apply it within its declared domain and scope. |
| Effective scheme | The by-value interpretation scheme used for the description's vocabulary; it is not a kind-identity authority. |
| Recognition explanation | A first-minute explanation that distinguishes this kind from neighboring kinds and objects. |
| Candidate-system range | Candidates must first be admitted as `U.System`; people, teams, organizations, and non-human technical objects are possible examples, not four subkinds declared here. |
| Conditional neighboring references | Add neighboring references for assignment state, capability, Method, naming, and Bridges only when the receiving use depends on them. |
| Non-inference boundary | Keep description, classification, assignment and other neighboring claims separate; state an explicit contrast when it prevents a plausible mistake in the current use. |

A description can suffice for recognition. For classification check the candidate and situation against the applicable `KindSignature`. Return `not-applicable` for a candidate outside the declared domain or a situation outside the declared applicability. If applicability is unresolved, withhold judgement (C.3.2 §6). Apply the criterion only to an admissible case. One failed necessary condition rules out membership. Missing facts leave a result unknown only when they can change it (C.3). For an appointment before performance, check the qualifications the appointment actually requires.

#### F.4:4.2 - Description versus Neighboring Values

| Current question | Direct locus |
| --- | --- |
| What local system-role kind is this, and does a candidate satisfy it? | A.2 with C.3 and C.3.2 |
| Which admitted system is assigned to it, and for which uninterrupted occurrence? | A.2.1 |
| Does this assignment satisfy this state condition during the required window? | A.2.5 |
| Can the system do the relevant Work? | A.2.2 |
| Which Method, MethodDescription, WorkPlan, or Work occurrence is current? | A.3, A.15, A.15.1, and A.15.2 |
| Which substitution, incompatibility, qualification, bundle, or other relation among kinds obtains? | A.2.7 |
| What durable name should the kind or description have? | F.18 and F.5 |
| Can a claim about one kind serve a purpose stated in terms of another? | C.3.3 to test a directional correspondence between distinct kinds |
| How are two exact source-local senses related? | F.9 to test the proposed relation between exact F.17 `SchemeSenseCell` values with distinct meanings |
| How does an episteme figure in a claim about evidence, a source, status, publication, assurance or the use of a clause? | Identify the direct relation. Trace the claim back to the clause. Is the claim reporting what the clause says, quoting or paraphrasing it? Did someone use the clause to derive a conclusion or to test a proposal? Several uses may apply. For a binding rule, establish what gives it force here and whether this work falls within its scope (§7.3 and F.18:4.2d). |
| Which relation position admits which filler kind? | A.6.5 and A.6.RSIR |

F.4 points to these loci; it does not copy their ontology.

Keep the description episteme, the exact local system-role kind it describes, the `KindSignature` that states the membership criterion, the effective scheme used to read the description, and any classification judgment about a candidate separate. Add an F.17 `SchemeSenseCell` only when a later use needs a stable local-sense address; cite a `LocalSenseBasisRelation` only when that relation obtains. An ordinary F.4 description requires neither.

#### F.4:4.3 - Positive Construction Rule

Write a description in this order:

1. Name the described local system-role kind and state its candidate domain, operative membership distinction, one useful member/non-member boundary, and continuity rule. Record source or practice provenance only when it helps the reader locate or compare the definition.
2. Name the current `KindSignature` edition and effective reference scheme.
3. Give one short recognition paragraph. Start with the work the criterion concerns. Say whether it requires the ability to perform it, actual performance or another condition. To show the boundary in step 1, try a candidate in the domain that meets the criterion. Vary how it contributes and try to make one condition of membership fail while keeping the candidate in the domain. Check whether it still qualifies by another route. Use a near miss if possible, or explain the boundary by the rule itself. Compare the systems the entry admits under the assumed vocabulary with the declared candidates. Clarify A.1’s use of *System* if a plausible reading would exclude eligible systems. Keep restrictions the local rule imposes.
4. Recover the conditions of membership from the current signature. Which must hold together and which can replace one another? If asked about a particular system, check applicability and apply the conditions to that system (§4.1). When several parts contribute, establish how their contributions together meet the condition on that system. To shorten the description, try omitting one distinction at a time. Check how the shorter account handles the domain boundary and any incomplete information a reader may have. Restore the distinction if a judgement becomes unavailable or changes, including a new verdict where the evidence left membership open. Apply the continuity rule too. Could a change still count as a new kind under one account and a revision of the same kind under the other? Test each omission against what remains. This can give a sufficient account without establishing that it is the shortest possible.
5. State an explicit boundary when the current use could otherwise confuse the description with classification, assignment, capability, Method, Work or another neighboring claim.
6. Add neighboring references only when the receiving use depends on them.
7. Use F.18 for a durable public name. Use C.3.3 to test a proposed correspondence between distinct kinds and F.9 for a proposed relation between distinct local meanings.

