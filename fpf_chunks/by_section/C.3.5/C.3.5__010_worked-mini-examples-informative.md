---
chunk_kind: "child"
pattern_id: "C.3.5"
pattern_title: "KindAT — Intentional Abstraction Facet for Kinds (K0…K3)"
section_id: "C.3.5:9"
section_title: "Worked mini-examples (informative)"
source_path: "FPF-Spec.md"
output_path: "by_section/C.3.5/C.3.5__010_worked-mini-examples-informative.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "C.3.5 — KindAT — Intentional Abstraction Facet for Kinds (K0…K3)"
  - "C.3.5:9 — Worked mini-examples (informative)"
line_start: 63504
line_end: 63512
dependencies:
  - "A.2.6"
  - "C.2.2"
  - "C.2.3"
  - "C.3"
  - "C.3.1"
  - "C.3.2"
  - "C.3.3"
  - "C.3.4"
  - "C.3.A"
keywords:
  - "K0-K3"
  - "KindAT"
  - "assurance planning"
  - "declaration planning"
  - "editorial facet"
---

### C.3.5:9 - Worked mini-examples (informative)

- **K0.** `Account_US_GAAP_2025_Q1_Cohort`: suppose the approved quarter roster defines this cohort. Check the account identifier against that edition of the roster. Counting the confirmed entries answers a separate question. An executable test can speed up this lookup. Check both inclusions against the roster, including accounts the test must exclude. Now ask which cohort accounts may be used. Suppose all were eligible and a new rule restricts use to some but not all of them. The permitted choices have narrowed while the cohort remains the same (§1).
- **K1.** `RetrySafeRequest`: the declared criterion permits repeating a request after a lost reply without duplicating its intended effect. Check that property for the admitted failures, including a reply lost after the first execution completed.
- **K2.** `Account`: suppose a local rule requires the closing balance to equal the opening balance plus the signed entries for the period. For an account that must also stay nonnegative after every entry, test both rules. Start with 20. Withdraw 30 and deposit 40. The account closes at 30 but dips to −10. Reversing those entries gives the same closing balance and the account stays nonnegative. Use the signature edition and period that apply to each account. Check other relevant subkinds under their own rules.
- **K3.** Treat two simple undirected graphs alike for this use if a one-to-one pairing of all vertices preserves adjacency both ways. A four-vertex path and a triangle with an isolated vertex both have three edges, yet no such pairing exists. The isolated vertex would need a partner with no neighbours, and every vertex of the path has one or more. A distinct-kind correspondence still needs its own grounds under C.3.3.

**Now change the use.** A builder can attach one new leaf only at a designated vertex. Two four-vertex paths still match as plain graphs. If the designated vertex is an end on one and internal on the other, only the first can grow into a five-vertex path in one step. Ask the supplier to identify the attachment point and match that too. If any vertex is available on both paths, the original pairing carries every choice across. [C.40 §4.12.1](https://fpf.tools/C.40:4.12.1) shows when one representative can support further changes.

