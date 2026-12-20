---
chunk_kind: "child"
pattern_id: "B.5.MR"
pattern_title: "Compare Models by Refinement and Abstraction"
section_id: "B.5.MR:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.MR/B.5.MR__006_archetypal-grounding.md"
commit_sha: "2786c31a715796ffa75f147e62516624684f0c21"
heading_path:
  - "B.5.MR — Compare Models by Refinement and Abstraction"
  - "B.5.MR:5 — Archetypal Grounding"
line_start: 52134
line_end: 52151
dependencies:
  - "B.1"
  - "B.5.FM"
  - "B.5.TC"
  - "C.2.1"
  - "C.37.MM"
keywords:
---

### B.5.MR:5 - Archetypal Grounding

A temperature recorder specification allows a reading every one or two minutes. Requiring one minute preserves the units, clock and operating conditions. It retains the one-minute design and excludes two minutes. This is strict refinement for the question about permitted intervals. Conversely the earlier specification is an abstraction that still guarantees a reading in every hour of continuous operation. Did the recorder comply last night? Examine its operation.

Two recorders must use the same interval. Specifying their ranges independently retains (1,1) and (2,2) and adds (1,2) and (2,1). This strict abstraction preserves hourly coverage but loses agreement. To guarantee agreement, retain the shared setting and leave its value open.

**Now design a reporting method.** A supplier offers periodic recorders with intervals `p ∈ {2,3,4}` minutes. Specify which to accept and set one fixed report interval q of one to six whole minutes. Readings and reports start together at time zero. Each report must coincide with a reading. We can skip readings.

The first report after time zero requires q to be a multiple of p. This also suffices for every repeat. The shortest common interval for all three would be 12. How much choice can we leave the supplier? With q = 4 we retain {2,4}, and with q = 6 we retain {2,3}. These are all the maximal ranges. No permitted q is divisible by both 3 and 4. Any range missing either fits inside one of the two.

Suppose the scheduling tool offers only multiples of three minutes. It can still produce the second design. To keep both 2 and 4, only q = 4 would work. To recover that option, find where the three-minute rule entered generation and who can change it. Selecting again from the same output cannot give you q = 4.

Instead suppose the tool offers only 3 and 4. Now {3}, previously contained in {2,3}, is maximal alongside {2,4}. Retaining only the old maximal ranges and dropping the one we lost would hide this way to accept a three-minute recorder.

A work method screens requests under a criterion and then refers unresolved ones for a second judgement. A local revision adds a deadline to the referral while preserving the screening rule. A referral after the deadline was admissible under the earlier timing rule and now falls outside the local prescription. A second revision silently accepts some requests previously requiring referral. Compare that changed decision with the original rule before relying on it. An excellent record of one compliant case cannot settle the claim for the newly admitted cases.

To compare the local method with methods at other sites for their screening and referral duties, return to the prescription without the local deadline. It is an abstraction if every performance permitted by the local prescription satisfies it and at least one such performance is possible. The referral duty remains; the local deadline no longer follows. Removing that deadline from the model does not withdraw an actual site's deadline or establish that its workers performed the referral. Those are different assertions needing their own grounds.

