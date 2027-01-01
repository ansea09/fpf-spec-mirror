---
chunk_kind: "child"
pattern_id: "C.30.ILC"
pattern_title: "Cross-Scope Architecture Residual Triage"
section_id: "C.30.ILC:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.30.ILC/C.30.ILC__006_archetypal-grounding.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.30.ILC — Cross-Scope Architecture Residual Triage"
  - "C.30.ILC:5 — Archetypal Grounding"
line_start: 86035
line_end: 86076
dependencies:
  - "A.10"
  - "A.22"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.28"
  - "C.29"
  - "C.30"
  - "C.30.ASV"
  - "C.31.ASAP"
  - "C.32"
  - "C.32.MLAO"
  - "C.32.PAD"
  - "D.3"
  - "D.4"
  - "G.5"
  - "G.6"
keywords:
  - "conflict across holon scales"
  - "cross-scope residual"
  - "declared scope"
  - "first architecture move"
  - "frustration"
  - "interlevel conflict"
  - "local repair"
  - "residual-bearing locus"
  - "structure kind"
---

### C.30.ILC:5 - Archetypal Grounding

#### C.30.ILC:5.1 - Which failure does the exchange explain?

**Where to look first.** In an assembly cell, the motion of each arm contributes to the cell’s cycle. The controller also supplies records for an audit. An assembly team retunes the arm controllers. Individual arms finish faster, yet the team reports more cell stoppages and more audit exceptions. Which effect, if any, follows from the change?

- For the stoppages, compare the time the arm controller takes to acknowledge a request with the interval the cell controller allows. Use the active configuration and the recorded reason for a stop to distinguish a timeout from a shortage of material. To explain an increase across jobs, also check which jobs and operating conditions were compared.
- For the audit exceptions, compare the records the retuned controllers supply with the information the auditor needs to settle the question under review. Changed audit criteria can produce more exceptions even if the controllers supply the same records.

If an exchange can return an acknowledgement no earlier than 10 seconds after a request and the receiver accepts it only within 5 seconds of that same request, the design cannot complete that exchange as specified. The two bounds already settle the design decision. To attribute a particular cell stop to this conflict, establish which request was outstanding at the deadline, whether a reply had arrived by then and which rule actually stopped the cell. A competing explanation matters when it changes the causal account or the action the recipient needs. Apply C.28 when attributing a change in the rate of stops across jobs to the retuning.

Where the cell can continue after a timeout, check the result of that alternative. If a particular stop prompted the inquiry, establish what triggered it. Counts of stops and exceptions tell the team where to investigate. The result of the investigation determines whether to change the exchange, the control functions, the evidence supplied for the audit or something else. Use C.30.ASV when a structural view helps establish that result.

**Should the team replace the interface?** On another job the cell must accept every valid acknowledgement, which can take up to six seconds, and report a missing reply within eight. The only setting is how long to wait. At the limit the cell processes an arriving reply before declaring it missing. Reporting takes no further time. Every wait from six through eight seconds works. For a wait of *w* seconds, the margins are *w* − 6 for accepting a reply and 8 − *w* for reporting silence (§4). Increasing the wait from six to seven changes the margins from (0, 2) to (1, 1). The two margins depend on the same setting and move in opposite directions. Every valid reply still arrives within either waiting period. A report of silence goes out one second later. If reporting instead takes two seconds after waiting, the latest permissible start of reporting is six seconds. Only a six-second wait now works.

