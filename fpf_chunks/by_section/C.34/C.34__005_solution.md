---
chunk_kind: "child"
pattern_id: "C.34"
pattern_title: "Assess Structural Correspondence for Architecture Use (Equivalence and Morphisms)"
section_id: "C.34:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.34/C.34__005_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.34 — Assess Structural Correspondence for Architecture Use (Equivalence and Morphisms)"
  - "C.34:4 — Solution"
line_start: 94691
line_end: 94731
dependencies:
  - "A.22"
  - "A.6.3.NAR"
  - "A.6.M"
  - "C.16"
  - "C.25"
  - "C.29"
  - "C.30"
  - "C.30.AD"
  - "C.30.ASV"
  - "C.30.STRAT"
  - "C.30.TFS-REL"
  - "C.31"
  - "C.31.ASAP"
  - "C.32"
  - "C.32.ACE"
  - "C.32.ADR"
  - "C.32.PAD"
  - "E.18"
  - "F.15"
  - "F.9"
keywords:
  - "directionality"
  - "equivalence"
  - "lost structure"
  - "mapping mode"
  - "morphism"
  - "preserved structure"
  - "scope"
  - "structural correspondence"
---

### C.34:4 - Solution

**Find or check a match.** Begin with the conclusion or action at issue. Work back to the participants, relationships and rules on which it depends. For each, look for its counterpart by tracing how the two accounts were produced, or by following the same work in the two arrangements. To match records of the same station, for example, look for the designation in force at the time and check it against the installation. To find what could serve in its place after a redesign, trace the supplies, actions and results the neighbours rely on. Several new parts may have to supply them together.

**Test the inference.** Take the argument you used in the first arrangement and try it in the second. Check each premise there, including the meaning and direction of each link. Every connection in the source can have a counterpart in the target even when the target has extra connections. To rule one out in the target on the strength of its absence in the source, show that any such target connection would have a source counterpart. If several matches fit, work out what follows under each. Look for an assignment, observation or design rule that would distinguish them where they give different answers. Keep any conclusion supported across them all. A particular match may itself be what you were asked to establish.

