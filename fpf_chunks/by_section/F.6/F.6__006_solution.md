---
chunk_kind: "child"
pattern_id: "F.6"
pattern_title: "SystemRoleAssignment and Performed-Work Attribution Check"
section_id: "F.6:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/F.6/F.6__006_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "F.6 — SystemRoleAssignment and Performed-Work Attribution Check"
  - "F.6:4 — Solution"
line_start: 149346
line_end: 149487
dependencies:
  - "A.1.1"
  - "A.10"
  - "A.13"
  - "A.15"
  - "A.15.1"
  - "A.15.4"
  - "A.2"
  - "A.2.1"
  - "A.2.2"
  - "A.2.5"
  - "A.3"
  - "A.6.9"
  - "A.6.REL"
  - "C.3.3"
  - "E.10.ROLE"
  - "E.17"
  - "F.18"
  - "F.4"
  - "F.5"
  - "F.9"
keywords:
  - "already admitted U.Work"
  - "complete post-admission A.13/A.15.1/F.6 basis"
  - "conditional profile"
  - "deprecated performedBy compatibility only"
  - "direct case fact"
  - "exact Work-assignment relation"
  - "holder equality"
  - "performedUnderAssignment"
  - "same obtaining A.13 assignment"
  - "separate evidence"
  - "temporal coverage"
---

### F.6:4 - Solution

Treat performed-Work attribution as one direct relation species under `U.Relation`.

#### F.6:4.1 - Direct Relation Declaration

```text
performedUnderAssignment : U.Relation
  WorkOccurrenceSlot: U.Work, U.EntityRef
  SystemRoleAssignmentSlot: U.SystemRoleAssignment, U.RelationRef

when performedUnderAssignment(W, RA) obtains:
  attributedPerformerSystem(W, RA) := RA.HolderSystemSlot
```

`WorkOccurrenceSlot` names a dated Work already admitted under A.15.1 from independently grounded performance history, A.13-qualified actual performer facts, Method, extent, and containment. The typed slot consumes that completed membership result; F.6 does not establish `W : U.Work`; a finding that also invalidates a consumed admission premise invokes section 4.2's premise recheck.

The declaration-local `SystemRoleAssignmentSlot` names one occurrence of an admitted assignment species declared under `U.SystemRoleAssignment`. Its `U.RelationRef` names that occurrence and is limited to `U.SystemRoleAssignment`.

Filling the two slots, matching the holder, or finding temporal overlap does not establish that this Work was performed under this assignment; the case must independently establish that link.

For an obtaining attribution:

```text
S = attributedPerformerSystem(W, RA) = RA.HolderSystemSlot
```

`S` is the admitted System already recovered as an actual performer through A.13 and used by A.15.1 to admit `W`; F.6 does not discover it. `RA` is the assignment under which that Work is attributed. The projection exposes the holder already carried by `RA` only to test equality with `S`; it creates neither performerhood, Work, attribution, classification, nor a generic assignment occurrence and discards none of RA's additional participants.

A legacy `performedBy` claim can simply identify a performer. Recover that System through A.13 and the dated Work through A.15.1. To attribute performance to a particular assignment, also establish the link under §4.2. Say that the holder performed this Work under this assignment (`performedUnderAssignment`).

No evidence, log, status, MethodDescription, result, publication, context record, or assignment-state assertion is a generic attribution participant.

#### F.6:4.2 - Obtaining and Occurrence Identity

The direct Work-assignment attribution is a world-side fact, separate from any assertion or evidence. A positive check requires all of the following:

