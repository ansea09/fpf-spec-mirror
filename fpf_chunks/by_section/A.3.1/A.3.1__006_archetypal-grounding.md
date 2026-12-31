---
chunk_kind: "child"
pattern_id: "A.3.1"
pattern_title: "U.Method: Reusable Way of Doing with Explicit Applicability"
section_id: "A.3.1:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.3.1/A.3.1__006_archetypal-grounding.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "A.3.1 — U.Method: Reusable Way of Doing with Explicit Applicability"
  - "A.3.1:5 — Archetypal Grounding"
line_start: 11318
line_end: 11400
dependencies:
  - "A.1"
  - "A.1.1"
  - "A.15.1"
  - "A.15.2"
  - "A.22"
  - "A.3"
  - "A.3.2"
  - "A.6.1"
  - "A.6.5"
  - "A.6.RCD"
  - "A.6.REL"
  - "B.1.5"
  - "C.2.1"
  - "C.2.P.DR"
  - "C.29.1"
  - "C.3.1"
  - "C.3.2"
  - "C.39"
  - "E.18"
  - "E.18.1"
  - "E.20"
  - "F.9"
  - "G.5"
keywords:
---

### A.3.1:5 - Archetypal Grounding

Across the slices below, recognize a `U.Method` by a stable project answer to this question:

```text
For which kinds of participants and circumstances should this way work? How should the performer proceed, to achieve what? Which actions are required or forbidden, what must remain possible or within limits, and when should the performer stop?
```

**Example of identifying a comparison method.** `DuplicateDefectReportComparison` applies to two defect reports for the same product and release. Both must include symptom and version data. Stop if either is missing. Comparing symptoms and versions alone can leave repeated incidents indistinguishable. Which comparison can settle the question?

Suppose the service logs every incident once with a unique identifier. Each report refers to a logged incident and gives its symptoms and version accurately. For each report, find all log entries consistent with its symptoms and version. If a report has no match, check the premises. Disjoint nonempty lists establish `different incidents`. A single common ID as the only match for both establishes `same incident`. If overlap leaves both answers possible, record `insufficient information`. The rule for handling several matches helps identify this method. Another evaluator might be required to investigate further before returning that verdict.

**Actual-transformation branch.** The `Etch_Al2O3` case in 5.1 closes the reusable method without actual-change facts. If a later assertion says that `Wafer-22` changed during Work `W-143`, identify the Work under A.15.1 and the actual transformation of `Wafer-22` under A.3.4 separately; connect them only through a declared predicate or return `missing-governor[work-to-change]`.

Manufacturing, optimization, proof, graph or query overread, and clinical triage differ in material, representation, and assurance needs, but they share the same method-identification question. The archetypal failure is also shared: a nearby description, plan, run, mechanism, formalism, or evidence relation takes the method name and silently changes what the project can rely on.

#### A.3.1:5.1 - Manufacturing recipe

**Situation.** A fab process engineer must decide whether two current SOP editions describe the same alumina-etch method before either description is cited in a work plan. The engineer needs a reusable method identification.

**Reusable way and applicability.** `Etch_Al2O3` applies to alumina-coated silicon wafers whose substrate class and coating range satisfy `RecipeWindow-Al2O3-3`, using a qualified `PE-4` plasma-etcher family and the gas-mixture range declared by that window. Its generic participants are the wafer surface, qualified etcher, admitted gas mixture, and target-depth parameter. Suppose the recipe sets limits on silicon loss at the end and on pressure and temperature throughout exposure. The operator keeps pressure and temperature in the specified ranges and adjusts exposure to reach the target depth within the limit on silicon loss. A temperature reading at the stop alone could miss an earlier peak.

**Preconditions and stop.** The method is applicable only when the wafer material and coating range are known, the selected `PE-4` calibration is current for the planned use, the admitted gas mixture is available, and the safety interlocks required by `RecipeWindow-Al2O3-3` are part of the intended setup. If the recipe fails to state the material/coating range, calibration requirement, gas mixture, target-depth stop, or limits on silicon loss, pressure and temperature needed to identify the way, keep `alumina etch` as a method cue until that meaning is recovered. If a particular wafer or setup fails the stated range or calibration requirement, retain the identified Method and stop that planned use under its applicable admission or gate rule.

**Visible identification result.** Under effective `FabProcessScheme-2026`, where `Al2O3`, `target depth`, and `substrate preservation` refer here to the coating material, the specified removal depth and the specified limit on silicon loss respectively, the engineer can write:

