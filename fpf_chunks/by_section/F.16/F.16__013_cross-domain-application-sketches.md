---
chunk_kind: "child"
pattern_id: "F.16"
pattern_title: "Worked-Example Template (Cross-Domain)"
section_id: "F.16:12"
section_title: "Cross-domain application sketches"
source_path: "FPF-Spec.md"
output_path: "by_section/F.16/F.16__013_cross-domain-application-sketches.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "F.16 — Worked-Example Template (Cross-Domain)"
  - "F.16:12 — Cross-domain application sketches"
line_start: 154852
line_end: 154877
dependencies:
  - "A.10"
  - "A.15"
  - "A.2"
  - "A.2.1"
  - "A.3"
  - "A.6.1"
  - "A.6.RCD"
  - "B.1.5"
  - "B.3"
  - "C.16.P"
  - "C.3"
  - "E.10.D1"
  - "E.13"
  - "F.0.1"
  - "F.1"
  - "F.10"
  - "F.12"
  - "F.15"
  - "F.17"
  - "F.2"
  - "F.3"
  - "F.4"
  - "F.6"
  - "F.7"
  - "F.9"
keywords:
  - "case values"
  - "direct relations"
  - "evidence"
  - "general method"
  - "joint conclusion"
  - "scope"
  - "working situation"
---

### F.16:12 - Cross-domain application sketches

These sketches select claims and routes for a later worked case. They become replayable examples only after their exact local meanings, subject facts, source passages, observations and results are supplied.

#### F.16:12.1 - OWL class and FCA formal concept

**Situation and claim.** To teach how to decide whether one classification can serve in place of another, start with what the recipient needs to retrieve. In a product catalogue, can a search using an FCA formal concept stand in for a query using an OWL class named *Pump*?

Identify the products returned by each query under its own rules and match the product identifiers. If substitution permits extra results but no omissions, every product returned by the original query must appear in the replacement result. For exact replacement, check the reverse inclusion too. A match on this catalogue settles the comparison for these data. To extend it to future additions, explain how the OWL class definition and the attributes defining the FCA extent constrain membership for new products and any existing products whose classification could change. Keep OWL subclass semantics and FCA lattice order distinct.

#### F.16:12.2 - System role and RBAC role

**Situation and claim.** To distinguish assignment of work from permission to act, ask who has been given the task and who is allowed to perform the operation. In this case the same System has an operator assignment and permissions grouped by an RBAC role. When another System takes over the work, trace what happens to the assignment and to each permission.

Recover the local system-role kind under A.2 with C.3 and the exact assignment under A.2.1. For claimed dated Work, recover the performer's A.13 core and independently admit the Work under A.15.1; add F.6 only for precise attribution through that same obtaining assignment. F.4 supplies a kind description only when one is needed.

Resolve *role* under E.10.ROLE and F.0.1 §5.2.5. Apply the governing access policy to the grouping and A.2.8.PER to each claim of granted permission before and after the handover. Check any separation-of-duties constraint. Whether either System actually has access at the time of use is a further question (F.9 §12.2). A table row or shared spelling establishes neither sameness nor disjointness.

#### F.16:12.3 - Method description, Work, and service promise

**Situation and claim.** To teach how to choose the population for an evaluation, distinguish the target duration in a build MethodDescription from what the provider undertook. Does the weekly promise cover each accepted build request or only completed builds? Under the first promise an accepted request that never started still belongs in the population. Start with the accepted requests and match them to the dated build Work and observations of actual duration. Under the second, begin with completions. Use the agreed treatment of unfinished requests and the end of the week.

Use A.3.2 for MethodDescription membership, A.15 and B.1.5 for delivery Work and any claimed evaluation Work or Method enactment, C.16 for observations and measured values, and A.2.3 with F.12 for promise evaluation. Use A.6.1 when the exact evaluation application and result binding are current; use A.10 for a descriptive account of independently established evidence relations and bounded reliance, and B.3 only for an actual named assurance claim.

Identify the MethodDescription edition where the claim or its replay depends on it. To show which edition the performer used, identify evidence of use (F.11). The same duration can fit two editions. A comparison table may show promised and observed values, but it establishes neither Work, result, status, nor a verdict episteme.

