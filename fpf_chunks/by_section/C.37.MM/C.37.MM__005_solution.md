---
chunk_kind: "child"
pattern_id: "C.37.MM"
pattern_title: "Coordinate Related Models for Use and Handover"
section_id: "C.37.MM:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.37.MM/C.37.MM__005_solution.md"
commit_sha: "4f2ece17f0a03994781037126715cf2840540941"
heading_path:
  - "C.37.MM — Coordinate Related Models for Use and Handover"
  - "C.37.MM:4 — Solution"
line_start: 88860
line_end: 88924
dependencies:
  - "B.5.MR"
  - "C.2.1"
  - "C.37"
  - "E.17.0"
keywords:
---

### C.37.MM:4 - Solution

#### C.37.MM:4.1 - Establish what the models must support together

Name the intended inference, action or reproduction task and its possible outcomes. Identify which model supplies which premise. For each premise recover the modeled entity, conditions, interpretation and relevant edition. A local name for several models supplies a convenient reference. If the proposed **multimodel** is to be relied on as a coordinated set, establish the consequential connections that let the models support this use.

To combine bounds for successive intervals, establish that the end of each interval is the start of the next, and that the bounds apply to the same chain under compatible conditions. An engineer can use this test to answer a station’s acceptance question. “The station's acceptance requirement is an upper bound on the delay from a sensor event to the start of valve opening. The controller model bounds the delay from the event to the command at the actuator input. The actuator model bounds the delay from **that very command at its input** to the start of valve opening. If the respective bounds are 100 ms and 40 ms under the same operating conditions, their sum, 140 ms, bounds our end-to-end delay. That meets the 150 ms requirement on those assumptions.” The command event is the end of the first interval and the start of the second. That shared event warrants addition. If the first bound ended at transmission and the second began at receipt, the intervening communication delay would also need to be bounded. A wiring diagram specifying where the command should go and a trace showing which valve actually received it can play different roles in applying the argument to an installation.

When several models concern the same entity, establish its identity across them. When they concern different entities, state the actual relation. A system, the work that produces it and a cost estimate for that work can all affect one design decision. The estimate's use depends on what work it covers. For an admitted holon, B.1 and the kind-specific method govern the inference from the constituents and their organization to a result for the whole. A modeled relation with independently identified participants needs no presumption of physical parts.

##### C.37.MM:4.1.1 - Choose and connect the required ranges

Start with the composition scales and model distinctions the decision needs. C.39.SA §4 guides the choice of range. Its §4.1 traces a dependence across scales and tests it after a model change. Give the chooser access to both method and evidence.

1. Follow the composition of each kind of holon as far as needed. A system integrates components. A composite Method combines submethods under a construction rule. Which performances constituted this particular Work? An overlapping or earlier performance may help from outside. Which claims and grounds belong to an episteme and which sources does it draw on? Which knowledge and practice does a discipline integrate? Distinguish parts, alternatives and suppliers.
2. Which alternatives must the models distinguish? Use B.5.MR for abstraction and refinement. You can vary the scope of composition at fixed abstraction or compare models of the same whole.
3. Connect the participants. Work enacts a Method, a system participates in the Work and a report relies on an observation made during it. A rule applying at each scale, an influence across scales and a joint effect need grounds for different relations. Recover the organisation of control too if it matters.
4. Could all local claims hold under a different connection that changes the answer? Recover the connection or state what depends on it. A partial answer can settle a decision. For a range show why the grounds cover it. A general rule or bound can suffice.

For example, two desks of one publishing service must issue consistent instructions to a shift today. Comparing stop clauses belongs to the release Method. Which reviews formed part of today’s Work? An independent earlier review can still count as evidence if accepted. Check the translation and source edition each report actually covers. Both reviews can be correct while one source calls for stopping before an operation and the other afterwards.

If differences lie elsewhere and the accepted test of equivalence establishes the same stop condition in both translations, the texts agree on that question. Can the desks issue them together? Suppose only approved texts, authority, staff and channels for both in the same window remain necessary. With all in place they can. A missing channel defeats that plan. Actual receipt needs delivery evidence.

Return from this occasion to the general argument (C.39.QR:4.1). Across disciplines, establish agreement on the claim the joint action needs. Editorial practice identifies applicable clauses. Local rules can restrict editions. One issue supplies evidence about particular texts and reviews. A larger service can still be examined on one occasion. Its size leaves the level of model abstraction open. Preserve the types and ranges when transferring the argument.

#### C.37.MM:4.2 - Test the joint conclusion

Align units, conditions, time, configuration and the standing of each value as stipulated, observed or predicted where it matters. Do all commitments hold in at least one common case? Pairwise agreement can hide a conflict. Trace it back to the models or their interpretation. Identify any missing premise or correspondence.

