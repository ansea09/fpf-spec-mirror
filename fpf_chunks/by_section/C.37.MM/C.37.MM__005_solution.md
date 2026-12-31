---
chunk_kind: "child"
pattern_id: "C.37.MM"
pattern_title: "Coordinate Related Models for Use and Handover"
section_id: "C.37.MM:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.37.MM/C.37.MM__005_solution.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.37.MM — Coordinate Related Models for Use and Handover"
  - "C.37.MM:4 — Solution"
line_start: 96010
line_end: 96099
dependencies:
  - "B.5.MR"
  - "C.2.1"
  - "C.37"
  - "E.17.0"
keywords:
---

### C.37.MM:4 - Solution

#### C.37.MM:4.1 - Establish what the models must support together

Start with the result a person or system needs to infer, act on, change or reproduce. Try to obtain it from one account. At the first step where a fact, a convention or a way of working is missing, look for what could supply it in the other accounts. If no such step is apparent, try a different possible reading of what seems settled. Check whether the answer, the action available or its grounds change. Identify which model supplies which premise. For each premise recover the modeled entity, conditions, interpretation and relevant edition. A local name for several models supplies a convenient reference. If the proposed **multimodel** is to be relied on as a coordinated set, establish the consequential connections that let the models support this use.

*What must we work out together? Trace each part of the argument to the model that supplies it. Try another way to connect the models. What changes in the answer? Who can settle the difference or revise the models? Start with what the next user will have and know how to do. Follow the links to each fact they need. Which choices will still be open when they have to act?*

**May I add these time bounds?** Identify the event at each end of every interval. Match the end of one to the start of the next along the same execution. When those events coincide, the intermediate times cancel in the sum of elapsed times. If the bounds apply together, their sum bounds the elapsed time between the two outer events. For a gap, include its own bound. For overlap, adding the durations counts the shared time twice. Check whether the resulting upper bound is useful and whether the intervals cover the whole delay.

