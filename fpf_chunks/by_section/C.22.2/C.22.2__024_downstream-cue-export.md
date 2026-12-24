---
chunk_kind: "child"
pattern_id: "C.22.2"
pattern_title: "ProblemCard"
section_id: "C.22.2:23"
section_title: "Downstream Cue Export"
source_path: "FPF-Spec.md"
output_path: "by_section/C.22.2/C.22.2__024_downstream-cue-export.md"
commit_sha: "23799eb0e8ff25ae71cddc2e0b5101f2f05235d8"
heading_path:
  - "C.22.2 — ProblemCard"
  - "C.22.2:23 — Downstream Cue Export"
line_start: 68664
line_end: 68678
dependencies:
  - "A.10"
  - "A.15"
  - "A.15.5"
  - "A.19"
  - "A.21"
  - "A.6.3"
  - "A.6.3.RT"
  - "A.6.4"
  - "A.6.P"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.16.Q"
  - "C.18"
  - "C.19"
  - "C.2.1"
  - "C.2.P"
  - "C.22"
  - "C.22.1"
  - "C.22.PFR"
  - "C.24"
  - "C.25"
  - "C.27"
  - "C.28"
  - "C.29"
  - "C.32.P2S"
  - "E.10"
  - "E.10.MOVE"
  - "E.16"
  - "E.17"
  - "E.17.ID.CR"
  - "E.18"
  - "E.18.1"
  - "E.2"
  - "E.9"
  - "F.9"
  - "G.11"
  - "G.5"
  - "G.6"
  - "G.9"
keywords:
---

### C.22.2:23 - Downstream Cue Export

Pass on the Thin content (§2.1) with the exact signal reference, claim polarity where applicable, and the disposition of the next use (§12). Include any gap that prevents `P2W-ready` use. Supply source content the recipient cannot otherwise recover (§7).

Add the qualification window, freshness condition, reason for follow-up, validation boundary and stopping condition when needed. Pass on exact PFR, source-set, A.15.6 Work or representation references only where established and relied on. The recipient still needs independent grounds and authority for the downstream action.

Choose the next pattern by the receiving question:

- For P2W carry-through, use E.18.1 with the accepted problem-side distinctions.
- For TaskSignature constitution and assignment, use C.22.
- For selector-facing selected-set use, apply G.5 when that relation is current.
- When the missing contribution is development of reusable material through feasible variations, use C.40; use C.18 to preserve the generation or archive account when needed.
- For intended or performed Work, use A.15 only after its object is current; when the question is whether intended Work may enter its boundary, A.15.5 governs `WorkEntryReadiness@Context`.
- For evidence, gate, autonomy, or any other claim, apply the direct pattern; the whole card never carries that claim by itself.

