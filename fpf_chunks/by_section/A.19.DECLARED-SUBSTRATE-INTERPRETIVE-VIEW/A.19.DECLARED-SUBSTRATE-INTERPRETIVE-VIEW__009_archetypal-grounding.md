---
chunk_kind: "child"
pattern_id: "A.19.DECLARED-SUBSTRATE-INTERPRETIVE-VIEW"
pattern_title: "Interpretive Views of Declared Source Sets and Search/Outcome Spaces"
section_id: "A.19.DECLARED-SUBSTRATE-INTERPRETIVE-VIEW:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.19.DECLARED-SUBSTRATE-INTERPRETIVE-VIEW/A.19.DECLARED-SUBSTRATE-INTERPRETIVE-VIEW__009_archetypal-grounding.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "A.19.DECLARED-SUBSTRATE-INTERPRETIVE-VIEW — Interpretive Views of Declared Source Sets and Search/Outcome Spaces"
  - "A.19.DECLARED-SUBSTRATE-INTERPRETIVE-VIEW:5 — Archetypal Grounding"
line_start: 42409
line_end: 42445
dependencies:
  - "A.0"
  - "A.19"
  - "A.19.SOURCE-SET-SPACE-SUBSTRATE"
  - "A.6.3"
  - "A.6.P"
  - "C.19"
  - "C.24"
  - "E.17"
  - "E.17.0"
  - "E.24.PUB"
  - "G.10"
  - "G.2"
  - "G.5"
keywords:
  - "DeclaredSubstrateAtlasView"
  - "DeclaredSubstrateInterpretiveView"
  - "TraditionAtlasView"
  - "TypedSetViews"
  - "atlas-form interpretation"
  - "declared-substrate interpretive view"
  - "interpretive qualifiers"
  - "interpretive-only reading"
  - "thin interpretation"
---

### A.19.DECLARED-SUBSTRATE-INTERPRETIVE-VIEW:5 - Archetypal Grounding

#### A.19.DECLARED-SUBSTRATE-INTERPRETIVE-VIEW:5.1 - System

The QD archive identifies the tested configurations of a system (§5.1 of A.19.SOURCE-SET-SPACE-SUBSTRATE). A reader asks which members of this archive are neighbors of candidate p under its declared metric.

In this constructed case, `Archive-12` uses `BehaviorCharacteristicSpace@ed=12` and `ArchiveNeighborhoodMetric@ed=4`. The archive lists q and r as its only members besides p. The declared neighborhood criterion is distance at most 0.3. Distances from p to q and r are 0.2 and 0.8 respectively. An ordinary `DeclaredSubstrateInterpretiveView` groups q with p and leaves r outside that neighborhood, showing the criterion alongside the grouping. The source Coordinates and metric remain recoverable. Now try distances of 0.29 and 0.31 instead. Only the first qualifies. Both round to 0.3 to one decimal place. Give the reader the unrounded distance or the result of applying the threshold before rounding (§4).

This grouping answers the neighborhood question. No fuller atlas is needed. Now ask which candidate the developer could produce from p in one edit. The same distances fit a generator offering only q and one offering only r. Show the permitted edits alongside the distances (§4.9). A permitted edit producing the target establishes one-step reachability. To exclude it in one step, bound or characterise all direct successors. To exclude a target even after several steps, compare p with the target. Look for a difference none of the permitted edits can remove. For instance, if edits only swap two tests, each test keeps its number of occurrences. A target with one extra test is then unreachable. More generally, prove that some condition holds at p, survives every permitted edit and fails at the target. Absence from a sample of edits leaves the question open.

#### A.19.DECLARED-SUBSTRATE-INTERPRETIVE-VIEW:5.2 - Episteme

What can readers infer only by connecting several views of the same source set? Here they want to know where a profile from a SoTA palette appears in the archive or on the front and which estimate of adoption outcomes, if any, applies to it. To match the entries, trace each to its source profile and how the entry was derived (§4.5). An atlas can show these links and the qualifications on comparisons across scales while keeping the palette accessible.

The active interpretive head is `DeclaredSubstrateAtlasView`. It reads one declared palette-facing substrate line whose source-set family remains `TraditionPalette`, whose active derived view remains `TraditionFront`, and whose base palette remains recoverable through `SoTAPaletteDescriptionId`. The cited spaces stay explicit as `TraditionComparisonSpace@ed=3` and `AdoptionOutcomeSpace@ed=2`. The atlas reading keeps together the declared set views `TraditionFront` and `TraditionArchive`, the `OutcomeMapRef` value `PaletteToAdoptionOutcomeMap@ed=1`, the distortion note `CrossTraditionComparisonLossNote@ed=1`, and the local `G.2` specialization `TraditionAtlasView`.

The reader can trace a particular profile to the palette, check whether it appears in the front, and inspect its estimated adoption outcome under the named assumptions. If the task is to explain why a profile was selected, the selection rule and its application must support that explanation. Showing it in the front establishes its recorded membership. Keep the loss note with comparisons that depend on it. Several views can support one explanation while retaining the same base palette.

#### A.19.DECLARED-SUBSTRATE-INTERPRETIVE-VIEW:5.3 - Boundary anti-case

One note starts from "atlas view" language, then quietly changes the base outcome posture and argues that only one shortlisted tradition should remain live.

The changed-relation and retention claims need their own governing patterns.

The author can compare a hypothetical mapping with the declared one under `A.19.SOURCE-SET-SPACE-SUBSTRATE:4.8`. A revision of the shared mapping belongs to its authorized maintainer. Use `C.19` for the claim about which candidate traditions remain live and `G.5` for a declaration of a selector outcome.

#### A.19.DECLARED-SUBSTRATE-INTERPRETIVE-VIEW:5.4 - Use-situation spread

Use the interpretive-view family this way across different working situations:

| Working situation | Choose | What must stay explicit | Common miss avoided |
| --- | --- | --- | --- |
| Archive-side QD line that only needs one metric cue so the reader can see local neighborhoods | Thin interpretation | One base substrate, one inspection question, one active source set, and the specific metric qualifier doing work. | Forcing atlas form into a case that only needs one simple reading aid. |
| Palette-first synthesis line that really needs several declared views, spaces, declared map refs, and loss notes held together | Atlas interpretation, with `G.2` when the case is tradition-facing | The base palette, derived view, cited spaces, qualifying map-ref/distortion refs, and the connections needed to answer the inspection question. | Letting the most salient visible atlas overlay replace the palette-first base line. |
| Derived tradition/front note that only needs to remind the reader how to read one already-declared substrate | Thin interpretation | The inspection question, derived-view recoverability, and the base palette when it would otherwise disappear. | Treating every derived tradition reading as if it were already full atlas work. |
| Passage that starts changing the outcome posture, survivor set, or publication result | Do not use this pattern | The boundary out to substrate repair, publication, or policy stays explicit. | Smuggling retargeting or policy decisions into interpretive-view prose. |

