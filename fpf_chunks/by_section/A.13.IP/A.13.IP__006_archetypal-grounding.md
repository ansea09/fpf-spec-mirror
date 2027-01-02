---
chunk_kind: "child"
pattern_id: "A.13.IP"
pattern_title: "Infer an Agent’s Policy or Aim from Its Actions"
section_id: "A.13.IP:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.13.IP/A.13.IP__006_archetypal-grounding.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.13.IP — Infer an Agent’s Policy or Aim from Its Actions"
  - "A.13.IP:5 — Archetypal Grounding"
line_start: 33983
line_end: 33996
dependencies:
  - "A.13"
  - "A.6.CO"
  - "A.6.CO.RE"
  - "C.16.IR"
  - "C.28.CM"
  - "C.40"
keywords:
  - "Promise Theory"
  - "inverse planning"
  - "inverse reinforcement learning"
  - "revealed preference"
  - "reward identification"
---

### A.13.IP:5 - Archetypal Grounding

#### A.13.IP:5.1 - Why did the transporter take the detour?

A transporter always takes the longer route. It avoids a rough stretch and ends near the charging point for the next run. The apparent preference for a smooth ride might also reflect the next assignment. Was the short route open to this vehicle? Did the planner know? A closure reported only to the planner could explain the entire record.

Suppose both routes were known to be open. Under either proposed rule the detour is still predicted for the same next run. To separate the rules, look for a run on which charging afterwards is unnecessary and the same load still benefits from a smooth ride. The charging rule alone now favours the shorter route if travel costs matter. The other rule still favours the detour if avoiding rough travel is worth that cost. A dispatch override could make the recorded routes identical again. Examine the planner’s proposal before the override. None of these observations establishes a promise to protect a load.

#### A.13.IP:5.2 - What does a choice of editions reveal?

An editor values one additional verified source at an unknown number w of minutes of extra work. Suppose these are the only differences that matter and the editor minimises total time less w times the number of verified sources. The editor chose an edition with one extra source at two extra minutes, then used the quicker edition when the extra source would have cost five minutes. Suppose both alternatives were considered each time. Allowing ties, 2 ≤ w ≤ 5. In a new choice with the same valuation and both options considered, an extra source costing one minute will be taken. At three minutes either choice is possible.

Now learn that the five-minute option was neither shown nor otherwise considered. The upper bound disappears. The one-minute prediction stands, but at six minutes either edition could now be chosen. Look for a comparison in which both editions really did compete under that same valuation. Choosing the quicker one when the extra source costs five minutes would rule out paying six. Taking the extra source at seven would imply taking it at six. A choice at six itself could be a tie.