Return to immediate reporting. Now a reply at nine seconds must also be accepted. A report that a reply is missing must be correct when issued. Up to and including second eight the late reply and a missing reply can leave exactly the same observations. No rule using only those observations can report the missing reply in time and avoid reporting the late one as missing. Could the sender supply evidence by second eight that distinguishes these outcomes? Return to [§4](https://fpf.tools/C.30.ILC:4) with the new exchange and its own failure possibilities.

**What remains after the restriction ends?** In a test rig, only one arm may train at a time during start-up. Afterwards both may operate together. Suppose the controllers keep their learned settings. At release, what settings can each arm have reached with and without the restriction? If nothing else can carry an effect forward and the same pairs of settings remain possible, the restriction leaves the same later possibilities under the same conditions (§4). Their frequencies could still differ. To investigate an actual effect on cycle time, compare available records and, where needed, repeated trials with and without the start-up restriction, using the same initial controllers, matched jobs and the same later operating rules. If the cycle times differ beyond ordinary variation between trials, could that difference persist at the same settings? Use what the controllers do and any comparable records first. Restore matching settings and repeat if the comparison could still change the conclusion enough to justify the work or if the trial is due. If matching the settings removes the difference, investigate how the early restriction could have acted through them. Before ruling out the target cycle time, check whether the team can change those settings in operation or reach the target by another permitted route (§4).

An auditor wants to reconstruct who acted. A public reader wants to compare counts. Those purposes are compatible. Ask whether both recipients need the same view of the controller log. Suppose the auditor can identify the operator only from a name in the export, and the publication rule excludes names. A single identical export cannot serve both uses under these conditions. Giving the auditor access to a separate view would let the publisher omit names from the public one. If instead the auditor can already consult the internal log, the proposed extra export may be unnecessary. Return to [§4](https://fpf.tools/C.30.ILC:4). With a single export, including the name for the audit conflicts with omitting it from the publication. If both formats are available, each use is possible alone. With separate views the auditor can identify the operator and the public can compare counts without seeing names.

#### C.30.ILC:5.2 - What belongs to the whole and what limits it?

A practitioner’s “system level” can refer to the cell as a whole or to a decision entrusted to the cell operator. Grinding and packing can compete for the same power supply even when neither controls the other. An inspection may belong to a delivery even when it finished before packing began. An inspection for another order can compete for the same inspector during packing. If hiding a drawing layer concealed an annotation needed to read the design, restore its visibility for that use. To change the equipment itself, identify what that change would make possible in use, maintenance or another affected activity.

**An application to method design.** The evidence available to a method depends on what its evidence selection submethod admits. Take a method for reconstructing how a community chose among variants of a practice. One of its submethods selects the evidence. Suppose it admits only the inventor’s account. In a community that chose by comparing results after the inventor left, only the groups’ records preserve the reasons for the choice. Improving the transcription of the inventor’s account leaves the decisive evidence out. Change the selection rule to admit records of the comparison and check which variants the groups actually considered. Revising the rule in a handbook changes the description. The investigation gains access to the evidence when the investigator applies the rule and obtains the records. If neither group kept its records and no other evidence can establish the reasons, [changing the rule](https://fpf.tools/C.30.ILC:4) still leaves the past choice unexplained. For a future comparison, arrange for the groups to record which alternatives they considered and why they chose as they did.

#### C.30.ILC:5.3 - Who can remove the constraint?

**Does the new layout change the flow?** A team redraws its module boundaries and reports more order-to-cash exceptions. For the proposed layout, trace one eligible order through the required handoffs and identify any new transfer the design imposes. For the current workflow, compare the handoffs actually used for comparable orders before and after the change. The redrawn boundaries may simply expose transfers that already occurred. A new transfer can justify inspecting its interface. Attributing the rise in exceptions to that transfer requires comparing its effects under the relevant conditions. Use C.30.TFS-REL for the flow and C.16 for the exception measure. Suppose an order specification permits an alternate handoff for returns under a stated amount. A qualifying return can use it under that rule. If another order requires the customer’s agreement to the change, the team can explain the delay and request the exception. The original handoff stays due until the agreement takes effect.

**Could the agent have acted differently?** An agent pursuing a local objective enters a mode the supervisor has prohibited. Could a local rule have prevented the violation? Use the information available to the agent before it acts. If it can exclude that mode and still do the required work, check that repair. Suppose two situations call for incompatible actions. If the agent still cannot tell them apart when it must act, even after all the local checks it can make, no local rule can secure both outcomes. Investigate an earlier signal or a change to who chooses. If the job itself could change, take that proposal to whoever can authorise it. Keep the prohibition in force unless it is lawfully changed (§4). [Which observations would suffice](https://fpf.tools/C.32.LCA:4.3)? Use `C.30.LCA` to check what the view shows. Establish safety, causality and gate decisions separately.

**Can the evidence be reused?** A reusable certification evidence set removes repeated evidence work for several product variants, but one variant has a hidden environment difference. Follow the test result to the operating conditions on which it depended. Compare those with the conditions for each variant. Where they differ, establish whether the original test covers the new range. If the summary cannot tell you, return to the test conditions in the source. Name the work and the evidence this affects. The practitioner uses `A.10` for source recovery and bounded reliance, and `G.6` when the provenance path must remain addressable. Check what the applicable certification rule accepts as evidence for that variant.

**When do we need other arrangements?** Several decompositions reduce local module work but each creates a different integration, control-rate, or evidence-reuse residual in another declared scope. `C.30.ILC` records the residuals and first architecture moves. If the team needs a residual-reducing candidate palette, stop the C.30.ILC use and apply `C.32.MLAO` for the residual-reducing frame and `C.32` for the candidate palette. Use `G.5` only when the palette or retained set must be declared as a selected-set result for downstream use. Return to [§4](https://fpf.tools/C.30.ILC:4) to distinguish an incompatibility from a failure of the options tried so far.

| Archetype | Without C.30.ILC | With C.30.ILC |
|---|---|---|
| Composition scales and scopes | A residual across component, system, episteme, publication-use, control, environment, or product-line scopes is called generic complexity. | The affected declared composition scales or declared scopes, the structure carrying the affected parts or scopes, the residual, and the first architecture move are named. Two drives each drawing 6 A meet their separate 8 A limits. If both currents are drawn from the same 10 A DC supply line, their total of 12 A exceeds its limit. If 6 A is sustained, staggering the starts still leaves 12 A once both are running. If 6 A occurs only at startup, the engineer can test a staggered schedule using the startup and running currents and the supply limit throughout. |
| Episteme as described holon | A diagram, measurement note, or conflict memo has its own structure, but a second description about it is interpreted as if it selected a repair. | In the account in §5.1, identify the assertions linking actions to named operators. Removing those links can leave public totals intact while defeating attribution from that account. Check whether the auditor has another source before proposing a separate view. Describing that conflict does not select a repair or authorise access. Use the applicable discipline to establish the evidence, measurements or decisions each claim requires. |

