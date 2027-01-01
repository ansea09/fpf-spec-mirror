---
chunk_kind: "child"
pattern_id: "A.6.1"
pattern_title: "U.Mechanism - Reusable Law-Governed Operation Declaration"
section_id: "A.6.1:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.1/A.6.1__002_problem-frame.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "A.6.1 — U.Mechanism - Reusable Law-Governed Operation Declaration"
  - "A.6.1:1 — Problem frame"
line_start: 20663
line_end: 20690
dependencies:
  - "A.1"
  - "A.1.1"
  - "A.10"
  - "A.15.1"
  - "A.15.2"
  - "A.19"
  - "A.2.6"
  - "A.22"
  - "A.22.CGUS"
  - "A.3.1"
  - "A.3.2"
  - "A.6.0"
  - "A.6.5"
  - "A.6.RCD"
  - "A.6.REL"
  - "B.3"
  - "C.2.1"
  - "C.29"
  - "C.3"
  - "E.10"
  - "E.10.ARCH"
  - "E.20"
  - "E.24.PUB"
  - "F.18"
  - "F.9"
  - "G.11"
keywords:
  - "AdmissibilityConditions"
  - "LawSet"
  - "OperationAlgebra"
  - "U.Mechanism"
  - "application binding"
  - "operation application"
  - "operation declaration"
  - "realization"
---

### A.6.1:1 - Problem frame

When different applications rely on one family of operations, declare the typed argument and result positions, the laws the operations preserve and the conditions under which each is admitted. Physical modeling, clinical calculation, selection and normalization can each require a declaration of this kind.

Use this pattern when the working question is:

> What operation family is being declared, which laws govern it, and under which claim scope, time and mechanism conditions may its operations be used, including a selected `CHR:ReferencePlane` when that distinction is current?

**Primary governed object.** One claim-bearing episteme being identified as `U.Mechanism`. Inside that episteme's C.2.1 identity, its `EntityOfConcernRef` identifies the declared operation family. `U.Mechanism` is a dependent durable U-kind governed through the `U.Signature` identity and content settlement; it adds operation and admission semantics to the reusable declaration.

The episteme and the declared operation family remain distinct: the episteme carries the declaration, while `EntityOfConcernRef` identifies the family.

**Primary working reader and concern.** When reusing or comparing an operation declaration, identify what the declaration itself fixes. The method that uses it, the entity that realizes it, the work that evaluates it and a publication that presents it each support different claims.

To find a common operation, trace what each caller can supply. Work back from each caller’s next step to a response or effect that would enable it. For uses that must share a response or cannot be distinguished in time, seek a response that serves them all. If none works, could callers supply a distinguishing input or select separate operations in time (§4.8)? Vary the proposed response or effect, including refusal where possible. Where a use would fail, trace the failure to the condition that use requires. Compare the proposal with the declaration if one exists (§§4.2, 4.6). Name the declared operation family, its `SubjectKind`, and its family-level `RangedValueKind`, then state its `OperationAlgebra`, `LawSet`, `AdmissibilityConditions`, and Applicability. Add a family-level `ResultKind` only when one distinct result kind is current.

For each reused operation, point to the argument or result meaning that carries the `SubjectKind`, `RangedValueKind`, or `ResultKind` meaning, then declare every additional argument and result meaning and ValueKind. Also state the operation's `ApplicationPredicate`, `ApplicationExtentRule`, and `ApplicationIdentityRule`. `ApplicationExtentRule` maps the facts at one independently grounded application locus to the semantically relevant boundary or interval over which that operation's predicate obtains; it is not the signature-level `ExtentRule` that determines kind membership at a selected context slice.

Open an actual operation-application binding only when one application has been independently identified and a downstream claim says which value that application used or returned.

Test the removal of a provider’s term or law under the chosen interpretation [and any proposed removals together](https://fpf.tools/A.6.0:4.5). Add a dependency manifest only where interpretation or law replay depends on the named contribution. Shared wording or a background citation alone establishes no dependency.

What goes wrong if this pattern is missed: implementation behavior, method instructions, evaluation outcomes, and publication metadata enter the declaration as if they were operation laws. A later user cannot tell whether the declaration changed, one realization failed, or only the evidence became stale.

What this buys: the declaration can remain stable while methods, realizers, evaluations, descriptions, and publications evolve under their own patterns.

Do not use this pattern merely because prose contains words such as mechanism, algorithm, process, or workflow. Recover the current object first. Use A.3.1 when the current object is a semantic way of doing, A.15.1 when it is performed work, and the direct system or episteme pattern when it is a physical assembly or a model description.

