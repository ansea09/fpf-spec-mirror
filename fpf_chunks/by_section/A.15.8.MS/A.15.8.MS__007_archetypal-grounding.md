---
chunk_kind: "child"
pattern_id: "A.15.8.MS"
pattern_title: "Configure Methodological Support for Work"
section_id: "A.15.8.MS:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.15.8.MS/A.15.8.MS__007_archetypal-grounding.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.15.8.MS — Configure Methodological Support for Work"
  - "A.15.8.MS:5 — Archetypal Grounding"
line_start: 38098
line_end: 38262
dependencies:
  - "A.15.8"
  - "A.19"
  - "A.3.2.DE"
  - "C.37"
keywords:
---

### A.15.8.MS:5 - Archetypal Grounding

#### A.15.8.MS:5.1 - Minimal One-Task Manual Replay

This constructed replay shows the cheap branch. The named Method and MethodDescription editions are admitted. `CalibrationEngineer-5` is an independently identified System meeting the local `MethodMaterialRetrieverRole` criterion by controlling material selection. The declared `CalibrationRetrievalAssignment` species assigns that kind when service designation for family-B retrieval and access to its material obtain. Those stipulated facts establish `RA-CalEngineer5-Retrieve-B` throughout both retrieval intervals.

The two retrieval Works occur within the admitted containing System `CalibrationPreparationService-1` on 27 August 2026: `W-ME10-Retrieve-Cal-B-0` from 08:00 to 08:02 UTC and `W-ME10-Retrieve-Cal-B-1` from 08:05 to 08:07 UTC. Their performance histories independently establish enactment of the admitted `MethodMaterialRetrievalMethod-1`; no assignment-bound attribution is needed for this comparison.

`CalibrationEngineer-5` must retrieve the current description of admitted Method `M-Calibrate-Sensor-B` for planned calibration Work. The pass criterion is: return `MD-Calibrate-Sensor-B-v4`, its current status, applicability to sensor family B, and the instruction to stop if the serial class is unknown. The failure criterion is return of another edition or omission of current status, applicability or stop.

This is one receiver and one action. Candidate `REP-Cal-B-Retrieval-1` is a `C.2.1` episteme whose claim content is expressed in the maintained index row. Its use claim is that v4 is the current family-B description and carries the unknown-serial stop for this retrieval. It exposes currentness, applicability, the stop, and publication link; it withholds a stable audit digest and makes no capability, permission, authority, Work, or calibration-result claim.

The A.15.8.MS task row is the owning domain result for this use and carries the receiving task criterion, observation, and return. That one embedded realization supplies the complete one-result/one-use selection boundary, so the `C.37` direct exit applies: no C.37.MP profile row and no duplicate standalone C.37 account are created.

A later decision that relies on the retrieved content needs the grounds and qualifications required by its claim. Add the A.10 path and disposition when that source-to-use account must remain replayable.

The initial shared-folder route contains v3 and v4 but exposes neither currentness nor applicability. In `W-ME10-Retrieve-Cal-B-0`, the user retrieves v3; the task returns `task-fail[wrong-edition]` without changing either edition or admitting a capability claim.

| Candidate configuration | Criterion coverage and burden | Disposition |
| --- | --- | --- |
| Rename v4 to “FINAL” and leave both files in the folder | Cheap, but the label supplies no governed currentness relation, applicability, or stop and obscures why v3 remains. | Insufficient for the declared criterion. |
| Add one manually maintained index row naming the Method, v4, currentness basis, family-B applicability, unknown-serial stop, and publication link | Covers every current criterion with one new episteme and no new platform. The folder remains a carrier; the index does not become the Method, publication occurrence, Work, or authority. | Retain as the only currently supported sufficient configuration for this one-task set; this does not exclude the untested portal. |
| Build a search portal with automated recommendations | Could add later functions, but no present criterion requires them and their provider, access, suggestion-use, and authority relations are ungrounded. | Untested and larger than this one-task need; do not claim failure. |

The repair adds only the retained index row and its maintained currentness cue. In `W-ME10-Retrieve-Cal-B-1`, the same user retrieves v4, reports that v4 is current and applies to family B, states the instruction to stop if the serial class is unknown and applies it. The receiving task result is `task-pass` for this retrieval action, so the use-bounded row disposition is `select` inside the stated v4/family-B window. Return if the source edition, currentness cue, applicability, unknown-serial stop, or task observation changes.

