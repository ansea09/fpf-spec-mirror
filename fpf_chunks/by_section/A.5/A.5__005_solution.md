---
chunk_kind: "child"
pattern_id: "A.5"
pattern_title: "Open-Ended FPF Kernel and Extension Layering"
section_id: "A.5:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/A.5/A.5__005_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.5 — Open-Ended FPF Kernel and Extension Layering"
  - "A.5:4 — Solution"
line_start: 16305
line_end: 16318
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

**What can the two practices share?** Start from a conclusion or operation both need. Work back in each practice. What does each term refer to, what does the operation require and what does its result let the practitioner infer? When a declaration gives a rule, take an action it permits in one practice. Check what would allow that action in the other and whether it would warrant the conclusion needed there. To reuse the rule over a range, show that this reasoning holds for every case and choice the receiving practice will rely on. Check the reverse direction for mutual use. For a term used in an equation, trace it to a setting, observation or assumption in the first practice. Try the operation in the second practice. Where would it still need an input, or a law connecting two quantities? Look there for a counterpart and check how it enters the work. Then try the same inference with the other practice’s inputs.

Replace a local value by an unknown everywhere the argument uses that same quantity. Let quantities that merely happen to agree vary separately. Repeat the derivation. Does the unknown cancel? Keep the conditions that made the calculation possible. Dividing out a common flow rate, for instance, still requires nonzero flow. If the answer changes, [work back to the range or relation that would suffice](https://fpf.tools/C.39.SMS:4.3). The practices can share the conditional inference even if they establish that condition in different ways. If they use different laws, check whether the laws permit different results in the range that matters. If they do, find the first operation where that difference can arise. Which earlier steps still work in both practices? Check the later steps too. What must each local operation supply for the same argument to continue? Keep that inference wherever both practices can establish its premises.

Use existing Kernel concepts for the shared meanings. Keep a law, fit or assumption with the extension whose conditions warrant it. To reuse a conditional result, establish its premises for the receiving use. If a new Kernel U-kind appears necessary, [try expressing the distinction with existing concepts](https://fpf.tools/A.11:2) and [test the proposed kind across domains](https://fpf.tools/A.8:3) under E.24.UK. Practitioners may still need to recognise and select the whole method for a distinct recurring task. Then [give it a full pattern](https://fpf.tools/E.4.CM:4.5) even if its component methods already have one.

In the cooling calculation, A.18 distinguishes the characteristic (fluid temperature) from its scale. Both extensions can cite the Celsius scale. The water-specific fit stays with its operating range. For the oil loop, trace the heat transfer through the tube and locate each temperature in the calculation. Look for a correlation for that kind of tube and heating or cooling conditions. Check its stated limits against the tube geometry, the oil properties at the temperatures it specifies and the flow regime. Use it only where it applies. Otherwise keep the conditional result and look for measurements of the missing quantities under the intended operating conditions.

**What changes with a declaration?** Trace each changed meaning or law to the steps that consume it. Derive their results again under the revised conditions. If a second argument still gives the same answer, keep it on those grounds. Which future uses now depend on that second argument? Here a change to the scale calls for checking calculations that use the scale. A revised water fit calls for checking predictions that used that fit.

When publishing a signature, [identify the terms and laws that one declaration needs from another](https://fpf.tools/A.6.0:4.5). Use `imports` for those dependencies and `provides` for the terms or laws it introduces for dependent declarations. Cite a registry entry such as a policy edition where it is used. E.5.3 governs the direction of imports. A.6.1:4.8 supplies the separate preservation tests when a mechanism declaration claims refinement, conservative extension or equivalence.

