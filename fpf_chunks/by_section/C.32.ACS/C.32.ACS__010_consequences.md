---
chunk_kind: "child"
pattern_id: "C.32.ACS"
pattern_title: "Architecture Characteristic Criteria Set"
section_id: "C.32.ACS:9"
section_title: "Consequences"
source_path: "FPF-Spec.md"
output_path: "by_section/C.32.ACS/C.32.ACS__010_consequences.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.32.ACS — Architecture Characteristic Criteria Set"
  - "C.32.ACS:9 — Consequences"
line_start: 89907
line_end: 89916
dependencies:
  - "A.1.1"
  - "A.10"
  - "A.17"
  - "A.18"
  - "A.19"
  - "A.19.CPM"
  - "A.2.6"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.16.P"
  - "C.25"
  - "C.30"
  - "C.30.P"
  - "C.31"
  - "C.31.ASAP"
  - "C.32"
  - "C.32.ACE"
  - "C.32.HCS"
  - "C.32.PAD"
  - "E.13"
  - "E.22"
  - "E.23"
  - "G.5"
keywords:
  - "Q-Bundle"
  - "architecture criteria"
  - "attainable observation"
  - "protected qualities"
  - "proxy risk"
  - "required result"
  - "structural alternatives"
---

### C.32.ACS:9 - Consequences

| Consequence | Benefit | Cost |
|---|---|---|
| Architecture optimization gets declared criteria. | C.32 and C.32.MLAO can use multi-criteria language without unnamed criteria. | A synthesis or optimization claim that relies on a criterion needs its admitted binding; candidate exploration can help resolve an incomplete draft. |
| The project can narrow the indicators while preserving what the comparison must distinguish (§4.2, step 5). | Broad catalogues inform the project without serving as the project criteria set. | Check all omissions together. Keep every constraint and all the information needed to interpret the result. |
| Anti-Goodhart guardrails are explicit. | Optimization can protect functional adequacy and other architecture concerns. | A single convenient score cannot govern choice by itself. |
| Measurement and eval remain distinct from criteria. | C.16 and ACE keep readings, eval programs, and eval results separate from criteria. | Some eval programs require additional receiving-pattern work before they can drive action. |
| Q-Bundle structure is preserved. | Composite quality families keep their C.25 structure. | ACS cannot shortcut a composite family into one scalar row. |

