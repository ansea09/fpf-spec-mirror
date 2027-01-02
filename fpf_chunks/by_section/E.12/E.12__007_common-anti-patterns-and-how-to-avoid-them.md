---
chunk_kind: "child"
pattern_id: "E.12"
pattern_title: "Didactic Primacy & Cognitive Ergonomics"
section_id: "E.12:6"
section_title: "Common Anti-Patterns and How to Avoid Them"
source_path: "FPF-Spec.md"
output_path: "by_section/E.12/E.12__007_common-anti-patterns-and-how-to-avoid-them.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "E.12 — Didactic Primacy & Cognitive Ergonomics"
  - "E.12:6 — Common Anti-Patterns and How to Avoid Them"
line_start: 133599
line_end: 133606
dependencies:
  - "C.11.DUA"
  - "E.13"
  - "E.2"
  - "E.9"
  - "F.19"
keywords:
  - "HF-Loop"
  - "Rationale Mandate"
  - "cognitive load"
  - "didactic"
  - "ergonomics"
  - "usability"
---

### E.12:6 - **Common Anti-Patterns and How to Avoid Them**

| Anti-Pattern | What a Manager May Observe | How to Respond |
| :--- | :--- | :--- |
| **The "Ivory Tower" Framework** | The FPF specification becomes an elegant account of abstract logic that practicing engineers cannot use. | Ask where the engineer first needs an unfamiliar way of reasoning. Can they justify the required conclusion with an operation they know ([EXD.3 §4.1.1](https://fpf.tools/EXD.3:4.1.1))? Check which assumptions and choices that operation preserves. Teach any missing step. Investigate a reported obstacle under §4.3. Authority to review leaves any amendment subject to the applicable editorial or content decision. |
| **The "Meaningless Rationale"** | The `rationale` field is filled with boilerplate text like "To increase assurance," without a connection to the problem. | The "So What?" test asks the author to explain the cognitive or practical benefit claimed for the formal work. A perfunctory `rationale` fails this pattern's rationale requirement; assess any assurance-level claim separately against its applicable `B.3.3` profile. |
| **Glorifying Complexity** | Teams prize the most complex, hard-to-understand models regardless of their usefulness. | The core principle of **Cognitive Elegance (P-1)** and the mechanisms in this pattern give teams a standing reason to favor simplicity and clarity. Inspect the specific obstruction and compare a meaning-preserving alternative; retain necessary subject complexity and independently justified controls. |

