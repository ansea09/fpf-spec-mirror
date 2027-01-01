---
chunk_kind: "child"
pattern_id: "C.32.MLAO"
pattern_title: "Architecture Candidates to Reduce Cross-Scope Residuals"
section_id: "C.32.MLAO:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.32.MLAO/C.32.MLAO__005_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.32.MLAO — Architecture Candidates to Reduce Cross-Scope Residuals"
  - "C.32.MLAO:4 — Solution"
line_start: 91318
line_end: 91391
dependencies:
  - "A.10"
  - "A.19.CPM"
  - "A.19.SelectorMechanism"
  - "A.6.M"
  - "B.2"
  - "B.2.P"
  - "B.3"
  - "C.11"
  - "C.18"
  - "C.19"
  - "C.19.1"
  - "C.29"
  - "C.30.ILC"
  - "C.30.LCA"
  - "C.30.STRAT"
  - "C.30.TFS-REL"
  - "C.31"
  - "C.31.ASAP"
  - "C.32"
  - "C.32.ACE"
  - "C.32.ACS"
  - "C.32.CONWAY"
  - "C.32.FAIL"
  - "C.32.PAD"
  - "E.10"
  - "E.10.ARCH"
  - "G.5"
keywords:
  - "Pareto front"
  - "conflict between local and whole outcomes"
  - "declared scope"
  - "former search term “multilevel architecture residual optimization”"
  - "holon scale"
  - "ideality pressure"
  - "residual-reducing candidate frame"
  - "scale amenability"
  - "stepping stone"
---

### C.32.MLAO:4 - Solution

Develop candidate changes around one recoverable residual; record them in the form needed for their use.

Work in eight steps:

1. Start from a `C.30.ILC`-compatible residual triage.
2. Name the affected composition scales or scopes and the selected structures that carry the residual. Supply declared refs when the receiving use requires them.
3. Explain why reducing the residual matters. Reuse adequate architecture-characteristic criteria and Q-Bundle slots; develop missing criteria through `C.32.ACS` when needed for the proposed use.
4. Develop or reuse a C.32 candidate palette. Investigation of a candidate may expose structure or criteria not yet understood.
5. For each candidate, state the residual it is expected to reduce, why changing the selected structure would reduce it, and the characteristics or criteria affected.
6. Assess the new burden, loss, exception, or source-return load that the candidate could create within the declared evolution window. State what is expected and unresolved; if none is identified, say which affected structures, scopes, and criteria were inspected.
7. Record the evolution window and any support that only keeps candidate plurality or directionality alive, such as NQD, OEE, an archive or front, stepping-stone retention, ideality, or BLP.
8. Stop at the frame, or name the pattern for the next question when a later claim is current: use `A.19.CPM` for explicit comparison, `A.19.SelectorMechanism` for set-returning selection, `G.5` for selected-set result declaration, `C.11` for local choice, `C.32.PAD` for an architecture decision, `C.30.AD` for architecture-description work, and `C.29` for a remaining question about choosing, transferring, or relying on a mathematical representation. For publication, use `E.24.PUB` for the occurrence, form, carrier, audience, bounded use and availability; add `E.17` when a source-backed face and return to source are needed.