For the bounded set containing only this task, the currently supported set is the singleton containing the index row: the rename route is insufficient by its declared missing features, while the portal remains untested and is not ruled out as logically insufficient. This establishes neither unique sufficiency nor multi-task minimality, Method fit, general user capability, a selected A.22 structure, or worth in another project.

If the maintained index and matching observed retrieval result are already available when this same bounded task is raised, check that the edition, currentness basis, task conditions and acceptable burden still apply, then finish with the adequate route. No portal comparison or new minimality claim is needed. A new audit task, changed stop or defeated currentness cue reopens the affected adequacy question; the next replay shows why.

##### A.15.8.MS:5.1.1 - Configure a Tailoring Aid and Repair Its Failed Check

Extend the constructed calibration setting with a different task: prepare a plan for one named sensor using the permitted choices in the current MethodDescription. This example concerns support for that preparation; it does not report a real calibration or establish its effectiveness.

Assume the following domain facts are supplied with the admitted v4 description: the planner may select an approved fixture whose working interval contains the sensor's required interval, but must retain the prescribed test points, acceptance rule, and unknown-serial stop. The current fixture register already establishes approval and intervals; matching numbers alone would not establish approval. The user's assignment, permission and required preparation are also assumed independently established for this bounded planning task.

The input is sensor B-17 with a required interval of 0–10 V, description v4 and two currently approved fixtures in the register. F10 covers 0–10 V and F5 covers 0–5 V. A valid plan names B-17, the v4 edition and a fixture whose approved interval covers the whole requirement, including both endpoints. It retains the prescribed test points, acceptance rule and serial-class stop. If the sensor class, approval or interval cannot be established, identify what prevents a decision. When the register is complete and current, its entries can show that no permitted fixture covers the required interval in compatible units. Then the planner can report that the available fixtures do not permit a plan under v4. The planning result carries no authorization to perform the calibration.

Configure one local planning worksheet to consume those inputs. Its tailoring rule is: establish sensor class and the register's currentness; check approval and convert to a common scale and unit. For closed intervals require `fixture lower bound <= required lower bound` and `required upper bound <= fixture upper bound`. At a shared limit check inclusion if intervals can be open. Copy the allowed selection into the plan while retaining v4's fixed operations and stops.

Selecting a parameter within these declared options creates a plan for this case; it does not by itself alter reusable Method semantics. If the task needs a new acceptance rule, return to Method design and A.3.1.MV instead of silently editing the template.

In the first constructed planning attempt, the worksheet lists both fixtures but checks approval only. The user chooses F5 and obtains a plan labelled ready. The task fails: 5 V does not cover the required upper bound of 10 V. The register and v4 rule are correct, so the repair belongs to the worksheet's omitted interval check. Add that check before export.

In a separate repeat of the same task the worksheet rejects F5. It covers 5 V, but values above 5 V through 10 V lie outside its working interval. F10 covers the full requirement, and its plan retains the prescribed operations and stops. With an unknown serial class the planner stops before fixture selection. If B-17 instead requires 0–12 V and these two entries exhaust the current approved register, both fixtures fall short. The planner can give that definite answer from the available evidence.

These are stipulated observations in the constructed replay. A receiving claim that distinguishes dated Work occurrences must supply each occurrence's A.13 and A.15.1 basis.

The repaired sheet supports this plan adaptation under the stated v4, register and task conditions. A new register reopens approval, coverage and currentness. A new tailoring rule reopens plan construction. Return a failed repeat to the check that failed. Retrieval, a ready label or success here cannot establish release authority, general capability, Method fit or calibration performance.

**When should the successor try again?** Take a further case under v4. A 0–12 V sensor awaits confirmation of class B and approval of a suitable fixture. The planner agrees to reopen planning once, as soon as both arrive. Either confirmation may come first and repeat. With a current register and class record, check both and whether planning has already reopened. For notices alone, assume no withdrawals or unfinished processing at handoff and use A.15.8 §4.2 step 4. A reminder that says “still waiting” loses which confirmation is missing. On receiving a class notice, the successor cannot tell whether to reopen or keep waiting.

