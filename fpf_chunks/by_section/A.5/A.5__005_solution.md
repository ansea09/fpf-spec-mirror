---
chunk_kind: "child"
pattern_id: "A.5"
pattern_title: "Open-Ended FPF Kernel and Extension Layering"
section_id: "A.5:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/A.5/A.5__005_solution.md"
commit_sha: "67094a75d46fb290a7b23d79f1748c6966346309"
heading_path:
  - "A.5 — Open-Ended FPF Kernel and Extension Layering"
  - "A.5:4 — Solution"
line_start: 14235
line_end: 14240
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

A.18 supplies the shared Kernel distinction between a characteristic, here fluid temperature, and the scale on which its value is expressed. Both engineering extensions can cite the same Celsius scale. Keep the water-specific fit and its operating range in the cooling extension. For the oil loop choose a correlation that covers its fluid, tube and flow conditions. Test a proposed new Kernel U-kind for cross-domain use under A.8 and check under A.11 whether an existing concept suffices.

When the extension publishes a signature, name the scale declaration it imports and the cooling declarations it provides under A.6.0. A change to the scale calls for checking the calculations that use it. A revised water fit calls for checking the predictions that use that fit. E.5.3 governs the direction of imports. A.6.1:4.8 supplies the separate preservation tests when a mechanism declaration claims refinement, conservative extension or equivalence. Cite a registry entry such as a policy edition where it is used. List in `provides` the declarations the extension actually supplies.

