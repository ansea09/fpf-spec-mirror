---
chunk_kind: "child"
pattern_id: "C.2.7"
pattern_title: "LanguageStateRepresentationFactorBundle — How Is the Representation Organized?"
section_id: "C.2.7:intro"
section_title: "Intro"
source_path: "FPF-Spec.md"
output_path: "by_section/C.2.7/C.2.7__001_intro.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.2.7 — LanguageStateRepresentationFactorBundle — How Is the Representation Organized?"
  - "C.2.7:intro — Intro"
line_start: 61782
line_end: 61795
dependencies:
  - "A.16"
  - "A.16.0"
  - "A.16.1"
  - "A.18"
  - "A.19"
  - "B.4.1"
  - "B.5.2.0"
  - "C.2.2a"
  - "C.2.6"
  - "C.2.8"
  - "C.2.LS"
  - "F.9"
  - "F.9.1"
keywords:
  - "factor bundle"
  - "locality"
  - "representation factors"
  - "representation organization"
  - "sparsity"
  - "symbolicity"
---

## C.2.7 - `LanguageStateRepresentationFactorBundle` — How Is the Representation Organized?

> **Type:** Definitional (D)
> **Status:** Stable
> **Normativity:** Normative unless marked informative

**Plain-name.** Language-state representation-factor bundle.

**Use this when** choosing a code, comparing representations or deciding what a recipient must be able to read. Start with what the recipient has to tell apart. For an existing code, follow a signal from the equipment or message to the recipient. When designing a code, try assigning distinct signals to two cases the recipient must distinguish, using the units they can read. What can the recipient inspect together, and how does the device or procedure turn the readings into a report? Identify the representation and its units at the step you are comparing (§4.1). Describe them directly if that suffices.

**What goes wrong if missed.** Two codes with the same fraction of units active can call for very different observations. A label such as “symbolic” can conceal a missing interpretation.

**What this buys.** Find which units carry the distinction a recipient needs, even when the rule for acting on it will be chosen later (§4.1.2).

