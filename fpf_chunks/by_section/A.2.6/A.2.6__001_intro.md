---
chunk_kind: "child"
pattern_id: "A.2.6"
pattern_title: "Unified Scope Mechanism (USM): Test Scope Membership and Combine Scopes"
section_id: "A.2.6:intro"
section_title: "Intro"
source_path: "FPF-Spec.md"
output_path: "by_section/A.2.6/A.2.6__001_intro.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "A.2.6 — Unified Scope Mechanism (USM): Test Scope Membership and Combine Scopes"
  - "A.2.6:intro — Intro"
line_start: 8115
line_end: 8153
dependencies:
  - "A.1.1"
  - "A.15.1"
  - "A.2.2"
  - "A.22"
  - "A.6.0"
  - "A.6.1"
  - "A.7"
  - "C.2.1"
  - "C.2.2"
  - "C.2.3"
  - "C.29"
  - "C.3"
  - "E.24.UK"
  - "F.9"
keywords:
  - "alone"
---

## A.2.6 - Unified Scope Mechanism (USM): Test Scope Membership and Combine Scopes
> **Status:** Stable
> **Type:** Ontic pattern


> **One-line summary.** Test which conditions a claim, capability or publication covers. Membership of a `U.ContextSlice` is true or false even when the evaluation returns `unknown`. It creates no `U.Relation` occurrence. To combine scopes, distinguish conditions on one input, successive stages and arguments covering different cases (§§7.1–7.3).

**Use this pattern when** you need to decide whether a claim, capability or publication covers a proposed use, establish where a combination applies or compare coverage before and after a change. The answer can depend on standards, environment, local senses, platform, cohort or time.

**First useful move.** What would you rely on for the proposed job? Identify which jobs, settings or uses the report, qualification or publication covers. Compare those limits with what is known about the proposed job, for example by inspecting the installed version where one exists. For a new declaration see §16.2. If you cannot yet tell which `U.ContextSlice` describes the job, use §7.1. Use `U.ClaimScope` for a claim, `U.WorkScope` for the work conditions covered by a qualified ability claim, and `U.PublicationScope` for use of a publication. Test the slice against the selected scope. A `false` result rules out relying on that coverage. On `unknown`, obtain the missing input, use the grounds available for a narrower conclusion, or leave the membership question open. Add a result episteme or table only when the receiving use needs one. If exact local senses must be translated, follow §7.5: name the obtaining F.9 Bridge and separate affirmative C.2.1 claim for this translation, then establish the A.10 evidence basis and applicable reliance condition before using the translated scope.

**What does membership settle?** A scope containing even one slice tells us where something applies. It leaves open which objects qualify as members of a kind and which method to use. Compare each applicable method's result and the means it requires with what the job calls for and what is available. If an applicable rule prescribes a method that cannot do the job, take the conflict to those who can resolve it. Where the choice is open, use the comparison to choose among suitable methods. Establish what was actually used separately.

**What goes wrong if missed.** Teams infer coverage from a document, table, “current context” label, or selected structure; treat an unevaluated slice as excluded; or mint `ScopeDelimitationRelation` occurrences for included and excluded slices. Those moves collapse predicate truth, evaluation, representation, and structure.

**What this buys.** One set-valued scope algebra supports exact membership, intersection, supported union, translation, widening, narrowing, and refit while keeping claim content, evaluation work, result epistemes, model-applicability relations, and selected structures separate.

**When a direct domain calculation is enough.** A standalone mathematical applicability question may be settled by its stated conditions and calculation. When a receiving FPF rule requires scope membership, identify the required scope and slice and apply that guard; capability gating requires `U.WorkScope` (§10.3). A result record remains optional unless the receiving use needs one. Section 20 explains the additional value of reusable scopes.

**Vocabulary boundary.** Use these scope names in live FPF wording:


* For epistemes, the only **scope type** is **`U.ClaimScope`** (nick **G** in F–G–R).
* For system capabilities, the only **scope type** is **`U.WorkScope`**.
* For publication views or forms, the only **scope type** is **`U.PublicationScope`**.
* The abstract architectural notion is **`U.Scope`** — a durable scope value identified extensionally through one exact `ContextSliceSet` value under the effective reference scheme. Intersection, SpanUnion, translation, widening, and narrowing operate on those extensions; refit changes an expression without changing the extension. `U.Scope` is **not** a `U.Characteristic` and MUST NOT appear in any `CharacteristicSpace`.

In “every team signed”, the teams are the domain of the quantifier. Which teams signed is part of the content of the claim. In USM, a `U.ClaimScope` specifies the context slices where that claim applies. A single slice may include a claim about many teams. Checking that a slice belongs to the scope leaves the signatures to be established. To interpret “every” in an utterance, use C.39.QR:4.1.1.

**When a promise concerns a share of the work**, establish the conditions under which the promise applies. Then identify the unit that its terms count (A.2.3 §7). For example, ten requests can have the same context slice. If each eligible request counts, the set of distinct slices loses the number of requests. For your own acceptance rule, F.12 §6.2 shows how to judge a share when eligibility is still open for some cases.

Use source terms such as *applicability*, *envelope*, *generality*, and *capability envelope* with their domain meanings. When they designate an FPF scope value, identify its kind through the names above.

**Cross‑references.**
- **C.2.3** (Formality assessment **F**) and **C.2.2** (F–G–R): this pattern **defines G** as `U.ClaimScope`.
- **A.2.2** (Capabilities): capability gating **SHALL** use `U.WorkScope`.
- **F.9** (Bridges): use an exact obtaining Bridge only when membership content must be translated across exact local senses; a different label or reference scheme alone does not trigger translation. F.9 supplies the direct semantic relation only. The separate C.2.1 claim states the exact translation use, direction, rule, tolerance, and polarity; A.10 or B.3 governs reliance on that claim.
- **Part E** (Publication discipline; e.g., **E.17 MVPK**): publication views, cards, and lanes MAY declare `U.PublicationScope` to bound **where** a publication is admissible; `U.PublicationScope` MUST NOT widen the underlying `U.ClaimScope`/`U.WorkScope`. (USM supplies the scope calculus; Part E supplies publication discipline.)