For **possibility**, exhibit a joint case with the outcome or prove one exists. For a usable setting, obtain and check one. For a **guarantee**, establish that there are joint cases and all give the outcome. One admissible exception defeats it.

Can we decide despite the uncertainty? A bound covering every permitted reading can settle a threshold even if we know only some readings in detail. Otherwise restrict the conclusion to those covered. If no fixed choice works throughout, can we wait for a distinguishing observation? Allow time to obtain it and act. For a guarantee, consider every possible report, including no timely report if that can happen. Show that waiting preserves a response for each report that works throughout the cases still compatible with it. Return any remaining limit or open choice.

For claims about actual performance, relate what was observed to the target claim and conditions. Better interpretation can leave the set of eligible candidates unchanged. Use B.5.MR for a claim of strict refinement.

#### C.37.MM:4.3 - Make the receiving use reproducible

To **read** the result a successor needs the types, meanings, constraints, editions and consequential links. A **metamodel** can give conventions for admissible models. A **megamodel** can identify the relevant models and links to their governing models. Refer to an accessible edition when sufficient. Keep grounds for higher-order choices if the conventions may change.

To **repeat, adapt or examine the derivation**, recover the method, inputs and assumptions. A glossary can explain an estimate without enabling recomputation. For a familiar method the edition and local values may suffice. To **check the conclusion independently**, establish the common target, conditions and meaning. Even with a premise missing from the original derivation, another method can establish the result or one admissible counterexample refute a universal claim.

To **act**, check means, capability and authority. A role assignment needs a system as holder (A.2.1). Transfer of the account leaves actual performance open.

#### C.37.MM:4.4 - Reopen only the dependent conclusions

Trace a changed observation, edition or interpretation to the conclusions and actions that use it. Reestablish the affected answers under the relevant conditions, obtaining a new check when needed or commissioned. Identify earlier evidence by edition. Return the consequences to the recipient and inform others as required.

**What can we change separately?** Work back from each requested result. Which other results must hold? Which merely display consequences we can recompute? Find one attainable revision satisfying all requirements or locate the conflict or open dependence. Reread the models. Can the successor make the changes together? Retain independent observations.

**Can we try different settings in any order?** A setting is what we choose in one view. Which other choices in the source must survive? Separate the record of our trials from the model we intend to restore ([C.39 §4.3.4.3](https://fpf.tools/C.39:4.3.4.3)).

Suppose an editor must produce one definite model for any setting from any admitted model. Reading back must give the chosen setting. Selecting the current setting must leave the model alone. Two successive selections must leave exactly what selecting the last one directly would have left. Then we can build the editor around **one reference setting**.

Select the reference setting. Keep the model you obtain. Selecting your old setting now gives you back your model, since selecting it directly would have changed nothing. Conversely, starting at the reference, choosing your setting and returning leaves that reference model intact. So the two moves pair the models one to one.

To build the editor, devise such pairings for each setting, pairing each reference model with itself. Switch via the same reference model each time. This gives all three properties. Preserve meanings and check that you can compute the matches. In [bidirectional programming](https://www.cs.ox.ac.uk/people/jeremy.gibbons/publications/ssbx-intro.pdf#page=8), the setting is the view and its partner at the reference represents the constant complement.

So if one setting admits fewer models than another in a finite design, the promise fails. Can you retain a dormant choice, limit the changes or [start another branch](https://fpf.tools/C.40:4.7)? When revising the model should itself depend on what we learnt along the way, decide which history to keep.

**Which differences are already settled?** On a common additive scale, link quantities by their known exact differences. Link a known value to zero. Add differences along a path, subtracting in reverse. The intermediate values cancel. If paths disagree, revisit the measurements and the identification of the quantities. With consistent differences and unrestricted shifts, a path settles the difference between its ends. Without a path, shift a whole connected group free of zero to change it while keeping the recorded differences. One known value per group suffices to recover all values.

**Which differences can a successor change?** Draw only the links for differences or values to keep. Their connected groups must each shift as one. For a requested change `d` in `y − x`, require `shift(y) = shift(x) + d`, even within one group. Start with zero shift at the reference. Follow requests, subtracting when going back. In each part disconnected from zero choose one initial shift freely. Two shifts required for one group prove a conflict. Otherwise these shifts work, given unrestricted integer steps, integer requests and joint editing. With incident links at hand visit each group once and each link at most twice.

For a freely adjustable `y − x`, take y’s group free of both x and the fixed zero. Shift that group alone to make the difference zero. This gives the reference model. Shift from there by the desired difference. Any intermediate settings drop out. This requires admissible, jointly feasible shifts throughout.

