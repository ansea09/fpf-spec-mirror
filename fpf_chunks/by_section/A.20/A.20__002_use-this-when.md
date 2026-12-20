---
chunk_kind: "child"
pattern_id: "A.20"
pattern_title: "Constraint Validity for Transformation Steps"
section_id: "A.20:0"
section_title: "Use this when"
source_path: "FPF-Spec.md"
output_path: "by_section/A.20/A.20__002_use-this-when.md"
commit_sha: "2786c31a715796ffa75f147e62516624684f0c21"
heading_path:
  - "A.20 — Constraint Validity for Transformation Steps"
  - "A.20:0 — Use this when"
line_start: 42515
line_end: 42535
dependencies:
  - "A.10"
  - "A.15"
  - "A.21"
  - "A.6.1"
  - "A.6.4"
  - "B.3"
  - "C.2.1"
  - "C.27"
  - "E.17"
  - "E.18"
  - "E.20"
  - "F.9"
  - "G.11"
keywords:
---

### A.20:0 - Use this when

Use A.20 when one transformation or one operation application is current in a transformation-flow structure and the question is whether that subject satisfies one named internal constraint for one stated case. It also applies when an A.6.4 bounded-use assertion q is current there and q's proposition is the named internal constraint. A.6.4 retains the separate current-case judgement.

**First useful move.** Recover the subject, constraint and case. Establish which requirement applies, which facts decide its satisfaction and what evidence is available for any claimed evaluation. A question about a past check can remain open even when its result was required. Give the supported outcome or the missing ground and its consequence for the receiving use.

**Quick worked case.** For an input of 25 °C, the rule in §5.1 requires 298.15 K. Suppose a tester reads that output from `TemperatureConversion-7` and checks both the formula and non-negativity. The combined constraint is `satisfied` for this case and window. Now suppose the tester copied 298.15 K from the formula. That gives the expected value. What did the converter return? Even a bound on its output can establish a violation (§5.2).

Stop after that result unless a gate, assurance argument, publication, or another named task needs it. Path and crossing structure, refresh, gate decisions, evidence, assurance, Work, and semantic bridges keep their own patterns.
**What goes wrong if missed.** A class label or green status replaces the constraint and test. An unknown or unrun required check disappears inside `pass`. A failed local constraint makes unrelated gate-fit facts look inapplicable. Copying the surrounding flow architecture into this result obscures the local finding.

**What this buys.** A practitioner can see which constraint was tested, why it applied, what case was used, what the result means, and which later decision may consume it.

**Not this pattern when.**

- Use `A.21` for a gate decision or profile consequence.
- Use `E.18` for transformation-flow positions, paths, crossings, valuations, or `PathSlice` identity.
- Use `E.17` for publication forms and faces, `G.11` for refresh work, and `C.27` for temporal-claim adequacy.
- Use `A.6.4` for retargeting semantics and `F.9` only for a separately claimed semantic correspondence.
- A `Signature`, WorkPlan, dated Work, or gate check does not enter A.20 merely because it occupies an E.18 position; use the pattern that defines the claim.

