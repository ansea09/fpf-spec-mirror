---
chunk_kind: "child"
pattern_id: "A.5"
pattern_title: "Open-Ended FPF Kernel and Extension Layering"
section_id: "A.5:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/A.5/A.5__005_solution.md"
commit_sha: "471664ac441f48c38a36064dddaed493e9ed5740"
heading_path:
  - "A.5 — Open-Ended FPF Kernel and Extension Layering"
  - "A.5:4 — Solution"
line_start: 15730
line_end: 15743
dependencies:
keywords:
  - "FPF architecture"
  - "declarative modularity"
  - "dependency versus specialization"
  - "domain extensions"
  - "extensibility"
  - "kernel boundaries"
---

### A.5:4 - Solution

**What can the two practices share?** Start from a conclusion or operation both need. Work back in each practice. What does each term refer to, what does the operation require and what does its result let the practitioner infer? Try the same inference with the other practice’s inputs.

Replace a local value by an unknown everywhere the argument uses that same quantity. Let quantities that merely happen to agree vary separately. Repeat the derivation. Does the unknown cancel? If the answer changes, [work back to the range or relation that would suffice](https://fpf.tools/C.39.SMS:4.3). The practices can share the conditional inference even if they establish that condition in different ways. If they use different laws, find the first operation at which the laws permit different results. Which earlier steps still work in both practices?

Use existing Kernel concepts for the shared meanings. Keep a law, fit or assumption with the extension whose conditions warrant it. To reuse a conditional result, establish its premises for the receiving use. If a new Kernel U-kind appears necessary, [try expressing the distinction with existing concepts](https://fpf.tools/A.11:2) and [test the proposed kind across domains](https://fpf.tools/A.8:3) under E.24.UK. Practitioners may still need to recognise and select the whole method for a distinct recurring task. Then [give it a full pattern](https://fpf.tools/E.4.CM:4.5) even if its component methods already have one.

In the cooling calculation, A.18 distinguishes the characteristic (fluid temperature) from its scale. Both extensions can cite the Celsius scale. The water-specific fit stays with its operating range. For the oil loop, choose a correlation that covers its fluid, tube and flow conditions.

**What changes with a declaration?** Trace each changed meaning or law to the steps that consume it. Derive their results again under the revised conditions. If a second argument still gives the same answer, keep it on those grounds. Which future uses now depend on that second argument? Here a change to the scale calls for checking calculations that use the scale. A revised water fit calls for checking predictions that used that fit.

When publishing a signature, [identify the terms and laws that one declaration needs from another](https://fpf.tools/A.6.0:4.5). Use `imports` for those dependencies and `provides` for the terms or laws it introduces for dependent declarations. Cite a registry entry such as a policy edition where it is used. E.5.3 governs the direction of imports. A.6.1:4.8 supplies the separate preservation tests when a mechanism declaration claims refinement, conservative extension or equivalence.

