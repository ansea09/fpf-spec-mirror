---
chunk_kind: "child"
pattern_id: "C.32"
pattern_title: "Architecture Candidate Synthesis"
section_id: "C.32:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.32/C.32__005_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.32 — Architecture Candidate Synthesis"
  - "C.32:4 — Solution"
line_start: 88794
line_end: 88968
dependencies:
  - "A.10"
  - "A.15"
  - "A.19.CPM"
  - "A.19.SelectorMechanism"
  - "A.22"
  - "A.3.4"
  - "A.6.F"
  - "A.6.M"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.16.P"
  - "C.18"
  - "C.19"
  - "C.19.1"
  - "C.25"
  - "C.30"
  - "C.30.ASV"
  - "C.30.ILC"
  - "C.30.LCA"
  - "C.30.P"
  - "C.30.TFS-REL"
  - "C.31"
  - "C.31.ASAP"
  - "C.32.ACE"
  - "C.32.ACS"
  - "C.32.CONWAY"
  - "C.32.FAIL"
  - "C.32.HCS"
  - "C.32.LCA"
  - "C.32.MLAO"
  - "C.32.MWA"
  - "C.32.P2S"
  - "C.32.PAD"
  - "E.18"
  - "E.22"
  - "E.23"
  - "G.5"
  - "U.Structure"
keywords:
  - "CandidateArchitecturePalette@Project"
  - "architecture candidate synthesis"
  - "architecture characteristics"
  - "retained alternatives"
  - "selected structures"
  - "trade-off front"
---

### C.32:4 - Solution

**What has to work, for whom?** → Check whether this whole must continue and what those relying on it need during the change. → Follow the result back to a connection that enables or limits it. → Try supplying the contribution another way or removing the need for it. → Follow each design through to use under the same conditions. → Check which changes must remain possible here and in the larger whole, who must still be free to choose and when. → What can the next decision rely on? What could call for another design?

