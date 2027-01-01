---
chunk_kind: "child"
pattern_id: "C.2.2"
pattern_title: "Reliability R in the F–G–R triad"
section_id: "C.2.2:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.2.2/C.2.2__005_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.2.2 — Reliability R in the F–G–R triad"
  - "C.2.2:4 — Solution"
line_start: 60263
line_end: 60422
dependencies:
  - "A.2.6"
  - "A.21"
  - "B.1.3"
  - "B.3"
  - "C.16"
  - "C.2"
  - "C.2.3"
  - "C.21"
  - "C.3"
  - "C.3.3"
  - "C.3.A"
  - "E.14"
  - "E.17"
  - "E.18"
  - "F.17"
  - "F.9"
  - "G.2"
  - "G.6"
  - "G.7"
keywords:
  - "ClaimScope (G)"
  - "Congruence Level (CL / CL^k / CL^plane)"
  - "F–G–R"
  - "Reliability (R)"
  - "TA/VA/LA lanes"
  - "direct relation"
  - "evidence-bound"
  - "pathwise justification (PathId)"
  - "qualitative synthesis"
  - "support dependencies"
  - "warrant"
  - "weakest-link limits"
---

### C.2.2:4 - Solution

#### C.2.2:4.1 - Canonical triad relation

**Definition DEF‑C2.2‑1 (Epistemic location).**
An epistemic location for a claim `c` is the tuple:

`Loc(c) = ⟨F(c), G(c), R_eff(c)⟩`

where:

* `F(c)` is the assessment of the expression properties needed for this use under C.2.3. It may use a declared profile or a justified local ordered summary; it is not a universal ordinal value.
* `G(c)` is Claim scope (A.2.6), treated as a **set-like scope object**.
* `R_eff(c)` is effective warrant for this claim and use. Its scale and meaning, including any probability or ratio in [0,1], come from the B.3 receiving model. An ordinal proxy retains its ordinal meaning. With no common quantitative model give unquantified R, the separate grounds and a bounded conclusion. Zero would be a quantitative judgement. For each path a guard uses, identify the PathId and model (§4.8.A, G.6).

For this exact claim state each condition affecting interpretation or use separately. No generic `K` or Context value enters the tuple. Distinguish assurance at design and run time (`S ∈ {design, run}`). Give the applicable `ReferencePlane`, effective scheme, model use, working situation, evidence basis and validity window. Plane crossings apply `CL^plane` to **R only**.

**Mode and assurance contribution.** When an authorised party chooses B.3.5 for a Working-Model claim or an applicable rule or agreement prescribes that profile for the claim, declare the profile's `validationMode` and grounding (E.14). B.3.5 governs its modes. Judge the actual contributions needed under B.3.3 (§4.6).

**Formal-input rule.** Keep the proof and its conclusion under the stated axioms. Empirical R may be N/A. Never substitute `R_proxy := F` in a warrant calculation. Converting F to another quantity requires a justified meaning, scale, conversion and assumptions for this use. Neither `line=formal`, a postulative mode nor rescaling F to [0,1] turns checkability into a probability about a real system.

Compare successive **assurance tuples** by expression properties, `U.ClaimScope` and warrant grounds. They imply no metric or dynamics. A `U.CharacteristicSpace` chart needs its own Characteristics and Scales (A.19).

#### C.2.2:4.2 - What Reliability R means in KD‑CAL

**Definition DEF‑C2.2‑2 (Reliability as warrant).**
`R` is a conservative, evidence-bound indicator of how strongly the claim "holds as stated" under its declared `U.ClaimScope` and the separately named evidence and use conditions. It is interpreted as *warrant strength*, not as truth.

**Interpreting the assessments.**

* A higher `R` means stronger warrant only within the same declared quantity, scale, claim, and receiving model. A number from another model is not automatically comparable.
* A change in F identifies changed expression properties or a justified change on a declared local scale. It can enable a particular check or reuse without establishing the claim's warrant or widening its scope.
* A larger `G` means “the claim applies to more cases,” but does not itself imply the claim is warranted in those cases.

#### C.2.2:4.3 - Dependence-sensitive support composition

