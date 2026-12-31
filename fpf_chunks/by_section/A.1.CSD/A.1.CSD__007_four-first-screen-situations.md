---
chunk_kind: "child"
pattern_id: "A.1.CSD"
pattern_title: "Discovering Systems That May Bear Consequences"
section_id: "A.1.CSD:5"
section_title: "Four First-Screen Situations"
source_path: "FPF-Spec.md"
output_path: "by_section/A.1.CSD/A.1.CSD__007_four-first-screen-situations.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "A.1.CSD — Discovering Systems That May Bear Consequences"
  - "A.1.CSD:5 — Four First-Screen Situations"
line_start: 4917
line_end: 4964
dependencies:
  - "A.1"
  - "A.1.SCR"
  - "A.10"
  - "A.14"
  - "A.15.9"
  - "A.6.RCD"
  - "B.1"
  - "B.1.2"
  - "B.2"
  - "B.2.2"
  - "C.11"
  - "C.11.CRC"
  - "C.11.DUA"
  - "C.13"
  - "C.2.1"
  - "C.27"
  - "C.28"
  - "C.29"
  - "C.30.ILC"
  - "D.1"
  - "D.6"
keywords:
---

### A.1.CSD:5 - Four First-Screen Situations

| Working situation | First action | First useful result or stop |
| --- | --- | --- |
| A flood-pump modernization may shift load, maintenance demand, downstream flow, and failure exposure. | To decide whether both pumps may run together, follow their discharge pipes to the shared channel. Compare their combined discharge at the proposed operating point with the channel’s capacity. If it would overflow, the engineer can rule out that setting. | Return an additional consequence claim naming the affected System and possible change when that claim changes a design constraint or monitoring condition. Finish if the current account already supports the configuration decision. If a missing relation blocks the next needed claim, stop that branch and name the exact missing relation. |
| An on-call and platform arrangement is being reorganized. | Follow the proposed transfer of night calls to the receiving team’s roster. Can its sole technician respond in time while committed to an on-site job? If that fails, can the existing cover still meet the obligation? Return the feasible options or the gap to the scheduling team. | Keep workload, capability, service, and organization consequences separate; return the missing bearer or relation to the organization-change Method. |
| A public appointment service is being redesigned through facilitated inquiry. | Applicants tell the design team that they reach the office by the morning bus. Can they get from the bus to the desk and complete confirmation in the proposed window? If access, timing or capacity rules that out, seek a later window or another way to confirm. | Return descriptive bearer claims to the facilitated inquiry; route participation, concern, and authority questions to their direct practice. |
| A nutrient pulse in a bioreactor may change living and engineered Systems. | Trace supported feed and effluent relations separately from modal biological and operating paths, and recover actual whole/part facts. | Return the separate consequence claims and current limit; choose spatial sampling, pressure observation or effluent measurement by what they contribute together to a feasible, worthwhile programme (§4.1 step 10). |

The same discovery action changes all four situations. Their domain Methods, quantities, evidence rules, and decisions remain different.

**What could the on-call team miss?** In the second case the platform records failures and sends the night calls. A loss of power can silence both. Even with an empty log, the platform could be down. The coordinator arranges a check from a different site. The site can see the interruption on its own power, but its message still has to pass through the affected platform. The team adds a radio link on independent power. Suppose the outage coincides with the on-site job. Trace the call through the remaining connections to someone who could act in time. Check the duty roster and communication records for the availability you rely on (§4.1, steps 4, 7 and 8).

**Who could be missing when the office reports no waiting?** In the third case the office measures waiting from the moment an applicant takes a ticket. After a change of hours it stops issuing tickets before the first bus arrives. Interviews at the desk can miss everyone who depends on that bus, including people who stopped applying. Residents ask whether everyone entitled to the service can still get confirmation. Include those who stopped applying. Compare both windows with the same bus timetable, allowing for the walk and the time to complete confirmation. Check for other ways to confirm. If actual access still turns on an unknown part of the trip, look first for existing accounts from those affected. Seek further evidence with them if it could settle that question. Anyone entitled to confirm who cannot do so now counts against a promise of access for all. To show a loss for that person, also establish that the old arrangement would have allowed confirmation under the same travel conditions. Who can still change the hours? See §4.1, steps 4, 7 and 9.

**Who could lose a choice?** The location review service still recommends the same office. Its replacement drops the reason for excluding a second office. Can the planner tell whether a change in bus times calls for reconsidering that office? Exactly one obstacle ruled it out, either a late bus or lack of space. A new early bus removes only the former. The planner can no longer tell which reason applied unless another source still supplies the distinction. See §4.1, step 4.

For example, a district coordinator must notify every reading room whose official opening hours will change next week. The signed decision changes the hours of North and West and explicitly preserves the hours of every other room in the district. Comparing the new hours with the previous ones confirms that both changes qualify. North and West complete the list. If a staffing decision preserves every room's official hours, the complete list for that question is empty. To answer whether any visitor actually faced a closed door, use evidence of operation. The signed decision alone leaves that question open.

