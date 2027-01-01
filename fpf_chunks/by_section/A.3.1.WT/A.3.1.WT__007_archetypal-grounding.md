---
chunk_kind: "child"
pattern_id: "A.3.1.WT"
pattern_title: "Design and Interpret a Method Work Trial"
section_id: "A.3.1.WT:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.3.1.WT/A.3.1.WT__007_archetypal-grounding.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "A.3.1.WT — Design and Interpret a Method Work Trial"
  - "A.3.1.WT:5 — Archetypal Grounding"
line_start: 12411
line_end: 12492
dependencies:
  - "A.10"
  - "A.15.1"
  - "A.3.1.CC"
  - "A.3.1.FT"
  - "A.3.1.QM"
keywords:
---

### A.3.1.WT:5 - Archetypal Grounding

**SSFD workplace projects.** More than 300 engineers took part in the three-year automotive programme. Training led to supported workplace projects typically lasting four to six months. Of the first 100 project reports reviewed, 72 recorded SSFD use and 41 provided enough detail for further analysis. The investigators distinguished direct and indirect contributions to 95 reported instances of benefit across those 41 projects.

The published paper supplies report evidence. Apply §4.1(7) to establish an occurrence at the scale claimed. The project report, direct observation or other evidence can provide those grounds. Give the findings each source supports and identify any grounds still missing for admission or for crediting particular contributors. The slices below distinguish possible answers to the later questions without admitting Work by citation.

#### A.3.1.WT:5.1 - Preserve the Status Branch

Before using the replay, establish whether SSFD is an admitted Method for the current FPF use. If it is, each supported project occurrence may be tested for its own obtaining `enactsMethod` relation. If it is not, admit the workplace Work independently, retain the SSFD account as a candidate, and name the independently admitted Methods whose enactment relations obtain. The report statement “used SSFD” does not perform either admission automatically.

#### A.3.1.WT:5.2 - Representative and Discriminating Slices

| Slice | Reported project facts used | Evidence returned | Stop retained |
| --- | --- | --- | --- |
| Project 11 | The report concerns functional analysis of a new by-wire steering system and records 48 failure modes for four system functions, 44 new requirements and design rules, 44 test cases for individual systems, and 33 requirements and test cases for the overall system. | One bounded application account for checking whether description, representation, and support claims were usable in that project situation, plus the reported results and burdens available from the source. | A test case can be designed without having been run. These counts alone leave open steering performance, capability across the programme and the effect of SSFD alone. |
| Project 32 | The report exposes difficulty representing the relation between a closed-loop sensor and controller. | A discriminating representation difficulty for A.3.1.CC and an unlike-situation comparison for A.3.1.FT. A.3.1.CC uses the direct representation governor for the affected action and C.37 when a selection question remains; when a Method-specific cross-use profile is needed, it checks the affected action and cross-use dependency under C.37.MP:4.2. The report establishes neither selection result by itself. | Do not turn the difficulty into general Method failure or claim that Project 11 supplies the counterfactual. |
| 41-report evidence set | The investigators identified 95 instances of benefits in 41 project reports and examined how SSFD figured in those accounts, including uses of its outputs in subsequent work. | The documented outputs and the investigators' interpretation of the pathways can inform later comparison of domain results, burdens and evidence strength in C.11.MV. | An estimate of what would have happened without SSFD requires additional grounds. A claim about a participant's current capability requires evidence about that participant's work. |

**What would show that the model has lost feedback (§4.1.1)?** Some engineers modelled the main flow while leaving out control feedback. Suppose the next analyst must recover what the controller should do when the sensor reading changes. Find in the control specification what should make the controller switch commands. Choose two permitted cases that call for different commands and look at what the model shows before the controller acts. Keep the main flow the same if the installation allows that comparison. If the sensor measures the very flow you would have to hold fixed, check whether the flow alone already tells the analyst enough. To test timing, look for a change in the reading for which acting on the current and the preceding reading would give different commands. Compare what the analyst could tell when the command was due. An earlier and a later response may leave the same total (§5 of A.3.1.FT). If the same available information fits both cases but different commands are required, it cannot determine the command. To show sufficiency, derive the required command throughout the relevant range from the model and stated support. Identify any contribution from another source. Whether an analyst used that information is a separate observation question. The difficulty in Project 32 suggests this comparison but leaves its outcome open.

Use the reported workplace conditions, results, burdens and gaps separately for coherence, transfer and worth (§4.1).

