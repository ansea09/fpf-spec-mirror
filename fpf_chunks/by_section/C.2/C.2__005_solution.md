---
chunk_kind: "child"
pattern_id: "C.2"
pattern_title: "Epistemic holon composition (KD-CAL)"
section_id: "C.2:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.2/C.2__005_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.2 — Epistemic holon composition (KD-CAL)"
  - "C.2:4 — Solution"
line_start: 58772
line_end: 58830
dependencies:
  - "A.1"
  - "A.10"
  - "A.6.3.RT"
  - "A.6.3.RT.OE"
  - "B.3"
  - "C.2.1"
  - "C.29"
  - "E.17"
  - "E.17.0"
  - "E.24.PUB"
  - "U.Episteme"
  - "U.View"
keywords:
  - "ClaimScope"
  - "Congruence Level"
  - "F-G-R"
  - "Formality"
  - "KD-CAL"
  - "Reliability"
  - "assurance"
  - "epistemic holon composition"
  - "evidence"
  - "knowledge"
  - "provenance"
  - "trust"
---

### C.2:4 - Solution

#### C.2:4.1 - Coordinates, constitution, and neighboring relations

**KD-CAL assessments for one episteme and use.**

* **Formality F.** Do the terms, predicates, semantics and inferences in this expression meet the needs of interpretation, execution or checking? Use C.2.3. Distinguish an expressed derivation from evidence that it passed a checker. Declare any local scale. There is no universal rank of languages or logics.
* **Claim scope G.** Where is the claim asserted to apply, under which assumptions? Use sets of `U.ContextSlice` with ∩, SpanUnion and translation. Under the applicable C.2.2 warrant model only R takes a congruence-loss penalty. Assess changes in F and G separately.
* **Reliability R.** What warrants this claim for this use? **R-claims MUST identify the grounds for that use.** Check assumptions, limitations, relevance windows and B.3.4 currentness where applicable. Apply §4.3 before calculating R. A level of formality cannot substitute for warrant. A proof under axioms needs no empirical score.

 **Congruence Level (CL), pairwise ladder.**
- `CL‑0` **Opposed/Disjoint** (contrastive; no substitution).
- `CL‑1` **Comparable / Naming‑only** (label similarity; no substitution).
- `CL‑2` **Translatable** (structure‑preserving correspondence in a declared fragment with **stated loss**).
- `CL‑3` **Near‑identity** (the declared invariants match).

*CL describes the relation between two epistemes. It has no separate characteristic space and sits outside F–G–R*.

**KD-CAL substitution constraint:** plane preservation and **CL ≥ 2** are necessary for a substitution under this calculus; substituting **type‑structure** additionally requires **CL = 3**. These conditions do not establish suitability for the proposed use.

Name the account to replace and its proposed substitute. Trace the recipient’s inference back to the quantities, relations and rules it uses. Work from what the substitute supplies to what the recipient needs. State the direction of transfer. Establish what corresponds to each required item or how to obtain its contribution another way. Try the inference within the precision and exceptions allowed for this use. State the correspondence rule and tolerated loss under the governing pattern. Check the grounds for relying on the account separately.

When local meanings cross semantic contexts, first test the F.9 Bridge predicate on the F.17 cells for those local meanings; keep the obtaining Bridge, bounded-use claim, and reliance result distinct. A CL value establishes no local system-role-kind membership or assignment.

**Constitution and neighboring relations.** Assess one claim and use of one episteme at a time. Under C.2.1, claim content, one EntityOfConcern and one effective reference scheme identify that episteme through `EpistemeConstitutionRelation`. Recover empirical grounding and edition separately. Section 10 locates the rules for views, expressions, mathematical representations, publications and carriers. For a change of notation, establish the correspondence and what the inference needs preserved.

#### C.2:4.2 - Four Δ‑moves (epistemic motion)

* **ΔF — Formalise.** Make the expression property needed by the receiving use explicit or stricter: resolve terms, supply a predicate or semantics, or express a required derivation. Name the changed property; a different calculus alone establishes no increase.
* **ΔG — Change the claim scope.** Which conditions does the new claim cover that the old one did not? Which are lost? Gains alone widen G (ΔG+), losses alone narrow it (ΔG−). When both occur, the scopes are incomparable by inclusion (A.2.6 §7.6). Changing the granularity of a decomposition affects G only if it changes the set of covered slices. For the level of abstraction of a model, use B.5.MR.
* **ΔR — Calibrate / Validate.** Revise warrant through support that bears on the claim: proof or reasoning, calibration, severe tests, or monitoring as applicable. State what the contribution changes. A formalization alone is ΔF, not an R increase; choosing new inquiry is a separate decision.
* **ΔCL — Congrue.** Establish or revise the congruence relation between **two** epistemes and state its warranted level (CL 0…3) under the declared correspondence rule.
  Moves compose into **paths**. A CL chain minimum retains only the ordered congruence meaning justified by the relation family; it is not a numerical reliability loss.

