---
chunk_kind: "child"
pattern_id: "C.2.7"
pattern_title: "LanguageStateRepresentationFactorBundle — How Is the Representation Organized?"
section_id: "C.2.7:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.2.7/C.2.7__006_archetypal-grounding.md"
commit_sha: "b3afa1ddf451abe2dcc66e17bc6af88a787ced43"
heading_path:
  - "C.2.7 — LanguageStateRepresentationFactorBundle — How Is the Representation Organized?"
  - "C.2.7:5 — Archetypal Grounding"
line_start: 60340
line_end: 60352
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

### C.2.7:5 - Archetypal Grounding
A model-state cue can use a highly distributed representation and be obtained from an identified recorded state; a symbolic note can be low articulation if its semantics are still vague.

**An announced address or a reading I choose?** Four lights can encode four states by lighting one. Eight can encode `8 × 7 / 2 = 28` states by lighting a different pair for each state. Both use a quarter of the lights. One active address identifies the first code’s state, while one fixed light read as off leaves three states open. In the second code, learning only that one specified light is on leaves seven possible partners. If the source always sends the lower address, receiving 7 identifies the other as 8. Yet to route alarms according to whether light 2 is on, that position alone suffices. The list `{2,7}` and vector `[0,1,0,0,0,0,1,0]` name the same pair in this order. Its meaning still depends on the decoder. Apply [§4.1.2](https://fpf.tools/C.2.7:4.1.2) to the two rules below.

For the pair code, take “any light in 1–4” and “any light in 3–6”. Either rule known in advance needs four fixed positions. Together they split the panel into four pairs. Record, for instance, positions 1–6. **Six** are necessary even though only two lights are on. If the supplier can instead send both active addresses, the operator can also try a rule outside this family. That changes the operation at the source. Compare its cost and availability before changing the recorder.

The supplier might send just the two verdicts. Together they tell us whether any light in 1–6 was on. Can we tell whether light 1 was on? A negative first answer rules it out. But “yes, no” fits both `{1,7}` and `{2,7}`.

Suppose a decision aid uses the eight-position code above. Lights 2 and 7 together denote one alarm state. The operator looks up the pair, then reads the procedure for that state. On a panel where each light announces an independent fault, the same two lit positions could call for two separate checks. The codebook tells the operator which reading applies here.

A researcher can describe a distributed activation pattern in a symbolic hypothesis. Assess the model-side code and the hypothesis's expression separately; symbolic form alone establishes neither the hypothesis's articulation nor its warrant.

