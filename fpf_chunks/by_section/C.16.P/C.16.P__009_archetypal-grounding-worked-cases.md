---
chunk_kind: "child"
pattern_id: "C.16.P"
pattern_title: "Restore Precision to Characteristic and Scale Wording"
section_id: "C.16.P:7"
section_title: "Archetypal Grounding - Worked cases"
source_path: "FPF-Spec.md"
output_path: "by_section/C.16.P/C.16.P__009_archetypal-grounding-worked-cases.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.16.P — Restore Precision to Characteristic and Scale Wording"
  - "C.16.P:7 — Archetypal Grounding - Worked cases"
line_start: 67700
line_end: 67714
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

### C.16.P:7 - Archetypal Grounding - Worked cases

| Wording | Repair |
| --- | --- |
| "This pattern is stronger." | Recover which claim is meant, including any characteristic and scale it uses. If the sentence means pattern-quality evaluation, use `E.21`; if a relation is still unclear, use `A.6.P` before assessing its strength; if the claimed degree has no basis, state the supported narrower gain or leave that degree unresolved. |
| "Architecture score improved." | Recover whether this is a score on a declared scale, pattern-quality coordinate, grounded architecture adequacy value, selected-structure characteristic value, Q-bundle value, benchmark result, gate threshold, or ordinary comparison. Check what the two scores refer to and how each was obtained. Could a change of cases or scoring rule account for the difference? State what improved under the applicable preference on a comparable basis, or what comparison is still missing. Use an adequate existing account directly. |
| "The metric supports launch." | Which launch condition could the value settle? What was measured, computed or assigned and how? Recover the scale, any scoring rule, the applicable limit or reference and the remaining launch conditions. For an actual launch, establish what part, if any, the result played in the decision. |
| "The model has robust quality." | Look for a change the model was meant to withstand (§5). Identify a prediction or action the recipient relies on. For example, vary an input within its specified limits and check whether the prediction stays within the agreed error or the action still achieves its purpose. If the limits are missing, qualify the claim by the changes actually examined and the results you could still obtain. Recover the quality-term or evaluative characterization under `C.16.Q`, Q-bundle under `C.25`, or mathematical-lens use under `C.29`. |
| "Latent axis explains behavior." | Recover the coordinate, factor, characteristic or local meaning of `axis`. Which behaviours does it separate or help predict, under what comparison? Establish any causal role separately (C.28). Use C.29 where the mathematical representation remains in question. |
| "The benchmark proves the method is better." | Recover the benchmark, conditions of testing, comparison set, characteristic and scale. What does the evidence support? Check any statistical inference and use in a decision. Use the patterns governing the evidence, decision and work claims as needed. |

**Worked comparison.** A report calls a new implementation “stronger.” The receiving question is how typical response time changed across four specified, matched workloads. The agreed summary is the median, here the mean of the two middle ordered times. Response time is elapsed duration on a ratio Scale. The earlier times are 80, 100, 120 and 140 ms. The corresponding new times are 70, 90, 110 and 130 ms. For these four cases, median response time fell from 110 to 100 ms.

If the requirement is a median of at most 105 ms on these cases, the new result meets it. If **each** case must finish within 105 ms, the 110 and 130 ms cases violate it, even though every paired case was 10 ms faster. The same records settle both questions. They provide no comparison for other workloads without grounds for transfer. A change in the tested workload mix would also require grounds for comparing the two editions.

