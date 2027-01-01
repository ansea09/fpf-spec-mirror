---
chunk_kind: "child"
pattern_id: "F.17"
pattern_title: "Make a Settled Naming Decision Recoverable for Reuse (Unified Term Sheet)"
section_id: "F.17:10"
section_title: "Static conformance rules for a UTS"
source_path: "FPF-Spec.md"
output_path: "by_section/F.17/F.17__012_static-conformance-rules-for-a-uts.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "F.17 — Make a Settled Naming Decision Recoverable for Reuse (Unified Term Sheet)"
  - "F.17:10 — Static conformance rules for a UTS"
line_start: 153940
line_end: 153961
dependencies:
  - "A.1.1"
  - "A.10"
  - "A.15.1"
  - "A.19.SPR"
  - "A.2"
  - "A.2.1"
  - "A.2.7"
  - "A.22.CGUS"
  - "A.6.5"
  - "A.6.P"
  - "B.3"
  - "C.2.1"
  - "C.2.P"
  - "E.10"
  - "E.10.D2"
  - "E.10.LRN"
  - "E.10.MOVE"
  - "E.11"
  - "E.17.0"
  - "E.24.PUB"
  - "E.24.UK"
  - "F.10"
  - "F.14"
  - "F.15"
  - "F.18"
  - "F.2"
  - "F.3"
  - "F.4"
  - "F.5"
  - "F.6"
  - "F.7"
  - "F.8"
  - "F.9"
keywords:
---

### F.17:10 - Static conformance rules for a UTS

Use these checks before citing a row outside its immediate sheet.

| Rule | Check |
| --- | --- |
| UTS-SCR-01 | The row resolves to one C.2.1 row episteme whose EntityOfConcern is one exact governed value; it points separately to that value's kind, the pattern that defines or constrains it, and the exact F.18 naming-settlement episteme. |
| UTS-SCR-02 | One row carries one naming decision and one governed value/use branch; mixed values or independently different uses are split. |
| UTS-SCR-03 | Every local sense resolves to one exact by-value ReferenceScheme, local expression, and local-sense claim; id, description, source publication, card, or basis relation replaces none of them. |
| UTS-SCR-04 | Each current card, cell and row meets a receiving need under F.14. Reuse adequate ordinary wording or existing naming when it supplies that result at no greater total cost over the intended uses (§4, step 2). |
| UTS-SCR-05 | The Tech designation and any Plain designation agree with the exact current F.18 NameCard without becoming the governed value; aliases and rejected candidates remain separate. |
| UTS-SCR-06 | Any cited `LocalSenseBasisRelation` has only its exact cell and basis episteme as participants; source-unit and publication facts remain qualifiers or neighboring objects. |
| UTS-SCR-07 | With the same scheme and sense claim, another expression raises a designation question. Different sense claims within one scheme, or different schemes, warrant an F.9 test when the row needs a semantic correspondence. If the proposed use relies on a Bridge, check that it obtains and assess the separate use claim and reliance. Without that correspondence question, no Bridge or use claim need be added. |
| UTS-SCR-08 | Any cited F.9 Bridge has exact endpoint cells and editions, an applicable relation-semantic profile, a true kind-defined predicate, and every required dependency. The separate affirmative C.2.1 use claim asserts that the Bridge is suitable in the stated direction under the given correspondence rule and loss tolerance, with current A.10 or B.3 reliance. For a chain, check the combined effect under F.9 §14.7. A negative use claim denies suitability. Check its grounds too. Where the evidence settles neither judgement, leave suitability open. Use only what current reliance supports. These findings concern use of the Bridge. |
| UTS-SCR-09 | A system-role-kind row does not identify `SystemRoleKindDescription`, `SystemRoleAssignment`, capability, Method, or Work with the governed kind; a status row does not turn a status family, value, or window into a system-role kind. |
| UTS-SCR-10 | Evidence, assurance, source, publication, description, relation, slot, interface, authority, and equivalence claims use the patterns that define, constrain, or test them rather than becoming row truth. |
| UTS-SCR-11 | Row id, block, table position, source title, file, carrier, suffix, and filled-cell count create neither value identity nor row adequacy. |
| UTS-SCR-12 | The row states the exact scheme, receiving use, and reader breadth actually checked; a narrow row claims neither universal nor corpus-wide reuse. |
| UTS-SCR-13 | C.2.1 row succession and E.24.PUB availability are independently recovered; row, edition relation, publication occurrence, form, carrier, rendering Work, and upload Work stay distinct. |

For each intended use, follow the citation from the terms, conventions and access available to the intended readers (§6). Derive which naming decision, governed value and defining or constraining rule apply. Try another reading their sources allow. If it changes any of these answers or permits a grounded excluded use, restore the missing distinction. Actual recovery by a particular reader is a separate claim. Schema conformance and maintenance aids such as row counts, label uniformity and stable identifiers do not establish that recovery.