**What must get through?** A path from each earlier input to the user can still leave the user unable to recover the required result. Pick a point at which the new design discards, combines or stores information. What can the user still draw on, including later access to the original? Try changing the earlier inputs while keeping everything available to the user the same. If one and the same later request would require different exact answers, the design fails that use. To find how much to keep, look for a family of possible histories in which each pair can be separated by some such request. The request may differ from pair to pair. A store that alone must carry those distinctions until the request arrives needs at least as many distinguishable states as there are histories in that family ([CMP.11 §4](https://fpf.tools/CMP.11:4)). Capacity leaves the encoding, timely update and recovery to be shown. For a choice among acceptable actions, [check for a feasible choice across all the histories still indistinguishable](https://fpf.tools/C.40.OC:4).

**Can we make the changes in the order shown?** A view can group several configurations together. One change may leave a configuration from which the next change is impossible, even though another member of the group permits it. Start with the allowed initial configurations in the first group. At each step follow the proposed change from every remaining configuration. Keep all results in the next group shown. At the end keep only acceptable finishes. Carry forward anything that constrains later changes, including outstanding commitments and authority. You can keep exact conditions in place of lists. Each retained result comes from a configuration already reachable. Trace one predecessor at a time back from a qualifying finish to recover a possible sequence. One such sequence can settle possibility without exploring the rest.

If nothing survives, check coverage. Did you allow every possible start and every permitted way of making each change? Only then does the empty result exclude this sequence. At the first failure compare the configurations reached by all the preceding steps with those from which the next step can succeed. If the view grouped them together, [refine the grouping](https://fpf.tools/CMP.13:4.5) so the search can tell them apart. To change the design, work back from the required finish as well. Which attainable configuration could you [connect to one from which the rest works](https://fpf.tools/C.39.INV:4.4.1)? Check other sequences separately. If the team must succeed despite uncertainty, [check what each participant can decide in time](https://fpf.tools/C.43:4.3).

For a grouping, ask how membership is determined. If both models use the same membership rule, apply it to the target. To use a grouping you worked out for the source, check what each test in the rule reads and establish that its result carries over. Include the effect of any extra members or links. One new link can join two formerly separate components. If membership is assigned independently, inspect the assignments or an applicable allocation rule and the facts it uses. For an assignment whose preservation is in doubt, keep the matched entities and links fixed. Could two different assignments fit them? The match alone cannot settle a question the assignments answer differently. If authority depends on the assignment, check who may act. Correspondence between two disciplinary models can matter even when both are at L2. A claim of model refinement has its own test in `B.5.MR:4.3`.

To review a correspondence, establish what the commission supplied and which choices it left open. A registry may fix the entities and the meaning of its fields while leaving the matching rule to a service or team. Inspect how the contributors justified that rule and where it can be used again. An earlier work record can show who chose it and what help was available. Running a supplied match can establish the comparison requested. To credit independent construction, establish the consequential choices the performer made under the stated conditions. Use `C.39.QR:4.3` when that attribution changes what work you can entrust to them.

Work in this order:

1. Use the work in question to find the connections to compare. State what each description, diagram, observation or tool result concerns. Name the source and target structures, including what the marks or labels denote on each side.
2. Name the intended architecture use: view correspondence, candidate comparison, structure recovery, generated-output admission, realization check, eval support, decision repair, or another receiving claim.
3. Choose a way to describe the match you established. For instance, compare two graphs with one kind of link and no parallel edges. To establish a graph homomorphism, give each source vertex one image and show that every source edge gives an edge between its images, respecting any required directions and labels. Two vertices can have the same image. For a graph isomorphism show that the assignment pairs vertices one to one, covers the target and also takes every target edge back to a source edge. These tests concern the chosen graphs. Check what their edges represent before applying the result (§5). A weaker sufficient correspondence can finish the work; an already established stronger result can be reused within its scope. Use `exactEquivalence` only when preservation of the entire selected structure is established within the declared scope.
4. For each relation or constraint the argument uses, name what it relates or limits and what the match establishes on the other side. For a rule of action include who may or must do what. Use FPF distinctions where the claim depends on them. Include relation-type semantics when edge or link meaning changes the use.
5. State directionality and scope or scale window, with any material lost or hidden structure. Distinguish an observed loss from preservation left unestablished by incomplete observation. Neither supports a claim requiring the missing preservation, but each selects a different next inquiry or repair.
6. Retain the mathematical definition, mapping and proof conditions needed by a formal preservation claim. Use `C.29` when choosing, transferring, or relying on that mathematical representation remains unresolved.
7. Cite `C.30.ASV`, `C.30.AD`, or their correspondence records when the relation is view or architecture-description correspondence.
8. Cite `A.6.3.NAR` when the target episteme or representation is a narrative rendering whose ordering rationale, preserved selected source structure, source-return condition, and any unresolved stronger assertion with the pattern that defines it must stay inspectable.
9. Use `F.9` for cross-context or cross-tradition substitution or claim transport that requires a Bridge. Use `F.15` when the receiving use needs its static or regression conformance tests.
10. Stop when the supported use and its grounds are clear, with any material limitation and the condition for resolving it. Apply an additional mapping, Bridge or conformance rule when that use requires it.

A route card, a published narrative, a framework or a demonstration may show just one way to proceed. For a question about permitted order, take two steps and derive from the governing rules when each can come first. Repeat with the presentation and the conventions and sources available to its reader. Does this allow a forbidden reversal or rule out a permitted one? Seeing only one order performed can leave the other unsettled. Where the rules leave a choice, establish which alternatives and subsequent moves are recoverable and when. Use the sequence test above to see whether a whole route is possible.

When both accounts require the same finite set of steps once each, taken one after another, and allow exactly the sequences consistent with their fixed precedence constraints, compare the orders in which each pair can occur on complete routes. With at least one such route in each account, this suffices. An order allowed by one account and forbidden by the other would reverse a required pair. Conditional permissions can defeat that shortcut. Suppose the only rule is that C needs at least one of A and B to have finished. Both orders of each pair occur, just as with no restrictions, but C cannot come first. To compare sets of finite routes, take any route to an acceptable finish in one account and follow the same steps in the other, retaining all reachable configurations as above. Does an acceptable finish remain? Show this works for every route you need to preserve. Reverse the comparison to find newly permitted routes. Where the reader has to act before learning which configuration applies, also check for a common way to proceed at that choice. For this comparison of a constraint-governed unfolding structure (CGUS), state the source and target, how you matched them, which orders and branches agree, what is missing, which way the conclusions travel and the use that supports.

`A.22.CGUS`, `E.18.3`, `C.32.P2S`, or another structure pattern continues to define or constrain the selected unfolding `U.Structure`; cite a `ClaimGraph` only if that structure claim must travel independently.

A demonstrative slice is a `U.Episteme` that presents one traversal of a qualified CGUS. Its correspondence to that structure may be checked here; `DemonstrativeUnfoldingSlice@Context` is a lineage cue, not a slice identity.

When that presentation is a narrative, `A.6.3.NAR` defines its source selection, ordering and connective account, preservation/loss, use, and return, not the selected structure.

The C.34 result identifies which inferences the match warrants, in which direction and for what architecture use. Distinguish a demonstrated loss from a match still in doubt.

