---
chunk_kind: "child"
pattern_id: "B.1.2"
pattern_title: "Coordinate Decisions About System Aggregation and Delimitation"
section_id: "B.1.2:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/B.1.2/B.1.2__006_solution.md"
commit_sha: "760d0c01aff92ffc95d8926d197f55f120b5b4d2"
heading_path:
  - "B.1.2 — Coordinate Decisions About System Aggregation and Delimitation"
  - "B.1.2:4 — Solution"
line_start: 44357
line_end: 44415
dependencies:
  - "A.1"
  - "A.10"
  - "A.12"
  - "A.14"
  - "A.19"
  - "A.22"
  - "A.3.4"
  - "A.6.F"
  - "A.6.M"
  - "B.1"
  - "B.2"
  - "B.3"
  - "C.11"
  - "C.13"
  - "C.16"
  - "C.2.1"
  - "C.29"
  - "C.30"
  - "C.30.AD"
  - "C.30.AD.BA"
  - "C.32.PAD"
  - "E.17"
keywords:
---

### B.1.2:4 - Solution

Which parts, allocations or external relations could make a difference to the whole?

Use an established fact about the whole directly when it settles the decision. To compare designs, hold their common requirements fixed and follow each proposed allocation or crossing to its consequence for the intended use. You can group designs with the same relevant consequence and grounds. Establish the facts for an actual assembly. Use the rows below as needed.

#### B.1.2:4.1 - Recover Each Result Or Blocker

| Working question | Subject pattern | Result or stop |
| --- | --- | --- |
| Which whole is being considered? | `A.1` and the kind-specific recognition pattern | For a design comparison, the proposed whole, its intended use and the arrangement under consideration. For a claim about an existing `U.System`, a recognized entity or the A.1 evaluation of its six constructive components and kind-specific condition, including any unresolved basis. |
| Which constituents are parts, portions, phases, or members, and how do they assemble? | `A.14`, the part-relation specialization, and `C.13` for constructive assembly grounding | For an actual system, the obtaining part relations and assembly. For a design comparison, the proposed relations and their consequences under the stated assumptions; otherwise the missing governor, participant identity, obtaining fact, or assembly basis. |
| Which boundary matters here? | A.1 for identity, A.14 and its specialization for parts, C.13 for assembly and the pattern for each crossing | If those facts or design stipulations settle the question, stop. If the use requires a choice among boundary readings, state what it includes, excludes and preserves, for what use. Cite the C.11 `ChoiceResult` or, for a project architecture decision after synthesis, the C.32.PAD `ArchitectureDecisionRelation@Project`. For another kind of choice identify the applicable predicate, source and result. Report a missing rule as `missing-governor`. For a decision under an existing rule, distinguish missing evidence from established lack of authority. Use C.2.1 for a durable claim about the decision and its grounds. Use §4.2 for a selected structure. |
| Which relation crosses that boundary? | The pattern for supply, flow, coupling, control, measurement, evidence, publication, transformation, commitment or the other relation at issue. Use F.9 for a needed correspondence or difference between F.17 local senses across semantic contexts. | Identify the participants, predicate and actual crossing or its proposed conditions. What relation, endpoint, binding or fact remains unresolved? |
| Which function is realized by which bearer? | The behavior, realization, allocation or part pattern (§4.5) | What must the bearer do and how would the proposed allocation support that use? For an existing system establish the realization or allocation. Establish parthood separately when claimed. |
| Which characteristic of the whole is claimed? | `C.16` and `A.19`; `C.29` when a mathematical representation-choice, transfer or reliance question remains unresolved | Recover the bearer, characteristic, assignment or value, and scale, together with any threshold, aggregation or inference rule, and lens-use boundary required by the claim; identify any missing basis needed for that claim. |
| What lets us inspect the claim? | C.2.1 for the account, A.2.4 for evidence or status use, A.10 for a source-to-use question, B.3 for assurance, C.29 for a mathematical lens, E.17 for a publication face | Identify the account and the evidence, assurance, description, representation, source or publication relation needed for this use. For architecture descriptions apply their specific pattern. |

If grounds are missing, check whether the remaining possibilities support the same decision. Give that decision and its grounds when they do. Otherwise return the established contribution and identify the missing result that could change the answer.

#### B.1.2:4.2 - Select A Structure Only When The Joint Organization Matters

