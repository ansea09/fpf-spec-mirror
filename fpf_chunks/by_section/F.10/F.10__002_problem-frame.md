---
chunk_kind: "child"
pattern_id: "F.10"
pattern_title: "Apply and Interpret Evidence, Standard and Clause Statuses"
section_id: "F.10:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/F.10/F.10__002_problem-frame.md"
commit_sha: "e63a5140c4c2a88a604bbf739677adb742bd0ecc"
heading_path:
  - "F.10 — Apply and Interpret Evidence, Standard and Clause Statuses"
  - "F.10:1 — Problem frame"
line_start: 148351
line_end: 148368
dependencies:
  - "A.10"
  - "A.15.1"
  - "A.2.4"
  - "A.6.1"
  - "B.3"
  - "B.3.4"
  - "C.2.1"
  - "C.28"
  - "C.29"
  - "E.17"
  - "E.24.PUB"
  - "F.17"
  - "F.18"
  - "F.9"
  - "G.11"
  - "G.6"
keywords:
  - "ClauseStatus"
  - "EvidenceStatus"
  - "StandardStatus"
  - "direct result"
  - "governed target"
  - "interpretation rule"
  - "scope"
  - "status families"
  - "status value"
  - "window"
---

### F.10:1 - Problem frame

**Use this when.** Use F.10 when a receiving use depends on a status word and its exact value, governed target, scope, window, source, rule, or use is still implicit.

Evidence can support a selection decision and still leave a question of fulfilment open. For example, a dashboard marks a service as eligible and the operator cites an approved monitoring method. What did the operator promise the customer? Which result would establish that the operator kept that promise?

**Primary EntityOfConcern.** One status-use relation connects an admitted bearer and an admitted target, which may be the same governed object, with one local status value, one ClaimScope/use scope, one validity window and one intended receiving use. F.10 does not define or create the target and does not turn a display, source, list membership, approval act, evaluation rule, result, or evidence item into the status-use relation.

**First useful move.** Ask what decision or report the status must support. Which object and conditions does the governing rule cover? Recover the result needed for that target, then interpret the local status for that use. A request for the meaning of a displayed label can finish with its source-local definition (F.0.1).

Recover the rule application and result when they are used. Identify dated evaluation Work separately only when that history is current and independently admitted under A.13/A.15.1.

**What goes wrong if missed.** One compact word does the work of domain result, evidence standing, standard approval, satisfaction of a clause, gate passage, release readiness, permission, and assurance at once. A dashboard list or traffic-light cell is treated as actual status use. An F.9 Bridge or family edge is treated as the explanation or evaluation rule. Design approval becomes runtime satisfaction.

**What this buys.** You can say how well the evidence supports a claim, which edition a body endorses and whether a particular clause applies or has been met. Each conclusion can change while the others stand. When two groups use the same label differently, you can explain what carries over.

**Not this pattern when.** Use the subject's direct pattern for its target and domain result; `A.2.4` for first evidence/status-use classification; `A.10`/`G.6` for source recovery, provenance, and bounded reliance; `B.3.4` for currentness and `G.11` for refresh; `B.3` for assurance; `C.28` for causal use; `A.21` for a gate; the direct permission, commitment, clause, standard, acceptance, release, or decision pattern for those results; `E.17`/`E.24.PUB` for publication; and `A.15.1`/`A.6.1` for performed evaluation work and actual bindings.

