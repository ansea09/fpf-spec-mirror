---
chunk_kind: "child"
pattern_id: "B.3.3"
pattern_title: "Assurance Subtypes & Levels"
section_id: "B.3.3:3"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/B.3.3/B.3.3__004_solution.md"
commit_sha: "891e266e252832781c8ffc078cddff0eb0a77958"
heading_path:
  - "B.3.3 — Assurance Subtypes & Levels"
  - "B.3.3:3 — Solution"
line_start: 48242
line_end: 48285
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
| Concept-Bridge Assurance | CBA | Do the load-bearing terms and participants correspond across the descriptions being used? | Compare the relevant meanings, referents and conditions through B.5.3 when movement across vocabularies can change the argument. A discovered or repaired mismatch can change the assurance conclusion. Performing a comparison does not itself improve a relation's congruence. |
| Verification Assurance | VA | Does the claimed consequence follow under the stated specification and assumptions? | Inspect the proof, logical argument or applicable construction. The result supports that consequence under those premises; it does not establish that a running system satisfies its environmental assumptions. |
| Validation Assurance | LA | Does the empirical basis support the claimed performance in the receiving conditions? | Examine relevance, coverage, measurement quality, limitations and contrary results. A simulation supports a claim about its modelled conditions; transfer to a system needs the applicable model-to-world warrant. |

A mathematical consequence may need a proof alone, a performance claim empirical support alone. A safety claim needs its protective argument and required evidence. Interpret `FV`, `EV` or `CL` only for the bearer and scale in the argument (B.3). Neither `FV ≥ threshold` nor `EV > 0` establishes adequacy. Follow a `verifiedBy` or `validatedBy` link to examine what it supports.

#### B.3.3:3.2 - Use a level only through its justified profile

Define a profile or levels for a recurring decision when comparison helps. Specify the claims, uses, conditions, meaning of levels, evidence rules, grounds for thresholds, measures, scales and grounds for reconsideration.

Work back from the actions recipients must distinguish. Hold the level fixed and change the subject, part tested or operating conditions. If a different action is warranted, preserve the distinction in the criteria or limit their scope. Include alternative sufficient arguments where allowed. Which missing condition could the rule overlook? Which supported cases would it exclude? A general argument may settle either question. Adjust the rule, retaining required exclusions.

Does one level support every use another allows? Establish the promised order across the applicable conditions. Better accuracy over a narrower range need not do so. State which uses each qualifies.

To endorse a level, show how the evidence meets its profile. To report a past assignment, identify the decision, designation or profile and scope. A mistaken assignment can still be a historical fact. The legacy names `Unsubstantiated`, `Substantiated` and `Axiomatic` supply no criteria. Axiomatic and constructive grounds concern a consequence or construction and imply no universal precedence over empirical support. Abduction alone assigns no level `L0`.

Weigh the protection a requirement buys against cost, delay and displaced work. A recommendation to amend it leaves the obligation and amendment authority in place. A one-off judgement can stop with the qualified result, without an `AssuranceLevel` or an explanation for its omission.

#### B.3.3:3.3 - Preserve scope and inspect the grounding

A claim about a design-time `MethodDescription` and one about performed `Work` or its `Trace` have different subjects. If the converter forms part of a measuring instrument, the converter’s calibration record can supply one error bound for the instrument’s accuracy calculation. Suppose converter error and the remaining error enter additively on the same output scale. If the calibration bounds the first by 0.8% of full scale and the other terms are jointly bounded by 1.2% of that same full scale throughout the required range, the triangle inequality bounds total absolute error by 2% of full scale. Applying a condition established for every operating mode to one of those modes uses range inclusion. For sets of readings, membership, inclusion and overlap can matter. Use bounds where they suffice. If passing and failing exhaust the outcomes on this criterion and at most two of 100 distinct readings failed, at least eight of any ten of those readings passed. Conversely, two groups of ten can each report nine passes yet share the same nine passing readings and have different failures. Their combined set then has nine passes among eleven readings. Establish the coverage and common conditions needed for the conclusion in the chosen direction.

State structural claims as readable Working-Model relations. When a publication choice or current requirement elects B.3.5's CT2R-LOG profile, follow its relation-specific grounding: structural parthood uses the applicable C.13 `sum` or `slice` construction trace; collection belonging uses the collection's `set` trace. These elected branches declare `validationMode=axiomatic`. Other permitted relation claims retain their applicable logical or empirical support. A level label alone does not elect this profile.

A grounding account and the author's `validationMode` are inputs to inspect. Neither creates the relation, makes an empirical premise true, nor decides its currentness. Assurance publications remain downstream of the Working-Model surface under E.14.

#### B.3.3:3.4 - Worked case: a useful empirical result and an irrelevant fresh test

A team needs a converter for non-safety-critical measurements within given temperature and input ranges. Calibration, an error analysis and observations in use support error below the justified tolerance of 2% of full scale throughout those ranges. Limit support to that use. A boot test and glossary mapping alone would establish startup and term correspondence, leaving accuracy open. For an invariant inspect its proof. A protective function or new range calls for its own assessment.

**Which reading should we request next?** Keep two explanations that fit the record but call for different decisions. Derive what each would let the recipient observe. For a decisive yes or no, can one feasible test or adaptive test plan separate every pair requiring opposite answers? Distinct pairs might otherwise require incompatible tests. Can we change the input or what the supplier returns?

For example, take inputs from 20 to 80 with full scale 100. Input 40 gave 40.4. The new use allows at most 0.2 error in the increase from 40 to 80. Suppose the readings are exact and the error is either a constant offset or a constant percentage of input. An offset of 0.4 cancels in the difference. A gain of 40.4/40 = 1.01 makes the increase 40.4, too large. The remaining rig goes only to 60. Ask for the reading at 60. A result of 60.4 identifies the offset and supports the use. A result of 60.6 identifies the gain and rules it out. Both pass the old tolerance. If the service returns only that verdict, even a fresh run leaves the choice open.

Now allow the response curve to bend above 60. Two curves agreeing through 60 can give 80.4 and 80.8 at 80. Even every reading the supplier can deliver would then leave the choice open. Seek a bound on that bend or access to a higher input. Include measurement uncertainty in the possible reports. Check who can select the input, obtain the reading and use it in time (B.3.4 §4.5). Use B.3 §4.9 to identify who chose the earlier test.