```text
MethodRef: Etch_Al2O3
SemanticBasisIfMeaningVaries: FabProcessScheme-2026 (`Al2O3`, `target depth`, and `substrate preservation`)
Applicability: alumina-coated silicon wafer; RecipeWindow-Al2O3-3; qualified PE-4 family
GenericParticipantMeanings: wafer surface; qualified etcher; admitted gas mixture; target-depth parameter
MethodConcern: remove the admitted alumina layer to the declared target-depth stop
ReusableAction: hold pressure and temperature within the declared limits, adjust exposure and stop at the target depth
Preconditions: material and coating range known; calibration current; gas and safety setup available
IntendedResultOrPreservedCondition: reach target depth with silicon loss within the stated limit at the stop. Keep pressure and temperature in range throughout exposure.
```

To finish the comparison, inspect what each instruction tells the operator to do. Suppose the first SOP tabulates the limits of `RecipeWindow-Al2O3-3` and directs the operator to end exposure at the declared target depth. The second incorporates that same window by reference and expresses the same operation and stop in prose. Both designate `Etch_Al2O3` and specify the same substrate class, coating range, calibration, range of gas mixtures and limits on pressure, temperature and silicon loss, including when each applies. The two editions describe the same Method for this plan. If the second merely says “etch for the set time”, establish whether the time setting implements the same target-depth rule throughout the admitted window or prescribes a different stop. Until that relation is known, the plan cannot treat the two descriptions as interchangeable on that basis.

For another pair of instructions, compare their operative choices and constraints at the variation that matters for the plan. A.3.2 determines whether each episteme qualifies as a MethodDescription. Authorization, actual Work, wafer change and metrology retain their own grounds under the corresponding patterns.

#### A.3.1:5.2 - Optimization model

**Situation and reusable way.** `JS_Schedule_v4` applies when the jobs, eligible machines, durations, precedence constraints, feasibility rules, and optimization objective are all stated for the scheduling problem. The planner or solver constructs candidate assignments under the declared search and stopping rules, rejects infeasible candidates, and compares the remainder by the declared objective. It records the best schedule found and whether optimality was established, `no feasible schedule` when infeasibility is established, or `no feasible schedule found within the stated search bounds`. Recover missing data when they can change the conclusion. A required job with no eligible machine establishes infeasibility even without an objective.

To decide whether the instructions for two solver packages describe the same method, compare their rules for generating and discarding assignments. A solver that receives only a shortlist might rank it exactly as the other does. Who would generate that list after a replacement? If a package specifies only the objective and constraints, you still need to find out how the solver works.

The MILP formulation and solver configuration are `U.MethodDescription` or formal-substrate candidates according to the claim. A feasible schedule can answer a question about what the machines could produce. It qualifies as a `U.WorkPlan` under A.15.2 when it specifies enough of the intended Work to coordinate it, such as the jobs a work centre is to run in each time window. Adoption of the plan may still be open. The dated solver run is Work, and its decision record is a separate result episteme. To establish production, use evidence of what was actually produced for the relevant jobs and period.

#### A.3.1:5.3 - Proof or derivation

`Gauss_Elimination` applies to a matrix and right-hand side over a declared algebraic domain in which the required row operations and pivots are valid. A mathematician or proof system transforms the equations to solved or echelon form. After each row operation, every solution must still solve the transformed system and every solution of the transformed system must solve the previous one. For instance, add a multiple of one equation to another, including its right-hand side. Every solution meets the new equation. Subtract the same multiple to justify the converse. For a variant that normalizes each pivot by an invertible row operation, a pivot of 2 can be normalized by multiplying the row by ½ over the rationals. Over the integers, 2 has no multiplicative inverse. An implementation restricted to invertible integer row operations needs another permissible step or must stop. An unspecified domain leaves the method identification incomplete. The visible result here is a method identification that a later derivation may enact.

Recover the claim-bearing episteme expressed by a textbook explanation, proof-assistant script, or formal rule set; apply A.3.2's membership test for `Gauss_Elimination`. A concrete proof-assistant run is Work, and the algebraic structure may be a formal substrate. Using the resulting proof for a project decision additionally needs an evidence or assurance relation.

#### A.3.1:5.4 - Graph or query overread