#### A.1.CSD:5.1 - Minimally Viable Worked Case: Nutrient Pulse

In this constructed case, `FeedPulsePlan-FP4` proposes a larger nutrient pulse for `BioreactorOperatingSystem-BR7`. The receiving investigation is `ProbeDecision-PD4`: decide whether and which further observations are worthwhile before changing the feed setting for the next 48 hours. The plan is the account's one exact focus EntityOfConcern; the ClaimGraph examines the possible feed-operation occurrence it specifies rather than treating the plan as a physical cause. The probe decision is the account's neighboring use.

Baseline instrumentation supports one obtaining substrate-transfer occurrence from `FeedLine-F2` into the reactor medium and one obtaining effluent-flow occurrence from `BR7` to `TreatmentTrain-TT2`. Take a complete A.1 recognition basis for the individual bacterial Systems as a case input.

For `BiofilmPatch-BP3`, microscopy and persistence observations support matrix-linked constituents and their obtaining part relations, persistent assembly under the same-matrix continuity rule, and nutrient-processing and shear-resistance characteristics of the whole. The case's governed biofilm-integration rule admits the patch as a constituent of `BR7`'s carrier assembly when its matrix attaches to `Carrier-C3`, its extent fits the available carrier surface, and it retains its matrix-connected identity at the declared operating flow. The case supplies those attachment, fit and continuity facts. Together with its physical organization and causal participation in nutrient transformation, these facts supply the A.1 recognition basis for the patch. Keep the constituent relations under their part-whole governors.

The proposed larger pulse has not occurred. The account therefore keeps four paths modal:

| Candidate bearer | Modal path and possible changed characteristic | Support and uncertainty | Receiver connection |
| --- | --- | --- | --- |
| sampled individual bacterial Systems near the inlet | Larger pulse -> higher local substrate concentration -> changed individual metabolic states and sample-level viability distribution. | Baseline gradient observations support plausibility; the proposed concentration field is unmeasured. | Retain the local-exposure limit; spatial sampling could distinguish inlet and bulk responses in a selected bounded trial. |
| `BiofilmPatch-BP3` | Larger pulse -> changed growth and matrix production -> changed patch coverage and shear resistance. | Current patch identity and coverage obtain; the proposed growth response remains model-supported and uncertain. | Preserve the current pulse alternative; short-window images may leave the growth response unresolved. |
| `BioreactorOperatingSystem-BR7` | Changed patch coverage and local transfer -> changed transfer efficiency and pressure drop. | Baseline pressure and transfer measurements obtain; the coupling under the larger pulse remains modal. | Preserve the pressure/transfer constraint; a trace during a selected trial could test the proposed coupling. |
| `TreatmentTrain-TT2` | Changed reactor effluent composition -> changed incoming load and treatment performance. | The effluent connection obtains; the proposed composition and downstream response are unmeasured. | Keep the downstream-load limit visible; an effluent observation could change whether a tested pulse may continue. |

The account keeps bacterial, biofilm, reactor, and treatment-train characteristics separate. It does not average them into one score.

Its discovery residual names an observed unattached aggregate outside `BiofilmPatch-BP3`. Current evidence supports treating the observed members as a collection; whether that collection also forms a whole/System remains `unknown` because assembly, persistence, and the kind-specific A.1 facts are unsupported. The aggregate's whole identity does not alter this receiving decision in the case, so it remains an explicit unknown.

If later reliance needs that identity, the relevant A.1/C.13 evidence would concern stable assembly, persistence, and behavior of the whole across observations; acquiring it still needs a worthwhile receiving contribution. Establish all A.1 conditions for positive recognition. A decisive incompatibility suffices to reject that reading.

The current pulse remains available while the larger pulse's consequences are modal. For the inquiry choice, suppose the domain investigation supplies these attainable contributions and full efforts, including preparation, any required trial operation, observation, and individual interpretation: spatial sampling can distinguish local exposure within 48 hours for one staff-hour; a pressure trace can qualify the transfer constraint for one hour; and an effluent observation can address downstream load for one and a half hours. Those answers could change the admissible pulse comparison. A two-hour imaging series would not discriminate the growth response in this window. These are illustrative planning premises, not biological thresholds or observed effects.

The programme has four available staff-hours after existing duties and adds half an hour of shared coordination and joint interpretation. All four proposed observations would take six hours and exceed that capacity. Spatial sampling, pressure observation, and effluent measurement together take four hours, finish in the receiving window, and supply the worthwhile discriminating contribution. The inquiry selects that programme while retaining the current pulse alternative and the unresolved biofilm-growth and aggregate-identity claims. If access, interpretation capacity, protection, or trial authority cannot support it, the available result is the qualified account with the current setting retained.

The domain practice governs whether any trial or subsequent feed change is admissible. Selecting observations neither performs them nor establishes their outcomes, causal effects, or permission. Reopen when a new whole becomes material, the feed configuration changes, an observation reverses a path claim, or the programme's contribution or feasibility changes.

