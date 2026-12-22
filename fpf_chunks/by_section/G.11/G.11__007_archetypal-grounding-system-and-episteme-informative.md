---
chunk_kind: "child"
pattern_id: "G.11"
pattern_title: "Decide Whether and How to Refresh SoTA Packs and Related Results (Telemetry and Decay)"
section_id: "G.11:5"
section_title: "Archetypal Grounding — System and Episteme (informative)"
source_path: "FPF-Spec.md"
output_path: "by_section/G.11/G.11__007_archetypal-grounding-system-and-episteme-informative.md"
commit_sha: "50938fb9bf4983689185df854daf4c2a14510a82"
heading_path:
  - "G.11 — Decide Whether and How to Refresh SoTA Packs and Related Results (Telemetry and Decay)"
  - "G.11:5 — Archetypal Grounding — System and Episteme (informative)"
line_start: 147135
line_end: 147164
dependencies:
  - "A.10.1"
  - "A.6.RCD"
  - "B.3.4"
  - "C.11.DUA"
  - "C.18"
  - "C.19"
  - "C.23"
  - "C.28"
  - "C.32.P2S"
  - "E.18"
  - "F.15"
  - "G.10"
  - "G.12"
  - "G.5"
  - "G.6"
  - "G.7"
  - "G.8"
  - "G.9"
  - "G.Core"
  - "G.Core.TriggerAliasMap.G11"
keywords:
  - "Bridge Sentinels"
  - "PathSlice"
  - "RSCR"
  - "deprecation"
  - "edition-aware"
  - "epistemic debt"
  - "re-shipping"
  - "refresh"
  - "telemetry"
  - "use-qualified currentness"
---

### G.11:5 - Archetypal Grounding — System and Episteme (informative)

**`U.System` illustration — Safety-critical maintenance loop (pump and calibration).**
A centrifugal pump is serviced under a documented procedure (method description). The sensors report vibration drift and a new edition of the calibration standard becomes available. Which inspections relied on conditions that actually changed? In this example a revised calibration condition affects the acceptance thresholds used for certain inspections. The team plans work on those uses under `G.11` and reports the actions performed, citing the new edition and the evidence or source relations. The pattern governing acceptance identifies the obsolete thresholds and issues deprecation notices while preserving identifier continuity. The date of the edition alone would leave open whether a threshold had changed.

**`U.Episteme` illustration — Living review and benchmark pack (claims and parity).**
A claim sheet behind a shipped SoTA pack changes (new evidence, retraction, or revised measurement definition). Calibration evidence changes, potentially affecting a bounded-use claim or a justified loss consequence. The maintainers identify which receiving uses depend on the changed row, retain matching results that remain supported, and use the canonical triggers to plan any needed targeted parity rerun. Re-shipping follows only when the publication needs the resulting change; a CL revision alone grants or withdraws no use.

**Example of separating support for a claim from a promise to review it.** Only a pack’s export date has changed. The claims, source editions, qualifications and intended use are unchanged and adequately supported. Keep the result. If all the recipient asked about was the effect of the new date, there is no refresh to plan, exception to seek or omission notice to issue.

Now suppose the maintainers have also agreed to check the source editions each quarter. Establish who checked which sources, when and how. Count an earlier review if the agreement accepts that performance for this quarter. Use its findings wherever they apply. If the review remains due, carry it out under the agreement. A check that finds no relevant change can fulfil the agreement while leaving the publication untouched.

**Example of a change that restricts use.** A benchmark provider shortens the period for which it supports comparisons with the reference run. The pack relies on that support. Identify the last period the comparison covers and tell later recipients which uses remain supported. To extend the comparison, determine what new evidence would be needed and whether it can be obtained. Plan the check or update when justified and feasible.

**Examples of choosing what to reconsider.** Follow the changed premise to the result that uses it. The examples differ in what changes and how the dependencies are represented.

* For a pump shortlist, the team uses the same two method descriptions, eligibility rule and source edition. The evidence still suffices for the same preliminary selection. Only the age alert has changed. Nothing has expired and no review is outstanding. Retain the shortlist without a new plan or omission certificate.
* **Example of a new eligibility limit.** In a local variation on G.5’s pump example, the two method descriptions and the 24-hour input stay fixed. The time allowed for each review drops from 30 minutes (`PumpReviewBudget-E1`) to 20 (`PumpReviewBudget-E2`). Here a method passes the time criterion if its supported upper bound on review time fits the budget and fails it otherwise. The two bounds are 18 and 25 minutes. Both still apply and satisfy the old time criterion. Only the first satisfies the new one. The second method could finish sooner, but its current bound cannot assure completion in 20 minutes. While E2 is a proposal the calculation forecasts its effect. When E2 takes effect, update the task signature and eligibility basis for the new selection. Use a new row edition wherever a row fixes the changed limit (G.5 §4.2). For this local result without an evidence graph, use `PatternScopeId=PumpTriageSelection`. If re-selection is chosen, plan the affected comparison through G.5, retaining both budget editions and the applicable task and row references. Report the work performed. Before republishing the change, run or cite the required regression check on the affected selection.
* A shipped QD archive expresses its affected dependencies in `PathSliceId=ArchiveCell-Q7`. A distance-definition change reopens the comparison using that definition. Retain the slice, old/new `DistanceDefRef.edition`, descriptor, insertion/emitter and policy pins, and the applicable G.9/G.10 evidence and shipping requirements. An OEE change to `TransferRulesRef.edition` similarly retains its affected graph slice, exact generator row edition and environment-validity scope. Nongraph support elsewhere does not relax these contracts.

**Shared calibration, different branch outcomes.** Continue G.6:5.5's constructed case. A correction to calibration qualification K establishes that its uncertainty statement applies only in the low-vibration condition. P1 and P2 both consume K, and selection S uses their acceptance results; P3 uses another calibration. The complete affected scope includes P1, P2 and S, while P3 retains its independent basis.

The inspection team checks the existing configuration records. The records show that M1 was obtained in the qualified condition, so the applicable measurement and acceptance rules preserve its supported result. M2 was obtained outside that condition; the old uncertainty statement cannot support V2 for the proposed use. Preserve the actual measurement history while returning its changed qualification to C.16 and the acceptance question to G.4.

Reconsider S under G.5 because it used V2. For example, suppose the triage rule keeps all candidates with a supported positive acceptance finding and sets the rest aside. V1 supplies such a finding for the first candidate. Acceptance of the second remains unresolved. Retain the first candidate alone for this use. If the task instead calls for a comparison of both candidates and V2 is indispensable to it, the team cannot return that shortlist. Under G.5 §4.4b, return `AbstainOutcome` for the missing grounds, or `EscalationOutcome` if the case warrants a specified decision or inquiry by another party.

For a later decision that requires V2, the team compares using a qualified independent measurement already available, obtaining a new calibration or measurement, narrowing the planned use and deferring it.

In this case, an available independent measurement covers the required conditions and its assessment fits the decision window; a full repeat campaign would arrive too late and adds no needed coverage. The team selects assessment of that measurement under the subject rules. If the assessment settles acceptance either way, reconsider S with that verdict. If acceptance remains unresolved, keep the shortlist for triage alone and defer or escalate the decision that needs V2. Record a new observation or performed refresh only when it occurs; the plan and the available measurement remain distinct.

