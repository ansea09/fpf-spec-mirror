---
chunk_kind: "child"
pattern_id: "A.6.CO.NET"
pattern_title: "Design an Offer Through a Group or Intermediary"
section_id: "A.6.CO.NET:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.CO.NET/A.6.CO.NET__006_archetypal-grounding.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "A.6.CO.NET — Design an Offer Through a Group or Intermediary"
  - "A.6.CO.NET:5 — Archetypal Grounding"
line_start: 18868
line_end: 18883
dependencies:
  - "A.6.C"
  - "A.6.CO"
  - "B.1.2"
  - "C.32.LCA"
  - "C.32.MWA.PP"
keywords:
  - "Promise Theory"
  - "aggregation"
  - "delegation"
  - "proxy"
  - "substitution"
---

### A.6.CO.NET:5 - Archetypal Grounding

#### A.6.CO.NET:5.1 - One visit or a choice of repairer

A repair cooperative has three workshops A, B and C. Exactly two are on call. A workshop on call sends a technician on receiving a direct order. An off-duty workshop does nothing. The pair stays on call until every order has arrived. Delivery and visits are reliable. A visit is needed. The customer knows only the rota rule and can send one batch of orders.

Ordering from any two secures a visit, but sometimes two technicians will leave. If only one may leave, mark each workshop ordered with 1, the others with 0. For the three possible pairs we need a+b = a+c = b+c = 1. Adding would make twice the number of orders equal three. No fixed batch works.

A dispatcher knows the pair and can send one reliable message before the customer orders. Two possible messages suffice for one visit: recommend A whenever on call and B otherwise. One constant answer would leave the failed fixed choice. To choose freely the customer needs three possible answers, one per pair. This assumes no other information reaches the customer. Letting the dispatcher place the order directly would solve the first problem and remove the second choice.

With a fourth workshop D and still any two on call, agree on the lists AB and AC. The dispatcher names one containing just one workshop on call. D need never be invited for the promise of one visit. Restrict the message to naming a single workshop to call and three names are needed. To identify the pair now takes six possible answers.

#### A.6.CO.NET:5.2 - A new laboratory can make the same measurement

A cooperative supplies a reading which the recipient accepts only with the signature of a laboratory it has approved. Suppose the new laboratory has no such approval yet and only the laboratory that measures can sign. The replacement can measure to the same accuracy and use the same messages. Changing the address alone leaves the reading unusable. Can the recipient approve the new laboratory before the first measurement? For a sample already consumed, find who can still attest to the original measurement. Approval for new work alone does not settle that question.

