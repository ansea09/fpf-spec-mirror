---
chunk_kind: "child"
pattern_id: "A.11.OP"
pattern_title: "Decision-Relevant Least Action and Operational Parsimony: When to Make a Step Mandatory"
section_id: "A.11.OP:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.11.OP/A.11.OP__006_archetypal-grounding.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.11.OP — Decision-Relevant Least Action and Operational Parsimony: When to Make a Step Mandatory"
  - "A.11.OP:5 — Archetypal Grounding"
line_start: 33222
line_end: 33273
dependencies:
  - "A.10"
  - "A.11"
  - "A.11.OP"
  - "A.15.1"
  - "A.15.7"
  - "A.19"
  - "A.3.1"
  - "A.3.2"
  - "B.3"
  - "C.11"
  - "C.11.DUA"
  - "C.19.2"
  - "C.42"
  - "E.11.PUA"
  - "E.11.PUR"
  - "E.13"
  - "E.23"
  - "E.5"
keywords:
---

### A.11.OP:5 - Archetypal Grounding

#### A.11.OP:5.1 - Duplicate status update and deterministic publication build

**Example of judging a duplicate by its use.** A team proposes a second status update before a repair decision. The team decides as soon as it receives the first update. A repeat would supply the same current facts and do nothing to bring the decision to anyone’s attention. The team can already choose whether to repair, stop or publish. No one needs a second report for assurance or recovery, and the first remains available. The team can set the frequency and owes no repeat. It leaves the second update optional.

**Example of deciding when to repeat a necessary operation.** The team also prepares a publication. Given the selected sources and settings, a deterministic build produces that edition. When the edition is missing, the team keeps the build because it creates the publication. After a build, the team can compare the selected inputs, including the build tools and settings, with the recorded inputs and verify the resulting file. If the order calls only for the edition and the verified file meets the delivery terms, the team can use it. If the record omits a setting that affects the output, the team must establish the match another way or rebuild. When the order includes an independent rebuild to check reproducibility, the team performs it and compares the outputs. The first copy then serves as a basis for comparison. The publisher decides whether to release the edition.

#### A.11.OP:5.2 - Exploration whose value appears in a later decision

**Example of a step whose value depends on a later choice.** A maintenance team is considering two methods for a recurring seal failure. Next week it can use Method A, use Method B or defer the repair. An investigation today could distinguish a fault that A addresses best, one that B addresses best, and a third case in which the team still cannot identify a suitable repair. The team would take the same immediate action on the equipment in all three cases.

Would the findings change next week’s choice? Compare the team’s best decision now with the decision it could make after each finding.

Suppose the team can choose any of the three courses. Without this investigation it will learn nothing more about the fault before deciding. Compare investigation, rework and deferral in interchangeable hours of effort over the same period. Minimise their expected total. The team assigns probabilities of 0.4, 0.4 and 0.2 to the three cases.

| Decision | Fault best addressed by A | Fault best addressed by B | Repair remains uncertain |
| --- | --- | --- | --- |
| Method A | 0 hours | 10 hours | 5 hours |
| Method B | 10 hours | 0 hours | 5 hours |
| Defer repair | 4 hours | 4 hours | 4 hours |

Without the investigation, A and B each cost five expected hours and deferral costs four. Suppose the investigation reliably identifies which column applies in time for the choice. Choose A in the first case, B in the second and defer in the third. The remaining expected cost is 0.2 × 4 = 0.8 hours. The information could therefore save 3.2 hours before counting the work to get it.

At one hour for the whole investigation, the expected total is 1.8 hours. The team investigates and uses the finding to choose.

At five hours for the same investigation, the expected total is 5.8 hours. The team defers on the information it has. A finding that arrives after the decision also loses this use. The cost comparison applies within the stated operating rules.

Now change the forecasts so that the team would choose A on every plausible finding. If nothing else depends on the investigation, choose A directly. The earlier comparison made the cost of inquiry decisive. Here the inquiry has lost its contribution to the decision.

#### A.11.OP:5.3 - Assurance evidence with an unchanged operating decision

**Example of preserving evidence while dropping duplicate work.** A release authority relies on evidence from a pressure-system check. The team expects the check to confirm its operating decision. Without the evidence the authority would lack grounds to accept the exposure associated with release. The check therefore contributes to assurance.

Establish the assurance needed for this release under the applicable rule, using `B.3` and the relevant evidence pattern. The release decision rests with the authority that uses that evidence.

A local rule also calls for retyping the accepted record. Everyone relying on it already has the original. Retyping adds no independent verification and would take the technician’s only hour available for correcting an identified defect. The body empowered to amend the rule can do so today. The team proposes accepting the original, keeping the check and using that hour for the correction.

Once that change takes effect, the technician can use the original. If the change comes too late, the technician follows the current rule or uses an authorized procedure to put the release on hold.

#### A.11.OP:5.4 - Recovery cue and discriminating language

**Example of a recovery aid.** After an interruption, a progress marker tells the analyst where to resume a long analysis. Without it, the analyst could repeat completed work or miss an unfinished part. On a short job where the analyst can already see where to resume, the marker is optional.

**Example of a distinction that changes the remedy.** A team has chosen a Method with a check that would have caught a fault. Compare the instructions available to the team at the time with the agreed check. Trace the team’s actions through the observations or test records for this job. If the records are inconclusive, look for evidence of the check itself or ask the team. Leave performance open if the evidence still falls short. Derive when and how to check from the instructions, available references and preparation the team is expected to have. Supply any missing step the instructions should teach. If the team skipped the check, investigate why where that would change the remedy. A report used to choose the remedy needs to distinguish the Method, its description and its performance.

#### A.11.OP:5.5 - Speculative compliance without a receiver

**Example of a proposed rule without a known use.** A team proposes preparing a compliance packet on every job for unspecified future reuse. The team finds no applicable duty or decision, delivery, assurance or recovery that depends on the packet. It leaves preparation optional.

Reconsider that choice if a participant identifies a use or an applicable duty. For a duty, check which jobs it covers and when it took effect.