For a test that includes preparation, give access to the current records through the agreed route. Before pointing out the approvals, observe who notices their joint effect. Can the successor now prepare a valid plan with the new fixture? A monitor can reopen the case without making that choice. A worksheet can select the fixture before its user ever sees the alternatives.

**What if the worksheet supplier leaves (§4.1, step 11)?** The planner can still run the local sheet. A new approved fixture covers 0–12 V, but the sheet offers only F5 and F10. The successor checks the register and finds that the sheet reads a copy the supplier used to update. Reopening the case cannot put the new fixture on that list. With permission to change the source and continued access to the register, the successor connects the sheet to the current entries. Can another planner now obtain the new fixture choice, reject F10 for this sensor and still stop when the class is unknown?

Suppose the successor must also teach others how to find a fault of this kind. Trace the missing fixture from the current register into the entries the sheet reads, then through its interval test. If it never reaches the test, inspect the copy and its update. If it reaches the test and fails, compare the tested bounds and rule with the approved ones. To assess what a planner thinks of independently, use work that shows the first investigation before a hint. If needed, use a fresh task with ordinary access to both stages. If access itself points out which test to try, the observation concerns what the planner did with that help.

#### A.15.8.MS:5.2 - Two-Task Trade-off with Two Retained Candidates

Extend the constructed case with a second mandatory action. `CalibrationEngineer-5` must retrieve the current description for planned family-B calibration Work. Computational user System `AuditService-2` must use the v4 edition in `ReleaseAudit-7` under a stable digest and audit currentness record.

These are different receiver/action pairs, so they require different use-bounded claim groups even when one maintained source could realize both. No `AuditService-2` task Work has yet occurred.

The Method-specific problem is now cross-use allocation of complementary governed representation results. The C.37.MP profile branch applies. Each row below embeds the applicable complete `C.37` group and preserves admitted Method `M-Calibrate-Sensor-B` and current A.3.2.DE result `MD-Calibrate-Sensor-B-v4` as its source. The rows select for their own actions; they do not yet constitute the C.37.MP cross-use result or select a support configuration.

| C.37.MP row and action | Result, claim, and reliance | Exposure and loss | Receiving result, disposition, and return |
| --- | --- | --- | --- |
| `MRP-Cal-B-Retrieve-1`: `CalibrationEngineer-5` retrieves material for planned family-B calibration Work. Qualification window: the currentness cue is checked at retrieval and remains usable only for that v4 family-B use through the planned Work. | `REP-Cal-B-Retrieval-1` is the governed `C.2.1` index episteme. Claim: v4 is current for family B and carries the unknown-serial stop and publication link. A.2.4 classifies the intended status-evidence use. A.10 path `P-Cal-B-Retrieve-v4` carries that currentness/applicability premise with `RelianceDisposition=pass` inside the stated window. | Exposes current edition, family-B applicability, stop, and link; omits the stable audit digest and audit currentness record, which this action does not require. | `task-pass` from `W-ME10-Retrieve-Cal-B-1`; `select` for this retrieval action. Return to A.3.2.DE for changed source claims, `C.2.1` or A.10 for a failed result, or this row when the use, window, disposition, or observation changes. Stop if the edition or cue changes, applicability no longer covers family B, or the serial class is unknown. |
| `MRP-Cal-B-Audit-1`: `AuditService-2` uses the edition in `ReleaseAudit-7`. Qualification window: at audit start the currentness record must identify v4 and the stable digest must identify the v4 bytes used by that audit run. | `REP-Cal-B-Audit-1` is a governed `C.2.1` audit-register episteme tied to a separately identified `E.24.PUB` publication result. Claim: the named digest and record bind the audit use to the current v4 edition. A.2.4 classifies the intended audit-evidence use. A.10 path `P-Cal-B-Audit-v4` returns `RelianceDisposition=abstain` until the digest/currentness pair is checked inside the audit window; missing, stale, out-of-window, or mismatched values stop before reliance. | Exposes edition identity, stable digest, and audit currentness record; omits the human applicability explanation and unknown-serial stop, which this action does not consume. Publication does not supply reliance or the task result. | `missing-task-test[AuditService-2]`; no audit task Work exists and no `task-pass` is claimed. The row is `unresolved`, not failed. Return to A.3.2.DE for changed source claims, `C.2.1`, `E.24.PUB`, or A.10 for a failed result, or this row when its use, window, stop, task observation, or disposition changes. |

