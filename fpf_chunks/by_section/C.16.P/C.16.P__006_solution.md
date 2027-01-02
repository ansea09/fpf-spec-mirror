---
chunk_kind: "child"
pattern_id: "C.16.P"
pattern_title: "Restore Precision to Characteristic and Scale Wording"
section_id: "C.16.P:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.16.P/C.16.P__006_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.16.P — Restore Precision to Characteristic and Scale Wording"
  - "C.16.P:4 — Solution"
line_start: 68380
line_end: 68427
dependencies:
  - "A.17"
  - "A.18"
  - "A.19"
  - "A.19.ECS"
  - "A.6.P"
  - "C.16"
  - "C.16.Q"
  - "C.25"
  - "C.29"
  - "E.10"
  - "E.10.ARCH"
  - "E.21"
  - "F.18"
keywords:
---

### C.16.P:4 - Solution

Rewrite the claim so the reader can recover its subject, the relevant characterization or comparison, its basis and the use it supports. Keep necessary applicability and stop conditions.

#### C.16.P:4.1 - Recovery sequence

1. **Read the trigger in context.** Recover what the expression asserts and who needs to understand or use it. If a decision depends on its interpretation, identify that decision. Distinguish the question asked from a comparison the available data happen to support. Retain the source wording when the repair needs an inspectable comparison.
2. **Recover the bearer.** Name the subject being characterized. For a relational Characteristic, retain the tuple required by its definition.
3. **Recover the construction.** Use §5 to find out what to ask. Trace the characterization or comparison to what the author observed, calculated or required and the terms used for it. What does the sentence let the recipient recover without supplying a missing premise? If several readings remain, apply each to the same material. Which difference would change the recipient’s conclusion? Look for the rule or undertaking that settles it. When the evidence supports several readings, report the corresponding answers. A familiar word alone need not denote an FPF kind.
4. **Use a recovered subject rule directly.** Once the construction is clear, apply its subject pattern from §6 or the relevant domain practice.
5. **Repair what remains hidden.** Recover the contributions needed by this claim: for a proposed measurement, its Characteristic, Scale and method; for an observed value, its observation and interpretation; for a computed or assigned value, the model or rule and the inputs it uses; for a calculation, the operations that the Scale admits; for a comparison, its reference or comparator set; for a threshold, its predicate and applicability; for an indicator, the indicated property or claim and the direct relation, including distortion risk for a proxy. For a proposed decision, which condition does this result settle? For an actual one, which rule, if any, did the participants use? Keep necessary use and stop conditions. If an indicator relation is required but no governing rule can state or test it, return `missing-governor` rather than storing an `indicatorRole` label. Use A.6.RCD:0.1 to distinguish that absent rule from missing case facts or a failed positive test. Add explanatory non-use guards only under the F.19:4 test.
6. **Separate further claims.** A measurement or score may contribute to evidence, a decision or another use. Apply the governing conditions for that additional claim; repairing the characterization alone does not establish it.
7. **Return a useful statement.** Say what the reader can now recognize, compare or conclude, or which missing contribution leaves the claim unresolved. Type-correct wording with no useful interpretation is insufficient.

**What improved, and which values now meet the applicable limit?** Recover where the comparison applies. For change on each case, match cases on the conditions held fixed and compare within each pair. For change in a summary, apply the same summary rule to each body of observations on the intended basis. If the mix changed, use [C.16.IR §4.4](https://fpf.tools/C.16.IR:4.4) to establish what can be compared at a common mix.

To tell whether **all** readings in a finite nonempty set meet a common upper limit on one ordered scale, use the greatest reading if it exists. Under a partial order several readings can be maximal. Check each one. Every reading is at or below some maximal reading, and each maximal reading itself has to pass. To identify **which** readings pass, include those at or below a passing one. Readings below a failing one may still pass. Compare any remaining readings with the limit or infer their verdicts from the order. If the condition is “at or below the limit”, a reading known to be incomparable with the limit fails it. An unknown comparison leaves that test open. For a limit on a summary, compare the summary instead. Could the same reported summary come from a set where all pass and one where at least one fails? If so, it leaves the first question open. Even improvement on every case can leave a reading above the limit.

When the receiving work needs a separate inspectable note, the following scaffold can retain the repair. Include only fields relevant to that claim:

```text
CharacteristicScaleRepairNote:
  triggerSpan:
  boundedTextSpanOrPublicationUnit:
  bearer:
  candidateConstruction:
  recoveredCharacteristic?:
  recoveredScale?:
  recoveredCoordinate?:
  recoveredValue?:
  recoveredScore?:
  unit?:
  scoringMethod?:
  indicatorRelationRef?: U.RelationRef for the selected indicated-characteristic, proxy, measurement-use, evidence-use, or other direct relation
  indicatorRelationDisposition?: direct-relation | ordinary-indicator-wording | missing-governor
  comparisonReferenceOrComparatorSet?:
  thresholdRuleOrReference?:
  proxyDistortionRisk?:
  relationFunctionClaimRef?:
  repairedWordingOrDemotion:
  admissibleUse:
  nonAdmissibleUse?:
  remainingReaderUse:
  disposition:
```

A local rewrite is sufficient when the sentence conveys the needed meaning and conditions. An ordinary PatternID can locate the governing rule. Include `relationFunctionClaimRef` only when the use depends on the identity of its defining or constraining ClaimGraph. Include `indicatorRelationDisposition` when an indicator or proxy relation is under repair, following §4.1. An explanatory `nonAdmissibleUse` guard is optional under F.19:4's independent-ground, plausible-reader, contribution and smallest-clear-correction test; its absence needs no entry.