#### C.2:4.3 - Composition (Γ_epist) and propagation

Let **Γ_epist** compose epistemes `{Eᵢ}` for one declared claim and use. B.1.3 supplies the synthesis/compilation Method; B.3 and C.2.2 govern warrant and scale discipline.

* **R (Reliability).** Separate essential premises, sufficient alternatives, complementary evidence, distinct scope slices and contrary evidence. Check for shared data, assumptions and bias. To calculate R, justify input meanings, scale compatibility, dependencies and the model for this use. Series and parallel arrangements alone justify no minimum, maximum or cap at the best individual support. Without a common model keep the separate grounds and limits.
* **F (Formality).** Check the properties required of the essential expressions and their connecting inferences. Establish that the whole preserves the claimed properties (C.2.3:15.1). Use a minimum as a bound only on a common ordered scale under a rule warranting it. Neither an axiomatic mode nor a `line=formal` tag supplies empirical warrant.
* **G (Claim scope).** Intersect the conditions that required premises place on the same slice. For successive stages, trace the reachable outputs into the next stage. To guarantee delivery, show how the participants can choose and finish with the information, means and authority they will have, meeting any promised deadline (A.2.6 §7.2). Keep the grounds for each supported area. Use `SpanUnion({G_path})` for independently supported areas under A.2.6 §7.3 and C.2.2's type-before-scope rule. Stronger support on the same slices leaves G unchanged. Exclude unsupported slices. Identify any gains and losses (§4.2).
* **CL (Congruence).** Keep each traversed mapping and the ordered meaning of its declared CL visible. A chain minimum is usable where that relation's congruence rule justifies it. A notation, scope-translation, kind, plane, source-local, model-use, or evidence-reuse relation contributes only its own warranted loss. A numerical Φ needs its receiving model; a monotone table or clipped output does not supply one.

When both conditions are necessary for success, their joint probability bounds the probability of success **from above**. Every success lies in the overlap. If the two conditions together suffice, every occasion in the overlap is a success. [B.1.3 §4.3](https://fpf.tools/B.1.3:4.3) derives the bounds when dependence or sufficiency is uncertain. Independence permits multiplication for the overlap. For that product to give the probability of success when both conditions are necessary, the overlap must also suffice up to events of probability zero.

A limited complementary source need not weaken existing grounds. Reconsider affected conclusions in light of contrary evidence. A proof of `A ⇒ P` can stand when evidence against A defeats its application.

**What if a premise changes?** Find each inference that used it. Follow the effect into each use, keeping the grounds of each alternative together ([B.5.RR §4.3](https://fpf.tools/B.5.RR:4.3)). A conclusion can survive on different grounds.

**Which grounds must travel with the conclusion?** Start with what the recipient must be able to produce. If a change only withdraws support, cross out every argument that needs a lost premise, including all uses of a shared source. For each request, group the changes the recipient cannot distinguish in time. Can they still give one answer warranted throughout that group? If they must also give reasons, a proof by cases can work. Establish that the cases exhaust the possibilities and show how the answer follows in each. If they must produce evidence, what can they obtain and supply by the deadline? To hand over one existing report now, cross out any report unavailable or invalid in a case still possible on their information. They must be able to identify and deliver a survivor. With none left, a proof that every case has a valid report cannot secure that handover. If a check or observation is allowed, try one they can make throughout the group. Regroup all possible histories by what the agent choosing next can still distinguish in time, allowing for an inconclusive result or no reply where possible. Can they supply the required evidence in each group, perhaps after further checks? Different findings can call for different evidence. If a branch runs out of time or means, try a different plan. To choose what to retain, [keep what will let the recipient serve any of the groups](https://fpf.tools/C.40.OP:4.4.1). For withdrawals identified before handover, or for deciding which uncertain sources to check under the conditions given there, use [C.29.1 §4.4.2](https://fpf.tools/C.29.1:4.4.2). If a change introduces contrary evidence, reconsider the force of the surviving arguments too.

Γ respects holon identities and boundaries. Assess permission to act and the value of further inquiry separately.

#### C.2:4.4 - What **must not** be conflated (normative guards)

* **Representation and carrier.** A particular file or sheet can carry the expression. It remains outside the episteme (C.2.1 §§4.0.9, 4.1–4.2, 4.6 and §11 item 11).
* **Work and guidance.** Systems perform Work. Use an existing synthesis when its premises, inferences and grounds apply. To credit its development, distinguish which participants supplied the premises, chose the connection, checked the argument and communicated it. For actual use, find where the recipient relied on the contribution. The same report can arrive too late for one decision and supply the grounds for the next.
* **CL is a qualitative ladder of preservation classes.** Do not average its values.