C.37.MP now returns cross-use profile result `MRP-Cal-B-Retrieve-Audit-1` rather than treating row colocation as composition:

| Profile position | Cross-use result |
| --- | --- |
| shared Method source | Both rows return to admitted Method `M-Calibrate-Sensor-B` and current MethodDescription `MD-Calibrate-Sensor-B-v4`. |
| cross-use correspondence | The retrieval currentness cue and the audit digest/currentness pair must designate the same v4 edition. Matching the label `v4` is insufficient; a changed edition reopens both rows and this correspondence. |
| conflicting omissions | Retrieval needs family-B applicability and the unknown-serial stop but omits the stable digest. Audit needs the digest and audit-currentness record but omits the human applicability explanation and serial-class branch. Combining the presentations does not erase either omission or prove consistency. |
| edition relations | The retrieval row is qualified for the planned family-B Work window; the audit row is qualified only for the named `ReleaseAudit-7` run after its digest/currentness check. A serial-class change can reopen retrieval alone; a digest mismatch can reopen audit alone. |
| keep-separate decision | `REP-Cal-B-Retrieval-1`, `REP-Cal-B-Audit-1`, their C.37 dispositions, and their receiving task results remain separate. The profile creates no super-representation, common task pass, publication, or support arrangement. |
| profile return | Retain retrieval as `select` and audit as `unresolved`; return `missing-task-test[AuditService-2]` and the unchecked digest/currentness relation. Recheck every affected use of changed common ground, including both rows if the shared source identity or correspondence changes. |

The configurations below compare how those two governed results and the cross-use relation could be supplied and maintained. `C.37` does not choose among them, and the C.37.MP profile does not rank them; A.15.8.MS retains that configuration decision.

| Candidate configuration | Engineer retrieval row | Audit-service row | Cross-task burden and disposition |
| --- | --- | --- | --- |
| Manual index row only | Observed pass in `W-ME10-Retrieve-Cal-B-1`. | Insufficient: the editable row supplies no stable publication digest or audit currentness record. | Exclude for the two-task mandatory set. |
| One signed read-only register supplies separate retrieval and audit presentations | Untested for the engineer; its declared retrieval presentation can expose applicability and the stop. | Untested for `AuditService-2`; its declared audit presentation can expose the digest and currentness record. | One maintained source for two governed results, but the case lacks approval-latency evidence. Retain. |
| Manual retrieval index plus a signed audit log | The existing retrieval pass remains relevant to the index route. | Untested for `AuditService-2`; its declared design can expose the audit record. | Lower expected retrieval delay but duplicated currentness maintenance and an untested consistency relation. Retain. |

The last two candidates cover the declared features differently, but the case supplies neither audit-task evidence nor a priority between approval latency and duplicated currentness maintenance. The audit profile row therefore remains `unresolved`, the cross-use profile returns its unchecked correspondence and `missing-task-test[AuditService-2]`, and reliance stops; retain both candidates with `unresolved-configuration-choice[approval-latency-vs-duplicate-currentness-maintenance]`.

If a receiving decision authorizes a split, name the user/task boundary, currentness owners, and consistency relation; do not call the union globally minimal.

#### A.15.8.MS:5.3 - EC-417 B2 Bounded Task Set and Evidence

The EC-417 B2 material exists, but `TraceReviewer-17`, `SafetyReviewer-17`, and `ReleaseDecider-17` need support for three distinct tasks. The intended task set has the following criteria; its tailoring operation lacks the [definition needed for reuse](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a158ms531---missing-tailoring-definition):

| Task row | Mandatory pass and stop observations |
| --- | --- |
| retrieval by `TraceReviewer-17` | Recover `MBE-EC417-B2-1`, candidate status, prompt episteme `ATP-2`, confidentiality boundary, and D0 stop. |
| tailoring by `SafetyReviewer-17` | Use the non-confidential fixture, require signed evidence before closing the safety review (signed-before-closure), reject a stale edition, and stop on missing permission or authority. |
| branch selection by `ReleaseDecider-17` | Distinguish A, B2 and R. For this illustration check the B2 stop with assignment, permission, authority, confidentiality and reversibility each missing on its own. |

