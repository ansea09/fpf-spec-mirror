---
chunk_kind: "child"
pattern_id: "C.30.STRAT"
pattern_title: "Clarify Stratification and Architecture Source Labels"
section_id: "C.30.STRAT:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.30.STRAT/C.30.STRAT__007_archetypal-grounding.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.30.STRAT — Clarify Stratification and Architecture Source Labels"
  - "C.30.STRAT:5 — Archetypal Grounding"
line_start: 84832
line_end: 84839
dependencies:
  - "A.10"
  - "A.15"
  - "A.19.SPR"
  - "A.2"
  - "A.20"
  - "A.21"
  - "A.22"
  - "A.6.F"
  - "A.6.M"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.16.P"
  - "C.2.P"
  - "C.28"
  - "C.29"
  - "C.30"
  - "C.30.ASV"
  - "C.30.ILC"
  - "C.30.LCA"
  - "C.30.P"
  - "C.30.TFS-REL"
  - "E.10"
  - "E.10.ARCH"
  - "E.11"
  - "E.17"
  - "E.18"
  - "E.8"
  - "F.18"
  - "F.19"
  - "G.5"
  - "G.6"
keywords:
  - "block"
  - "cache"
  - "expert"
  - "gate"
  - "ladder"
  - "layer"
  - "level"
  - "precision restoration"
  - "router"
  - "rung"
  - "source labels"
  - "stack"
  - "stratification"
  - "tier"
---

### C.30.STRAT:5 - Archetypal Grounding

| Template element | `U.System` illustration | `U.Episteme` illustration |
| --- | --- | --- |
| Source-label cue | A neural-network source says an `expert block` sits above a `router layer`. | A publication note says a `cache layer` keeps a diagram or view current. |
| Recovery result | Check what ‘above’ means in that source before inferring any routing direction. Learn which operation chooses the receiving submodel for a particular token. For top-one routing, use the scores and tie rule to find the preferred expert. Check the other tokens competing for its capacity and the admission rule. On overflow, does the token go to another expert, wait or pass through a residual connection without that expert’s contribution? | Identify the revision in question from the work the diagram will support. A past installation may call for the revision used then, even if the source has since changed. Compare that revision with the one from which the cache entry was generated. For the question at hand, trace a connection from the source to the diagram. Check its participants, direction and any condition on its use. Use an intact copy of the right revision when every connection the answer depends on can be read this way. |
| Next move | Use `A.6.M`, `A.6.F`, E.18, C.30.TFS-REL, G.5, or C.11 only for the recovered claim. | Use the episteme/publication route in C.30.STRAT:4.2, or A.19.SPR, A.3.3, C.27.TA, or C.27 only for the recovered claim. |

