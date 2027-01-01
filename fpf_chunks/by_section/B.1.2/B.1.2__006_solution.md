---
chunk_kind: "child"
pattern_id: "B.1.2"
pattern_title: "Coordinate Decisions About System Aggregation and Delimitation"
section_id: "B.1.2:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/B.1.2/B.1.2__006_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "B.1.2 — Coordinate Decisions About System Aggregation and Delimitation"
  - "B.1.2:4 — Solution"
line_start: 47545
line_end: 47611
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

Use an established fact about the whole directly when it settles the decision. Compare designs for the same intended use under the limits that apply to them all. Follow each proposed allocation or crossing to its effects in that use. Check separately which limits the design itself introduces. You can group designs with the same relevant consequence and grounds. Establish the facts for an actual assembly. Use the rows below as needed.

#### B.1.2:4.1 - Recover Each Result Or Blocker

| Working question | Subject pattern | Result or stop |
| --- | --- | --- |
| Which whole is being considered? | `A.1` and the kind-specific recognition pattern | For a design comparison, the proposed whole, its intended use and the arrangement under consideration. For a claim about an existing `U.System`, a recognized entity or the A.1 evaluation of its six constructive components and kind-specific condition, including any unresolved basis. |
| Which constituents are parts, portions, phases, or members, and how do they assemble? | `A.14`, the part-relation specialization, and `C.13` for constructive assembly grounding | For an actual system, the obtaining part relations and assembly. For a design comparison, the proposed relations and their consequences under the stated assumptions; otherwise the missing governor, participant identity, obtaining fact, or assembly basis. |
| Which boundary matters here? | A.1 for identity, A.14 and its specialization for parts, C.13 for assembly and the pattern for each crossing | If those facts or design stipulations settle the question, stop. If the use requires a choice among boundary readings, state what it includes, excludes and preserves, for what use. Cite the C.11 `ChoiceResult` or, for a project architecture decision after synthesis, the C.32.PAD `ArchitectureDecisionRelation@Project`. For another kind of choice identify the applicable predicate, source and result. Report a missing rule as `missing-governor`. For a decision under an existing rule, distinguish missing evidence from established lack of authority. Use C.2.1 for a durable claim about the decision and its grounds. Use §4.2 for a selected structure. |
| Which relation crosses that boundary? | The pattern for supply, flow, coupling, control, measurement, evidence, publication, transformation, commitment or the other relation at issue. Use F.9 for a needed correspondence or difference between F.17 local senses across semantic contexts. | Identify the participants, predicate and actual crossing or its proposed conditions. What relation, endpoint, binding or fact remains unresolved? To decide what the system can secure through an interface, check who can choose what and when (§4.3). |
| Which function is realized by which bearer? | The behavior, realization, allocation or part pattern (§4.5) | What must the bearer do and how would the proposed allocation support that use? For an existing system establish the realization or allocation. Establish parthood separately when claimed. |
| Which characteristic of the whole is claimed? | `C.16` and `A.19`; `C.29` when a mathematical representation-choice, transfer or reliance question remains unresolved | Recover the bearer, characteristic, assignment or value, and scale, together with any threshold, aggregation or inference rule, and lens-use boundary required by the claim; identify any missing basis needed for that claim. |
| What lets us inspect the claim? | C.2.1 for the account, A.2.4 for evidence or status use, A.10 for a source-to-use question, B.3 for assurance, C.29 for a mathematical lens, E.17 for a publication face | Identify the account and the evidence, assurance, description, representation, source or publication relation needed for this use. For architecture descriptions apply their specific pattern. |

If a fact is missing, check that at least one possibility remains. Do all the possibilities support the same conclusion and the grounds you must give? If so, return it with those grounds. Otherwise return the established contribution and identify the missing result that could change the answer.

#### B.1.2:4.2 - Select A Structure Only When The Joint Organization Matters

When a decision depends on several results together, explain how they combine for that decision. In a design comparison, the relations and constraints stipulated for each option can warrant a conditional conclusion. When the claim selects a `U.Structure` under `A.22`, identify the subject whose organization is selected. Establish its independently identified constituents, the relation occurrences that obtain for that subject, the applied constraints and the named selection-use frame with its admissible conclusion or action and stop or return condition. Relations between elements of a design can be present before the designed assembly exists.

