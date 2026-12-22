---
chunk_kind: "child"
pattern_id: "A.19.SPR"
pattern_title: "Repair State and Status Wording"
section_id: "A.19.SPR:5"
section_title: "Worked examples"
source_path: "FPF-Spec.md"
output_path: "by_section/A.19.SPR/A.19.SPR__007_worked-examples.md"
commit_sha: "5da65e6986f79fc64e5fa4a797f26996c0a24ac1"
heading_path:
  - "A.19.SPR — Repair State and Status Wording"
  - "A.19.SPR:5 — Worked examples"
line_start: 38618
line_end: 38653
dependencies:
  - "A.10"
  - "A.16"
  - "A.17"
  - "A.18"
  - "A.19"
  - "A.20"
  - "A.21"
  - "A.3.3"
  - "A.6.P"
  - "B.3"
  - "C.16"
  - "C.16.P"
  - "C.16.Q"
  - "C.2.2a"
  - "C.2.P"
  - "C.27"
  - "C.29"
  - "C.30.P"
  - "E.10"
  - "E.10.ARCH"
  - "E.11"
  - "E.17"
  - "E.19"
  - "E.21"
  - "E.8"
  - "E.9.DA"
  - "F.18"
keywords:
---

### A.19.SPR:5 - Worked examples

Each example starts with wording for the stated use; §4 determines which further details are needed.

#### A.19.SPR:5.1 - Physical-system state

**Before:** “Pump 37 is in a good operating state.”

**After:** “Pump 37 satisfies `InspectionOperatingCondition`: its coolant temperature is 72 °C, within the 60–80 °C band, and its discharge pressure is 315 kPa, above the 300 kPa minimum.”

For a relied-on inspection decision, make the measurement basis and applicable condition recoverable. Add the reading time, condition edition and recheck condition when the decision depends on them.

#### A.19.SPR:5.2 - Work-entry readiness is not gate passage

**Before:** “Release 12 is ready.”

**After:** “At 10:00 the A.15.5 check of `ReleasePlan-12` found the deployment in `PlanItem-Deploy-12` ready for entry under criterion C until 10:30. Recheck if a required input changes.”

For replay, make the plan, item, intended performance, criterion, input facts, result and reliance window recoverable. Identify a separate result episteme or checking Work only when that identity matters; a claimed Work needs its A.13 basis and independent A.15.1 admission, with F.6 only for assignment-bound attribution. The work-entry finding alone establishes no gate passage. Use A.21 for a distinct `OperationalGate(profile)` that consumes declared checks and publishes its own decision.

#### A.19.SPR:5.3 - Source use and currentness

**Before:** “The source posture is good.”

**After:** “We need to qualify a TS-2 cold start at −15 °C. The ordinary compensation range in edition E2 included that temperature. The current E3 range starts at −10 °C. For this release, check whether the particular unit has evidence from the new calibration method at −15 °C.” A.10.1:5.1 shows which units already have that evidence.

When the decision relies on the earlier claim from E2, assess that claim’s currentness under B.3.4 using the premises and time limits that matter to this use. Preserve source and result identities when the receiving operation depends on them.

#### A.19.SPR:5.4 - Other repairs

- **Evidence.** Reliance on claim C remains unestablished because the required calibration basis is missing. If the recipient needs to decide now whether that basis is established, this can settle the question. When further work depends on relying on C, establish who can supply the basis and assess it when available. Add evidence and currentness references when the receiving decision uses them.
- **Publication.** Replace “publication posture allows decision input” with “This publication exposes candidate input X for the decision; the decision rule still evaluates X.”
- **Mathematical lens.** Keep `LensUseBoundaryValue` in C.29 when its possible values and intended lens use are defined. State what the value permits for the intended lens use under C.29.
- **Temporal claim.** For a C.27 classification, name the temporal claim and its Dyn0, Dyn1 or Dyn2 reading. State the supported use; add the intervention account only when the claim is intervention-sensitive.
- **Project-side state.** Keep current framework-development status in its project record. Retain reusable guidance and worked examples that help the reader handle project status in the pattern’s stated practice.

