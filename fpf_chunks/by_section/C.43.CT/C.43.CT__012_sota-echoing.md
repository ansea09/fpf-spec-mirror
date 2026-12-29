---
chunk_kind: "child"
pattern_id: "C.43.CT"
pattern_title: "Keep Control through a Change of Controller"
section_id: "C.43.CT:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/C.43.CT/C.43.CT__012_sota-echoing.md"
commit_sha: "471664ac441f48c38a36064dddaed493e9ed5740"
heading_path:
  - "C.43.CT — Keep Control through a Change of Controller"
  - "C.43.CT:11 — SoTA-Echoing"
line_start: 111111
line_end: 111118
dependencies:
  - "B.1.5.RS"
  - "C.32.LCA"
  - "C.32.MWA.PP"
  - "C.43"
  - "C.43.EX"
  - "C.46"
keywords:
---

### C.43.CT:11 - SoTA-Echoing

**Who hands over what?** [Maggi and colleagues](https://eprints.whiterose.ac.uk/id/eprint/210010/1/s10111-022-00705-3.pdf#page=8) distinguish the initiator of a transition from the direction of transfer. [Patterson and colleagues, Table 3, strategies 17 and 21](https://interruptions.net/literature/Patterson-IntJQualHealthCare04.pdf#page=5) describe making responsibility apparent and delaying a transfer during critical activity. Adopt the first distinction in §4.1 and adapt the handoff strategies in §4.5. Knowing who requested the change need not tell us who now controls the process or when they can let go. With the same handover reports, §§4.4–4.5 ask how long the process can sustain the delay and what happens to an earlier command. The observations of work at shift changes supply no such time bound for a new process.

**What must the new controller remember?** [Åström, *Control System Design*, §6.7, Figs. 6.20–6.23](https://www.cds.caltech.edu/~murray/courses/cds101/fa02/caltech/astrom-ch6.pdf#page=30) gives the classic construction for a smooth change between manual and automatic operation. In §4.3 adopt switching increments or tracking the active signal where a one-time state assignment might go stale. The sampled mismatch bound is our derivation under the stated update rule. Allow for the cost of running both controllers. Recheck after a change of sampling rate, limiter or actuation delay. These preparations do not establish subsequent recovery.

**Can the participants initialise the new arrangement themselves?** [Zhang, *Bumpless Transfer of Distributed Feedback Realizations*, Theorem 1](https://arxiv.org/pdf/2612.12220#page=3) gives an exact linear test for a single switch with limited communication and no phase label. Adopt its simultaneous matching test for equal forced responses in §4.3. Recheck what each participant can compute if the allowed communication rounds or update schedules change. The paper also rules out exact deterministic transfer when identical local information requires disjoint settings. Section 4.3 uses that obstruction for the required behaviour. Ruling out exact reproduction of an old response can still leave a permitted transient. Establishing that two local decisions conflict can sometimes settle a choice before anyone derives a dynamic error bound. Obtain the latter from the applicable process model when the decision needs it.

