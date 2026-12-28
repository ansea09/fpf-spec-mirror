---
chunk_kind: "child"
pattern_id: "B.3.3"
pattern_title: "Assurance Subtypes & Levels"
section_id: "B.3.3:3"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/B.3.3/B.3.3__004_solution.md"
commit_sha: "e63a5140c4c2a88a604bbf739677adb742bd0ecc"
heading_path:
  - "B.3.3 — Assurance Subtypes & Levels"
  - "B.3.3:3 — Solution"
line_start: 50920
line_end: 50961
dependencies:
  - "A.10"
  - "B.3"
  - "B.3.4"
  - "B.3.5"
  - "C.28"
keywords:
---

### B.3.3:3 - Solution

Use B.3 to identify the target claim and receiving use. Ask what could make the proposed conclusion fail. Follow that possibility to the correspondence, inference or observation that can resolve it. A single applicable argument can settle the use. For a decision requiring several contributions, check that their subjects, conditions and conclusions fit together. A result can be given without an `AssuranceLevel`.

#### B.3.3:3.1 - Assurance subtypes answer different questions

| Subtype | Code | Question answered | Contribution and boundary |
| --- | --- | --- | --- |
| Concept-Bridge Assurance | CBA | Do the load-bearing terms and participants correspond across the descriptions being used? | Compare the meanings, referents and conditions that can change the argument. Use B.5.3 to interpret domain terms in an FPF claim and F.9 to test a bridge between distinct local meanings for the proposed use. A discovered or repaired mismatch can change the assurance conclusion. Performing a comparison does not itself improve a relation's congruence. |
| Verification Assurance | VA | Does the claimed consequence follow under the stated specification and assumptions? | Inspect the proof, logical argument or applicable construction. The result supports that consequence under those premises; it does not establish that a running system satisfies its environmental assumptions. |
| Validation Assurance | LA | Does the empirical basis support the claimed performance in the receiving conditions? | Examine relevance, coverage, measurement quality, limitations and contrary results. A simulation supports a claim about its modelled conditions; transfer to a system needs the applicable model-to-world warrant. |

A mathematical consequence may need a proof alone, a performance claim empirical support alone. A safety claim needs its protective argument and required evidence. Interpret `FV`, `EV` or `CL` only for the bearer and scale in the argument (B.3). Neither `FV ≥ threshold` nor `EV > 0` establishes adequacy. Follow a `verifiedBy` or `validatedBy` link to examine what it supports.

#### B.3.3:3.2 - Use a level only through its justified profile

Define a profile or levels for a recurring decision when comparison helps. Specify the claims, uses, conditions, meaning of levels, evidence rules, grounds for thresholds, measures, scales and grounds for reconsideration.

Work back from the conclusions or actions recipients must distinguish. Hold the level fixed and change the subject, part tested or operating conditions. If that changes the warranted conclusion, its scope or the action, preserve the distinction in the criteria or limit their scope. Include alternative sufficient arguments where allowed. Which missing condition could the rule overlook? Which supported cases would it exclude? A general argument may settle either question. Adjust the rule, retaining required exclusions.

Does one level support every use another allows? Establish the promised order across the applicable conditions. Better accuracy over a narrower range need not do so. State which uses each qualifies.

To endorse a level, show how the evidence meets its profile. To report a past assignment, identify the decision, designation or profile and scope. A mistaken assignment can still be a historical fact. The legacy names `Unsubstantiated`, `Substantiated` and `Axiomatic` supply no criteria. Axiomatic and constructive grounds concern a consequence or construction and imply no universal precedence over empirical support. Abduction alone assigns no level `L0`.

Weigh the protection a requirement buys against cost, delay and displaced work. A recommendation to amend it leaves the obligation and amendment authority in place. A one-off judgement can stop with the qualified result, without an `AssuranceLevel` or an explanation for its omission.

#### B.3.3:3.3 - Preserve scope and inspect the grounding

**What transfers to the receiving claim?** A design can establish a consequence under stated assumptions. To apply it to performed work, establish the steps and conditions that consequence depends on. A result for every member of a range applies to each subset. With a count or rate, first establish who was counted.

* **From a group to a subset.** If at most `f` members failed, a subset of `m` distinct members contains at most `min(m, f)` failures. With exactly two outcomes, at least `max(0, m − f)` passed. A pass rate for the whole can therefore leave a small subset entirely undecided.
* **From several groups to their union.** Under one criterion and one outcome per member, count distinct passes and distinct members. For each count, adding two group totals counts the overlap twice. Subtract the corresponding overlap once. If membership is uncertain, vary the shared passes and failures together within the possible memberships. Does the conclusion hold throughout? A weighted average by group size counts repeated appearances.
* **From components to a measured result.** Follow each contribution through the [measurement relation](https://fpf.tools/C.16:5.3.1) to the quantity used in the decision. For additive errors on the same scale, the absolute error of the sum cannot exceed the sum of the absolute bounds valid together. For a difference, subtract the two error terms before bounding. An identical additive error cancels. A common error proportional to the input remains proportional to the input difference. A positive estimated advantage greater than the absolute bound on its error stays positive. For an upper limit, compare it with the highest value the evidence permits, or use a justified upper bound. With measurement error defined as measured value minus reference value ([VIM §2.16](https://jcgm.bipm.org/vim/en/2.16.html)), subtract the error from the measured value to recover the reference value. If the measured value is `m` and the error lies in `[l,u]`, the reference value lies in `[m − u, m − l]`. A bound above the limit can leave compliance open.

**What evidence would decide the question?** Which explanations fit the evidence? If none do, check the model and evidence. If they all give the same answer, that can settle the question. For an unresolved choice, retain every explanation still possible. To construct a test, vary a controllable input where the competing predictions diverge. Can their difference exceed the uncertainty in distinguishing them? For each feasible test derive the reports each explanation permits, including uncertainty and what the recipient will actually get. Account for changes caused by testing when deriving the remaining explanations, choices and time. A report shared by opposing explanations leaves that test inconclusive on that branch. To secure a yes or no, choose one test whose every possible report settles the question or permits a further such choice in time. With a finite test budget, start where no further test is possible. A final report history suffices exactly when all explanations still possible there give the same answer. Work back, retaining a test only if all its branches suffice. The next test may depend on the report already obtained. Even if every opposing pair can be separated, check whether any one start works for all ([C.43 §4.3](https://fpf.tools/C.43:4.3)).

State structural claims as readable Working-Model relations. When a publication choice or current requirement elects B.3.5's CT2R-LOG profile, follow its relation-specific grounding: structural parthood uses the applicable C.13 `sum` or `slice` construction trace. Collection belonging uses the collection's `set` trace. These elected branches declare `validationMode=axiomatic`. Other permitted relation claims retain their applicable logical or empirical support. A level label alone does not elect this profile. A grounding account and the author's `validationMode` are inputs to inspect. Neither creates the relation, makes an empirical premise true, nor decides its currentness. Assurance publications remain downstream of the Working-Model surface under E.14.

#### B.3.3:3.4 - Worked case: a useful empirical result and an irrelevant fresh test

Can the available instrument distinguish two explanations that both pass the old test (§3.3)? [In §9 the two explanations predict different readings at 60. Which reading would justify using the converter to measure the increase from 40 to 80?](#b339---archetypal-grounding)