1. `W` is one exact dated `U.Work` occurrence already admitted under A.15.1 from its independently grounded candidate-action history, A.13-qualified actual performer basis, Method actually followed, temporal extent, and containing-System relation; that admission neither assumes nor depends on this F.6 relation;
2. the actual performer `S` has the A.13 core for this action and any scope, working situation and window needed by the attribution use: `S` is an admitted System, satisfies and is classified under one exact local agential system-role kind, and holds the same obtaining assignment `RA`; evidence supports those core facts, while a characteristic profile is required only for a consumed Grade, autonomy or profile result, criterion-dependent characteristic, or assurance use;
3. `RA` is one named assignment occurrence of a declared `U.SystemRoleAssignment` species, with all identity-bearing participants and its rule recovered;
4. the case establishes that `W` was performed under `RA`, rather than deriving that link from a label, common holder, assignment existence, or temporal overlap;
5. `RA.HolderSystemSlot = S`, the admitted System that actually performed `W`; and
6. RA's species predicate obtains throughout the attributed temporal extent of `W`.

Conditions 1–3, 5, and 6 are five constraints on a valid attribution but do not establish it. F.6 reuses the obtaining A.13 assignment; it does not create the A.13 classification, assignment, evidence, optional profile, or Work. Where the independent A.13/A.15.1 admission grounds still hold, missing or failed attribution leaves `W : U.Work` intact and leaves only this exact assignment-bound attribution unasserted. If the same finding invalidates a premise used in that admission, recheck the premise and its dependent conclusions under A.15.1.

Preserve independently grounded history and relations; absence of attribution alone is not evidence of no performance.

Two overlapping assignments held by the same System may satisfy all five constraints while the Work was performed under only one. To recover the link, start from the contribution required by each assignment and follow the actual action's initiation and execution, including the return of a result when it matters to that contribution. A request or commission can identify which contribution was undertaken; execution facts and any result-return facts can show whether this Work carried it out. Use the identity-bearing participants and rule of the actual assignment species to distinguish competing occurrences.

These facts may be recoverable from an existing execution trace, correspondence, direct observation or another adequate source; no particular record format is required.

Reuse an already established pairing. For an open pairing, trace what the performer undertook and did under that appointment. If several appointments fit, compare what the evidence could show about work undertaken under just one, under several, or under a different assignment altogether. Another commission may merely have used the result later. What, if anything, in the available evidence distinguishes those histories? Shared task wording, holder and time alone do not decide that question. If the available facts still cannot distinguish the assignments, leave the attribution unresolved rather than asserting both.

Select the Work occurrence from the contribution the recipient wants attributed. If it is one constituent of a larger job, identify that constituent under A.15.1 and check its assignment. An adequate commission and execution record can link the whole job directly to its assignment. Where the answer depends on contributions to that job, establish which performances composed it and how they supplied its result (B.1.5.EW). A confirmed assignment for a constituent can answer a question about that constituent. Its bearing on the whole depends on that Work-part relation and the contribution the assignment covered.

When a receiver needs an explicit attribution occurrence:

```text
PerformedUnderAssignmentOccurrenceKey =
  <WorkOccurrenceSlot, SystemRoleAssignmentSlot>
```

This key identifies an already obtaining relation; it does not make one obtain. The attribution extent follows `W`. When work continues, check the assignment and the link over the additional time. An interruption in the appointment rules out attribution of the whole interval to it even if the same holder was reappointed. As long as both participants and the direct relation remain the same, continued work or a later record of its end leaves one attribution occurrence. Another Work occurrence, separately identified Work part, or assignment episode yields another possible pair whose relation must be checked independently.

An assertion can state the exact pair, and evidence can support reliance on that assertion. Neither the assertion nor its evidence constitutes the world-side relation. If a record is missing, ask whether the work under this assignment would necessarily have left an entry still visible here (A.10 §4.6b). If not, the absence alone cannot rule out this link. Where the facts leave the link open, withhold attribution and state the limit on reliance. If another performer is established, rule this one out only where their contributions are incompatible. Failure of coverage or of the direct link rules the pair out.

#### F.6:4.3 - Preserve the Exact Assignment Species

Before checking or relying on attribution, recover RA's declared species and occurrence. This distinguishes the assignment even when the final practitioner sentence omits its full declaration. Every species declares:

