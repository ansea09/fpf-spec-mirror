---
chunk_kind: "child"
pattern_id: "A.19.UNM"
pattern_title: "Normalize Coordinate Values under Declared Invariants"
section_id: "A.19.UNM:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.19.UNM/A.19.UNM__007_archetypal-grounding.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "A.19.UNM — Normalize Coordinate Values under Declared Invariants"
  - "A.19.UNM:5 — Archetypal Grounding"
line_start: 43630
line_end: 43663
dependencies:
keywords:
  - "CV→NCV"
  - "NormalizationFixSpec"
  - "NormalizationInvariant[*]"
  - "NormalizationMethodId"
  - "NormalizationMethodInstanceId"
  - "fail-closed tri-state guard (pass\\"
  - "normalization"
  - "validity window (no implicit “latest”)"
  - "≡_UNM"
---

### A.19.UNM:5 - Archetypal Grounding

Use the normalization declaration to re-express coordinate values with their preserved and lost distinctions:
1) Choose an admissible configured method with its evidence and validity window.
2) Apply it to produce NCVs.
3) Return an inverse, equivalence, class-level operation or query result only when its additional conditions hold for the receiving use.

**Normalization before comparison.** A team compares alternatives using `normalization-based` comparability:
- CN-Spec declares:
  - `comparability.mode = normalization-based`
  - `normalization.invariants = {unit-alignment, polarity}`
  - a method instance `M_unitScale` with validity window `VW_2026Q1` and evidence pins,
  - a rule requiring abstention if the supporting evidence is missing.
- The team uses `M_unitScale` to normalize each coordinate value.
- The team compares the NCV-profiles under CPM.
- With required evidence missing for a slice, `UNM_Eligibility` returns `abstain` under this rule. Another policy could permit `degrade` for that evidence gap (§4.1).

**A many-to-one LUT.** Let D be `{0,1,2}` and `n(0)=0`, `n(1)=n(2)=1`. Applying n to 2 returns the transformed value 1. Equality of outputs partitions D into `{0}` and `{1,2}`: it is reflexive, symmetric and transitive. The directed edge `2→1` supplies no edge `1→2`.

The query `x>0` is constant on each class and can be answered from the class. The query `x>1` is false at 1 and true at 2, so no function of their common class can recover it. Retain x, split that class with the needed distinction, or return the unresolved answer set `{false,true}` when that set answers the receiving question. Selecting 1 as a representative would answer a question about the representative, not the lost original input.

Now let a partial operation f be defined at 0 and 1 but not at 2, with `f(1)=0`. Because `1 ≡_UNM 2` while availability differs, f cannot descend to a representative-independent operation on these classes. Matching only the outputs that happen to exist would miss the failure. Preserve the distinguishing input or refine the class before applying f.

**A use in developing methods.** Let `x` count the remaining compulsory replacements in a feasible combination (C.40:4.11.1). Suppose at most two remain and the generator knows which parts they are. A report that records only `n(x)` from the table above tells the developer whether any replacement remains. It cannot tell whether one part or two remain to be replaced. Two parts might have to change in a single step. Even an exact count of one can leave open which part to obtain after the generator is withdrawn. For the pairwise fit test in C.40, identify the requested substitution and obtain the two parent designs, if available. From the part to insert, follow each incompatibility with a retained part to the further replacement it forces (C.40 §4.11.1). The count alone supplies none of these connections. If either of two different replacements could be mandatory, check whether one available kit covers both cases. To identify the part the generator had selected, recover its proposal or evidence of its choice.

**Reversible conversion and partial normalization.** For exact temperature values in the declared physical domain, Celsius-to-kelvin conversion `n(c)=c+273.15` has inverse `c=k-273.15` on its image. For example, 20 °C maps to 293.15 K and back to 20 °C. Measurement uncertainty remains governed by its measurement result; the exact coordinate law does not remove it. More generally, a strictly monotone encoding on a totally ordered domain has an inverse on its image, not automatically everywhere in the named target.

Restrict the LUT above to D=`{0,1}`. Input 2 is then undefined, has no NCV and belongs to no kernel class of that partial normalizer. A policy's degraded-evidence allowance does not define n(2). Likewise, an idempotence claim needs composability and `n(n(x))=n(x)` on the named domain; a function's fibers do not prove it.

**Missing or stale inputs in a transformation flow.**
- A selector (or comparator) requires comparability under `normalization-based` mode.
- Suppose the receiving team has no coordinate value covering the required time. In the absence of an operand, `UNM_Eligibility` returns `abstain` even under a policy that permits degraded evidence.
- The receiver may reuse an adequate existing result, choose a justified acquisition, or leave this comparison unresolved. Any acquisition has its own planning and enactment basis.

