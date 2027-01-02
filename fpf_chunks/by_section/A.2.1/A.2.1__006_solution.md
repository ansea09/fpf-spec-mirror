---
chunk_kind: "child"
pattern_id: "A.2.1"
pattern_title: "U.SystemRoleAssignment - Contextual System-Role Assignment"
section_id: "A.2.1:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/A.2.1/A.2.1__006_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.2.1 — U.SystemRoleAssignment - Contextual System-Role Assignment"
  - "A.2.1:4 — Solution"
line_start: 6359
line_end: 6464
dependencies:
  - "A.15"
  - "A.15.1"
  - "A.2"
  - "A.2.2"
  - "A.2.5"
  - "A.2.7"
  - "A.3"
  - "A.6.5"
  - "A.6.REL"
  - "C.2.1"
  - "F.6"
keywords:
  - "assignment predicate"
  - "direct assignment species"
  - "holder System"
  - "identity"
  - "maximal interval"
  - "performedUnderAssignment"
  - "system-role kind"
---

### A.2.1:4 - Solution

Declare each assignment relation species directly under `U.SystemRoleAssignment`. Do not give the family one universal participant signature. Every admitted species declares:

- `HolderSystemSlot : U.System`;
- one declaration-local `AssignedSystemRoleKindSlot` whose `ValueKind` is the exact local system-role-kind domain used by that species;
- its direct assignment predicate and applicability;
- every additional actual participant that changes the predicate or occurrence identity; and
- its occurrence-identity rule.

The `HolderSystemSlot` and `AssignedSystemRoleKindSlot` names are declaration-local SlotKinds. Their spelling does not create global slots. Their complete A.6.5 SlotSpecs state ValueKind, refMode, participant meaning, multiplicity, and any constraints.

#### A.2.1:4.1 - Simple Direct Species