- a `HolderSystemSlot` whose `ValueKind` is `U.System`;
- a declaration-local `AssignedSystemRoleKindSlot` whose `ValueKind` is the exact local system-role-kind domain admitted for that species;
- every additional participant meaning and its `ValueKind`;
- the rule, applicability, and maximal uninterrupted occurrence identity.

An assignment occurrence supplies one participant value for each slot. In particular, it supplies one local system-role-kind value from the `AssignedSystemRoleKindSlot` domain; the value does not replace or narrow that declared domain.

A simple assignment may have only holder and kind. A project appointment may also have `ReviewCommissionSlot`. F.6 accepts both through the family ValueKind and holder projection while retaining the declared species and all participants that distinguish the assignment occurrence. Those participants and the assignment rule still do not establish that the Work was performed under the assignment; the case must establish that link separately. F.6 never creates a two-participant generic assignment beside the appointment.

Taxonomy, scheme, `KindSignature`, assertion, and `assignmentInterval` can interpret or describe RA without becoming participants by default. Verify temporal coverage from whether the assignment rule actually holds, not merely from a recorded interval.

Do not replace the species with one `Context` value. Recover what the source token denotes and use its direct pattern. It can denote a system or Work locus, claim scope, or selected `BoundedModelUseStructure`; those objects are neither interchangeable nor optional participants of generic assignment or attribution signatures.

#### F.6:4.4 - Attribution Check Sequence

1. Start from the exact `U.Work` occurrence already admitted by A.15.1 without an F.6 premise.
2. Recover the assignment occurrence, including its declared species, identity-bearing participants, rule, applicability, and time span.
3. Recover the link from the assigned contribution and actual initiation, execution or return of result as in section 4.2. Test every proposed pairing on its own grounds. More than one may hold.
4. Confirm the A.13 basis for this performer, contribution, exact agential kind and classification, and this very assignment, including holder equality and the applicable conditions (§4.2).
5. Confirm that the assignment predicate obtains throughout the attributed Work interval.
6. When all five checks pass, state the F.6 relation or say that the holder System performed the Work under that assignment. If the facts show that a required condition fails, rule out this pair. If the facts needed to decide the link or a condition are missing, leave the pair unresolved. Retain Work whose independent admission grounds still hold, and apply section 4.2's premise-recheck rule when the finding also affects those grounds; test any alternative separately.
7. Keep assertions and evidence separate: they can support reliance on the attribution claim but do not make the relation obtain.
8. Send classification, assignment state, capability, Method, evidence, source use, result, acceptance, publication, bridge, responsibility, and authority questions to their subject patterns.

This sequence is application guidance, not a new check record or workflow object. The first useful result is a finding that the Work was or was not performed under this assignment, an unresolved pair with the missing fact named, or a reference to the rule for the neighboring claim.

#### F.6:4.5 - Method and Work Boundary

`performedUnderAssignment` has no Method participant. A separate claim may say that the Work enacts one exact semantic Method. The holder System performs the Work; the Work, not the performer or assignment, enacts the Method.

The assignment, system-role kind, capability, Method, and MethodDescription do not act or perform Work. Citing a description can identify, constrain, or support a receiving use of the Method, but it neither enacts the description nor establishes `D : U.MethodDescription`; use A.3.2 to test that membership separately.

#### F.6:4.6 - Direct Neighboring Relations