The selected structure is non-agentive. Selecting it does not establish systemhood or the relations being selected. A diagram or other representation can express the selected organization; its form alone supplies none of the four discriminators.

#### B.1.2:4.3 - Make Interface Choices About Crossing Relations

Trace the recipient’s work to the step that uses an outside contribution. Try continuing without it, then with what the provider could supply. Note what the recipient could do in each case and when the contribution would have to arrive to help. Identify the endpoints, what each party can choose and what could prevent delivery. Distinguish an obligation, a working means of fulfilling it and an actual delivery. Apply §4.1 when choosing whether to expose a crossing, give it a namespace, bring the work inside, exclude it or keep the current arrangement. Who will meet each obligation and deliver the information to the right endpoint?

**Can the recipient secure what the job requires?** Suppose the recipient knows the job and can make just one request. For each available request find what the provider might deliver, including late or missing delivery where possible. Count items delivered together as one outcome. Use nonempty lists for a small menu. For a larger one try the intended request first. A bound covering its entire range can establish a guarantee. A bound that allows a violation leaves the question open until we know whether the violation can actually occur.

State what the recipient is trying to achieve. Mark each outcome that would suffice for that job. For a promise, make a separate set of marks against its terms. Read each set of marks for its own question. For a request to guarantee the result in question, every possible outcome of that request must have the corresponding mark. If all have it, that guarantee holds. One possible failure defeats its guarantee. A missing fact about an outcome matters if it could change the answer.

**What must we agree before committing the whole?** Work back from each promise to the outside contributions it needs and when. Keep alternative ways of meeting the promises together (B.1 §4.4). For requests drawing on one supply, apply the provider’s terms to the requests together. Trace the deliveries to the work and resources they would share. What combinations could the provider accept, and what could it then deliver together? Ask for a missing fact or commitment when the answer depends on it. Include capacity already held for other work and any change triggered by the requests themselves. A guarantee for each request made alone leaves their joint fulfilment open.

