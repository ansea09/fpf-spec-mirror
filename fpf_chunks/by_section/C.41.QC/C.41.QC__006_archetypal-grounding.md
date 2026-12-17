---
chunk_kind: "child"
pattern_id: "C.41.QC"
pattern_title: "Qualify Checklist Criteria and Checking Means"
section_id: "C.41.QC:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.41.QC/C.41.QC__006_archetypal-grounding.md"
commit_sha: "9c74e95a15bf8619eb75c05ceeaf1ebd1f13cd49"
heading_path:
  - "C.41.QC — Qualify Checklist Criteria and Checking Means"
  - "C.41.QC:5 — Archetypal Grounding"
line_start: 97295
line_end: 97334
dependencies:
  - "A.10"
  - "C.41"
  - "C.41.SR"
  - "C.41.UA"
keywords:
---

### C.41.QC:5 - Archetypal Grounding

**Example of deriving a criterion from how a result will be used.** A team asks, “Does the importer preserve item identifiers?” Retailers use the identifiers on earlier orders to retrieve the same items from the imported catalogue. The agreed format also calls for the original identifier in each stored item’s `catalogue_id` field. Two further checks concern reporting duplicates and keeping the previous catalogue intact when parsing fails.

Try an item whose original identifier is `A17`. Suppose the importer stores `1` in `catalogue_id` and a separate index still lets a retailer retrieve the same item by `A17`. Lookup succeeds for this order. The stored field fails the agreed format check. If a different team relies only on lookup and accepts either storage scheme, checking for `A17` in that field as a condition of acceptance would rule out a usable alternative. To qualify a check, first establish which question it will answer.

For the three properties in the description, a proposed check reports only that the input file was accepted. A file can be accepted even if `A17` is lost altogether. A successful import can also leave duplicate handling and recovery untested. The team constructs the following checks.

| Case | Distinction to establish | Observation capable of supporting it |
| --- | --- | --- |
| Valid catalogue with identifier A17 | Original identifier retained in the agreed field. | Compare the input identifier with `catalogue_id` on the corresponding stored item. |
| Two records with the same identifier | The described duplicate report occurs for that input. | Inspect the returned report and its association with the duplicate records. |
| Malformed input with a known prior catalogue | Parse failure leaves the prior catalogue intact. | Observe the failure and compare the relevant catalogue state before and after it. |

Check lookup separately by using the earlier order to retrieve the item and verifying which item was returned. Now consider the third property in the table. Before using an exit code to settle what happened to the earlier catalogue, establish what that code guarantees about the stored contents.

The team tests its proposed before/after comparison against an altered catalogue and an unchanged one. If it passes both, it has failed the intended discrimination; if it distinguishes them, that supports the comparison for those cases.

Complement that changed-catalogue challenge with a changed-question challenge. Use a constructed fixture whose before and after catalogues are both C. For these fixed facts, “Are the before and after catalogue contents identical?” has the expected answer **Yes**, while “Do the after contents differ from the before contents?” has the expected answer **No**. “Do both snapshots contain the same catalogue content?” preserves the first question and therefore its expected Yes. These answers follow from the fixture before any checker is run.

A checker that returns the same verdict for the opposite conditions misses the question; one that changes the first answer merely because it is reworded is unstable on that case. Passing these contrasts supports only this bounded discrimination.

To examine grouped judging, give a model the same before and after snapshots C, plus a report headed “Import summary”. Before any output, content identity has expected **Yes**, and the presence of that heading has its separate expected **Yes**. Compare the identity verdict when asked alone and when asked alongside the heading question, with the same evidence supplied. The extra question changes neither snapshot nor the identity predicate.

Repeat the contrast with a fixture whose after snapshot changes A17 to 1: identity is then **No** in both arrangements, while the heading answer stays Yes.

If grouping changes either identity verdict, investigate or restrict that arrangement; do not average the two distinct questions into a pass. Combining repeated identity verdicts has to answer to these fixture facts. Where grouped judging preserves the needed distinctions at lower cost, keep it.

For stored data, an adequate comparison of its values remains the cheaper starting choice.

A reliable record or applicable rollback guarantee can settle the post-state even when it was unobserved. Where neither the observation nor another adequate ground settles this run, report the state as unresolved. Tool failure is not an importer failure or success. Local parser correctness does not settle the encompassing response and catalogue state; C.41.SR connects those contributions.

**Example of qualifying the findings for repair.** Keep the requirements for both storage and lookup. This time the stored identifier is `1` and lookup by `A17` fails as well. In one installation the lookup index is rebuilt from the stored identifiers after each correction. In the other, changing the stored item leaves the old key in the separate index until the team requests an update. The team has access to both the stored item and the index in each installation. The checker rejects both imports and tells the team to restore `A17` in the stored item.

Suppose the wrong key is the only obstacle to lookup. In the first installation the usual rebuild restores lookup. In the second the team can follow the advice and correct the stored field, yet the retailer still cannot retrieve the item using the earlier order. One way to close the gap is to ask the team to restore lookup by `A17` as well. The team could correct the separate entry or arrange to regenerate it. Try retrieving the item from the earlier order as well as inspecting the stored field. To qualify advice for repair, vary what the correction reaches even when the failures look the same.

**Example of testing a proxy under the intended conditions of use.** For a workshop display, “readable” may be judged from a desktop preview while participants will read the projected content from the back of a room. Qualification varies the viewing condition relevant to the exercise and asks a representative participant to interpret the content. A font-size threshold can be a useful local proxy only if its basis supports that use. Reconsider that proxy if glare or contrast makes text unreadable despite the chosen size.

Across these examples, a proposed check can give a dependable answer to a narrower question. Establish what connects that answer to the intended use before relying on it for the broader decision.

