---
chunk_kind: "child"
pattern_id: "C.32.ADA"
pattern_title: "Architecture Decision Adequacy Scales"
section_id: "C.32.ADA:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.32.ADA/C.32.ADA__005_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.32.ADA — Architecture Decision Adequacy Scales"
  - "C.32.ADA:4 — Solution"
line_start: 94896
line_end: 94963
dependencies:
  - "A.1.1"
  - "A.10"
  - "A.15"
  - "A.15.1"
  - "A.19"
  - "A.2.1"
  - "A.2.6"
  - "A.21"
  - "B.3"
  - "C.16"
  - "C.2.1"
  - "C.25"
  - "C.29"
  - "C.30.AD"
  - "C.30.ASV"
  - "C.32"
  - "C.32.ACE"
  - "C.32.ACS"
  - "C.32.ADR"
  - "C.32.CONWAY"
  - "C.32.FAIL"
  - "C.32.MLAO"
  - "C.32.P2S"
  - "C.32.PAD"
  - "E.13"
  - "E.17"
  - "E.21"
  - "E.22"
  - "E.24.PUB"
keywords:
  - "ArchitectureDecisionAdequacyEvaluation@Project"
  - "E.21 labels"
  - "architecture decision adequacy"
  - "complete coordinate set"
  - "declared use"
  - "method docking"
  - "no average"
  - "publication projection"
  - "repair target"
---

### C.32.ADA:4 - Solution

Evaluate the complete coordinate set for one declared use without averaging its values. Identify the blocking weaknesses and the repair that can make the intended use adequate. Retain a sufficient result; select further improvement when its useful contribution warrants the work.

#### C.32.ADA:4.1 - Shared value meanings

Use the same ordinal value domain and labels as `E.21`. ADA specializes what counts as expression for architecture-decision adequacy; it does not create a second scale.

| Value | Label | Architecture-decision adequacy meaning |
|---:|---|---|
| `0` | `absent` | The coordinate is not expressed for the declared architecture-decision use. |
| `1` | `namedOnly` | The coordinate is named or implied, but cannot support reliance, action, evaluation, or repair. |
| `2` | `partiallyExpressedForDeclaredUse` | The coordinate is present but incomplete, fragile, misplaced, or too narrow for the declared use. |
| `3` | `sufficientlyExpressedForDeclaredUse` | The coordinate can support the declared use in the current project, with limits visible. |
| `4` | `wellExpressedForDeclaredUse` | The coordinate has clear refs, boundaries, source-return, and repair path for likely project changes. |
| `5` | `exceptionallyExpressedForDeclaredUse` | The intended readers can recover the coordinate, its grounds and the choices left to them with minimal effort throughout the declared use. Where the use extends to another team, later situation or kind of holon, the expression supports that transfer and preserves relevant neighbouring coordinates. |

**What still costs the reader work at 4?** Take a question the reader must answer or an action they must take. Include cases where someone else revises the decision. Which grounds must they find again, which versions must they match and which differences must they resolve? Try supplying the missing connection at the point of choice. If it would remove repeated work while preserving the grounds and other required uses, that effort is still avoidable. To justify 5, explain which remaining comparisons the decision itself requires and why readers can make them directly throughout the declared use.

Values are ordinal content evaluations. They are not measures, averages, votes, maturity ladder names, evidence weights, assurance levels, gate statuses, or implementation approval.

The result-bearing coordinate row uses the E.21 label domain with an architecture-decision coordinate:

| Coordinate | Value | Label | ShortRationale |
|---|---:|---|---|
| `<ADA coordinate>` | `<0..5>` | `<E.21 label>` | `<for 1..4, why the lower adjacent value would understate the expressed content and the higher adjacent value would overstate it; for 0, why 1 would overstate it and what would raise or reopen; for 5, what makes 4 too weak and what would lower or reopen>` |

`5` is not required for every use. Stop conditions are declared before evaluation. A lower diagnostic floor may be used for exploration or internal discussion, but it does not make the decision ready for developer work, implementation commitment, or governance enforcement.

#### C.32.ADA:4.2 - Complete coordinate set

Evaluate every coordinate. If a coordinate is not live, mark it `notTriggered` only with a short reason grounded in the declared use. An established absence of required content can warrant a low value; an unperformed check or unavailable basis leaves the dependent value unestablished. Name that missing judgement, retain supported coordinate results and keep the complete evaluation as draft until its required basis is available. Do not use `notTriggered` to conceal that gap.