#### A.3.1.WT:5.3 - EC-417 Early Stop

The [full EC-417 application](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#fpfreference169---choose-the-method-development-result-needed-for-release-ec-417) supplies the receiving problem, alternatives, calculations and the distinct limits used below.

The team retrieved the candidate and distinguished alternatives, including five individual stops. The tailoring test caught a stale edition. The tailoring operation remained incompletely defined, and nobody tested its stop for missing permission or authority. These observations give a baseline for support. None establishes entry to B2. Find the entry under `AD-EC417-B2-Trial-1` and the dated work up to the stop (§4.1, steps 7–8).

A stop before entry leaves no B2 trial to count. Include each trial that began in the trial count. Count it once among the failures if the team enters R, has a capacity failure or has a supplier-pinout/integration-bundle mismatch failure, even if several occur. Record every reason. The team can follow the supplier Method correctly, fail the B2 trial and still save the release through recovery ([FPF.Reference §16.9.8](https://fpf.tools/FPF.Reference:16.9.8)).

#### A.3.1.WT:5.4 - What survives a change to the calibration report?

This constructed case illustrates how later checks can reuse the same Work while reaching their own conclusions.

`M-Unit-Review-1` requires reviewers to identify units, normalize readings and check the tolerance before release. In this trial accept a pair within 0.1 K and withhold release on an unresolved discrepancy. `WP-ME11-1` plans two temperature-sensor calibration reviews that week. `S-Rep-1` has two identical readings in degrees Celsius. In `S-Disc-1` change only one label to kelvins, keeping both numbers. Direct comparison would still pass. Correct conversion now puts the difference beyond tolerance. Will this reviewer detect it and stop release with the same support and description?

The interpretation relies on `CAP-R17-1`: holder `Reviewer-17`; calibration-report-review Work family; temperature-sensor-report envelope; measure “four of four seeded unit cases detected with description edition 4”; current through day D30; qualification record `QR-R17-1`. The qualification, assignment, permission to inspect the report, and release authority remain different facts. The trial also records description edition 4 and the manually retrieved conversion table as A.15.8.MS support inputs.

Both reviews are admitted as Work by `Reviewer-17` in `Calibration-Team-A` enacting `M-Unit-Review-1`. `W-Rep-1` (10:03–10:10) accepts the report in seven minutes. In `W-Disc-1` (11:14–11:26, one table lookup) the reviewer converts, detects the excessive difference, stops release and returns the report for correction. Check both decisions against the readings and tolerance before using them as evidence of fit. Keep the WorkPlan, Work, decisions, timing and observation account distinct.

| Later use | Evidence returned | Stop retained |
| --- | --- | --- |
| A.3.1.CC coherence | The two occurrences identify the description edition and the operations followed; neither exposed an internal contradiction in this slice. | A.3.1.WT does not conclude that the whole MethodDescription or Method construction is coherent. |
| A.3.1.FT fit or transfer | The matched pair records one changed situation condition and the resulting task observations for one current holder. | One discriminating occurrence establishes no transfer to another holder, domain, tool, or qualification window. |
| C.11.MV practical worth | The domain decisions, seven- and twelve-minute burdens, lookup, and stop are available for comparison with named alternatives. | A task pass establishes neither net worth nor causal contribution. |

If only the design was ordered, a report pair with the stated controls, available reviewer, observation points and interpretation can complete it before `W-Disc-1` takes place. If that trial was ordered and the reviewer has yet to perform it, return `missing-performed-work` for the outstanding performance. If only the evidence is requested, an adequate earlier report of comparable Work may already settle the relevant question. State which observation it supplies and which conclusion it supports.

If the method itself has yet to be established, report `missing-method-admission` for the claim that this work enacted it. A missing qualification record can leave `missing-capability-basis` for a claim about the reviewer. If the claim needs a direct relation the evidence does not establish, identify that gap as `missing-direct-relation` (§4.1).

Suppose instead that an expert chose the pair and a trainee ran the comparison. Observing both actions lets us attribute the comparison to the trainee. For the design assignment, look first for work in which the trainee chose the contrast with the support they will have. If the assignment still turns on that ability and the evidence is insufficient, give the trainee another report and observe which contrast they choose (§4.1). If we also withdraw the conversion table, a failure with the changed units and reduced support leaves open which change mattered. Compare the effects of changing each condition alone before attributing the failure.

**What can the verdicts alone tell us (§4.4)?** In `W-Disc-1` we already know the reviewer converted the values. Suppose instead that future reports will show only whether each pair of readings passed the comparison. Could we tell three proposed rules apart? Assume the reviewer applies one rule without error to every pair in the trial. A stop withholds approval of that pair. The reviewer still examines every other pair. The three possibilities are to compare temperatures in common units, compare just the displayed numbers, or stop whenever the units differ. For this exercise accept a difference up to 0.1 K under the first rule and a numerical difference up to 0.1 under the second. A pass settles only this comparison. Each pair uses Celsius and kelvin.

One pass or stop cannot distinguish three rules. Keep the temperature fixed and change its numerical expression, then keep the number fixed and change the temperature. For a temperature reading, add 273.15 to the Celsius value to obtain the kelvin value ([NIST, SI Units – Temperature](https://www.nist.gov/pml/owm/si-units-temperature)).

| Proposed rule | 20 °C and 293.15 K | 20 °C and 20 K | Number of passes |
| --- | --- | --- | --- |
| Compare temperatures | Pass | Stop | 1 |
| Compare displayed numbers | Stop | Pass | 1 |
| Stop on mixed units | Stop | Stop | 0 |

With a decision per pair the two tasks suffice. If the first pair passes, that one answer already distinguishes the first rule. If only the total survives, the first two rules tie. No two such mixed pairs can give three distinct totals. Each pair can pass at most one of the first two rules, since the conversion shifts the number by 273.15. For distinct totals alongside zero, one rule needs at least one pass and the other at least two. Give one kind of agreement more weight. Add a third pair at the same temperature in both units, for example 10 °C and 283.15 K. The totals are now 2, 1 and 0 respectively. A colleague who sees all three verdicts can recover that same total. The two recipients can share one trial (§4.4).

**What if the first stop ends the entire trial?** On any first mixed pair, at least two rules would stop. The recipient could get the same final record under both. No ordering or number of later pairs can guarantee identification in that trial. We would need a different observation, such as a record of how the reviewer reached the decision, or permission to run separate trials under the same rule.

If the reviewer can switch rules between pairs in the full trial, two stops could also come from comparing numbers on the first task and temperatures on the second. And if the question concerns a requirement to convert, even a series of correct conversions could come from a reviewer free to skip them. Check the applicable procedure separately (C.11.MV:4.4). Return to §4.4 when the alternatives, permitted variation between tasks or observations available to the recipient change.

#### A.3.1.WT:5.5 - Did the developer notice that the trial needed revision?

Now investigate how the developer revises the test in §5.4. The reviewer still applies one fixed rule. Give the developer the three possible rules and the two pairs used when a verdict came back for each. Keep the earlier analysis of totals with the investigator. A replacement instrument processes one batch of exactly two mixed pairs. The team has only the instrument’s report and knows the submitted pairs. The developer can change one or both pairs before submitting the batch. In this example the developer is responsible for giving the team a way to identify the rule from the report, or for explaining why this cannot be done.

Suppose the new instrument returns only the number of passes. Asking the developer to “find two rules with the same total” supplies a way to detect a failure. To observe who notices that the old test has become inadequate, let the developer encounter the new reporting specification in the ordinary job. Check what they did before anybody requested a revision. Did they look for another source of the lost distinction, try to change the readings or show that no change to the batch would do? If you have already asked for a new test, you can still observe how they construct it.

**Predictions for the observer.** One account predicts that after finding a tie the developer will propose different readings and work out their verdicts. Another predicts that the developer will first classify all possible mixed pairs by which rules would accept them. Each pair adds at most one pass across the three rules. Two pairs therefore supply at most two passes, whereas three distinct nonnegative totals require at least three passes in all (0 + 1 + 2). The developer who derives this bound can rule out every change of readings before trying any.

A developer could also try new readings, then discover that bound. The final proof alone leaves the order open. If a program supplied the classification, the developer could still have devised the proof without having thought of grouping the pairs (§4.1.2).

**When should the old test survive?** Keep the job and work out what would follow if the replacement reported the position of the first passing pair, or zero if none passes. With the old pairs in order, the rules in the table give 1, 2 and 0 respectively. Alternatively, keep the total alone and ask only whether the reviewer follows the rule of stopping on every mixed pair. For the old batch, zero identifies that rule. Either of the other two gives one pass.

**Back to method development (§4.4.1).** Vary separately what the next performer can observe and what they must decide. This lets you compare attempts to change the method with a justified decision to retain it. To learn which attempt the developer made, you still need the work itself or evidence of it.

