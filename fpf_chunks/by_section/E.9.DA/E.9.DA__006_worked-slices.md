---
chunk_kind: "child"
pattern_id: "E.9.DA"
pattern_title: "Evaluate a DRR for Its Declared Authoring Use (Decision-Adequacy CharacteristicSpace)"
section_id: "E.9.DA:5"
section_title: "Worked slices"
source_path: "FPF-Spec.md"
output_path: "by_section/E.9.DA/E.9.DA__006_worked-slices.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "E.9.DA — Evaluate a DRR for Its Declared Authoring Use (Decision-Adequacy CharacteristicSpace)"
  - "E.9.DA:5 — Worked slices"
line_start: 125067
line_end: 125086
dependencies:
  - "A.19.ECS"
  - "E.10"
  - "E.19"
  - "E.21"
  - "E.22"
  - "E.23"
  - "E.8"
  - "E.9"
  - "F.19"
keywords:
---

### E.9.DA:5 - Worked slices

**Ordinary case — an overbroad wording DRR.** `DRR-ROLE-TRIGGER-03@2` selects this answer for an E.10 amendment and its named consumers: “replace every bare *role* with *system role*.” The review request fixes the use as authoring input for that amendment. The E.9.DA default floor is `3`.

Before assigning coordinates, the evaluator checks the wording problem, system-role practice, the strongest meaning-recovery alternative, misuse and recovery cases, and the predecessor text of the affected `A.6.5` consumer. `A.6.5:1` and `A.6.5:4.1` expose the omitted question. Does each occurrence denote a local system-role kind, or does it denote a relation-participant meaning, a declaration-local slot, an assignment, or an ordinary non-terminological use? The warning uses ‘role’ to name the ambiguous word. Replacing that quotation changes the warning. In the declaration distinguish the assigned system-role kind from the SlotKind designating the position.

The amendment already fails the required use. To choose the status, check §4.5. Here the required use remains the same, the choice of where to define the terms is settled and the record needs no split. The result is `repairBeforeDrafting`. The blanket replacement collapses distinct objects and uses into one term. First repair the DRR so it selects recovery of the intended meaning. Write *system role* for the local kind. Where the text denotes an assignment, participant meaning, SlotKind, or ordinary use, name that meaning. Reopen when the revised DRR distinguishes those uses, names the consumers that depend on the change, and the actual-host replay preserves precision and readability. The compact result suffices here.

**Reliance-bearing extension.** Suppose a named later comparison needs one stable result episteme, `E9DA-Result-ROLE-03@1`, but no Method, application, or Work identity. The complete result would still cover every coordinate; the following one-row excerpt shows the level of detail and why this value falls below the floor:

| Coordinate | Value | ShortRationale | EvidenceLocus |
|---|---:|---|---|
| `LexicalAndNamingClosure` | 2 | The rule gives a usable replacement in “A role value is confused with the system that holds it” when the value is the assigned system role. That is more than naming the issue (`1`). It would also replace the quoted word in the warning about ambiguous *role*, changing what the warning identifies. The rule supplies no way to distinguish that use, an assignment or a slot from the system-role kind, so it falls short of `3`. | `DRR-ROLE-TRIGGER-03@2`, selected-answer row, `A.6.5:1`, `A.6.5:2`, `A.6.5:4.1` |

The effective floor is `3`, so this row contributes to `repairBeforeDrafting`; another high coordinate cannot compensate. The result's bounded search basis names the wording problem, actual host, strongest meaning-recovery alternative, and the omitted question above. This comparison needs no Method, application, or Work reference. Include witness and evidence-use references only if it relies on them.

**Reviewing a decision distributed across several patterns.** The DRR selects the precision-restoration move, assigns positive responsibilities to selected loci, states the first drafting action, carries source payload into examples and conformance, and closes only the alternatives needed to explain the answer. Try drafting the explanation a practitioner will use before seeing the example. Can the author recover the source distinction there? Check the result against the original problem and compare the affected passages before and after the change (§4). To find the DRR adequate for drafting, establish that every required floor is met and no blocker remains (§4.5). A reliance-bearing evaluation may additionally publish coordinate values and an aggregate result, but the ordinary judgement does not wait for that apparatus.

**Architecture-impact DRR.** A decision record cites a diagram. Apply `ArchitectureSourceAndViewLossClosure` with that diagram held fixed. If a path drawn between two components could carry either a proposal or an authorised instruction, check which the decision relies on and what establishes the path’s use. Check which passages carry the decision and where the publication stops. A description locates material; it is neither the architecture, the decision, nor the assessment result. Open exact Method, application, Work, and result identities only when the reliance uses them; do not open one because another is present.