Assess each statement at the source needed for the decision. An omission in a memo can make the memo unusable for its audience. It leaves open whether the governing decision contains the missing provision. To judge transfer to another team, identify which information and help it will have. Take a task the team must perform, such as deciding whether a proposed change is allowed. First trace what the team could recover and justify in time from the instructions, sources and help it will have. Compare this with what the governing decision requires and permits. Do not count a difference you spotted only because you knew that decision as one the instructions explain. A trial on one task can expose a gap. For a judgement on a wider range, establish which differences across it could affect that work and examine them too. Reuse adequate evidence for that coordinate and its stated use. Claim that another team actually succeeded only when its performance is evidenced.

| Coordinate | What is evaluated | Repair when weak |
|---|---|---|
| `BoundedDecisionQuestionRecoverability` | Decision subject, described holon, exact `U.ClaimScope`, relevant A.2.6 `U.ContextSlice` membership, effective reference scheme, applicable plane, any time qualification required by the decision or use, status, and decision question can be recovered; a selected `BoundedModelUseStructure` is named only when it independently changes interpretation. | Repair the missing decision-subject, scope, slice, or model-use-structure assertion using `C.32.PAD`, A.2.6, or A.1.1. |
| `CandidateBasisAndSelectionTraceability` | Candidate palette, residual frame, comparison, selection, selected set, or reason no candidate-set question is live is recoverable. If the selection depends on which alternatives were possible, can you distinguish those the designers could not pursue, those they left untried and those they examined and rejected? | Check the [reach of the comparison](https://fpf.tools/C.32.PAD:4.1). Repair the missing candidate, comparison, or selection assertion using the applicable content in `C.32`, `C.32.MLAO`, `A.19.CPM`, `A.19.SelectorMechanism`, `G.5`, or `C.11`. |
| `AffectedStructureAndDescriptionAdequacy` | Affected selected structures, views, architecture descriptions, correspondence, structural-information lens uses, and source-return are recoverable. | Repair the missing structure, description, correspondence, or lens-use assertion using `C.30`, `C.30.ASV`, `C.30.AD`, `A.6.F`, `A.6.M`, or `C.29`. |
| `ArchitectureCharacteristicTradeoffAdequacy` | Architecture characteristics, criteria rows, Q-Bundles, eval readings, accepted losses, and guardrails are explicit. | Repair the missing characteristic, criterion, reading, loss, or guardrail assertion using `C.32.ACS`, `C.32.HCS`, `C.25`, `C.32.ACE`, `C.16`, `C.31`, or `C.31.ASAP`. |
| `MethodAndWorkDockingAdequacy` | Can a team find what the parts must achieve together, which services must continue, what each affected part must deliver, which constraints still apply, what it can decide and when its choices need coordination? When the decision prescribes a procedure, establish which one and on what authority. Where it leaves the method open, can the team choose a way to deliver those results together within the applicable constraints and honour any commitments it has made? For a decision to start, check capability, permission and readiness for the work in either case. Name the intended System when readiness depends on its identity. For performed work, identify the acting System and the extent of its Work. Actual Work retains its obtaining A.13 assignment basis even when the record omits separate assignment fields. Explicit assignment refs and F.6 are added for precise assignment-bound attribution; responsibility remains independently governed. | Repair a missing decision boundary through `C.32.PAD`. For the claims the decision relies on, repair the missing MethodDescription, Method, A.13 performer basis, A.15.1 Work fact, optional assignment species and F.6 attribution, responsibility predicate or missing governor, readiness, or expected-effect assertion using `A.15`, `A.15.1`, `A.15.2`, `A.15.5`, `E.8`, `E.11.PUR`, `A.6.RCD`, or `C.24`. |
| `ArchitectDeveloperSplitAdequacy` | Structures fixed by the decision, refinement left open to developers, holon-transition or BOSC-triggered boundary refs, and source-return condition are explicit. | Repair the split or claim-kind assertion using `C.32.PAD`, `A.15`, or `B.2.P`; use `B.2` only when whole reidentification is triggered. |
| `PublicationProjectionAdequacy` | ADR-like or other publication projection carries the needed section functions for the declared readers. | Use `C.32.ADR` for the needed projection and `E.24.PUB` for the publication occurrence, form, carrier, audience and availability; add `E.17` when a source-backed face and source return are needed. |
| `EvidenceEvalAndGateExitAdequacy` | Eval, evidence, assurance, gate, or institutional-governance assertions are named only when live, with their exact predicates and subject-pattern locators. | Repair the assertion using `C.32.ACE`, `C.16`, `A.10`, `B.3`, `A.21`, or the named institutional-governance content. |
| `EvolutionAndReopenConditionAdequacy` | Reopen, supersession, stronger-source return, and changed-context triggers are clear. | Repair the reopen, supersession, archive/front, improvement, or source-currentness assertion using `C.32.PAD`, `C.32.FAIL`, `C.18`, `C.19`, or `E.23`. |
| `TransformerTransformedCorrespondenceAdequacy` | Required correspondence between a separately typed influence-source architecture and the transformed-side architecture is recoverable when the decision depends on it. Keep a modal or unresolved synthesis frame distinct from an exact row about an obtaining influence occurrence under `C.32.CONWAY`. | Use `C.32.CONWAY` to repair the correspondence frame or exact pair row. Use `A.15`, `A.3.4`, `A.3.4.P`, or `E.18` only for a separately current Method/Work, actual-change, or flow-structure claim. |
| `NonOverreadAndSubjectAssertionAdequacy` | The decision, description, publication, Method, eval, evidence, assurance and gate claims retain their distinct meanings and applicable definitions or tests. Exact predicate or ClaimGraph identity is needed when the claim or intended reliance depends on it. | Repair the overread, relation, wording, or name using `A.7`, `A.6.P`, `E.10`, `F.18`, or the subject pattern for the unresolved question. |
| `ConsequenceAndRepairGuidanceAdequacy` | Consequences, accepted losses, weak coordinates, and next repair instructions are actionable for the declared use. | Repair the missing consequence, projection function, or coordinate assertion using PAD, ADR, or the coordinate-specific subject pattern. |

#### C.32.ADA:4.3 - Use-specific stop conditions

Declare the use before scoring. Common uses:

| Declared use | Ordinary stop condition |
|---|---|
| Internal architecture discussion | Every triggered coordinate is evaluated; `0 absent` coordinates block reliance, and values below `3 sufficientlyExpressedForDeclaredUse` name the patterns or sources that must be repaired. |
| Ready for architecture review | No triggered coordinate below `3 sufficientlyExpressedForDeclaredUse`; candidate basis, trade-off, affected structures, work split, and reopen condition are strong enough for reviewers to inspect by value. |
| Ready for developer work or implementation commitment | Every triggered coordinate is at least `4 wellExpressedForDeclaredUse`. Establish that the versions, operating conditions, permissions and choices on which those findings depend can hold together for the implementer’s work. A qualified end-to-end result can supply this ground for the conditions it covers. When operating conditions or choices remain open, establish that the instructions work across the required combinations or that authorized participants can adapt in time with the information available. A lower diagnostic floor can serve a separately declared diagnostic use. |
| Ready for ADR-like publication | Check the publication functions, including status and access to the source, under `PublicationProjectionAdequacy`. Check supersession and when to return under `EvolutionAndReopenConditionAdequacy`. Require at least `4 wellExpressedForDeclaredUse` for both and for other coordinates needed for the declared publication. If developers will rely on the record for their work, apply the developer-work test as well. |
| Ready for governance enforcement | Every triggered coordinate is at least `4 wellExpressedForDeclaredUse`; enforcement status requires a separate current gate, evidence-use, assurance, or governance result. |

Use these as ordinary defaults. A project can declare stricter stop conditions. It must not weaken a triggered coordinate by hiding it under an average, and it must not call a diagnostic result ready for developer work or governance enforcement.

#### C.32.ADA:4.4 - Locate the repair

For each unsupported use, find the first point where the reader lacks a necessary fact, permission or instruction. Compare what the decision settles with what its publication makes available in time. If the decision supplies what is missing, check whether the reader could find and apply it at that point. Restore authorised access or revise how the record leads the reader to the instruction (C.32.ADR §4). Where the decision itself leaves a gap, identify who can supply the missing contribution or settle the open question. If the required provisions cannot be used together, identify which ones conflict and who could reconcile them. Recheck the findings that depended on the change (§§4.2–4.3). See the complete OrderFlow evaluation in §5.

