---
chunk_kind: "child"
pattern_id: "A.1.RI"
pattern_title: "Reidentifying an Object across Observations"
section_id: "A.1.RI:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.1.RI/A.1.RI__006_archetypal-grounding.md"
commit_sha: "471664ac441f48c38a36064dddaed493e9ed5740"
heading_path:
  - "A.1.RI — Reidentifying an Object across Observations"
  - "A.1.RI:5 — Archetypal Grounding"
line_start: 3572
line_end: 3612
dependencies:
  - "A.1"
  - "A.3.3.PI"
  - "A.3.3.TR"
  - "B.5.RR"
  - "B.5.TC"
  - "B.5.TU"
  - "C.11.DUA"
  - "C.16.IR"
  - "C.16.MR"
  - "C.2.1"
keywords:
---

### A.1.RI:5 - Archetypal Grounding

#### A.1.RI:5.1 - Associate two moving objects and retain an unresolved alternative

Consider two persistent point objects with independent motion on one axis; their paths may cross. At each end of a one-second interval assume one distinct detection per object and no extras. Positions are assumed known in one common frame. Initially A is at 0 cm and B at 10 cm. Later R is at 1 cm and S at 9 cm.

The motion account limits speed to 2 cm/s. Construct the complete associations:

| Association | Required displacement magnitudes | Result under the speed bound |
| --- | --- | --- |
| A to R; B to S | 1 cm each | Admissible; the two straight paths give a joint realization. |
| A to S; B to R | 9 cm each | Excluded; each exceeds the permitted displacement. |

Under these premises, R observes the continuing A and S the continuing B. A's displacement is +1 cm and B's is -1 cm.

Now allow speed up to 10 cm/s. Both associations have admissible straight paths. The observations leave A's displacement as either +1 or +9 cm; choosing the shorter path adds a preference absent from the speed-bound premise.

Suppose the next question is instead the mean position of these two objects. It was 5 cm and is still 5 cm under both associations. That calculation can proceed without another observation. If a later action must address A, could an available service reach A under either association? Where the choice depends on identity, obtain a discriminator in time or use a provisional association only where the task permits the risk.

If the motion premise changes again to a bound below 1 cm/s, neither complete association fits. Reconsider the bound or the observation account before asserting an identification.

#### A.1.RI:5.2 - Test associations together

Keep the one-second, independent, persistent-point and complete-detection premises. Initially A is at 0 cm and B at 1 cm; later R is at 2 cm and S at 3 cm. Each displacement is at most 2 cm.

The admissible pairs are A-R, B-R and B-S. B's nearest detection is R. Assigning it first leaves A without a permitted observation. The joint association A-R with B-S satisfies every constraint and uses each later observation once. It is the only complete association under these premises.

Now increase the displacement limit to 3 cm. This admits A-S. Changing the proposed match for A from R to S frees R for B, so B-R can now occur in a complete association. Nothing about the distance from B to R has changed. If you had saved every former complete association, you would still have to recover whether B-R was individually possible.

**Back to the Method.** When each list has one distinct detection per object in the same population and no extras and all further restrictions concern individual pairs, you can use the reassignment argument in C.32.MWA.PP §4.7.1. Treat each earlier observation as a job and each later one as a slot. A successful reassignment shows that another identification fits. To establish what happened, you still need grounds to exclude the competing accounts. If objects interact or detections can be missed or repeated, include those conditions when reconstructing the alternatives.

#### A.1.RI:5.3 - Separate a process run from a reused number

An operator wants to compare resource use in two reports carrying the same process number. The object of interest is one process run. Both reports concern the same machine boot and PID naming scope. Assume reliable reports and a fixed start time for each run. Do the two observers measure time from the same origin in the same units (§4.1)?

The reports give start times of 1,000 and 2,400 ticks after boot. On Linux the value in `/proc/pid/stat` can depend on the reader’s time namespace. At 100 ticks per second a 14-second difference between clock offsets could account for the entire gap. Until the clocks are related, the gap alone cannot rule out one run. Suppose instead that both observers use the same clock and tick rate. The different start times exclude continuation of the earlier run. Keep the two runs’ resource totals separate. Subtracting them would give no measure of interval use by one run.

If the reports contain only the number and executable name, they can fit either continuation or termination followed by reuse. An available lifecycle event may distinguish them. For ongoing supervision, a retained process reference such as a Linux PID file descriptor can make a fresh number-based inference unnecessary.

This case resolves run continuity. A question about a service continuing through replacement processes uses the service's own continuation criterion.

