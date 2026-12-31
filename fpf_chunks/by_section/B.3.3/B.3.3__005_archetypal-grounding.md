---
chunk_kind: "child"
pattern_id: "B.3.3"
pattern_title: "Assurance Subtypes & Levels"
section_id: "B.3.3:9"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/B.3.3/B.3.3__005_archetypal-grounding.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "B.3.3 — Assurance Subtypes & Levels"
  - "B.3.3:9 — Archetypal Grounding"
line_start: 51420
line_end: 51429
dependencies:
  - "A.10"
  - "B.3"
  - "B.3.4"
  - "B.3.5"
  - "C.28"
keywords:
---

### B.3.3:9 - Archetypal Grounding

A team needs a converter for non-safety-critical measurements within given temperature and input ranges. Calibration, an error analysis and observations in use support error below the justified tolerance of 2% of full scale throughout those ranges. Limit support to that use. A boot test and glossary mapping alone would establish startup and term correspondence, leaving accuracy open. For an invariant inspect its proof. A protective function or new range calls for its own assessment.

**Which reading should we request next?** Apply §3.3 to a change in the quantity the recipient needs. The supplier can return either a reading or a verdict against the old tolerance.

For example, take inputs from 20 to 80 with full scale 100. Input 40 gave 40.4. The new use allows at most 0.2 error in the increase from 40 to 80. Suppose the readings are exact and the error is either a constant offset or a constant percentage of input. An offset of 0.4 cancels in the difference. A gain of 40.4/40 = 1.01 makes the increase 40.4, too large. The remaining rig goes only to 60. The offset stays at 0.4 while the gain adds one hundredth of the input. Raise the input to 60 and ask for the reading itself. A result of 60.4 identifies the offset and supports the use. A result of 60.6 identifies the gain and rules it out. Both pass the old tolerance. If the service returns only that verdict, even a fresh run leaves the choice open.

Now allow the response curve to bend above 60. Two curves agreeing through 60 can give 80.4 and 80.8 at 80. Even every reading the supplier can deliver would then leave the choice open. Seek a bound on that bend or access to a higher input. Include measurement uncertainty in the possible reports. Check who can select the input, obtain the reading and use it in time (B.3.4 §4.5). Use B.3 §4.9 to identify who chose the earlier test.