When a decision depends on several results together, explain how they combine for that decision. In a design comparison, the relations and constraints stipulated for each option can warrant a conditional conclusion. When the claim selects a `U.Structure` under `A.22`, identify the subject whose organization is selected. Establish its independently identified constituents, the relation occurrences that obtain for that subject, the applied constraints and the named selection-use frame with its admissible action and stop or return condition. Relations between elements of a design can be present before the designed assembly exists.

The selected structure is non-agentive. Selecting it does not establish systemhood or the relations being selected. A diagram or other representation can express the selected organization; its form alone supplies none of the four discriminators.

#### B.1.2:4.3 - Make Interface Choices About Crossing Relations

Which external contribution does the system need? What can the recipient specify and what may the provider decide? Identify the endpoints, the relation and the conditions of provision. Distinguish an obligation, a working means of fulfilling it and an actual delivery. Apply §4.1 when choosing whether to expose a crossing, give it a namespace, bring the work inside, exclude it or keep the current arrangement. Who will meet each obligation and deliver the information to the right endpoint?

**Can the recipient still secure what the job requires?** Suppose the recipient knows the job and can make just one request. Characterize the possible outcomes of each available request. Use a list for a small menu. Otherwise try the intended request first. A bound covering its entire range can establish the guarantee. A possible violating outcome defeats it. A wider estimate containing a violation may leave it open. Count items delivered together as one outcome. Include late or missing delivery where possible. Each list must be nonempty.

Mark the outcomes that meet the job's requirement. Can the recipient choose a request whose entire list is marked? A possible outcome known to fail defeats that request’s guarantee. An unresolved outcome leaves it open unless another ground settles it. To compare arrangements across all such jobs, apply B.1.1 §4.4. For each old request find a new one whose possible outcomes are all on the old list. If none works, a job accepting exactly the old list exposes the loss. Check whether that job matters here.

**How many requests must the service distinguish?** With a finite menu and every set of acceptable outcomes possible, retain one request per distinct minimal list. This is the least number that keeps exactly those guarantees (B.1.1 §4.4). If the supplier can already tell which job it is, check whether the same request still has the same possible outcomes across jobs.

**Example.** A team can order one executable test, choosing input 9 or 10. Each test includes an independently derived expected answer. Under a new agreement the team can still order one test, but the supplier chooses the input. Either test may still arrive and either will exercise the runner. Of these two inputs, only 10 distinguishes the rule “accept 10 and above” from “accept strictly above 10”. The team can no longer count on getting the test at 10. To secure either input on demand, the service must distinguish two requests, one for each input. Restoring the team's right and means to specify the input restores the choice without changing the parts of either system.

**Back to the decision.** The comparison holds for fixed sets of possible outcomes per request and requirements on the outcome alone. For a sequence of requests, follow how each response affects the next choice (B.1.5.RS §4.3). To assess the recipient's own ability, identify which choices it must make without supplied answers (A.2.2 §2.1). To credit actual work, follow who chose the rule, what was ordered and delivered, and who used the result (A.22 §4.5).

#### B.1.2:4.4 - Characteristics of the Whole

Infer a characteristic of the system from those of its constituents only after the bearer, characteristic relation or assignment, scale, and aggregation or inference rule are selected under their subject patterns.

Useful families include:

- additive quantities such as mass, cost, energy stock, or material amount;
- limiting quantities such as pressure rating, weakest connector, safety class, or availability bottleneck;
- logical or capability claims such as emergency-stop availability or vulnerability exposure;
- architecture characteristics that depend on selected structure.

Use C.16 and A.19 for the characteristic, scale and aggregation rule. Retain the assumptions, correspondence and limits of any mathematical lens (C.29). For capability, check the whole's coordinated performance conditions (A.2.2 §8). Reconsider whole identity under B.2 only if changed facts leave that question open and consequential.

#### B.1.2:4.5 - Functional Elements And Bearers

A functional element in a functional view is not automatically a system part. Recover the functional claim and its intended behavior, the bearer under its kind and identity rule, the independently established realization or allocation relation, and any obtaining parthood relation. C.2.1 identifies a claim episteme when one must be cited; C.30.ASV qualifies an architecture structural view when that is the use.

Use A.6.F only to resolve an unclear function expression and A.6.M only to resolve module or interface wording. Neither pattern admits the bearer or establishes allocation or parthood. One bearer can realize several functions and one function can require several bearers when the domain relations support those claims.