Can a link establish where an interval was meant to end, or also where it actually ended? To claim the latter, establish that the occurrence and its timing belong to the execution in question. See [§5.1](https://fpf.tools/C.37.MM:5.1).

To check whether two entries concern the same subject, trace each name to what it designated when the entry was made. Compare independent particulars such as installation and serial number. One position can be occupied by different units in succession. Where the intended connection is between different subjects, establish what links them and when (C.34 §4). For a claim about work on a system, identify which work on which system it covers. For an admitted holon, B.1 and the kind-specific method govern the inference from the constituents and their organization to a result for the whole. A modeled relation with independently identified participants needs no presumption of physical parts.

##### C.37.MM:4.1.1 - Choose and connect the required ranges

Start with one step in the work. Trace what supplies it and what the result must establish or enable, within any larger undertaking that relies on it. This can reveal a question about how parts form a whole, about what a model lets the reader distinguish, or about both. C.39.SA §4 guides the choice of range. Its §4.1 traces a dependence across scales and tests it after a model change. Give the chooser access to both method and evidence.

1. Follow the composition of each kind of holon as far as needed. A system integrates components. A composite Method combines submethods under a construction rule. Which performances constituted this particular Work? An overlapping or earlier performance may help from outside. Which claims and grounds belong to an episteme and which sources does it draw on? Which knowledge and practice does a discipline integrate? Distinguish parts, alternatives and suppliers.
2. Keep the same subject and question in view. Within the possibilities the model leaves open, try varying a feature it does not settle. Could that change what the practitioner can conclude or do? Test linked variations together. This gives a reason to distinguish alternatives even without changing the composition scale. Use B.5.MR for abstraction and refinement. You can vary the scope of composition at fixed abstraction or compare models of the same whole.
3. Connect the participants. Work enacts a Method, a system participates in the Work and a report relies on an observation made during it. A rule applying at each scale, an influence across scales and a joint effect need grounds for different relations. Recover the organisation of control too if it matters.
4. Could all local claims hold under a different connection that changes the answer? Recover the connection or state what depends on it. A partial answer can settle a decision. For a range show why the grounds cover it. A general rule or bound can suffice.

**When can we stop?** Test whether the premises jointly establish what the participants need to agree on. Where their tasks differ, they may need agreement on only a part. Then check that the means and authority needed for each task can be brought together at the time of action. Agreement on the content alone does not establish that the participants can act together. To establish that they did, return to evidence of the work ([§5.2](https://fpf.tools/C.37.MM:5.2)).

When transferring the argument, reconstruct what people do in the new setting up to the step the argument is meant to support. For each premise find what could establish it there. Check that these grounds hold together. A change in who makes the decision, or in what they can observe then, may require a different way of obtaining the result. Conditions on what counts as evidence or gives someone authority can vary between fields. The size of the whole described leaves open which distinctions the model makes.

What if a new question calls for a different range? Follow the new dependence. Reuse a relation only where the original grounds still apply ([C.39.QR §4.1](https://fpf.tools/C.39.QR:4.1)).

#### C.37.MM:4.2 - Test the joint conclusion

Align units, conditions, time, configuration and the standing of each value as stipulated, observed or predicted. **Do the models admit a common case?** Start with a possible reading of one model. Carry its constraints into the next and keep every compatible extension, including alternative matches between entities. Repeat with the accumulated constraints. With finite alternatives, return to an earlier choice when an extension fails and try the next possibility. A constraint covering many alternatives can save that enumeration. An extension fitting the last two models alone can contradict the first. Exhausting all possibilities without a joint case establishes a conflict. To isolate one conflict, hold a consistent background fixed. Set one constraint aside for diagnosis. Leave it out only if you can show that the rest still conflict. With finitely many constraints and a conclusive test each time, trying each in turn leaves a conflict in which every remaining constraint is necessary (C.30.ILC §4). Otherwise report the conflict established so far. Check the interpretation of the surviving constraints. Further independent conflicts may remain.

**Can different people check the parts separately?** Keep the links between the parts. Compare what the local checks and those links admit together with what the original condition admits. Could an originally possible case fail to pass? Could the parts pass together without representing any originally possible case? If both answers are no, the new checks preserve the possible joint cases. Agreement on the possible values of each part alone would miss a dependence between them. To repeat a correction, check the permitted changes as well (§4.4). [Try two reviews](https://fpf.tools/C.37.MM:5.2). Where the model parts share choices, [F.0.2.OA §4.5](https://fpf.tools/F.0.2.OA:4.5) gives a condition under which checking neighbours suffices for extending each local possibility to a whole. First establish that the parts and their links express all the restrictions on the whole.

For **possibility**, exhibit a joint case with the outcome or prove one exists. For a usable setting, obtain and check one. For a **guarantee**, establish that there are joint cases and all give the outcome. One admissible exception defeats it.

Can we decide despite the uncertainty? A bound covering every permitted reading can settle a threshold even if we know only some readings in detail. Otherwise restrict the conclusion to those covered. If no fixed choice works throughout, can we wait for a distinguishing observation? Allow time to obtain it and act. For a guarantee, consider every possible report, including no timely report if that can happen. After each possible report, show how to act in time with what the recipient can then distinguish. Check that the same preparation allows all these continuations, including the one needed if a report never arrives. Return any remaining limit or open choice.

For claims about actual performance, relate what was observed to the target claim and conditions. Better interpretation can leave the set of eligible candidates unchanged. Use B.5.MR for a claim of strict refinement. See [§5.3](https://fpf.tools/C.37.MM:5.3) for the effect of interpretation and [§5.4](https://fpf.tools/C.37.MM:5.4) for a decision that can survive an open question.

#### C.37.MM:4.3 - Make the receiving use reproducible

To **read** the result a successor needs the types, meanings, constraints, editions and consequential links. A **metamodel** can give conventions for admissible models. A **megamodel** can identify the relevant models and links to their governing models. Refer to an accessible edition when sufficient. Keep grounds for higher-order choices if the conventions may change.

To **repeat, adapt or examine the derivation**, recover the method, inputs and assumptions. Knowing what an answer means can leave open how to produce it. For a familiar method the edition and local values may suffice. To **check the conclusion independently**, establish the common target, conditions and meaning. Even with a premise missing from the original derivation, another method can establish the result or one admissible counterexample refute a universal claim.

To **act**, check means, capability and authority. A role assignment needs a system as holder (A.2.1). For a joint conclusion, who chose how to match the subjects? Follow the match into the inference and the result into its [actual use](https://fpf.tools/A.15:4). A successor can repeat an inference yet be unable to revise the match when either model changes.

#### C.37.MM:4.4 - Reopen only the dependent conclusions

Trace a changed observation, edition or interpretation to the conclusions and actions that use it. Reestablish the affected answers under the relevant conditions, obtaining a new check when needed or commissioned. Identify earlier evidence by edition. Return the consequences to the recipient and inform others as required.

**What can I change in one view?** Trace each affected value to its source. Check whether it reports an independently fixed decision, follows from a calculation or is open to the editor. For a calculated value, find the inputs on which it depends. For a commitment, check who can change it and when. [An untouched field](https://fpf.tools/NOT.6:4.5) can play any of these roles. Keep independent observations as evidence. For edits through several views [find one revision](https://fpf.tools/C.39.RO:4.3) that meets all the intended changes together. If the conditions cannot hold together, [locate the conflict](https://fpf.tools/C.37.MM:4.2). If a dependence is still unknown, say what would settle it.

**Which models must stay fixed this time?** Protect them even if you can edit them on other occasions. For each relation among values that the revision must preserve, establish whether it must hold only at the end or throughout the work. In the latter case, try a joint update if separate edits would break it, and check whether you can make that update in one permitted step. Where models disagree, work out which others could change to restore consistency. If two fixed models alone force a conflict, changing a third cannot resolve it. Trace the conflict to what must stay fixed. If a commitment can be reconsidered, take it to whoever can change it. [See how fixing one more dimension can rule out a proposed edit](https://fpf.tools/C.37.MM:5.5).

**How far does a correction reach?** Trace it back to a local input, a shared rule or both. Keep the way of producing the views fixed. A rule can then vary if supplied as an editable input. From each proposed source regenerate all affected views. Check every intended change and retained decision. If these proposals fail, look for another permitted revision using the search below. Where the commitments cannot be met together, ask who can revise them or redesign how the views are produced. Check the new correspondence.

**In what order can I update the models?** For a finite set of models, draw a link for each pair that has to agree. If these are the only dependencies and a unique simple path leads from one fixed model to each of the others, you have a tree rooted at the fixed model. Work outwards from it. At each link, take the model nearer the root as the parent. For every situation the procedure can reach there, check that the other model, the child, already agrees with the parent or can be brought into agreement by an allowed change to the child alone. Check the intermediate states too. An agreed link stays correct because later steps change neither model. If some earlier choices would block a later update, restrict those choices or search jointly as below. Starting at the leaves can leave an earlier result out of date.

For a finite set of known alternatives with updates you control, start from the current models. Include any permissions and resources affecting later choices. From each new combination try every permitted update. To recover one sequence, record the step that first reached each combination. Check all links at a proposed destination. Stop at a satisfactory result or continue until no new combination appears. The exhausted set includes every reachable result: a first step out would have added another.

**Can I get there more cheaply?** For fixed nonnegative costs that add along a route, keep [alternative ways in](https://fpf.tools/C.31.IA:4.2). Start at zero cost. Whenever a route first reaches a combination or lowers its cost, carry that cost forward. Repeat until no cost improves. If the combination determines [all further choices and costs](https://fpf.tools/C.32.MWA.RL:4.3), a loop saves nothing. Along any route the final cost recorded at each step is at most what the route has cost so far.

Two revisions may give the same corrected view. What happens in another use of the shared rule with the local input unchanged? [Find conditions under which the two rules give different answers](https://fpf.tools/C.37.MP:4.4). Which answer does that user need? Which further revisions could each source still support? Include those a successor has to be able to make. If there are solutions and all agree on the promised work, the request settles that much. Recover the author’s choice separately if it matters.

**Who can apply the correction?** Hold the request and everything the editor can see fixed. For each possible source, which instructions would work? If one list is empty, more information alone cannot help. Otherwise [look for an instruction common to all](https://fpf.tools/C.37:4.1). It may have different effects on hidden parts. If the lists have no common entry, which differences could the editor learn in time? Could the source holder choose and apply the edit instead?

**Can we try different settings in any order?** A setting is a value chosen in one view. If people can revisit it indefinitely, the editor has to leave them able to exercise the next choice. Even if all the settings combine freely, a correction that works once can lose that ability. [Compare any two finite sequences of requests from one start](https://fpf.tools/C.37.MM.IE:4.1) that end at the same settings. Include doing nothing.

* Must we get the original source back on a return, even in details the views hide? If only the current source and request guide the editor, check readback and the effects of reselection, overwriting and exchanging adjacent edits. [Construct the editor by matching sources](https://fpf.tools/C.37.MM.IE:4.2). If a separate record can guide the edit, enter the source itself at each combination of settings in [the table of required results](https://fpf.tools/C.37.MM.IE:4.3). [How much must the record retain](https://fpf.tools/C.37.MM.IE:4.4)?
* Is the promise to leave exactly the same work open at each destination? [Find what must agree after every further revision](https://fpf.tools/C.37.MM.IE:4.3). If the current source cannot tell the editor enough, [find which distinctions it must remember](https://fpf.tools/C.37.MM.IE:4.4).

What would it cost to make the change and still allow the next one? [How much time could we save by remembering more](https://fpf.tools/C.37.MM.IE:4.5)? If either promise fails, which choices could you give up? Would keeping separate versions help? At handover check that the successor has the means, knowledge and permission to carry out the edits.

**Which differences are already settled?** Find each statement giving the difference between two values. Check which quantities it concerns, their order in the subtraction and their units. For exact differences on one additive scale, draw a point per quantity and an arrow from the subtracted quantity to the other. Write the signed difference on the arrow. For a known value draw an arrow from zero to its point and write that value on the arrow. Add differences along a path, subtracting in reverse. The intermediate values cancel. If paths disagree, revisit the measurements and the identification of the quantities. With consistent differences and unrestricted shifts, a path settles the difference between its ends. Without a path, shift a whole connected group free of zero to change it while keeping the recorded differences. One known value per group suffices to recover all values.

**Which differences can a successor change?** Draw only the links for differences or values to keep. Their connected groups must each shift as one. For a requested change `d` in `y − x`, require `shift(y) = shift(x) + d`, even within one group. Start with zero shift at the reference. Follow requests, subtracting when going back. In each part disconnected from zero choose one initial shift freely. Two shifts required for one group prove a conflict. Otherwise these shifts work, given unrestricted integer steps, integer requests and joint editing. With incident links at hand visit each group once and each link at most twice.

For free adjustment, suppose each proposed difference starts at an integer and any integer may be requested. To adjust `y − x`, first check whether the retained links put x and y in the same group. If so their difference is fixed. Otherwise at least one group is free of the fixed zero. Pick one such group once. To change the difference by `d`, shift y’s group by `d` if you picked it, or x’s by `−d` if you picked that one. Setting the difference to zero gives the reference partner for this source. Successive shifts add to the shift from the initial to the final setting. This gives a [single-choice editor](https://fpf.tools/C.37.MM.IE:4.2). If several differences are to be adjustable independently, check that the edits chosen for them preserve one another’s settings and commute.

**Which differences can we offer as independent settings?** Under the same conditions, shrink each group that must shift together to one point. Draw a separate edge for each proposed adjustable difference between the resulting points. Keep the direction for adding changes. Ignore it when looking for cycles. The settings can be offered together exactly when these edges have no cycle, counting an edge back to its own point and a pair of parallel edges as cycles.

Around a cycle, signed changes must sum to zero. Changing just one edge breaks that condition. Conversely, without cycles, fix one point in each connected part, choosing the group of zero wherever present. Removing an edge separates its ends. To set its difference, shift the entire side away from the fixed point by the required change, reversing the sign if it is the side of the subtracted quantity. Every other edge lies on one side, so its difference stays put. The fixed points and final settings determine every shift from the start along the unique paths. This gives the same source in either order when the quantities are the only things changed.

**To offer as many independent controls as possible**, start with the required ones. If these already form a cycle, decide which control to release or which fixed relation to reconsider. Otherwise try the remaining candidates in any order, adding an edge whenever it joins two still separate groups of points. Each addition reduces the number of connected parts by one. Every skipped edge has its ends connected at the finish, so all the proposed edges together could join no more parts. No cycle-free selection can do better by count.

**What would each adjustment disturb?** Compare only sets that leave the required choices open. For the construction above, cut the edge being adjusted. The side away from the fixed point tells you exactly which quantities move for a nonzero change. Compare the work of moving them and updating the dependent views for the edits you expect. In a tree free of zero you can try different fixed points before committing to one. See [§5.5](https://fpf.tools/C.37.MM:5.5).