**Which conflict or loss would ease, and how?** Follow the change through all the contributions that must coincide. After a split, which contributions still depend on the same resource, rule or decision? Could each group change its part on its own, test it on its own and put it into use while the other parts stayed as they were? Check each freedom separately. For independent changes, derive [which mixtures have to work](https://fpf.tools/C.31.IA:4.2). For a return to the previous arrangement, follow [what the new one has already put into circulation](https://fpf.tools/C.32.MWA:4.3.1). Use steps 2–6 for the affected scopes, structures, criteria and possible new burdens. Name what could still be done, what would be lost and which changes would now need another group’s help or agreement. Leave any dependent conclusion open while a premise is missing.

**Change the connection that makes the conflict unavoidable.** Start with [a set of demands the present arrangement cannot meet together](https://fpf.tools/C.30.ILC:4). Keep the demands fixed. For each shared decision, find which choices the separate uses would allow. If the uses have no choice in common, try giving them distinct decisions. How many settings would suffice? Suppose we can group the uses freely, each allows a nonempty closed interval of available settings with finite endpoints on the same scale and any common setting serves the group. For a finite list [take the lowest upper limit](https://fpf.tools/C.29.1:4.5.1). Give that setting to every use whose interval includes it. Repeat with the uses left over. Each interval that supplied a limit lies entirely below the next such interval, so none of those uses could share a setting. This gives the fewest distinct settings. Can the design provide them, and route each use to its setting in time? If the split itself changes the permitted ranges or creates a common load, work them out afresh. If a choice could serve them all but the work needed to supply it will not fit, change how that work is provided. Check the new arrangement against the other demands as well. A conflict can involve several decisions whose separate ranges look adequate. Keep the permitted combinations when working back to what must change.

**What should change when earlier work limits the later choices?** With the current arrangement, trace how a local improvement commits a resource, preserves a setting or rules out another configuration. Which later use loses an option, and at what point could someone still keep it? Compare the courses that remain possible after the early constraint ends ([C.30.ILC §4](https://fpf.tools/C.30.ILC:4)). If the choice can be made later, try postponing it until the participants can tell what they need. If the commitment must be early, trace each possible later demand back to what would already have to be available. Try preparing what all can use and reserving time or capacity for the rest. Check that one preparation can serve all the demands you cannot yet distinguish and that you can finish on what you will learn later (C.32.LCA §4.4.2). Try leaving each part of the commitment open in turn, then check the choices left open together. There may be several ways to do this without giving up any more freedom than necessary. If a commitment has already been made, work back from the lost option to what it would take to recover it. Include the work of recovery, any interval without service and what else depends on the old choice. Compare the resulting proposals under the same later demands. An arrangement that performs well once reached can still be unusable if the transition defeats a protected use.

**Could a change in the organization open another design?** Where must the designs of the parts match? Could the designers use an existing agreement, or could one group adopt the other’s interface? For an unresolved choice, find who could have raised it, who could still revise each design and how they could reach agreement. Before attributing a lost alternative to the division of design work, check [which routes were actually available](https://fpf.tools/C.32.CONWAY:4.1.1). If none served, propose a way to explore the alternative. What could the groups change within the present division instead? If they already developed the design, find what prevented its use ([§5.1](https://fpf.tools/C.32.MLAO:5.1)).

**Should we assign shares in advance or let the participants draw on a common supply?** If the parts can draw for themselves, derive [which draws can occur together](https://fpf.tools/C.32.LCA:4.4) under their actual permissions and information. Who, if anyone, must know the whole demand? If one holder must make a final allocation, use the following calculation. Take the period the allocation must cover. Trace which jobs can coincide and which choices the participants may still make. Form cases from demands that can occur together, including coordination. Keep separate any differences in what the participants could know or do in time. For this calculation assume a finite list covering all such cases (the conditions below), one fixed supply and a minimum for each part in each case. Trace each part’s work to what it must draw on that supply. To justify a minimum, show both how the part could manage on that amount and why less would fall short. Assume the amounts add, division is unrestricted and any surplus can go unused. The totals below are lower bounds. They suffice if the parts can work together at their minima with what each can learn in time under the proposed allocation.

* For shares fixed before the condition is known, give each part its largest requirement across the conditions. Their sum is necessary because each share must cover its own peak. Check what each part would do with that same share across conditions.
* If the holder knows the condition in time, add the requirements in each condition first. Take the largest sum. With partial information, find fixed shares for the conditions still possible on each observation available to the holder. Take the largest total across observations.
* For a final allocation, which conditions must the holder distinguish? First compare the sum of the individual peaks for all conditions with the supply. If it fits, those shares need no additional information to fit. Otherwise, for each part pick one condition in which it needs its largest share. Keep just the conditions you picked. They still demand exactly the same shares, so there is a conflict involving at most as many conditions as there are parts. With two parts, checking single conditions and pairs suffices for this calculation. To see which of the conditions you picked you actually need, try omitting one, recompute the peaks and keep the omission only if their sum still exceeds the supply. Try each of the picked conditions in turn, stopping at once if only one remains ([C.30.ILC §4](https://fpf.tools/C.30.ILC:4)). The conditions left form a minimal conflict. Together they force the shares over the limit, but dropping any one of them would suffice to fit. If removing a condition would have made the shares fit, removing it after further omissions still would, because none of the peaks can rise. One such search need not expose all conflicts. Repeat it on any group of conditions still possible on a single observation for which the shares would exceed the supply. For each such conflict, every observation must let the holder rule out at least one of its conditions. This splits the group even when different observations leave overlapping sets of conditions possible. If every such minimal group is split, the calculated shares fit on every observation. Any excess would contain such a group. A single condition over the limit defeats even a fully informed allocation. Compare the saving with the delay, authority and means needed to reassign the resource.

**Will the proposed allocation work?** Check each part’s choice of action on what it will know, including its own share. Even a holder who can tell two conditions apart might assign a part the same amount in both. Could it need different instructions? If the minima fail together, seek other allocations and [local rules that work together](https://fpf.tools/C.32.LCA:4.4) across all observations. If all you have is a bound, distinguish a proven sufficient supply from a minimum no arrangement could improve on. If supply falls short, trace what the parts use it for. Could [one check serve several uses](https://fpf.tools/C.32:4)? Recalculate the demand including preparation, conversion, local checks and any repeated work ([§5.1](https://fpf.tools/C.32.MLAO:5.1)). Could the parts change when they need the resource or how they obtain it?

**Should the work be split or should someone mediate?** Identify what one party needs that the other cannot supply under the current conditions. If different demands could each be served separately, find who could distinguish them before routing the work. Check which commitments and limits would still be shared. If an intermediary could change the contribution, derive what it must return from what the recipient needs to do or establish. Which inputs would let it produce that result? Test both new connections together, including delays, failures and what happens if the same intermediary is needed elsewhere. If the available inputs leave incompatible results indistinguishable, changing their form alone cannot help. [Work back to the missing observation or decision](https://fpf.tools/C.32.LCA:4.4).

For a claim of improvement across scopes, identify what is being compared and for whom. Recover the work each proposal entails, what can proceed concurrently and what determines completion. Compare each change with the same starting arrangement. For the same work, compare frequencies under each design on a common mix of incoming cases with the same rules for counting and accepting them. If the design changes which cases arise or reach a check, follow the same incoming work through both designs. Holding the later mix fixed could hide that effect. To attribute a difference to the design, establish how the change would produce it and account for other changes that could explain it. When the mix is unknown, compare the alternatives for each kind of case. Include shared costs and interactions across cases. Use the applicable rules, records or bounds to restrict the possible mixes. If the conclusion holds across them, the exact frequencies can remain open. Otherwise identify which frequencies could change the answer and establish them or give the conditional results. Examine the effects of changes to the counting or acceptance rules separately ([§5](https://fpf.tools/C.32.MLAO:5)).

| Candidate change family | Consider when | Proposed repair and what to examine |
|---|---|---|
| `splitScope` | One scope carries incompatible tempo, functional demand, constraint, or admissibility condition. | Try separate units. Check what they still have to coordinate. |
| `mergeScope` | Mediation creates more burden than separation saves. | Remove the boundary. Check for new coupling. |
| `addMediator` | Direct cross-scope dependency is brittle. | Introduce an intermediary. How could it fail? |
| `addControlStructure` | Rate, feedback, policy, or supervisor conflict persists. | Adds or changes control relations, states timing burden, and names any direct control-responsibility predicate with actual participants; if none is admitted, records the missing governor instead of inferring responsibility from the control structure. |
| `addInterfaceGrammar` | Variation grows through unmanaged interface variants. | Names allowed variation, conformance expectation, and exception risk. |
| `repairFunctionBearerGap` | A residual-reducing functional change has no feasible bearer at the affected composition scale or within the declared scope. | Proposes or changes a feasible bearer, splits the function, changes placement, resource access, or control relations, or rejects the candidate. Any responsibility change uses its direct domain predicate; if none is admitted, record the missing governor. |
| `addEvidenceScope` | Reusable candidate bearer lacks reusable evidence scope. | Makes evidence maintenance part of the candidate. For a current evidence use, apply `A.10` for source recovery and bounded reliance, and the applicable subject rule to judge whether the evidence supports the named claim or satisfies the applicable condition for acceptance. |
| `addWorkMethodScope` | Repeated work remains bespoke because method structure is missing. | Proposes reusable method structure for the repeated work and names review or training burden. |
| `repairArchitectureInfluenceCorrespondence` | Which option does the division of design work exclude? If a rule, operating arrangement or performed Work constrains the change, establish how it does so. For a correspondence between two architectures, identify the structures on each side. | Use `C.32.CONWAY` for the design question and the wider relation. Compare changing the source of the constraint, the proposed design or both with accepting a bounded mismatch. Distinguish a change in the way designers work together from a change to the product alone. Establish any actual A.3.4 `U.Transformation` separately. |
| `proposeBoundedException` or `applyBoundedException` | Does the proposed exception need a new decision? If a standing rule or an authorized decision already covers the case, state why it applies. | Record the consequences, cost of removing the exception and conditions for reconsideration. While a decision is pending, assess the proposal conditionally. |

**Comparison-input boundary.** Compare consequences while developing alternatives. Leave the formal comparison and any choice to the receiving method. For each alternative, explain how you expect the change in connections to reduce the loss, what new burden could arise and which uses could continue or have to change. Include source-return conditions when a later use needs omitted distinctions, and C.29 lens-output references when used.

Those references are diagnostic inputs only.

Admitted profiles and a `ComparatorSpec` belong to the receiving explicit-comparison pattern.

If the current claim is explicit comparison, use `A.19.CPM` with admitted profiles and a declared `ComparatorSpec`. If the claim is local choice over an existing option set, use `C.11`. If the claim is set-returning selection, use `A.19.SelectorMechanism`. If the claim is selected-set result declaration, use `G.5`. For publication, use `E.24.PUB` for the occurrence and audience availability, with `E.17` when a source-backed face and source return are needed.

**What does the model let us change?** Before acting on a change in a residual vector, a graph partition, a front of alternatives, a dependency matrix (DSM), a renormalization group analogy or a claim about frustration, find what the calculation or comparison says about the work (C.29). For a partition, identify what each link represents. Follow the dependencies now internal to a group and those that cross the new boundary. Establish which exchanges, joint checks or waits would disappear, which would remain and who would take on any new work. State which connections matter, what the model reveals or omits and what, if anything, justifies expecting a reduction in the loss. Use the relevant comparison, selection or choice pattern for any further claim.

**Method, culture, and episteme discipline.** For a Method-family, culture, practice, or episteme case, first name the described holon, optimization question and use, selected structures, and the pattern that defines or constrains each load-bearing claim. If a publication family or publication face is in view, decide whether it is the described holon, a selected structure, an architecture description, or an MVPK face before using it. C.32.MLAO defines only the residual-reducing architecture candidate frame; use the applicable patterns for Method, Work, publication, evidence, ethical, and decision claims.

**Dynamic candidate discipline.** A preferred or retained candidate is bounded by an evolution window, source conditions, and the pattern for the next question that admitted the preference or retention. NQD, OEE, C.18, and C.19 can keep a front, archive, pool, or stepping stone visible; they do not select the architecture and they do not turn a front member into a durable optimum.

**Ideality and BLP discipline.** TRIZ ideality can suggest residual-reducing candidate changes: remove a support bearer, transfer a useful function onto an existing resource, or generalize a bearer so fewer selected structures carry more useful functions. BLP can prefer a more general scale-amenable bearer only inside its declared scale window and audit boundary. Both lines guide candidate generation. When removing a bearer, inspect transferred functions and possible coupling, evidence, control and source-return burdens; retain the applicable scale boundary and receiving comparison or choice rules.

**Function-bearing feasibility.** Identify what would perform the required function under the applicable interface, placement, resource, control, information and evidence conditions. A compatible qualified bearer can support a design-time feasibility claim. An assignment alone leaves its capability open. Failure to find a bearer leaves a search question. Who can choose how to supply the function? A possible failure under a proposed rule defeats the guarantee for that rule. It defeats a promise to succeed under every allowed choice if that choice is covered. If the design leaves the choice to the operator, look for a rule that works on the information available at each choice (§4). To rule out the guarantee, establish what defeats each permitted rule, even if the reasons differ. A changed bearer, split function or different placement can be a further candidate. A reduction in the required function changes the promise and needs the authority to revise it.

**Architecture-influence and transformed-side discipline.** When a residual is carried by one independently typed architecture-side source constraining architecture content for a changed referent, use `C.32.CONWAY`. For each actual side, keep the exact C.30 described holon, obtaining `ArchitectureRelation`, and selected `U.Structure` together; keep candidate, required, desired, or expected content in an exact C.30 `ArchitectureClaim`. Keep the changed referent and any actual A.3.4 `U.Transformation` separate. Then prepare residual-reducing candidates that change the influence-source side, the transformed side, both sides, or a bounded mismatch as comparison inputs or downstream candidate alternatives. Influence, transformation, flow, Work, and module-interface claims belong to their exact relation pattern, `A.3.4`, `E.18`, `A.15`, or `A.6.M` when current. Use `C.29` when a separate question remains about choosing, transferring, or relying on a mathematical representation of structural similarity.

**Level, stratification-term, and whole-reidentification discipline.** When stratification wording leaves the relevant object or relation unclear, use `E.10.ARCH` and `C.30.STRAT`. When `BOSC`, `MHT`, `MET`, `MFT`, emergence, boundary-crossing or promotion wording leaves the claim kind unclear, use `E.10` and `B.2.P`. Use the recovered subject pattern directly when the meaning is already clear. Use `B.2` only when a whole-reidentification question remains after the existing-whole explanation check; otherwise use the subject pattern for architecture, boundary, capability, function, measurement, publication, work, or lens claims.

**Stop condition.** Stop when the needed candidate account explains the residual, affected scopes and structures, proposed changes and possible new burdens. Preserve the distinctions, loss and source-return conditions needed by its receiving use. An exploratory account may finish with unresolved questions; comparison or decision inputs must meet their receiving rules.

**Reconsideration condition.** A changed residual, structure, criterion or evolution window reopens the affected candidate claims. Preserve any supported account and useful provisional questions. A missing binding blocks the use that needs it; it does not erase independent information. Retain a candidate for a new window only when its premises hold, and revise or retire the affected claim when they do not. Use `C.30.ILC` when the residual is missing, `C.32.ACS` when criteria rows are missing, `C.32.ACE` when eval results are needed but not current, `C.29` for a remaining mathematical-representation choice, transfer, or reliance question, and `A.19.CPM`, `A.19.SelectorMechanism`, `C.11`, `G.5`, or `C.32.PAD` when the downstream claim is current.