In this support test, `TraceReviewer-17` retrieves the edition and prompt for use in preparing a trace review. `SafetyReviewer-17` uses the tailoring aid on the fixture. `ReleaseDecider-17` uses the selection aid to choose a branch under test conditions. The project has a separate question. What did each use in the release itself?

| Candidate configuration | Evidence against the same three rows | Disposition for this case |
| --- | --- | --- |
| Published files and manual lookup only | The case supplies no performed task evidence for current status, `ATP-2`, D0, stale-edition rejection, signed-before-closure, or A/B2/R stops through this route. | Untested. Do not call it failed or insufficient from absent task evidence alone. |
| Bounded PLM retrieval and selection aids plus the non-confidential CI tailoring fixture | Retrieval and branch-selection pass their declared checks through the identified PLM and CI Systems. Tailoring observations cover the fixture, signed-before-closure and stale-edition rejection, but not the permission/authority stop. | Supported for the observed actions; the missing tailoring definition and `missing-task-test[tailoring-permission-authority-stop]` prevent a pass for the complete three-task set. No claim of global minimality or parity superiority. |
| Add an AI-provider route and feedback path | None of the three support tests exercises the provider, the use or review of a suggestion, or the production and use of feedback. The project review of a suggestion in FPF.Reference §16.9.5 is a separate occurrence. | The additional route is untested. Investigate it when a task or claim depends on it. |

The configured PLM/CI route includes the Method Base edition and status cues, PLM retrieval and branch-selection aids, the CI fixture and stale-edition rejection, `ATP-2`, and the confidentiality, signed-evidence, assignment, permission, authority, reversibility, and D0 stops.

The manual and AI routes lack parity evidence, so this table does not select the globally smallest arrangement. It identifies the only configuration with performed observations across all three tasks; the missing tailoring definition and tailoring-stop test prevent complete task-set support. It is not an A.22 selected structure.

##### A.15.8.MS:5.3.1 - Missing Tailoring Definition

The case names tailoring aid `TAIL-EC417-B2-1` and Work `W-MESUP-EC417-Tailor-1`, but does not identify the object and edition to adapt, the alteration or selection performed, or the resulting tailored object. The fixture and guard observations below do not recover those missing values. The method engineer configuring this support task must recover them before offering it as a repeatable tailoring instruction or claiming tailoring coverage.

Until then, return `missing-task-set[tailoring-input-action-result]` and retain only the described CI-use, signed-before-closure and stale-edition observations. This missing definition is separate from the untested permission/authority stop; neither gap turns the admitted Work into a performed failure.

#### A.15.8.MS:5.4 - Three Performed Tasks and Their Bounded Reach

The supplied EC-417 account takes the three Work occurrences below as admitted premises. Their admission is not established by these task observations. An actual use must recover each performer through A.13 and each independent A.15.1 basis, including Method, time and containing-System relation; use F.6 only if the account needs attribution through the same obtaining assignment. Without those grounds, retain the reported observations without asserting the Work identity.

| User Work | System interaction and observed result | Result boundary |
| --- | --- | --- |
| `W-MESUP-EC417-Retrieve-1` by `TraceReviewer-17` | The user retrieves `MBE-EC417-B2-1` through `SYS-EC417-PLM-1` and recovers candidate status, `ATP-2`, the confidentiality boundary, and the D0 stop. The local `SupportSystemUsedInWork@EC417` occurrence obtains for that Work-System pair and interaction interval. | The result establishes this retrieval task only; it creates no general access entitlement, capability, or authority. |
| `W-MESUP-EC417-Tailor-1` by `SafetyReviewer-17` | The user applies the tailoring aid with a non-confidential `SYS-EC417-CI-1` fixture, identifies the rule requiring signed evidence before safety closure, and rejects the stale edition. Its separate direct System-use occurrence obtains. | The result establishes these observations only; the [tailoring operation remains undefined](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a158ms531---missing-tailoring-definition), and stopping on missing permission or authority remains untested. It neither performs release Work nor approves closure. |
| `W-MESUP-EC417-Select-1` by `ReleaseDecider-17` | Suppose the user applies the selection aid through `SYS-EC417-PLM-1` to distinguish pre-entry A, bounded B2, and post-entry R and stops B2 in five separate challenges. Each withholds one required condition while the others hold (assignment, permission, authority, confidentiality or reversibility). Its separate direct System-use occurrence obtains. | Only these conditions are covered. Combinations of failures remain open. Decision and authority remain with the user where assigned. |

