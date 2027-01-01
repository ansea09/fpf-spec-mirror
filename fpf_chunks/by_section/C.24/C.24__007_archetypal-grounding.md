---
chunk_kind: "child"
pattern_id: "C.24"
pattern_title: "Plan Tool or Service Calls for a Fixed Action (C.Agent-Tools-CAL)"
section_id: "C.24:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.24/C.24__007_archetypal-grounding.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.24 — Plan Tool or Service Calls for a Fixed Action (C.Agent-Tools-CAL)"
  - "C.24:5 — Archetypal Grounding"
line_start: 74101
line_end: 74204
dependencies:
  - "A.10"
  - "A.15"
  - "A.15.1"
  - "A.15.2"
  - "B.1.6"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.18"
  - "C.19"
  - "C.25"
  - "C.28"
  - "C.40.JF"
  - "C.44"
  - "C.5"
  - "E.17"
  - "E.23"
  - "E.24.PUB"
  - "G.5"
  - "G.6"
  - "G.9"
  - "U.PromiseContent"
keywords:
  - "agentic tool-use"
  - "call planning"
  - "route probe"
  - "service calls"
---

### C.24:5 - Archetypal Grounding

**What does a cheaper call make possible?** In [C.25 §5](https://fpf.tools/C.25:5) the smaller diagnostic peaks at five blocks and retains four. The repair needs five more. With only six blocks available, retaining the report leaves the team three blocks short even if the provider waives the fee. The other diagnostic peaks at eight blocks and cannot finish within the allowance.

The repair needs only the verdict. The full report is due afterwards. The provider offers a version of the smaller diagnostic that still peaks at five blocks. Assume one block preserves the verdict and all state needed to regenerate the report. The repair releases all five blocks before regeneration, which needs five free blocks. With six, the team can now perform all three operations ([§4.1](https://fpf.tools/C.24:4.1)).

Each diagnostic or regeneration costs the same fee. Other costs total one credit and the budget is five. Both calls fit at a fee of at most two credits each. A fall from three to two opens this route if the report still arrives in time and satisfies the order. Merely repricing the old plan would miss it ([§4.2](https://fpf.tools/C.24:4.2)).

**Can the observation wait?** Read a specimen’s label before washing removes it. If a required test consumes the only specimen and delivery calls for that specimen intact, reading first saves the observation but leaves the order impossible by that route.

**Did the reading reach the decision?** A controller keeps its setting both with a reading inside the tolerance and with its input disconnected. For the earlier run, trace which value, if any, reached the active decision rule and when it was sampled. Check whether the comparison with the limit governed the setting. A controller might use a stored reading after disconnection or make that comparison only for a display. Check the active mode and timing. If only the unchanged setting survives, leave both explanations open. A new trial can settle how it responds now ([ATC-5](https://fpf.tools/C.24:4.3)).

**Domain-prescribed action before Work.**

In a constructed catalogue-maintenance case, CatalogueMethod_3 requires rebuilding a digest when the catalogue’s source checksum changes. That condition is established; no choice of action remains and the rebuild has not begun. Plan the two admitted Methods directly:

```text
CallPlan:
  actionBasis:
    domainPrescribedAction:
      methodRef = CatalogueMethod_3
      prescriptionRef = catalogue_method_v3#changed-source-digest
      prescribedAction = rebuild_digest
      applicabilityAndStop = changed_source_checksum; stop_if_input_version_changes
  objective = digest_for_the_fixed_catalogue_version
  plannedCallsInOrder = [ReadCatalogueMethod_2, BuildDigestMethod_4]
  plannedBudgetEnvelope = {time<=10_minutes, cost<=catalogue_budget, risk<=read_and_derived_file_only}
  stopOrReplan = input_version_changes_or_next_call_cannot_be_kept_within_budget
  nextPlannedAction = confirm_required_entry_permission_then_run_read
```

The prescription fixes the action, while work-entry permission remains separate. If a permitted route probe is needed, its CheckpointReturn retains this same domainPrescribedAction branch and states the tested Methods, findings, spent/residual budget and next action. A changed prescription or input condition reopens the domain basis. Neither form invents an A.15.7 decision or completed Work.

**A.15.7 decision into a known route.**

During ongoing repository-repair Work, changed source facts make `produce_patch_and_verify` the next action under the current repair Method. Using the steering Method in A.15.7, the responsible maintainer makes that decision. The retained decision names the repair agent as intended performer, the changed-source fact, and test failure as the stop and feedback condition. Because the call plan relies on the decision later, the team retains it in one episteme identified under C.2.1. The episteme describes the situation-responsive decision; it is not a C.11 `ChoiceResult`.

```text
CallPlan:
  actionBasis:
    situationResponsiveDecisionEpistemeRef = patch_action_decision_17
  objective = produce_patch_and_verify
  plannedCallsInOrder =
    - methodRef = InspectRepositoryMethod_4
      methodDescriptionRef = inspect_repo_route_v3
    - methodRef = EditCandidateMethod_2
      methodDescriptionRef = edit_candidate_route_v2
    - methodRef = TargetedTestMethod_7
      methodDescriptionRef = targeted_tests_route_v5
  plannedBudgetEnvelope = {time<=45_minutes, compute<=x2, cost<=y2, risk<=r2}
  stopOrReplan = first_targeted_test_failure_or_loss_of_budget_cover
  nextPlannedAction = check_entry_permission_before_inspection
```

The agent reports a failed test. If the agent ran the wrong test, check how it matched the intended operation to an entry in the current catalogue. If the intended test ran, did the maintainer see the failure and order a change? Establish each contribution ([ATC-5](https://fpf.tools/C.24:4.3)). If the failure reveals an assumption the plan needs, [replan from the changed repository](https://fpf.tools/C.24:4.2).


**Constructing a route from a fixed result.**

The team has accepted a one-off order to deliver this week's report and obtain the recipient's acceptance. That commission fixes the action. The team selects how to carry it out. The maintained interface specifies the timestamp unit, the recipient's week boundary and time zone, and the required report format. Four admitted Methods extract the rows, convert their timestamps, aggregate by week, and render a conforming report. For the specified input size and one sequential performer, they take at most 2, 3, 4 and 1 minutes respectively, including setup and handovers. The team has 12 minutes.

Work backwards from acceptance. The four calls prepare the report in at most 10 minutes. Their outputs establish that it can be ready to send. The recipient also provides an admitted submission Method. Under its stated conditions it delivers a conforming report and returns the recipient's acceptance within 2 minutes including any preparation and handovers. The intended performer has access, the receiver is available for the full interval, and the prepared report meets its entry conditions. The five-call plan therefore fits the 12-minute budget. The time bound warrants adopting the plan under the stated conditions. To close the actual job by its deadline, establish when this recipient accepted this report. Acceptance after the deadline means the commissioned job finished late. Delivery itself may have been on time. An undated acceptance can establish receipt and acceptance while leaving timeliness open.

If the export already supplies compatible timestamps, the remaining calls fit in 9 minutes. If the submission service promises only to queue the file within 2 minutes, the time budget covers entry into the queue on those terms. Check which event the order counts as delivery. For any later delivery or acceptance, include the remaining steps and their times before promising to meet the deadline.

If the timestamp unit or week boundary is missing, recover that interface or receiving condition from its authoritative source. The magnitude of sample numbers does not establish a unit. If the recipient now needs a different report, check what the order still covers before replanning. A change in the export format alone may call for a different conversion under the same order.

**Unfamiliar route.**

In this constructed repair case, `ci_route_choice_09` fixes the action: produce a candidate patch and run the targeted tests. The proposed `ci_patch_plan_09` orders `EditCandidateMethod_2` and `TargetedTestMethod_7`, has an upper duration bound of 25 minutes, and stops for replanning if the reproduction changes or the tests fail twice. Adoption here requires a supported guarantee that the repair fits the enactment time left after route probing.

Before adopting that plan, the maintainer checks what counts as reproducing the failure. For this case, `MinimalReproductionMethod_5` requires the same failure in two consecutive runs on the fixed repository revision, with the trace and reproduction evidence collected on that revision. One such run has completed. Another matching run would meet this condition if it is the next run. To count on the failure recurring during the repair, find what produces it and whether those conditions will still hold then. The enactment budget covers both this route probing and the planned repair.

```text
CheckpointReturn:
  actionBasis:
    fixedOptionChoiceResultRef = ci_route_choice_09
  objectiveOrTaskFamily = unfamiliar_ci_failure
  testedMethodRefs = [LogTraceMethod_2, MinimalReproductionMethod_5]
  evidenceRefs = [trace_result_1, reproduction_result_1]
  burnedBudget = 15_minutes
  residualBudget = 30_minutes
  recommendedNextAction = check_remaining_cover_before_deciding_on_repeat
  commitTrigger = stable_reproduction_and_current_evidence_for_maintainer_review
```

**Before the repeat**, check whether a route needing no repeat could already do the job. For this one reserve 25 minutes for the repair. Can the maintainer arrange the repeat, evidence check, decision and entry within the other five? A bound of three minutes for all four leaves at least 27. If the repeat alone takes six, even an immediate decision leaves at most 24. Seek a tighter bound for the whole route, another qualified route or an authorized budget change. Otherwise stop. If the repeat might fail, account for that branch too before promising completion.

**After the repeat**, use actual remaining time. Stable reproduction with current evidence lets the maintainer consider adoption subject to time, safety and assurance. The repair agent still needs entry permission.

**Two vendor routes with one token.**

Vendor A and Vendor B both publish a route called `search`. `vendor_a_search_v2` states scheme `VendorA API`, edition `2026-07`, intended use `repository text search`, and selected Method `RepositoryTextSearchMethod_3`. `vendor_b_search_v5` states scheme `VendorB agent tools`, edition `2026-08`, intended use `web source retrieval`, and selected Method `WebSourceRetrievalMethod_8`. The shared token identifies neither binding; the description fields do. An executable adapter, if used, remains distinct from the Method it implements, and its execution remains separate Work.

**Scale comparison, when current.**

The cheap C.19.1 probe for `BatchSearchMethod_3` and `IndexedSearchMethod_6` returns `bounded scale comparison` for the same repository-search task and `10k–100k files` window. Suppose time and missed-match rate are the objectives and cost is a ceiling. Within budget, the index is faster with no higher missed-match rate. To prefer it throughout that window, establish that dominance with uncertainty allowed across the window. Results of `repo_search_benchmark_12` at selected sizes alone can leave intermediate sizes open.

If the evidence for one Method covers only small text files and the evidence for the other covers only large mixed repositories, the task difference leaves their relative performance on the receiving workload open. Return `no scale-based preference`. A tie-break written for established equivalent performance does not apply to that finding. The project can use a local policy that covers the actual case or seek a waiver when overriding a preference that would otherwise decide the use.

**Near misses.** A route label with no recovered Method remains probe material. A plan with no Work is still intent. A trace row does not prove performer, assignment, Method, or service acceptance. If the holder reserved a fresh decision, a satisfied `commitTrigger` still leaves adoption open. A standing conditional adoption can already settle the route when its terms hold.

**Transfer examples.** The same result shape works for research assistance, program repair, and lab automation. The Methods and safety conditions differ; the plan/checkpoint boundary does not.

