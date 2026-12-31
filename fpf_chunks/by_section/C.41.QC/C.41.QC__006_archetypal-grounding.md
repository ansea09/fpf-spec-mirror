---
chunk_kind: "child"
pattern_id: "C.41.QC"
pattern_title: "Qualify Checklist Criteria and Checking Means"
section_id: "C.41.QC:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.41.QC/C.41.QC__006_archetypal-grounding.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.41.QC — Qualify Checklist Criteria and Checking Means"
  - "C.41.QC:5 — Archetypal Grounding"
line_start: 110214
line_end: 110241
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
| Valid catalogue with identifier A17 | Original identifier retained in the agreed field. | Match the input item to the stored one by independent evidence, such as a distinct test description known to carry through. Compare its input identifier with `catalogue_id`. If the match itself is uncertain, report that limit. |
| Two records with the same identifier | The described duplicate report occurs for that input. | Inspect the returned report and its association with the duplicate records. |
| Malformed input with a known prior catalogue | Parse failure leaves the prior catalogue intact. | Observe the failure and compare the relevant catalogue state immediately before and after the run. Isolate or account for other writers. If the catalogue itself must stay intact throughout, trace every change or establish why none can affect it. If readers must be protected, check what they could read during the run. |

Trace how the earlier order selects an item, including any separate index. Where the rules and known state leave the result open, retrieve the item and check which one comes back. For a past lookup, use evidence from that occasion. For storage, an exit code would suffice only if every route to that code ensured the required stored value. For a failed parse, an applicable rollback guarantee can settle what happened to the earlier catalogue even if the comparison tool failed. Without that comparison or other grounds the state remains open. A correct parser can still be part of an import that damaged the catalogue ([C.41.SR §4.2](https://fpf.tools/C.41.SR:4.2)).

**Did the judge notice a change?** Consider two identical snapshots and a report headed “Import summary”. From their contents alone, answer “Same contents?” with Yes, “Different contents?” with No and “Do the contents agree?” with Yes. Change only the identifier in the second snapshot from `A17` to `1`. The answers must now be No, Yes and No. A judge that reverses every warranted answer will still change its verdict on every contrast that requires a change (§4.2).

Compare the required answers to “Same contents?” alone and alongside “Is the report headed ‘Import summary’?” The heading answer stays Yes. A judge answering Yes to both for both pairs would pass on the unchanged pair and miss the alteration. For a claim about a particular judge, use available verdicts or obtain the missing ones under both arrangements. Check repeatability and other possible causes before attributing an error to grouping.

**What should the checker report?** Keep the requirement to restore both storage and lookup. Suppose both fail because the stored key is wrong. The report says to restore `A17` in the stored item. Suppose the team has the same tools and access at both installations. In one, correcting the field automatically rebuilds the index before the next lookup. In the other, lookup stays broken until someone corrects the separate entry or requests a rebuild. Trace both the stored field and retrieval by the earlier order, retrying the lookup where needed. Either way of restoring lookup can pass.

Must the report say which installation this is? If the team can check lookup after the field correction and still request a rebuild in time, one instruction to restore and verify both can serve. Now suppose they must submit all work at once. Requesting a rebuild is forbidden at the automatic installation and required at the other. If the team has no other way to tell them apart in time, no single request will do. The checker must obtain and convey the missing distinction or the work must change (§4.2).

**What did the second evaluator add?** Two evaluators independently compare the dimensions on the same drawing with the specified tolerance. If they agree, we have two judgements on one drawing. Neither has measured a physical part. If a production check requires measurements from two parts, arrange both observations (§4.2).

**A proxy for readability.** If participants need to read a projection from the back of the room, glare there can hide text that meets a font-size threshold on the technician’s screen. That possibility defeats a guarantee from font size alone. For actual readability, use evidence from the intended viewing conditions, obtaining observations there if needed.