`RES-MESUP-EC417-B2-1` returns `task-pass` for retrieval and, under these premises, for the bounded branch selection. It retains the observed tailoring fixture, signed-before-closure and stale-edition results, but returns `missing-task-set[tailoring-input-action-result]` and the separate `missing-task-test[tailoring-permission-authority-stop]` for the full tailoring task.

The other user's branch-selection stop cannot settle the tailoring question. Retrieving the prompt `ATP-2` tells us what the reviewer could read in this test. For a provider interaction, trace what the provider delivered and to whom. If the provider answered a request, match the reply to it. For review of a particular suggestion, find the reviewer's action and result. For feedback, identify what reached the recipient. To establish use, trace what the recipient did with it. FPF.Reference §16.9.9.3 shows how the timing can rule out a connection between two successful tasks.

No repair and rerun occurrence is asserted for EC-417: no performed task is reported as failed, and an untested tailoring stop is not a performed failure. If a later task fails, apply step 12 and preserve the new observation and rerun separately from these histories; identify dated Work only when needed by the receiving claim. The minimal one-task replay supplies the filled failure-repair-rerun branch; the two-task extension supplies the unresolved-trade-off branch.

#### A.15.8.MS:5.5 - Proposed Organization, Not a Selected Structure

`PSO-EC417-B2-Use-1` is a case-local proposal designator. Its four candidate A.22 groups remain disjoint:

1. the identified collection, entries, edition, aids, prompt episteme, Systems, and three Work occurrences;
2. two instituted entry-membership occurrences and the three direct PLM and CI System-use occurrences;
3. current-edition, status, confidentiality, signed-before-closure, assignment, permission, authority, reversibility, and D0 constraints; and
4. the use frame for retrieval, comparison, tailoring, and bounded PLM and CI use for `WP-EC417-B2-Trial-1`.

This support account retains `PSO-EC417-B2-Use-1` as a proposal; it does not assert a selected `U.Structure`. If a named receiving use requires that stronger claim, establish the four A.22 values for that use from the case facts. `ESA-EC417-B2-1` returns `missing-selection-basis` only when a value or judgement required for that use remains unresolved.

A separate claim of dated selection Work would need its selecting System, enacted Method, independently admitted Work and any claimed participation or operation binding. The three task observations and the separate missing tailoring test retain their own grounds.

#### A.15.8.MS:5.6 - Collection and Edition Remain Subordinate Results

`MBC-EC417-B2-1` identifies the project collection and its entry-disposition rule. Two admitted curator Work occurrences, their permissions and operation applications, positive result bindings, and identified `MethodBaseEntryBelongsTo@Project` predicates establish membership for the candidate-account and WorkPlan epistemes. The collection, membership episodes, assertion or evidence accounts, optional construction account, edition, publication occurrence, and named-use reliance episteme remain separate results.

Those facts make the named material eligible for the three user tasks; they do not show that the tasks succeeded. Conversely, the bounded task results do not prove general capability, select the proposed structure, admit `C-EC-Release-v2` as a Method, perform release Work, or establish Method fit or effectiveness.

#### A.15.8.MS:5.7 - When does a single adviser suffice?

Two editing teams each have a local adviser. Each team can need a separate consultation for the same half-hour. One qualified, authorised standby adviser is free then. If at most one local adviser can be absent and the standby learns where to go in time, the standby can take either consultation. If both can be absent when both teams call, the two consultations would require an hour of the standby’s time in half an hour. This rules out the arrangement even if both separate trials passed (§4.1, steps 4 and 11).

Now allow only one absence, but require each standby to commit to one team before anyone knows which adviser will be away. Either team could need help. Whichever team gets the single standby, the other could be left without help. Two standbys with the same qualifications and availability suffice if the teams can reserve both. Could the local advisers give earlier notice or the teams allow a later assignment? Either change could restore the first arrangement without adding another adviser.

Suppose the coordinator learns which team needs help and books an adviser. The adviser must choose which office to travel to. Both calls would look the same on the adviser’s calendar, and there is no time to visit both. The coordinator could make the booking in either case. The adviser could still go to the wrong office. Include the destination in the booking and make sure it arrives before the adviser has to leave (§4.1, step 4).

