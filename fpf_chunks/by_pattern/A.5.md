---
chunk_kind: "parent"
pattern_id: "A.5"
pattern_title: "Open-Ended FPF Kernel and Extension Layering"
section_id: null
section_title: null
source_path: "FPF-Spec.md"
output_path: "by_pattern/A.5.md"
commit_sha: "67094a75d46fb290a7b23d79f1748c6966346309"
heading_path:
  - "A.5 — Open-Ended FPF Kernel and Extension Layering"
line_start: 14217
line_end: 14244
dependencies:
keywords:
  - "FPF architecture"
  - "declarative modularity"
  - "dependency versus specialization"
  - "domain extensions"
  - "extensibility"
  - "kernel boundaries"
---

## A.5 - Open-Ended FPF Kernel and Extension Layering

**Normativity:** Informative. **A.6.0 `U.Signature`** and **A.6.1 `U.Mechanism`** govern declaration boundaries; **E.5.3** constrains dependency direction and **E.10** governs terminology.

> **Status:** Stable

### A.5:1 - Problem frame

A second team wants to reuse a water-loop cooling calculation for an oil installation. Which part of the calculation belongs in the shared Kernel, and which assumptions can the second team use?

### A.5:2 - Problem

The first team fitted its heat-transfer coefficient for water flowing through a given tube between 20 and 40 °C. Applying that value to an oil loop would extend the fit to a fluid with different flow properties.

### A.5:3 - Forces

A common temperature scale lets both teams interpret the readings. Each team needs a heat-transfer relation that applies to its fluid and operating regime.

### A.5:4 - Solution

A.18 supplies the shared Kernel distinction between a characteristic, here fluid temperature, and the scale on which its value is expressed. Both engineering extensions can cite the same Celsius scale. Keep the water-specific fit and its operating range in the cooling extension. For the oil loop choose a correlation that covers its fluid, tube and flow conditions. Test a proposed new Kernel U-kind for cross-domain use under A.8 and check under A.11 whether an existing concept suffices.

When the extension publishes a signature, name the scale declaration it imports and the cooling declarations it provides under A.6.0. A change to the scale calls for checking the calculations that use it. A revised water fit calls for checking the predictions that use that fit. E.5.3 governs the direction of imports. A.6.1:4.8 supplies the separate preservation tests when a mechanism declaration claims refinement, conservative extension or equivalence. Cite a registry entry such as a policy edition where it is used. List in `provides` the declarations the extension actually supplies.

### A.5:End

# **Cluster A.IV.A - Signature Stack & Boundary Discipline (A.6.\*)**

