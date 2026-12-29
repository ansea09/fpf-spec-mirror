---
chunk_kind: "child"
pattern_id: "C.16.RM"
pattern_title: "Repair a Measurement Model or Arrangement"
section_id: "C.16.RM:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/C.16.RM/C.16.RM__002_problem-frame.md"
commit_sha: "471664ac441f48c38a36064dddaed493e9ed5740"
heading_path:
  - "C.16.RM — Repair a Measurement Model or Arrangement"
  - "C.16.RM:1 — Problem frame"
line_start: 66790
line_end: 66799
dependencies:
  - "B.5.MPC.R"
  - "B.5.RR"
  - "C.11.DUA"
  - "C.16"
  - "C.16.IR"
  - "C.16.MR"
  - "C.28"
  - "C.29.2"
keywords:
---

### C.16.RM:1 - Problem frame

Use this pattern when a measurement disagrees with an expected result or cannot distinguish the cases needed for the work. A detector combines a beam with background light. A voltmeter changes the voltage it measures. A program turns correctly recorded counts and times into an incorrect rate. Each situation offers a different place to repair.

**First useful move.** Put the wanted quantity beside the indication and recover the relation used to connect them. To locate a source of ambiguity, try another value of the sought quantity in the model. What else could vary to keep the indication the same (§4.2)? If no explanation fits, check where the calculation or the model first conflicts with the evidence. If a detector responds to beam plus background, repeating that reading leaves their separate contributions unknown; a reading with the beam removed can make the difference between beam-on and beam-off readings usable.

The Method selects and carries through a change to a measurement model, its computation or the actual arrangement. The useful result is a corrected interpretation, an adequate changed measurement, a conditional design result or a remaining limitation with its effect on the work. C.16 supplies the measurement, model, performed work and obtained-result meanings.

The examples assume elementary algebra, bounds and units. The subject law, calibration and operating conditions come from the relevant physical or other domain practice. Apply an established correction or repair procedure directly when the fault and applicable remedy are known. Use the present Method when the choice of what to change remains consequential.