Which histories are possible under the same proposed rules? For a promised chance of success, fix one feasible rule. For each circumstance the promise covers, calculate or bound the chance of success over the outcomes that can arise there ([C.11 §4.2.2](https://fpf.tools/C.11:4.2.2)). Check individual guarantees as well. For a guarantee covering every case over a bounded number of decisions, work back from the required results. Start with the last decision on each course. For each possible joint delivery, which actions would meet all the promises? Keep only actions that work across all deliveries the decision maker could still confuse at that point. Work back through earlier choices, keeping a choice only if it leaves a way to proceed after every possible response (C.43 §4.3). When the next decision maker may have forgotten an earlier choice or never learnt it, bring the possible histories together again by what that decision maker can tell in time. Require the same instruction wherever they cannot distinguish histories that remain possible together. If none works, reconsider earlier choices you can still set. An earlier rule may prevent the conflict. Where a choice must remain open, keep every promised alternative available from the same preparation, even if the same agent will decide later. Check the instructions together, including decisions made separately by several parties ([C.32.LCA §4.4](https://fpf.tools/C.32.LCA:4.4)). For continuing service, what must we be ready to do again after each delivery? Show that the starting arrangement supports it and that the same rule meets each demand in time while restoring readiness for every continuation still owed. Include any cumulative use of reserves. A plan for each finite stretch of work can assume different starting commitments.

Where no choice remains, find why. If an allowable delivery rules out every action, identify the shortfall and the terms that permit it. If the difficulty is deciding in time, group deliveries by the action that would work. Can the provider commit to one such group or tell us in time which group covers the delivery? Return the consequence to both parties while they can revise the proposal. Check what the revision would leave for the other promises (C.43 §4.1.1).

**Would a change of supplier preserve every guarantee?** For fixed outcome lists and jobs defined by acceptable outcomes, apply B.1.1 §4.4. For each old request find a new one whose possible outcomes are all on the old list. If none works, a job accepting exactly the old list exposes the loss. Check whether that job matters here. A supplier can retain the full range of deliveries and lose a guarantee by taking over the choice between them ([§5.0](https://fpf.tools/B.1.2:5.0)).

**How many requests must the service distinguish?** Suppose the recipient can choose any one request from a finite menu, each has a fixed nonempty list of possible outcomes and every set of acceptable outcomes can define a job. Keep one request per distinct list that contains no other list as a proper subset. Each discarded list contains a retained one, so a retained request can meet every job the discarded one secured. Conversely, each minimal list defines a job of its own. A new service with exactly the same guarantees must offer a request confined to that list. Any strict reduction would give a new guarantee, so it must offer the list itself ([B.1.1 §4.4](https://fpf.tools/B.1.1:4.4)).

A narrower commission can cost less. For each available request find all the required jobs it secures. Choose a set of requests that covers every such job and compare the costs of complete covers. If the provider already knows something about the job, a single request may secure different results under different information. For each job, check the full range of outcomes still possible under the provider’s rule and what each party can know in time ([§5.0](https://fpf.tools/B.1.2:5.0)).

For a sequence of requests, follow how each response affects the next choice (B.1.5.RS §4.3). To assess the recipient's own ability, identify which choices it must make without supplied answers (A.2.2 §2.1). To credit actual work, follow who chose the rule, what was ordered and delivered, and who used the result (A.22 §4.5).

#### B.1.2:4.4 - Characteristics of the Whole

Infer a characteristic of the system from those of its constituents only after the bearer, characteristic relation or assignment, scale, and aggregation or inference rule are selected under their subject patterns.

Use the way the constituents contribute to decide what to calculate (B.1 §4.4).

- For an additive quantity, identify what contributes once and what contributes on each use. Add non-overlapping contributions to the same total ([§5.1](https://fpf.tools/B.1.2:5.1)).
- For a limiting quantity trace what each indispensable element must withstand or supply to support the proposed performance. Where all must carry the same load, the smallest applicable rating bounds the load you can promise on those ratings. What the installed assembly can actually carry depends on its condition and the way it is used. For a shared load, follow the connections to find what sets each share. Can the operator choose the shares, or does the assembly determine them? If any division of a nonnegative load among finitely many elements is available up to their individual limits, assign each in turn as much as it can take of the remainder. If any load remains after the last assignment, every element has reached its limit. The load then exceeds the sum of the limits, so no other division could work. Otherwise the assignments give a way to carry the load under these assumptions. For an installed system establish which divisions its connections and controls actually allow. If the connections restrict the division, work out which shares can occur together for each available setting. To guarantee performance, find a setting or a way to adjust it in time that keeps every resulting share within its limit and meets the other conditions on the assembly ([C.39.SA §4.3.1](https://fpf.tools/C.39.SA:4.3.1)).
- For a logical property such as emergency stop availability, trace each way of obtaining the result back to the states of the parts and any outside contributions it depends on. Use the rule for the whole to check which combinations suffice. To show possible failure, find one admissible combination in which the property is false. If success requires at least one working alternative, look for a single situation in which each alternative lacks something indispensable. Check the whole rule too. If it calls for exactly one response, two simultaneous responses can also defeat it. For a capability, check which functions suffice together under the circumstances in question. A common dependency can disable several alternatives at once. Establish who can select and engage a working alternative in time.
- For an architecture characteristic identify which change in connections or allocation could alter the result even with the same parts.

Use C.16 and A.19 for the characteristic, scale and aggregation rule. Retain the assumptions, correspondence and limits of any mathematical lens (C.29). For capability, check the whole's coordinated performance conditions (A.2.2 §8). Reconsider whole identity under B.2 only if changed facts leave that question open and consequential.

#### B.1.2:4.5 - Functional Elements And Bearers

A functional element in a functional view is not automatically a system part. If the function is still to be found, follow what the recipient does to the first point where a change in what reaches them could affect their work (A.1.STM §§4.0–4.1). What could the assembly supply or prevent there? Vary what else might supply it. Keep the responses that would serve the intended use, including any the recipient must remain free to choose. If another source could take over or create a new need, reconsider which response, if any, the whole must supply. For a claimed function, start with the specified behaviour. Trace the response back to the operations and connections it needs. Use the design to locate proposed bearers. For an installed system, follow those connections on the equipment or in evidence of its operation. Compare any installation records with what you find. If the response fails, distinguish the assigned function from what each part still does. Identify each bearer under its own identity rule. Establish the allocation or realization and any claimed parthood separately. C.2.1 identifies a claim episteme when one must be cited; C.30.ASV qualifies an architecture structural view when that is the use.

Use A.6.F only to resolve an unclear function expression and A.6.M only to resolve module or interface wording. Neither pattern admits the bearer or establishes allocation or parthood. One bearer can realize several functions and one function can require several bearers when the domain relations support those claims.