**Definition DEF‑C2.2‑3 (Support composition).**
For claim `c`, distinguish required premises, sufficient alternatives, complementary evidence, support for different scopes and counterevidence (B.1.3). For each argument `P`, `SpineClaims(P)` are its necessary premises and lemmas. `SpineRelations(P)` are the scope, kind, plane, notation, source-local, model-use and evidence-reuse relations traversed. An incidental citation belongs to neither. Keep sources, assumptions and limits visible.

**What difference could dependence make?** If the conclusion needs a quantity, express it in terms of the contributions. Use compatible scales and a justified model (B.3). Trace repeated observations, data and common causes of error back to their sources. Keep each shared unknown the same wherever it enters the calculation. Can it cancel? If it remains, find how far it can change the result and which comparison could settle the question.

For two conditions, count occasions when neither holds. Subtracting both failure probabilities from one subtracts simultaneous failures twice, so add their probability `q` back. For marginal probabilities `p` and `r` the overlap is `p + r − 1 + q`. To reach `h`, `q` must be at least `h + 1 − p − r`. Independence would give overlap `pr`. To infer the same lower bound for success from the conjunction alone, establish that the two conditions together suffice ([B.1.3 §4.3](https://fpf.tools/B.1.3:4.3)).

**What can you still find out about a particular lot?** Now take two tests A and B, each intended for one application to each of the same *n* units. Check this against the lot roster and the rules for missing results and retests. For an incomplete list, check whether a missing result leaves an unknown outcome or means the test never took place. Apply the lot rule to untested units. For each test, bound the total on a fixed roster by counting unknown outcomes first as failures, then as passes. For the paired results, count confirmed passes on both as a lower bound for the overlap. For an upper bound count units that could still have passed both, including confirmed joint passes. With only bounds for the two totals, use their lower limits in the lower bound below and their upper limits in the upper one. Joint constraints may tighten these bounds. For the following calculation suppose both tests cover all *n* units once. Given *a* passes on A and *b* on B, what is the number *x* of units that passed both? At most the smaller count. Even if all *n − a* units failing A passed B, at least *b − (n − a)* B passes would still have to be among the A passes. Hence

`max(0, a + b − n) ≤ x ≤ min(a, b)`.

If any pairing is possible, every integer in this interval works. Put *x* of the B passes among the A passes and the rest among the A failures. For batches partitioning the lot, use each batch's counts. Add the lower bounds and the upper bounds separately. Other restrictions can exclude pairings. For shared measurement errors, see C.16.IR §4.3.

You can use the same return to failures on a fixed lot. Let *y* count units failing both tests. Then `x = a + b − n + y`. To decide whether `x ≥ h`, compare *y* with `h + n − a − b`. When the bounds leave this open, a list of failures on one test lets you look up the other result for just those units. With only the totals, opening paired results can take all but one unit ([C.29.1 §4.4.1](https://fpf.tools/C.29.1:4.4.1)).

If all failures lie in a known subset, every unit outside it passed both tests. Apply the bounds to the subset and include the known passes. A probability for future production needs its own grounds.

**Before access ends**, find who can still make the comparison and what they can return. To apply that one threshold, a warranted verdict suffices. To answer for any threshold chosen later, retain *x* or a way to recover it. Two possible counts separated by a later threshold require different answers. For separate decisions by batch retain that information per batch. To identify a failed unit retain the relevant links. Credit the choice of comparison, the match and the use of the result separately (C.2.P §4.1.3).

**Must we recalculate everything after a revision?** Trace the verdict to the inputs it depends on. Carry each change through every use of that input (B.5.RR §4.3). Check that at least one revision fits the evidence. If none fits, examine the conflicting premises. If all the revisions still possible give the same verdict, that can settle the comparison. A request for the revised value still needs that value. For a ratio `N/D` with `D > 0`, reaching threshold `t` means `N − tD ≥ 0`. Treat a possible zero denominator separately. If the difference is additive, keep the unchanged subtotal `s`. For every remaining term bound its revised contribution `cᵢ` between `lᵢ` and `uᵢ`, accounting for its effects on numerator and denominator together. Include every use of a changed input and count each term once. Adding the inequalities gives `s + Σ lᵢ ≤ N − tD ≤ s + Σ uᵢ` even when the extremes cannot occur together. A nonnegative lower bound establishes a pass. A negative upper bound establishes failure. Otherwise the bounds leave the verdict open. To settle it, try joint constraints or obtain the additional information needed. You can settle the verdict while the revised score remains unknown (§5.2).

**Other support.** A maximum can select the strongest sufficient argument on a common scale. Corroboration requires checking what the sources add. Different methods may exclude different rivals or share a bias. Neither a universal minimum nor a ceiling at the strongest source follows. Keep the `G_path` slices distinct (A.2.6). Where `p` and `¬p` conflict, separate cases only on established grounds. Preserve contrary evidence. Narrow, qualify or withhold a conclusion where needed. A study that tells us little, insufficient support overall and evidence against the claim have different consequences.

Without a common numerical model, keep the separate support and limitations. A reasoned conclusion within those limits may suffice. For further inquiry, distinguish required work from optional checks and compare what can be obtained in time with what it costs (C.11.DUA §4.2). Use C.19.2 to judge how much setup and application work is worthwhile and C.11 to choose among options.

##### C.2.2:4.3.1 - Who passed enough tests?

You know the number of passes on each test. How many units qualified? Can you name one? For instance, a team might qualify by reproducing at least two of three findings. If there are three teams and each reproduces just one finding, a different one for each team, every finding has a replication and no team qualifies.

For the general calculation take the same `n ≥ 1` units on each of `m` tests, one pass or failure per unit per test. A unit qualifies exactly when it has at least `k` passes, with `1 ≤ k ≤ m`. Suppose the test totals are the only constraints. Write `sᵢ` for the passes on test `i`.

**Could at least `t` units qualify?** For `1 ≤ t ≤ n`, add the passes, counting at most `t` from each test. The answer is yes exactly when

`Σᵢ min(t, sᵢ) ≥ k × t`.

The proposed units need that many passes between them. To see why this suffices, line up the `t` units in a circle. Give out the counted passes one test at a time, one per unit in turn. Resume each time at the next unit. No test visits a unit twice. Every complete turn gives each unit one pass, and there are at least `k` turns. Place any excess for each test on distinct units outside the circle.

**Must at least `t` qualify?** Try to disprove it. Could `n − t + 1` units each have at least `m − k + 1` failures? Apply the same calculation to the failure totals `n − sᵢ`. If that many units could fail, the answer to **must** is no. Each question takes one pass over the totals. To find the least and greatest possible counts, find the largest `t` with a yes to **must** and the largest with a yes to **could**, respectively. Start with zero assured and `n + 1` impossible. Test the integer halfway between, rounding down. Move the yes or no limit to that value until the limits are adjacent. Further constraints can rule out the arrangements that attain these limits. The bounds still hold.

**Which one?** Return to totals alone. If the least count is zero, even complete records might reveal no qualifying unit. For a positive minimum `L`, suppose you know all the names and each lookup opens one named unit’s complete results. You may nominate a unit by deduction. Allow `d = n − L` lookups to name one qualifying unit. Stop at the first one. After `d` misses any remaining name works. Why might even a reader who chooses as they go need all `d`? Take an arrangement with just `L` qualifying units. Reveal a different failing record for each new name requested, up to the last failure. Every assignment of these records to the names preserves the totals. Until the last miss, any unexamined name you propose could still get a failing row.

**Before losing access**, agree on `d + 1` names. Someone who can see all the results can tell you which one to use by sending its position on this list. Agree on a reliable message. With no further lookups or clues, fewer than `d + 1` possible messages could direct you to at most `d` names. All of them could fail together. If you must also show the results, arrange to keep the evidence.

#### C.2.2:4.4 - Relation-specific congruence penalties route to R only

A reused claim may traverse more than one independently governed relation. Before calculating `R_eff`, state what changed and use the rule for that change. A.2.6 owns claim-scope operations; C.3/C.3.3 owns kind relations; F.9 owns a semantic Bridge between exact local-sense cells; notation, reference-plane, model-use, and evidence-reuse relations keep their own definitions. None is a universal crossing relation.

**Invariant INV-C2.2-1 (R-only penalty routing).** For each traversed relation `r` whose rule declares a congruence loss:

- `F_out = F_in` for the penalty alone. If reuse also changes the expression or the properties required of it, assess the resulting F separately (C.2.3).
- `G_out = translate(r, G_in)` only when `r` is an applicable A.2.6 scope translation; otherwise `G_out = G_in`.
- `R_out ≤ R_in` on the named ordered warrant scale for a loss-only transformation, with any numerical penalty justified by that relation's receiving model.

Translate scope explicitly (A.2.6). Any widening needs grounds of its own. A semantic Bridge alone changes neither kind nor scope. A kind or plane relation alone supplies no semantic correspondence. Assess a changed expression under C.2.3 and episteme identity under C.2.1. Correcting an assessment of F can leave both unchanged. For evidence reuse establish the evidence-use or reliance claim.

Record the relations on each path. Stop the affected reuse if a required relation or operation is missing, unresolved or inapplicable.

#### C.2.2:4.4.A - Scope revision and evidence reuse

Compare the conditions of the revised claim with those under which the evidence was obtained. For each part of the new scope, find what the evidence establishes directly and justify any extension. Qualify or withhold conclusions where the connection is missing (§4.5).

Does the scope cover a whole interval? A claim at the observation times may leave intermediate values open. Cover each instant, including the endpoints, by a reading within time `d`. If the reading error is at most `e` and the quantity can change by at most `v` times the elapsed time in either direction, its deviation from that reading is at most `e + vd` by addition of the two bounds. Allow that margin inside each applicable limit. For a one-sided limit, bound only the deviations towards it. If this test fails, check which deviations can occur together before inferring a possible breach (C.16.IR §4.3). Establish the evidence for the claim within that scope separately (§5.3).

#### C.2.2:4.5 - Effective reliability under reuse: a justified loss model

**Definition DEF‑C2.2‑4 (Effective reliability under reuse).**
A relied-on relation may introduce loss in the support for the receiving claim. Name that relation and its scope, semantic, notation, model-use, evidence-reuse, kind, or reference-plane rule. The corresponding `CL`, `CL^k`, or `CL^plane` is an ordinal summary belonging to that relation family; the ranks are not amounts to subtract from R.

A quantitative loss model names the receiving quantity and scale, input meanings, dependencies, loss interpretation, derivation or calibration, and applicability assumptions under B.3. If the model uses functions `Φ`, `Ψ`, `Φ_plane`, and a combining operation `Π`, cite the definitions and versions used by the model. A policy identifier, table, monotonicity, boundedness, or clipping to [0,1] does not by itself justify any of them.

For a loss-only interpretation on an ordered scale, worsening fit cannot by itself count as an improvement in warrant. The model must justify any pathwise CL minimum, repeated-loss treatment, or neutral term for an absent relation. Preserve separately justified ordinal chain-congruence operations in C.3.3; they do not provide a numerical R penalty.

**How much support can a failed condition cost?** If `P(A) ≥ p` and `P(¬B) ≤ q`, at most `q` can be lost by requiring B as well. The lost event `A ∩ ¬B` lies within `¬B`. Hence `P(A ∩ B) ≥ max(0, p − q)` without an independence assumption. With `p = 0.82` and `q = 0.15` the lower bound is 0.67. Both bounds must apply to the same use. A CL rank supplies neither.

**Reuse conditions.** Apply a relation's justified admissibility or protection condition to the named use before relying on it; neither this pattern nor a bare CL rung creates a universal waiver obligation. If the condition is unsupported, limit or stop that reliance while retaining any independently supported source conclusion.

#### C.2.2:4.5.A - Formality and scale discipline

* A local ordinal formality summary, CL, and ordinal R proxies permit only operations justified for their ordered meanings, not arithmetic pretending they are ratio-scale measurements. A formality profile is not one number to rescale.
* A numerical R requires a justified receiving model even at high formality. A complete formal proof remains useful with empirical R marked N/A; a missing empirical score does not demote the theorem.
* When support has no common numerical model, state its separate contributions, limitations, and the bounded conclusion. Use validity windows, empirical reproducibility information, and B.3.4 decay only where the claim actually consumes them.

#### C.2.2:4.6 - Assurance lanes

Use B.3.3 to select the assurance contributions needed by the claim and receiving use. In this KD-CAL account, these labels distinguish contributions when reporting them is useful:

* **TA** (Typing assurance): establish the types and semantic correspondences needed for this transport or composition. Use B.3.3’s Concept-Bridge Assurance when the conclusion depends on whether meanings, referents or conditions correspond across descriptions. When the argument also relies on a tool, establish separately whether that tool is qualified for the operation it performed.
* **VA** (Verification assurance): logical/algorithmic checking, proof, model checking, static guarantees. For model checking, which behavior can the model represent? If you checked only up to a given length, what would force a violation to appear by then (A.3.3.TR §§4.4–4.5)? If the method explores all allowed starts and sequences to that length and the question concerns those prefixes, keep that narrower result. A delay of that length leaves eventual delivery open.
* **LA** (Validation assurance): empirical adequacy under declared conditions, tests, benchmarks, telemetry.

Keep each contribution interpretable in the form the use needs, such as SCR, notes or lane tags. Combining them numerically requires the model in §4.3.

#### C.2.2:4.7 - Scope operations are kind-safe (and use the ClaimScope algebra)

Establish the kinds of the claim subjects before combining their scopes.

**Well-formedness constraint WFC‑C2.2‑1 (Type before scope).**
Let `G1` and `G2` be claim scopes for claims about entities of kinds `K1` and `K2`. For conditions that must hold on the same occasion, express each on a common description of that occasion before taking `G1 ∩ G2`. For successive stages, find which outputs of the first stage can actually reach the second and apply its conditions there ([C.2 §4.3](https://fpf.tools/C.2:4.3)). Use `SpanUnion({G_i})` for independently supported areas. In each case the operation is defined only if:

* `K1 = K2`; or
* an established inclusion (C.3.1), correspondence (C.3.3) or justified conversion makes this operation well typed for these participants and this direction. Show which premises it preserves. A cast alone supplies no such grounds.

A scope translation (A.2.6) cannot repair a type mismatch. Establish any required semantic correspondence separately under F.9, with its bounded use.

#### C.2.2:4.8 - Minimal authoring recipe

1. State the claim, EntityOfConcern, relevant kinds (C.3) and exact membership conditions for `G` (A.2.6).
2. Give the conditions affecting interpretation or use and any required `validationMode` (§4.1).
3. Show how the grounds support this claim (B.3.3). Include references, stubs or lane tags as required and any applicable validity windows or currentness rules (B.3.4).
4. Identify the roles and dependencies of the evidence. What still follows if a shared premise changes (§4.3)?
5. For each reuse, establish the relation and its fit or loss under §4.4. Stop that reuse if a required relation is missing.
6. Return F, G, the supported conclusion and its limits. Give numerical R only with the model, calculation and applicable loss definitions (§4.5). Otherwise give the separate support and reasoning. Keep the choice of inquiry or action separate.


#### C.2.2:4.8.A - Authoring template: claim-local support summary

For a guard or decision using path-specific R, identify the quantity, model, inputs and use. G.6 PathId references can suffice. The table is optional.

| PathId | Receiving claim and support | Quantity and model | R result | Fit and limitations | Lane tags | Validity |
| --- | --- | --- | --- | --- | --- | --- |
| P-1 | A ∩ B; the two bounds in §4.5 | Probability lower bound; union-bound argument for the stated events | ≥0.67, not a point estimate | No numerical penalty follows from a CL rank; both input bounds must apply to this same use | Applicable TA/VA/LA references | Intersection of the input-bound validity conditions |

Keep each path's PathId, scope, model and applicable CL summaries. A chain minimum needs the relation's ordinal meaning. Distinguish the theory version of a proof from the currency of observations. For unquantified R, prose can give the separate contributions and limits.