| Current question | Direct exit | Why it stays separate |
| --- | --- | --- |
| Does the assignment obtain? | `A.2.1` | The declared species and predicate, the occurrence's participant values, and the occurrence-identity rule precede attribution but do not establish it. |
| Does the holder count under its system-role kind? | `A.2`, C.3.2 | Classification is not supplied by attribution. |
| Does the assignment satisfy a state predicate? | `A.2.5` | State has its own predicate, relation, window, assertion, and evidence. |
| Can the holder perform the Work? | `A.2.2` capability and fit | Ability is not actual performance. |
| Which Systems actually performed the Work as a whole or one of its constituent Work occurrences? | Use `A.13` for the Systems whose contributions the question asks you to identify, at the scale of the claimed Work. Use `A.15.1` for the actual occurrence and F.6 for each precise attribution to a performer's obtaining assignment. | A commission can ask about the team's Work as a whole or about each member's part. A lead's signature alone cannot establish which members supplied the findings. For each child Work recover its own A.13 performer basis including a covering assignment, its A.15.1 admission and its Work-part relation. Apply F.6 if the question also asks under which assignment that part was performed. Missing or failed attribution alone leaves independently admitted child Work intact; a finding that invalidates a consumed admission premise requires the separate recheck in section 4.2. |
| Did a passive test article participate in Work? | the domain rule that defines passive participation; if no such rule is current, `A.6.RCD` returns `missing-governor` | Holding a test-subject assignment does not make the article a performer or establish passive participation. |
| Which Method did the Work enact? | `A.15.1`, `A.3.1`, and A.3.2 only for a separate description-membership question | Method, description, and assignment do not become performers. |
| What supports the attribution assertion? | `A.10` or the direct evidence relation | Support concerns knowledge or use, not relation obtaining. |
| Which encountered material is relied upon? | `A.15.4` | Reliance on a visible item is not attribution. |
| What changed, first existed, was measured, evaluated, delivered, or accepted? | `A.6.1` only when the claim consumes one exact operation application or returned-value binding; `A.15.PROD` plus the subject's identity rule for a produced entity or its inception; `C.2.1` for a result episteme; otherwise the exact change, measurement, evaluation, delivery, or acceptance pattern | Each claim follows its own pattern, and none supplies a performer-attribution participant. An operation binding alone establishes neither production nor a result episteme. |
| Does another context have a corresponding kind or assignment? | `C.3.3`, `F.9`, `A.6.9` | A Bridge merges neither kind nor assignment and does not retarget Work. |
| Does a selected model-use structure change this attribution interpretation? | `A.1.1` plus the receiving assertion or use | Generic assignment and attribution gain no optional structure participant. |

#### F.6:4.7 - Source Shorthand and `RoleEnactment`

`Holder#Role:Context@Window` is readable source notation only. Identify the system denoted by the shorthand, the local system-role kind, the assignment species and occurrence, and the object denoted by `Context`. The source spelling is not a signature.

When a source uses `RoleEnactment` or `RoleEnactmentFact`, recover what it claims. Its meaning in that source can answer a terminology question. For a claim that dated Work was performed under an assignment, identify the Work and test `performedUnderAssignment`. This direct relation suffices without a second enactment kind.

#### F.6:4.8 - Lightweight Use

After the Work–assignment link and its necessary constraints are established, ordinary use can stop at:

```text
InspectionWork-17 was performed by Robot-7 under InspectionAssignment-17.
```

Expose declarations and occurrence keys only when a dependent use must distinguish occurrences, cite one as a participant, compare assertions, or preserve provenance. If the assignment cannot be recovered for this attribution, retain the independently grounded Work and actual performer, leave the attribution unresolved, and apply section 4.2 to any affected admission premise. State any source-reliance or evidence limit under its direct predicate.

Another pattern may require a **complete A.13/A.15.1/F.6 basis** when its receiving use needs both admitted Work and precise assignment-bound performer attribution, and may point here instead of repeating this declaration and check sequence.

For a combined claim, first establish under A.13 the actual System to which each relevant contribution is attributed at the scale claimed. Identify its agential kind and criterion, classification, obtaining assignment, applicable scope, situation, window and core evidence. A.15.1 independently admits the dated Work from its performance history, at least one obtaining `enactsMethod` relation, its extent and at least one obtaining locally declared Work-to-System containment relation. F.6 then tests each required Work–assignment pair against the obtaining assignment of the performer whose contribution is at issue. An established team performance can answer for the team while authorship of an individual finding remains open.

The combined basis is not an A.15.1 membership test. If the evidence leaves the link open, withhold attribution. If it rules out the link, reject that pairing. In either case retain independently admitted `W : U.Work` while its grounds hold (§4.2). A characteristic profile remains conditional, and another enactment or containing-system relation is named only when the receiving use relies on it.