When the holder and assigned kind exhaust the participants, establish what selects this system to supply the contribution in the kind’s definition. A stable test for membership alone leaves selection open. Could two appointments still differ? If so, use §4.2 ([§5.5](https://fpf.tools/A.2.1:5.5)).

#### A.2.1:4.2 - A Stronger Species Retains Its Real Participants

Hold the system, assigned kind and time fixed. Could two assignments coexist? What could end one while leaving the other in force? Now follow the same holder in the same role through a change of commission, position or installation. Would the previous assignment still cover the next act? Check what the appointment or installation rule keeps in force. If the assignment follows the commission, replacing the commission changes the assignment even when the duties continue without a break. If a commission, position, locus or other participant changes the predicate or occurrence identity, declare it in this species ([§5.3](https://fpf.tools/A.2.1:5.3) and [5.5](https://fpf.tools/A.2.1:5.5)).

The domain rule determines which values participate. A decision record, roster entry or evidence about a participant can help identify it. Find what brings the assignment into force under the appointment or installation rule. Where a record is involved, check how the entry is made. Could someone correct it without a new assignment, or could the assignment end before the entry changes? Check separately whether making that entry helps constitute the assignment.

If no current pattern admits the proposed participant kind or direct predicate, return `A.6.RCD missing-governor` for that specialized assignment. Do not hide the gap in an optional field.

#### A.2.1:4.3 - Occurrence Identity

Identify the event or circumstances that put the assignment into effect under the rule for that species. Follow the assignment until it ceases to be in force or one of the participants changes. A pause in the work can leave the assignment in force. A brief release followed by reinstatement separates two assignments even if no work fell due during the break. In the formal description one occurrence spans the maximal uninterrupted interval during which the direct assignment predicate is true for those fixed participant values. A later resumption is another occurrence.

A reference field ending in `...SystemRoleAssignmentRef` uses `U.RelationRef constrained to U.SystemRoleAssignment` and resolves to the exact occurrence while keeping its declared species recoverable.

An assignment assertion or occurrence description can state `assignmentInterval` with a temporal reference, start, end or explicit open end, and continuity claim. A later assertion may close an open interval while referring to the same world-side occurrence when obtaining was uninterrupted. Changed claim content is separately identified under C.2.1.

A gap in evidence establishes neither continuity nor a split. Retain what the remaining evidence settles. Where it leaves the predicate open, whether the assignment obtained remains `unknown`. Seek evidence of what kept the assignment in force or ended it during the gap ([§5.2](https://fpf.tools/A.2.1:5.2)).

Keep ordinary interval content here. When a positive temporal aspect itself becomes a relied-on object—its temporal reference, validity or currentness window, duration, cadence, rhythm, or interval structure—use `C.27.TA` for that aspect and keep the assignment occurrence separate. Use `C.27` only for the different question of whether a temporal claim is adequate.

Taxonomy, scheme, `KindSignature`, assertion, interval description, and selected publication form can be cited when they matter to interpretation or evidence. Only the species' declared participants and predicate determine world-side occurrence identity.

#### A.2.1:4.4 - One Strong Occurrence, Not a Generic Duplicate

For one species, different values of a required participant distinguish assignments even under one predicate, with the same holder, kind and period. A statement about the holder and kind alone can report that at least one such assignment obtains. If several assignments could give that same pair, the pair alone cannot identify one or tell us how many obtain. Use the species rule to check whether the other participants are determined. Recover any missing distinction and check continuity under §4.3. Keep precise Work attribution to the actual assignment ([§5.5](https://fpf.tools/A.2.1:5.5)).

Every admitted species supplies the common projection:

```text
holderSystem(RA : U.SystemRoleAssignment) = RA.HolderSystemSlot
assignedSystemRoleKind(RA) = RA.AssignedSystemRoleKindSlot
```

Reading off the holder and kind from an established assignment leaves all its participants in place and adds no occurrence. Keep the link to the assignment if the reader must recover those other participants. The two projected values alone can be identical for different commissions (§5.5).

#### A.2.1:4.5 - Assignment and Classification Are Independent

A C.3.2 judgment classifies one system under one local system-role kind for one signature edition and slice. An assignment occurrence relates participants under its species predicate. Either can be current without the other.

An assignment can be one membership feature only when the exact local `KindSignature` explicitly cites that independently obtaining predicate. A later `U.SubkindOf` result records monotonic implication among independently evaluated judgments; it creates no broader assignment. See [§5.1](https://fpf.tools/A.2.1:5.1).

#### A.2.1:4.6 - Demand-Driven Materialization

For a simple claim you can stop after stating which system was assigned, in what kind and under what conditions for the period in question ([§5.1](https://fpf.tools/A.2.1:5.1)).

Expose an occurrence identifier only when a receiver must distinguish episodes, cite the assignment as a participant, compare assertions, or preserve provenance. If a required participant or predicate is unresolved, state that missing basis and limit the claim. Use A.6.P to recover unclear relation meaning; return `A.6.RCD missing-governor` only when the recovered relation lacks an applicable governor. Never insert a dummy value or broaden the assigned-kind domain.

#### A.2.1:4.7 - Direct Neighboring Relations

| Current question | Direct exit | Why it stays separate |
| --- | --- | --- |
| Does the holder count under the system-role kind? | `A.2`, `C.3.2` | Classification is a four-input judgment, not assignment obtaining. |
| Can the holder do the Work? | `A.2.2` capability and fit | Assignment does not create ability. |
| Does the assignment satisfy a state predicate? | `A.2.5` | State has its own predicate, relation occurrence, and truth interval. |
| Which Method admits or organizes the Work? | `A.3`, `A.15` | Method and MethodDescription do not assign a holder. |
| Was Work performed under this assignment? | `A.13`, `A.15.1`, `F.6` | Use A.13 to identify the actual performer and A.15.1 to admit the dated Work independently. Because this question explicitly asks under which assignment the Work was performed, F.6 then checks that separate relation against the assignment already used by A.13. |
| Does a decision or installation help constitute this species? | the direct domain relation and species predicate | It matters only when the admitted species says so; an episteme is not a generic participant. |
| May I still sign off? Is the holder responsible, committed, permitted, authorized, or able to access something? | the admitted direct domain predicate, `A.2.8`, `A.2.8.PER`, or `missing-governor` | Evaluate the claim about the holder using the direct predicate and its declared participants. If the holder takes up the same role again, [does the permission name this holder, a kind or the former assignment?](https://fpf.tools/A.2.8.PER:4.2) [Is it still in force?](https://fpf.tools/A.2.8.PER:4.4) |
| What supports use of the assignment claim? | evidence, reliance, provenance, source-use, or publication pattern | Support concerns the assertion; it does not make the relation obtain. |
| Does a model-use structure change this receiving interpretation? | `A.1.1` plus the receiving assertion or use | It is not an optional participant of the assignment family. |

Assignment-establishing world-side relations and epistemic support are not interchangeable. A constituting decision or installation occurrence affects a species only when its direct predicate says so. Evidence can support relying on the assertion without constituting the assignment.

#### A.2.1:4.8 - Performed-Work Attribution

F.6 retains one direct attribution with a comparison-only projection:

```text
performedUnderAssignment(W : U.Work, RA : U.SystemRoleAssignment)
attributedPerformerSystem(W, RA) := RA.HolderSystemSlot
```

A.13 first identifies the actual performer `S`, and A.15.1 independently admits `W : U.Work` from its performance history, enacted Method, temporal extent, and containing-System relation.

F.6 is needed only for a **precise assignment-bound attribution**—when the current use must also say exactly under which assignment `W` was performed. It then establishes `performedUnderAssignment(W, RA)` against the same assignment already used by A.13 and requires `S = attributedPerformerSystem(W, RA) = RA.HolderSystemSlot`.

The projection exposes the assignment holder only for comparison with `S`; it identifies neither assignment nor performer. A missing or failed F.6 check alone leaves independently admitted Work intact; recheck an admission premise only when the same finding questions it.

`SystemRoleAssignmentSlot` in F.6 accepts any admitted assignment species because its `ValueKind` is the family `U.SystemRoleAssignment`. It is not a union of a generic relation and stronger non-assignment values.

Assignment does not prove that Work occurred. Work and assignment have separate identity rules; whether performed Work ends an assignment depends on the species predicate. For wording such as `RoleEnactment`, establish the actual performer under A.13, including the assignment in force. Use A.15.1 to admit the dated Work independently of F.6. When the question also asks whether the performer did this work under that assignment, test `performedUnderAssignment` separately (F.6). Do not create a duplicate run-time kind or occurrence.

**Which requests did the performances satisfy?** Start with the requests in force, including any for which no response arrived. For each one, establish whether it calls for a new performance, an existing result or both. Trace what actually supplied it. One performance can serve several requests when their terms allow it. If they require separate performances, can you match each request to a qualifying occurrence without using one twice? For a finite list with one performance due per request and eligibility decided per pair, try [matching requests to occurrences](https://fpf.tools/C.32.MWA.PP:4.7.1). If sharing is restricted to certain groups, test the permitted groupings together. A successful match establishes possible coverage. Failure rules it out only if the search covers all eligible occurrences and pairings or otherwise excludes every completion. Use the performance history to establish [which request each occurrence actually served](https://fpf.tools/A.2.1:5.5). Distinguish [performance under an assignment](https://fpf.tools/F.6:4.2), [fulfilment of an order](https://fpf.tools/A.15.1:12) and [fulfilment of a plan item](https://fpf.tools/A.15.2:4.5).

#### A.2.1:4.9 - Source Context Shorthand

`Holder#Role:Context@Window` is source notation, not the assignment ontology. Apply E.10.ROLE to recover the system-role kind or another meaning. Recover the object denoted by `Context` and its direct relation separately. It can be an actual system or Work locus, a claim scope, or a selected `BoundedModelUseStructure`; these have different kinds and uses.

If one assignment species depends on a structure or locus, its direct pattern declares that participant and stronger identity law. Otherwise keep the recovered object in the receiving assertion or use; never invent a generic context participant. To check who set the terms used in an exchange and what the receiver took them to mean, trace each distinction across the boundary ([A.1.1 §4.6](https://fpf.tools/A.1.1:4.6), [§5.4 below](https://fpf.tools/A.2.1:5.4)).

