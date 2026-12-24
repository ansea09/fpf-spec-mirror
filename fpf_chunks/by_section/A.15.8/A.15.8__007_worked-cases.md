---
chunk_kind: "child"
pattern_id: "A.15.8"
pattern_title: "Work-Performance Configuration and Recovery Testing"
section_id: "A.15.8:6"
section_title: "Worked cases"
source_path: "FPF-Spec.md"
output_path: "by_section/A.15.8/A.15.8__007_worked-cases.md"
commit_sha: "891e266e252832781c8ffc078cddff0eb0a77958"
heading_path:
  - "A.15.8 — Work-Performance Configuration and Recovery Testing"
  - "A.15.8:6 — Worked cases"
line_start: 34725
line_end: 34764
dependencies:
  - "A.1"
  - "A.10"
  - "A.13"
  - "A.15.1"
  - "A.15.2"
  - "A.15.4"
  - "A.15.5"
  - "A.15.7"
  - "A.15.8"
  - "A.2.1"
  - "A.2.2"
  - "A.2.4"
  - "A.22"
  - "A.6.RCD"
  - "A.6.REL"
  - "C.11"
  - "C.2.1"
  - "C.2.P.DR"
  - "C.27.TA"
  - "C.30"
  - "E.23.CAE"
  - "E.23.CDI"
  - "F.6"
keywords:
---

### A.15.8:6 - Worked cases

#### A.15.8:6.1 - Literature qualification across a researcher, services, and files

**Situation.** A second researcher must be able to continue a literature assessment after the first session ends. A copy shows what the paper says. What establishes which edition the first researcher read and why they rejected the claim? In this constructed case `LiteratureQualificationWork-2026-08-27-AM` runs from 09:00 to 11:00 UTC on 27 August 2026 within the admitted containing System `ResearchService-3`, enacting the admitted `LiteratureQualificationMethod-2`. The independently identified performer System `Researcher-17` satisfies the local `LiteratureQualifierRole` criterion by controlling source selection and claim qualification. The declared `ResearchAssignment` species assigns `LiteratureQualifierRole` to a System when its question designation and authorized source access obtain. Those stipulated facts establish `RA-Researcher17-Question6` throughout this interval and complete the A.13 core.

This constructed case stipulates the full A.15.1:4.1 admission basis, including that core, the independent performance history, A.1:4.2 construction, and a declared containing-System relation covering the complete occurrence. Because this account also compares accountability, F.6 then checks attribution through that same assignment.

A search service, language-model service, repository, pinned papers, claim sheet, and unresolved-question note support the Work; none becomes a performer or constituent of a new whole merely by appearing in the configuration. A reviewer may continue later.

**Handoff.** Without the original session, the reviewer must recover the question, editions, grounds for acceptance and rejection, open uncertainty and next test. The papers are available. One citation leaves the edition open and the claim sheet omits the reason for rejection. Ask the source and record owners to recover those two connections. Suspend reliance on that qualification while retaining independently supported claims.

**What would reopen the assessment?** Suppose the first researcher promised a review when a missing comparison appears. Establish who took over that commitment and who will see the new edition in time. Asking for the old reason tests recovery on request. The reviewer might be reading it for the first time. Establish what the successor had learned and undertaken before the new edition arrived. To observe whether the successor spots the occasion, preserve the attempt with the new edition before asking about that comparison. A reviewer who first conceives the need for review on reading the edition can reach the same decision without recalling any such intention.

#### A.15.8:6.2 - Non-human distributed computation after worker loss

**Situation.** In this constructed case, `SettlementComputationWork-2026-08-27-Run42` runs from 08:00 to 12:00 UTC on 27 August 2026 within the admitted containing System `SettlementService-2`, enacting `SettlementMethod-5`. Its independently identified performer Systems `Worker-1` and `Worker-2` satisfy the local `SettlementExecutorRole` criterion through observed message processing and settlement-effect control. The declared `SettlementExecutionAssignment` species assigns that kind when registration for Run42 and connection to its queue obtain. Those stipulated facts establish `RA-Worker1-Run42` and `RA-Worker2-Run42` while each worker is registered and connected.

The full A.15.1:4.1 admission basis is stipulated, including A.1:4.2 construction and a declared containing-System relation covering the complete occurrence. The performance history establishes the Method enactment. No assignment-bound attribution is required for these workers.

They exchange messages and use an object store, configuration values, intermediate results, completed-effect records, and provenance records. Another worker must continue without duplicating an irreversible settlement effect.

**Probe.** The independently identified `RecoveryTestController-Run42 : U.System` satisfies the local `RecoveryProbeControllerRole` criterion by controlling worker removal and observing recovery. `WorkerLossRecoveryProbeWork-Run42-P1 : U.Work` runs from 09:15 to 09:20 UTC on the same date within `SettlementService-2`. The full A.15.1:4.1 admission basis is stipulated, including A.1:4.2 construction and a declared containing-System relation covering the complete occurrence. Its history establishes that it enacts the admitted `WorkerLossRecoveryTestMethod-1`.

The declared `RecoveryControllerAssignment` species assigns `RecoveryProbeControllerRole` when probe designation and connection to the control interface obtain. Those stipulated facts establish `RA-Controller42-P1` for that interval and complete the A.13 core. The comparison also uses which assignment covered the probe, so F.6 checks attribution through this same assignment.

After a message has been emitted but before its local completion record is available, the controller disconnects `Worker-1`. That assignment ends. `Worker-2` stays connected and attempts recovery from the selected state.

**Observation and result.** The process can restart. The channel state conflicts with the record of which message produced which effect. Could one history have settled the transaction and another still require payment? Replaying risks a duplicate in one, skipping risks omission in the other. If settlement is final, keep it. Before retrying, rule out effects already produced or still possible from any earlier or concurrent attempt, or ensure at most one effect across all attempts. Verify completion separately. Check what a checkpoint, Chandy–Lamport snapshot, event history or transaction protocol actually establishes about the effect. For a distinct repair Work apply §4.2 step 6. An ordinary correction can remain within the current Work.

#### A.15.8:6.3 - Equipped performer in a present WorkPlan

**Situation.** `ConcertPerformancePlan-2026-09-12` is one present `U.WorkPlan`. Its declaration-local content names a musician and a robotic prosthesis controller as intended performers for a proposed performance after device replacement. It also names an instrument, cue source, power support, control link, and allowed latency. None of this content is a future Work occurrence or obtaining assignment.

**Probe.** The current plan proposes a rehearsal under changed latency and a degraded visual-cue condition. Its material, timing, control, threshold, and stop rules are taken from the applicable music-performance, robotics, human-factors, and safety Methods. If the account identifies a dated rehearsal Work, first recover each actual performer through A.13 and admit that Work independently under `A.15.1`.

**Observation and result.** Current evidence leaves recovery after cue loss within the required timing window unresolved. The WorkPlan-focused account names the intended performers, support and control relations, return condition, uncertainty, and the planned probe. Obtain the needed recovery evidence through the planned rehearsal or another sufficient source, or stop the dependent use. Change the cue/control relation or narrow the proposed use when the result requires it. Capability claims for the musician, device, or any independently admitted whole stay separate.

**What changed.** The presenter can decide which service to promise. Suppose either an audible cue or a visual cue would suffice on its own and each uses the same powered receiver. If loss of that receiver is allowed and removes both of the only available cues, the plan cannot guarantee timely cueing. The two separate cue-loss rehearsals could both succeed. For an order limited to characterizing one rehearsal, report the observed timing in that rehearsal. For a separately commissioned new rehearsal, the order remains open until the rehearsal is carried out.