A graph path, SQL query, checklist predicate, or dashboard table may itself be the current direct object or may represent a relation, state, evidence structure, provenance structure, or publication face. It supports a method identification only when the project can state the reusable action, admissible inputs, intended result, and any branch or stop condition that changes that identification. A query can itself express a reusable way to find the highest valid inlet reading recorded during a shift. Select those readings and return their maximum if any. A maintainer can recover those choices from the query and its field definitions. Running it on Monday’s shift supplies Monday’s result. To assess the physical peak, find out where the sensor was, when it sampled, how it was calibrated and which readings the query dropped. Could a short surge fall between samples, or could the validity filter remove the highest reading? Use justified limits on change and measurement error to bound the peak. For example, suppose every instant of the shift is within two seconds of a valid inlet sample taken during that shift. Allow up to three units of change over any such gap and one unit of measurement error. At any instant the true value is at most `3 + 1 = 4` units above the nearest such reading. So the peak is at most four units above the largest valid reading. At the instant of that largest reading the true value was at least the reading minus one. This gives a lower bound on the peak. Check the ends of the shift and any gaps left by filtering. Claim the peak itself only as precisely as that evidence warrants.

Ordinary wording such as a graph “routes” or a query “calls” is usable when the operation and its participants are recoverable. Apply C.2.P.DR when a representation's form or layout is treated as sufficient to establish method order, dated Work, gate passage, or authority.

##### A.3.1:5.4.1 - Example of a revision that depends on how the instructions were derived

Suppose a product qualifies if and only if it passes at least two distinct tests from one approved group. The developer publishes a table of all qualifying pairs. Given complete results, the operator accepts if a listed pair passed and rejects otherwise. This lookup and the fixed table define the method in use. Preparing the table is separate work.

Two manuals give the same lookup instructions and the same table. Their appendices explain how to regenerate it. Let A, B, C and D name four tests. In one manual the approved group is ABCD. In the other the groups are ABC, ABD and ACD. Both yield all six pairs. The developer now takes each manual in turn, raises the minimum to three passes within one approved group and rebuilds the table for triples. What if only B, C and D pass? The operator accepts under the first revision and rejects under the second. Each pair occurs together somewhere, yet no group in the second manual contains all three.

**Which questions must the developer ask?** Start from the revised rule. For each possible triple, look up its three pairs. A missing pair rules the triple out. For each triple left, establish whether one group contains it. If the groups are otherwise unrestricted, *any* selection of the remaining triples could be right. Make each selected triple a group and make each uncovered listed pair a group of its own. You recover the old table exactly. So even knowing the answers for all the other triples cannot settle the last one. If just those three tests can pass together while the others fail, the answer changes the verdict on that outcome.

If the approving body guarantees that any three tests whose pairs are all listed share at least one group, the developer can issue the new table directly. Include every triple that passes the three pair checks.

**What might reveal a change of reasoning in this example?** Suppose the developer has only the six pairs and this guarantee. Counting a triple as approved whenever all its pairs appear gives the right list. Now consider another job with the same table and no such guarantee. A developer who treats the pairs as sufficient would approve all four triples. One who investigates what the table leaves open can now explain why several incompatible lists fit it and ask for a ruling on a particular triple. If the assignment itself says “check joint approval”, you can observe how the developer checks it. You have already chosen to look beyond pairs.

**Which groups should you keep for repeated changes of threshold?** For this question, start from the original finite list of nonempty groups. Drop each group strictly contained in another. Every pass counted in a smaller group counts in the larger one too. This suffices for any common minimum. Conversely, suppose any set of passes is possible and every positive threshold up to the number of tests is of interest. Take any nonempty set, let exactly those tests pass and require that many passes. Acceptance tells you that the whole set lies in a group. Keep the accepted sets for which no strictly larger set containing them passes its own test. These are exactly the groups retained above. This identifies the distinctions required, regardless of how you store them.

**Back to the development task.** Derive the distinctions to retain from the revisions you want to support. For a choice the instructions leave open, ask which fact about their derivation would change the answer. If operators themselves must establish which tests belong together, compare how they do that as part of the present methods.

#### A.3.1:5.5 - Clinical triage protocol

To identify `SepsisTriage_v3` recover the adult emergency-department population, assessment window, stops and rule mapping observations to urgency and next response. A missing rule leaves the method underspecified. Even with the rule in hand, stop this assessment if the evidence is insufficient, the presentation lies outside its scope or another protocol is required.

Recover the claim-bearing episteme expressed by the protocol PDF, order-set screen, or decision-support rule and apply A.3.2's membership test for `SepsisTriage_v3`. Keep its carrier and publication form separate. A clinician's dated assessment is Work. The physiological model or score formula may be a formal substrate or mathematical lens. Admission policy, treatment release, and evidence that triage reduced harm remain neighboring claims under their own patterns.