Use an adequate existing candidate account directly. If you have no design yet, start with the effect the recipient wants. If that is still unclear, try the recipient’s work with the means already available. Where it stalls, compare what reaches the recipient with what they would use at that step. Try supplying the difference in thought. If the work already succeeds, look for a delay, cost or risk the recipient wants to reduce. Try removing its source and check what the recipient could then do. Use step 4 to sketch a first arrangement that could produce the effect. Return to steps 2 and 3 as you identify possible parts and connections. To start from one current or proposed configuration, trace a required result or constraint through the selected structures: which bearer and relation supply it, and where does the arrangement fail, impose a material burden or leave feasibility unknown? Use the applicable change in the table below to construct a variant, then follow its changed inputs and connections through to the receiving result. C.32.MWA.PP supplies this tracing and construction for performance and provision; C.32.LCA supplies it for control, and [C.32.CONWAY §4.1.1](https://fpf.tools/C.32.CONWAY:4.1.1) for the influence of the division of design work or a wider constraint on development or production. Keep the incumbent when it is adequate, including as a comparison candidate.

Construct each alternative far enough to explain how it could deliver the same required result. Identify what changes hands, who or what performs the changed operation, and which other work depends on its output. Two drawings of the same connections can support different inquiries while describing one arrangement. A different assignment, interface or order of work counts as an architectural alternative when it changes an operative connection. When assessing an architect's work, identify which connections the brief already specified and which ones the architect constructed and justified. Selecting from supplied designs can answer a selection assignment.

The palette retains the configurations needed by the receiving question. `ArchitectureSynthesisFrame@Project` can expose their connections and `CandidateArchitecturePalette@Project` can retain the result. Selection, publication and decision remain separately governed uses.

Work in seven steps:

1. State the synthesis question and the intended next use. Which whole is to be organized, and what makes another eligible if the brief allows a replacement? Name any current C.30 architecture relations and selected structures that can change that question.

   **What has to stay the same?** Suppose a different whole could deliver the same result. Try the substitution in the recipient’s work. Check what would be lost and which agreements or prior findings rely on the original whole. The work can depend on this particular whole continuing, on a property another whole could also have or on uninterrupted delivery. Check each that applies.

   Where continuity of a particular whole is claimed or matters to a requirement, right or inference, apply its identity rule at each step and across the transition as a whole ([A.1 §4.2](https://fpf.tools/A.1:4.2), B.2 §4.0). Replacing a part can preserve the whole. If the part itself must continue, test its identity separately. If continuity would fail, locate the change responsible. Could another component take over a function while you keep the connection that preserves identity? Could a different order preserve it throughout? Check delivery during the transition whenever the use requires it.

   If the brief allows different wholes, compare them for the same work in use. Trace the limits on the old arrangement to what the recipients rely on, to the design itself or to an applicable rule or agreement. Carry over what still applies and establish any limits specific to the replacement. A family can delimit the eligible alternatives. Attribute each arrangement to the whole it would organize. Treat the family itself as one holon only when its own construction warrants that claim.
2. Explain the contributions of the structures needed to explain the choice. Start with the effect the recipient relies on and any proposal for producing it, using `A.6.F` for unresolved function meaning, and constructive module/manufacture or placement/deployment structures when they shape the question. Add control, flow, Method, Work, local-kind or classification, assignment, information, evidence or scale structures only when they change it. Send unresolved claim-bearing role wording through `E.10.ROLE`.

   For each candidate treated as feasible, establish which bearers can supply the required functions. A design that fixes an arrangement still has to meet the conditions of its commission. Distinguish a demonstration in one allowed mode from a guarantee over operating conditions or choices that remain open. For a guarantee, establish that the arrangement or a timely way of adapting it covers the required combinations, using the information and authority actually available. Retain unknown or failed feasibility for investigation or repair.
3. State the characteristics and any Q-Bundle slots that matter for the comparison, reusing existing criteria rows when available. Use C.32.ACS when a criteria-row construction is needed. Keep functional demand, characteristic, criterion, evaluation result and decision distinct.

   **Which decision constrains several characteristics?** Start with a result that matters in use. Check where the design falls short or leaves little margin. Even with ample margin, [where could a small change have a large effect](https://fpf.tools/C.30.ILC:4)? Trace each result back through the operations that determine it. What do the accounts share ([C.30 §4.5](https://fpf.tools/C.30:4.5))? Take one transfer, setting or call on a resource. [Trace its participants into the other view](https://fpf.tools/F.0.2.OA:4.2). Could we change one occurrence while leaving the other alone? Look for what would prevent that. One setting used twice, two settings kept equal by agreement and two settings that happen to match today give us different design choices. Check the proposed match against the [connections and order of work](https://fpf.tools/C.30.ASV:4.8). Hold the independent conditions fixed. Take one admissible choice for the shared decision. Try completing the design and work out the relevant characteristics for that same completion. Vary the remaining choices together where one affects another. If no completion works, find what prevents it or leave feasibility open (below). Repeat for the other admissible choices, or derive bounds if you can decide the question without enumerating them. When the arrangement must work across conditions, check that your choices can be made in time as in step 2. A change can improve several results together. Separate optima can also require incompatible completions. For each recipient, trace how a change in a characteristic affects their work. Use that effect to propose a limit or to identify a preference. Check the proposal with those affected where possible. If the priorities are unsettled, compare the alternatives under each plausible ordering of the priorities. Identify any trade-off that would change the choice. Keep the settings with a completion that delivers the results needed together and respects all binding limits. If none does, [look for a different way to supply the contributions](https://fpf.tools/C.32.MLAO:4).

   If none of the combinations found so far works, which dependency prevents the required combination? Does improving one result make another worse, or could removing one obstacle improve both? Trace what each use requires. Try separating decisions, changing what they share or changing where or when the dependency must be met. Check each new design against the same needs in use and all commitments and rules that still apply. Even within the same whole, which limits came from the old connection alone? Derive the limits of the new one. One workable combination establishes feasibility for the conditions it covers. To rule a design out, cover all its settings and permitted ways to complete them. Otherwise keep it open while comparing further proposals.
4. Generate candidate architecture configurations. For a first arrangement, start with what has to be delivered, kept working or established and when (A.3.1 §4.1). If you can examine how someone already achieves it, trace the effect to the operation that produces it. Otherwise compare the demand with what would happen unaided. For each shortfall, try using an effect the available parts can produce. For a claim, look for a rule that would establish it and work back to its premises. Sketch what any missing part would have to do. From the way the proposed process works, derive what it needs to start, continue and finish where required. Check whether the available participants or components could meet those needs together under the conditions of use. Try connecting them. Where a contribution is missing, work back from it in the same way or identify what still needs developing. To devise another arrangement, follow the required effect back to a contribution it depends on. Try supplying it through a different component or connection. Try changing the interaction so the contribution is no longer needed. Trace each proposal forward through the affected uses. Where relevant, vary the decomposition, allocation, A.6.F function bearing, bearer count, placement, interface grammar, a control or transformation-flow relation, Method use, future assignment conditions, an independently established responsibility relation, evidence scope, or information structure. Check who could authorize a bounded exception and what use it would preserve.

   **Must the next part wait?** What could it prepare before the previous part finishes? If the missing input is the state left by its predecessor, try working out how this part would change each state it could receive. Could it pass on that rule? Combine neighbouring rules by using the result of the earlier one as the input to the later one. If the parts have what they need to prepare their rules independently, try preparing them in parallel ([CMP.2 §4.3](https://fpf.tools/CMP.2:4.3)). Check when each intermediate output is due and what still has to wait. Include the cost of storing, combining and passing the rules.

   **Must we revisit the whole history for each new answer?** Take what an earlier input contributes to the answer. Which part depends on the later request? Try collecting what can already be calculated into a state you can update as each input arrives. [Can a recurrent block do the work of attention](https://fpf.tools/CMP.3:4.2)? If a later request could [expose a lost distinction](https://fpf.tools/C.34:4), trace which earlier items it needs. Try preserving direct access to those items and summarizing the rest. Show how to combine both contributions before counting the saving.

   **How much of the search do we need?** For one design, stop at a complete assembly that meets the requirements and that the participants can put to use. For a promise to keep choices open, check what could still be selected *after the same preparation*. For a complete catalogue, estimate how much you would have to deliver even if finding each design were free. Each independent choice with two settings doubles the number of entries if both can be combined with everything else and all combinations must be shown separately. Count only distinctions required by the catalogue. Could you instead supply the choices and a way to recover a requested design from them? Check who would exercise that choice, what they can know by then and whether they can combine the parts with their actual resources. Use [C.29.2 §4](https://fpf.tools/C.29.2:4) to compare the work and the means. If the catalogue itself is owed, agree any change to that promise.

   **How can we find assemblies we have missed?** For a fixed division into finitely many parts, list the alternatives for each, including omission where allowed. Include each connection or setting that still needs a choice. Start with the choices already fixed. Take one choice still open and try every option for it, keeping the partial designs separate. Check each restriction as soon as the choices it depends on are known. Drop a partial design only when no completion can work. Repeat for each surviving design until every choice is settled or no proposal remains. If the only restrictions concern single choices or pairs, decisive checks on those choices and pairs suffice. Every complete design passing them meets all the restrictions. Every acceptable design survives, since its own remaining choices provide a completion at each step. A shared limit can depend on several choices at once. For instance, any two of three simultaneous loads can fit the supply while the three together exceed it. Check the whole combination against the limit. If a necessary fact is missing, keep feasibility open. With finite lists of choices, alternatives and tests, each test terminating, this search ends. The result covers only the divisions and alternatives examined.

   **Can we find one design without listing them all?** For finite choices, give each restriction a table listing the combinations it permits on the decisions it uses. Include every restriction, including any common limit. For a decision that occurs in none, list its options separately. Join the lists by links forming a [tree](https://fpf.tools/F.0.2.OA:4.5) in which the lists mentioning any one decision are connected through lists mentioning it. To find such a tree, set aside a list whose decisions still used elsewhere appear together on one other list. Record the latter as its neighbour. Repeat down to a single list and put the links back in reverse order (F.0.2.OA §4.5). With such a tree, remove a combination if it has no match at some neighbour agreeing on all the decisions the two share. Repeat until nothing changes. An empty list rules out this design space. Otherwise start with any surviving combination and extend it along the tree. All the decisions shared with the design built so far come through the neighbour you are matching. A feasible assembly survives each removal because its own choices match across every link. This can save work when each list is manageable. A tree showing which parts belong together need not have this property for the restrictions. If one decision recurs on separate branches with no record of it between them, two matches can demand different settings for that decision. If no such tree exists, connect the lists by any tree. Carry each recurring decision along its paths. Extend each intervening row by all possibilities for the added decisions. This keeps every old solution and introduces no new one since every old restriction still applies. The lists can grow too large. Compare with the search through partial designs. Check separately [who could make those choices independently](https://fpf.tools/C.31:4.1.1).

   **Which changes must remain possible?** Establish [which combinations the parties must be free to choose](https://fpf.tools/C.31.IA:4.4). If two parties may change their contributions independently, take one permitted choice from each of two working designs under the same conditions. [Can you complete a design that combines those choices](https://fpf.tools/C.31:4.1.1) and meets the requirements? If you find a combination that rules out every completion, use the conflict to construct an alternative. What did one side rely on that the other can no longer supply? Could the connection carry it, could the receiving side obtain it elsewhere, or could the parties change the two sides together? A proposal that gives up a promised choice needs a change in the agreement. Check the resulting arrangement against all combinations still allowed, including joint changes by more than two parties.

   **Who may go first?** When both the old and the proposed designs work, can each team adopt its change whenever it is ready? What could a new part need that its old partner cannot supply? Which users could still encounter that combination? What could keep that use going? Try a temporary connection, a common supplier or a change to the [groups that must switch together](https://fpf.tools/C.31.IA:4.2). For a temporary connection, find the earliest occasion on which someone could rely on it and the conditions for withdrawing it. Include work already under way. If only a particular order works, who could secure it? [Compare a prescribed order with freedom to go first](https://fpf.tools/C.32:5.1). Even with [one fixed order](https://fpf.tools/C.32.MWA.RL:4.4), the supplier may be able to make several changes available together or offer the first one sooner. [Choose the first offer](https://fpf.tools/C.32.MWA.RL:4.1) from the earliest use it enables, what must stay available and what can still be offered next. If the recipient can choose when to adopt it, which continuations must remain possible after each choice?

   **Work back from the larger whole.** What must the part still deliver if the rest of the design can change? For each permitted arrangement of the rest, derive the contributions it can accept. Include any claim on the same time, staff or equipment. If both sides may choose independently, each contribution on offer must work throughout that range. Keep what all the arrangements can accept. A part can adapt to a request if its design allows it. If so, compare the whole response rule across the arrangements, including what can reach the part in time. If one contribution falls outside, find the arrangement that excludes it. Which operation there depends on the missing property? Could we change what that operation needs, or when it needs it? Work back from that operation to the earliest point when its actual prerequisites can hold. Seek a change in the dependency if the limit follows from what the operation consumes. Seek a change in provision if what it needs could be available in time but the arrangement fails to supply it. Test both together where each one alone leaves a shortfall.

   **How late can we leave the choice to the recipient?** For each option, work back to what must be ready when the provider learns of the choice. At each earlier commitment, what choices could the recipient still make, as far as the provider can tell? Find [one preparation that covers them all](https://fpf.tools/C.32.LCA:4.4.2). Could we prepare the common part, or have several alternatives ready? Check the authority, time and means for that preparation, including any work we will discard. If starting one option commits the recipient to it, we have moved the decision earlier. Does the agreement allow that? To see how late the choice can be made, compare the times for which a common preparation exists. If earlier notice can always be retained and acted on later without changing those options or obligations, a feasible time implies that all earlier permitted times work as well. Under that condition you can search for the boundary. Check whether it too is feasible ([§5.1](https://fpf.tools/C.32:5.1)).

   **Which orders of changes could we promise?** For each feasible plan find the set of sequences it can serve. Include all permitted overlaps, work already under way and the evidence needed for acceptance. The plan includes later instructions. At each decision they must work together using only what each participant can tell in time. Until the requests become distinguishable, any preparation must serve all the possibilities still open. One plan must cover all the sequences the promise allows. Taking the union across incompatible plans would give the provider advance knowledge of the request.

   To find the limits of the freedom available from a finite list of plans, keep the sets that no other plan strictly enlarges. Each discarded set lies within a retained set. To choose a plan for a particular promise, compare costs and losses across all the plans that cover it. A plan covering less may cost less. If none covers it, trace the first conflict. Could we change how we supply a shared operation, change what each replacement needs, or agree a different [grouping or order](https://fpf.tools/C.31.IA:4.2)? Return to [the product in use](https://fpf.tools/C.31.IA:4.5) to check the consequences ([§5.3](https://fpf.tools/C.32:5.3)).

   To keep the old options, follow the proposed change through the larger whole again. Check who can decide in time, what still has to be done together and what becomes of work already under way.

   **Can we keep the method?** Find the operation or ordering that the new arrangement would change. [Does the method already allow that variation](https://fpf.tools/A.3.1:4.7)? A different submethod may fit the same whole. [Check each use of the replacement](https://fpf.tools/B.1.5.RS:4.1). If the arrangement would change a method we promised to keep, try changing its provision instead. Could someone else perform the same operation, or could we have its inputs ready earlier? Check that the method and our commitments allow that change too. [Distinguish changing the rule from changing the arrangements for using it](https://fpf.tools/C.32:5.1).

   Modal candidate wording creates no assignment occurrence and proves no Work occurred. Use a WorkPlan, policy, commitment, permission, decision, or other truthful prospective object when one applies. For a claim about actual Work, establish each performer System and its assignment under A.13. Use A.15.1 to admit the dated Work and recover the Method followed. If the account or its user needs precise attribution, name that assignment occurrence and its declared species, then apply F.6.

   F.6 identifies neither assignment nor performer, missing or failed F.6 attribution alone leaves the Work intact while its independent A.13/A.15.1 grounds still hold, and an assignment never carries responsibility by itself.
5. Explain which connections you propose to change, which ones would still work and how you know. Trace the effects on each use to identify expected gains, known losses, compliance with constraints and material unknowns. Separately, compare what the description shows with what someone needs to know to use the design. If a necessary detail is missing, say when and how to recover it from the source. Leave the dependent claim open if the detail cannot be recovered in time.

   **How could a colleague use your account to propose a further change?** State what you replaced, where and what still has to reach the next operation. Take the characteristic at issue back to what determines it. For a shared block, how many settings must you provide separately, how many copies must be present together and how often is each used? Tying the weights of several layers can reduce the number of independent parameters while leaving all the calls in place. Trace each saving or extra cost to the work it affects. Give the conditions for your estimate and keep any measured result with the configuration and workload that produced it. [Could the same description fit a design in which the gain disappears](https://fpf.tools/C.30.AD:4.3)? Restore the missing distinction or qualify the conclusion.

   Start with the event or service the comparison concerns. Use the question, the agreement or the next step in the work to identify what counts as delivery or performance. If availability matters, establish when the recipient can first use the result. For ongoing duties, check what must continue to work and for how long. For continuing service, try a request at a time when a proposed change could interrupt it. Check any duty to stay ready even when no request comes (A.3.1 §4.1). The work can finish, be accepted and become available to its user at different times. For each alternative trace what has to happen before the event in question. Which gains can the next operation use, and which will disappear in a wait common to the alternatives? For a finite nonempty set of prerequisites that stay available, take the last readiness time, including the performer’s, if work starts as soon as all are ready. Add the duration to obtain the finish. For uncertain readiness, compare the designs on each range where the limiting prerequisite stays the same and check for changes of order within it (E.7 §4.1, §5.1 below). Compare the alternatives under the same external circumstances and with the same available resources. Follow how each design changes the load and resources left for other work. Apply each binding acceptance criterion within its scope. A gain on one operation can trade against a loss on another ([§5.1](https://fpf.tools/C.32:5.1)). Compare the candidates under each operating condition that the evidence still allows. When the same choice holds throughout, carry it forward with that range of use. If the choice reverses, compare the circumstances that produced the two answers. Which circumstances can the decision maker distinguish in time? For those still indistinguishable, is there an acceptable choice in common even if the preferred design changes? A preference among the candidates examined extends to all eligible configurations only when the comparison covers them or an applicable bound rules the others out.

   **Could we meet the deadline by changing where the data or the work go?** Follow one request back from the result due. Which operation first needs each input? Compare moving the input to the operation with doing the work where the data are and sending the result. What could we prepare before we know which request will arrive? For a later calculation, [try sharing an earlier result](https://fpf.tools/CMP.3:4.2). Where the data have to stay available, follow each copy from allocation until the last reader can release it. Could we discard a copy earlier and [recover what that reader needs in time](https://fpf.tools/CMP.3:4.4)?

   Now keep one proposed placement fixed. At each device count what occupies memory together, including buffers and the means of choosing a route. In a mixture of experts, weights can occupy memory even when the router sends no token to that expert. For each token, which experts could provide an acceptable contribution before it is due? If each token needs one place, each place can serve one token, the places can be used together and each pairing can be judged on its own, [try assigning the tokens](https://fpf.tools/C.32.MWA.PP:4.7.1). A group with too few places shows where to try another connection, another copy of an expert or a change in when the inputs arrive. For a token that needs several experts, check which groups of contributions can be supplied together. Check what the routing rule can actually select with the information and time it has. If changing the expert changes the answer, establish whether the new answer will serve.

   Rework the timing and [joint demand](https://fpf.tools/C.32.LCA:4) for the same arrangement, including transfers and what happens to requests that wait, take another route or go unserved. A fixed assignment needs to work in every situation the router cannot distinguish when it commits. If placement must precede knowledge of the workload, can one placement support the promised responses across all the workloads still possible? If freeing the memory would force a late transfer, try changing what the receiving operation needs (§4, step 4).

   **Which earlier findings still apply?** A change can invalidate a finding about the same whole. A result established for a range of arrangements can cover a replacement. Check what the argument or permission covered. Apply all the changes together to the premises it used. What follows for this candidate? If the old argument fails, look for another sufficient one. Give the grounds that now support the conclusion or leave it open. A requirement for a particular proof or approval still needs to be met. If several uses call for a check, what would let one examination serve them all? Match what was examined, under which conditions, to what each use requires. Establish whether each may rely on the same evidence. Retain the local checks still needed. Include the work to make the finding usable in each place and to check it again after a change ([§5.1](https://fpf.tools/C.32:5.1)).

   If continuity is uncertain, retain what follows either way. Where the answer changes, identify what would settle the question. If the brief requires the original whole, a proposal known to replace it could satisfy only a revised brief. For a changed arrangement use the rule for the property at issue. For a single known use of a source, see A.10. To find and reassess uses of a changed source, see [A.10.1](https://fpf.tools/A.10.1).
6. When a front, archive, search result, or pool-treatment policy is being used, cite `C.18`, `C.19`, or NQD and OEE support as generation or retention support only. Keep the C.32 candidate content separate from archive work, front membership, pool treatment, selected-set result declaration, publication, and local choice.
7. Stop when the palette supplies the candidate content needed by the receiving question, such as comparison, archive use, selected-set declaration, publication, choice or repair. That content need not perform the receiving operation in advance.

Together these contributions explain how the proposed relations make a configuration possible and what they constrain. Ordinary prose or rows can carry that account. Cite a defining rule through `relationFunctionClaimRef` only when the interpretation or receiving use depends on its identity; a pattern citation normally suffices to locate the rule. Name an evolution window when the expected use or comparison assumptions depend on that range of change.

**Architecture-characteristic improvement loop.** A completed palette can finish the current question. Reopen synthesis when changed characteristic pressure or feedback warrants another configuration. The practitioner uses characteristic pressure or criteria from `C.32.ACS`, `C.31`, `C.25`, `C.16`, `C.16.P`, `C.31.ASAP` or a local Q-Bundle to construct selected-structure changes, stating which characteristics should improve, whose work would benefit and which other uses could suffer. Recheck any limits protecting those uses.

`ArchitectureCharacteristicImprovementLoop@Project` is a local feedback record for reopening C.32 synthesis when characteristic pressure changes.

Keep each receiving claim with its subject pattern:

- Criteria rows stay with `C.32.ACS`;
- Q-Bundles with `C.25`;
- scale preference with `C.31.ASAP`;
- measurement with `C.16`; and
- eval programs and eval results with `C.32.ACE`.

Improvement-question framing and repeated-improvement method stay with `E.22` or `E.23`.

Use `A.19.CPM` for comparison, `A.19.SelectorMechanism` for set-returning selection, `G.5` for selected-set result declaration, `C.11` for local choice, and `C.32.PAD` for a project architecture decision. For publication, use `E.24.PUB` for occurrence and audience availability, with `E.17` when a source-backed face and return are needed.

In this loop bring the changed demands on the architecture into C.32 and return the resulting alternatives. Does a new evaluation, a change in which candidates dominate, a retained or rejected alternative or a return to a source change what you need to configure? Reopen synthesis when it does. A change in what users need or a newly discovered dependence can also require another arrangement even if every existing proposal keeps its rating.

To use an evaluation result as feedback, recover the bearer, criterion or characteristic, scale or qualitative basis, affected structures and conditions of comparison. [What has the evaluation established](https://fpf.tools/C.32.ACE:4)? A loss of margin can rule out an intended extension while leaving the present design usable. Find which operation or combination would exhaust the margin. Check what would have to run together. Try spreading the load over time, sharing it with another provider or changing what the work consumes. Follow the proposed extension back to the use that calls for it and try meeting that need another way. Compare the resulting options under the same demands and allowances.

```text
ArchitectureCharacteristicImprovementLoop@Project:
  projectWorkOccurrenceRef?: U.EntityRef constrained to U.Work
  architectureSynthesisProjectUseRelationRef?: U.RelationRef resolving to the synthesis-feedback or work-use relation
  describedHolonRef:
  currentArchitectureCharacteristicPressureRefs:
  architectureCharacteristicCriteriaSetRef?:
  architectureCharacteristicCriteriaRowRefs?:
  synthesisQuestion:
  candidatePaletteRef:
  architectureCharacteristicEvalResultRefs?:
  changedSelectedStructureRefs:
  improvementClaimPatternLocator: C.32.ACS | C.32.ACE | C.31 | C.25 | C.16 | C.16.P | C.31.ASAP | other pattern for the next question
  nextSynthesisQuestion?:
  sourceReturnCondition?:
```

| Synthesis position | Typical selected structure | What it contributes | First pattern for the next question |
|---|---|---|---|
| Functional demand | `FunctionalStructure` | A.6.F-recovered functional demands, dependencies, constraints, and candidate bearer pressure. | `C.30.ASV`, `A.6.F`, `C.30.TFS-REL` when flow relation is current. |
| Constructive bearer | `ModuleInterfaceStructure`, material, manufacturing, or component relation. | Candidate modules, interface grammar, substitutability, variation slots, and fabrication burden. | `A.6.M`, `C.31`, `C.30.ASV`. |
| Placement and locality | `PlacementDeploymentStructure` or `MaterialSpatialStructure`. | Location, latency, access, environment, maintenance, and source-return burden. | `C.30.ASV`, domain pattern when current. |
| Control and flow | `ControlStructure` and `TransformationFlowStructure`. | Feedback, supervisor relation, rate, flow relation, crossing, and transformation relation. | `C.32.LCA` for constructing and comparing control arrangements; `C.30.LCA` for control-description or view adequacy; `E.18`, `C.30.TFS-REL`, `C.27.TA` for timing and `C.27` for what it supports. |
| Method, Work, local-kind or assignment, information, and evidence | Method and Work structures; relations among local system-role kinds, classifications, or assignment structures; direct allocation or responsibility relations; information and evidence structures. | Prospective enactment burden, independently established responsibility, data custody, evidence reuse, assurance pressure, and source return. | `E.10.ROLE` for unresolved wording; A.2 and A.2.1 for recovered kind, classification, or assignment; A.15 for actual Work, with F.6 only when precise assignment-bound attribution is expressly consumed; the admitted direct domain predicate or missing governor for responsibility; `A.10`, `B.3`, `C.25`, and `C.31` when those claims are current. |

Candidate architecture changes are local C.32 entries for candidate configurations. They are not FPF work occurrences, method steps, or receiving-pattern claims. A change is admissible only when the selected structure being changed is named.

| Architecture-change kind | Constructive use | Minimum repair against overread |
|---|---|---|
| `configurationSynthesis` | Coordinate several selected structures into one candidate architecture configuration. | Explain how the selected structures work together. For an improvement claim, identify the alternative, characteristics and grounds. |
| `functionalAllocationChange` | Change the candidate A.6.F bearer or the module, Method, Work, local kind, separate System-classification judgment, assignment, control, or other structures that constrain its functioning. | Keep the functional predicate and bearer distinct from every neighboring structure; unresolved “role” wording goes through `E.10.ROLE`. |
| `functionBearerFeasibilityRepair` | Repair a candidate whose functional structure names a required function that no admitted bearer can bear under module, placement, resource, control, or evidence constraints. | Add or change an A.6.F bearer, split the function, change placement or resource access, change the direct control or responsibility relation, or reject the candidate. If a lower demand would make the candidate feasible, take the proposed change to the authority that owns the commitment. Compare against the demand in force until that authority changes it. |
| `functionBearerConsolidation` | Transfer a required function onto an existing bearer under the selected-structure constraints, remove a support bearer, or propose one more general bearer for several functions. | State the functions transferred, the bearer removed or generalized, the affected architecture characteristics, the lost options, and the BLP scale window or waiver when scale advantage is claimed. |
| `structuralSubstitution` | Replace one selected structure with another candidate structure. | Follow the same use through both arrangements. Name the parts that must still work together, how they could do so and which uses would be limited or lost. |
| `relationRetargeting` | Change an affected relation endpoint, direct responsibility relation, system-role assignment, dependency relation, admissible-use boundary, or source-return relation. | Name the relation kind and its predicate before using the change in a candidate; if a needed responsibility predicate is absent, record the missing governor. |
| `architectureInfluenceCorrespondenceSynthesis` | Coordinate candidate structures when an independently typed architecture or other source constrains transformed-side architecture content for a changed referent. | Use `C.32.CONWAY:4.1.1` to recover the operative constraint and construct applicable changes; name the changed referent and any independently grounded A.3.4 transformation separately; name each typed influence source by kind and its direct relation when an influence occurrence is asserted, otherwise keep the pressure synthesis-local with its `missing-governor`, unresolved-grounding, or false-predicate disposition; for each actual architecture side keep the C.30 holon, obtaining `ArchitectureRelation`, and selected `U.Structure` visible, and keep modal content in `ArchitectureClaim`; then prepare influence-source-side, transformed-side, joint, or bounded-mismatch candidates with affected architecture characteristics, expected gain, known loss, any needed source-return condition, and the pattern for the next question. |
| `decompositionOrAllocationChange` | Propose reallocation of a module, future assignment condition, Work boundary, evidence relation, data custody, control relation, or variation slot across structures; retarget responsibility only through its direct domain predicate. | State the proposed boundary, participant conditions, prospective object, and migration burden. Do not create an assignment or Work occurrence from candidate wording; return the missing governor when the needed responsibility relation has no current predicate. |
| `placementOrDeploymentChange` | Change locality, deployment, material placement, installation, or maintenance access. | Name the affected structure and the latency, access, source-return, or environment burden. |
| `flowOrControlVariant` | Change transformation flow, control depth, rate band, feedback boundary, or mediator relation. | State the timing, control, observability, or accountability burden created by the change. |
| `interfaceGrammarChange` | Narrow, split, widen, or stabilize an interaction boundary. | Apply `A.6.M` when module-interface relation repair is current. |
| `declaredScopeOrCompositionScaleChange` | Propose a change in how constituents are grouped in the identified whole, or split, merge, add or remove a declared scope. Identify the affected constituents, whole or scope in the candidate. | Name the affected reference, use `C.30.STRAT` when the wording is only a stratification term, and use `B.2` only when whole reidentification is current. |
| `boundedException` | A residual may cost more to remove than the benefit justifies. | Check the commitments and authority to accept it. State what the exception covers, when to reopen it and which rule would govern a wider use. |

**How do we decide what to change first?** Trace the required function to its proposed bearer. Check how the bearer gets its inputs and performs the function there. Follow its output to the operation that needs it. Establish separately what any acceptance procedure calls for, who may allow an exception and on what grounds. When the bearer cannot supply a usable result or qualify for that use, keep the intended effect fixed and try another allocation. When the grounds are missing, establish what evidence would decide between keeping and changing the arrangement ([§5.2](https://fpf.tools/C.32:5.2)).

**Which designs could we be overlooking?** Ask who can propose a division of the system that cuts across the division of design work. Who could work out its consequences for all the parts? Where a promising architecture needs a different arrangement among designers, [work out which decisions and communications it requires](https://fpf.tools/C.32.CONWAY:4.1.1). If you want to make that design easier to pursue, consider the inverse Conway maneuver. Trace other constraints on production, verification or approval separately. For a claim that one architecture influences another, use `C.32.CONWAY` to identify the relation.

To explain the search, name the design decision, the alternatives open to the designers and what helped or limited their exploration. A question about that search can end with competing explanations and what would distinguish them. For a proposal to change something, a report of a change or an exact pair under [C.32.CONWAY §4.2](https://fpf.tools/C.32.CONWAY:4.2), establish the following.

- Identify what would change or did change. Establish any actual transformation separately under A.3.4.
- Identify each influence source by kind. Give the direct relation for each occurrence you assert.
- For each actual architecture, name the C.30 described holon, obtaining `ArchitectureRelation` and selected `U.Structure`.

Modal architecture content stays in an `ArchitectureClaim`.

In the C.32.CONWAY frame for a proposed or reported change, distinguish an absent kind or predicate (`missing-governor`), unresolved facts and a predicate that fails. None supports an exact pair row.

For a candidate change, say which side would change, which characteristics are at stake, what you expect to gain, what you would lose and when you need to return to the source. Consider changing either side or both, or accepting a bounded mismatch.

When developing alternatives, keep the candidate palette as the C.32 result. Use `C.32.CONWAY` for the explanation of the search and, where relevant, the change frame or an exact pair row.

Influence alone supplies no acting System, local system-role kind, System-classification judgment, assignment, Work, changed-referent identity, or transformation participation. Transformation, acting and Work attribution, exact influence, transformation-flow, and module-interface claims belong to `A.3.4`, `A.12`, `A.2.1`, `A.15.1`, `F.6`, the direct influence pattern, `E.18`, `C.30.TFS-REL`, or `A.6.M` when current.

Where you rely on a match, identify what corresponds in the designs, accounts or actual arrangements. Check by the rules of the field which connections, conclusions or possible actions carry across the match and in which direction. Use `C.34` to judge whether that suffices for the proposed use. Use `C.29` when mathematical representation choice, transfer or reliance is unresolved.

A richer dossier is optional. Open it when source views, relation notes, measurements, C.29 lens outputs, evidence or failure repairs affect the next architecture use. Ordinary use needs one recoverable account per configuration; a row is one convenient form.

**Downstream use.** The C.32 result is architecture-specific candidate content. Use `G.5` to declare a selected-set result, `C.11` for a fixed local choice, and `C.32.PAD` for a project architecture decision. Use `C.18` or `C.19` for archive, front, pool-treatment, or generation policy when that claim is current. Use `C.30.AD` for architecture-description work. For publication, use `E.24.PUB` for occurrence and audience availability, with `E.17` when a source-backed face and return are needed.

**Stop condition.** Stop when the palette supplies the selected structures, proposed changes, gains, losses, constraint fit and relevant limits needed for the next use. Retain source return where it protects that use.

**Lowering and return.** A single visible configuration can be the starting point for synthesis; use :4 to construct another configuration only when the question needs it. Recover a missing architecture claim through C.30 or candidate content through its available source or description. Repair an unqualified feasibility, gain or loss under C.32.FAIL, retaining the supported content and identifying what remains unknown.

When an adequate palette or retained configuration answers the synthesis question, stop; continue to comparison, selection, publication, choice, decision, evidence or assurance only for the receiving question that remains.

Reopen C.32 when a criteria row, eval result, retained alternative, front relation, source-return trigger or source-currentness change alters the structures under pressure or acceptable loss.

