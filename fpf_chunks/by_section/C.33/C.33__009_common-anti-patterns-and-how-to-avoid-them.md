---
chunk_kind: "child"
pattern_id: "C.33"
pattern_title: "Assess Structural Information for Architecture Use"
section_id: "C.33:8"
section_title: "Common Anti-Patterns and How to Avoid Them"
source_path: "FPF-Spec.md"
output_path: "by_section/C.33/C.33__009_common-anti-patterns-and-how-to-avoid-them.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "C.33 — Assess Structural Information for Architecture Use"
  - "C.33:8 — Common Anti-Patterns and How to Avoid Them"
line_start: 93966
line_end: 93976
dependencies:
  - "A.22"
  - "A.6.3.NAR"
  - "A.6.M"
  - "C.16"
  - "C.18"
  - "C.19"
  - "C.2.8"
  - "C.25"
  - "C.29"
  - "C.30"
  - "C.30.AD"
  - "C.30.ASV"
  - "C.30.STRAT"
  - "C.30.TFS-REL"
  - "C.31"
  - "C.31.ASAP"
  - "C.32"
  - "C.32.ACE"
  - "C.32.ADR"
  - "C.32.P2S"
  - "C.32.PAD"
  - "E.18"
  - "F.15"
  - "F.9"
  - "G.5"
keywords:
  - "ADR"
  - "captured structure"
  - "diagram"
  - "missing structure"
  - "observer boundary"
  - "partial description"
  - "relation graph"
  - "source return"
  - "structural information adequacy"
---

### C.33:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Why it fails | Repair move |
| --- | --- | --- |
| Diagram as complete architecture | The diagram may show modules or links while hiding placement, runtime dependency, control authority, evidence structure, bearer constraints, or data custody. | Which relation would settle the reader’s question? Could two arrangements fit the diagram yet differ on that relation (§4)? In the C.33 note state what the diagram establishes, any missing structure or meaning that matters, the supported use and when to reopen the dependent claim or question. Add its predicate and assertion identity only when that identity must travel independently. |
| ADR as realized structure proof | A decision record can carry decision memory and method expectation without showing what was built or how it behaves. | Check which installation and version the evidence actually covers. An attachment to the record may already settle that question (§5). Use `C.32.PAD` for the project decision claim and `C.32.ADR` for its record projection; use C.33 only for the structural content and loss carried by the record; state realization claims using the architecture or evidence predicate and cite the pattern that defines or tests it when that reference is needed. |
| Narrative as complete architecture | A narrative can preserve a route through selected structures while hiding placement, alternatives, measurements, interfaces, or realized structure. | Trace a choice the reader must make. Could another arrangement fit the same account and change that choice or its grounds? For a sequence, check the moves left open after each outcome (§4). Use `A.6.3.NAR` for the structure-to-narrative rendering relation and C.33 for captured and lost selected structure before architecture reuse. |
| Code-agent graph as safe-change authority | A graph can expose observed and inferred relations while leaving unknown regions and hidden invariants. | Follow the proposed change to a dependency it could affect. Check what the agent actually examined, what it inferred and whether the inquiry would have exposed the dependency if present (§4). State the observation class, confidence, unexplored regions and what uses they rule out. Use the patterns that define the safe-change, assurance, gate, and release checks when those claims are current. |
| Metric as structural adequacy | A score, entropy value, epiplexity estimate, benchmark trace, or dependency F1 supports only the conclusion established by its calculation, measurement or evaluation conditions. | Retain the mathematical model and correspondence needed by a computed value; use `C.16` when measurement is claimed, `C.25` for a current Q-bundle claim, and `C.32.ACE` for architecture evaluation. Use `C.29` for an unresolved mathematical-representation choice, transfer, or reliance question. |
| Neural label import | Terms such as attention, SSM, router, expert, cache, pruning, distillation, and NAS can hide several structure kinds and characteristics. | Follow the input through the operation the source describes. Trace who or what selects each path and where state is stored. Identify the arrangement and any characteristic at issue. Distinguish what can happen from what was observed. For a change compare these on both sides, including what was kept and lost (§5). Identify what remains unknown and any further claim and test the intended use needs. |

