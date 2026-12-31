---
chunk_kind: "child"
pattern_id: "A.19"
pattern_title: "CharacteristicSpace: Coordinates, State Predicates and Dynamics Hook (A.CHR‑SPACE)"
section_id: "A.19:0"
section_title: "First use: choose the coordinates and decide whether to add a state predicate"
source_path: "FPF-Spec.md"
output_path: "by_section/A.19/A.19__002_first-use-choose-the-coordinates-and-decide-whether-to-add-a-state-predicate.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "A.19 — CharacteristicSpace: Coordinates, State Predicates and Dynamics Hook (A.CHR‑SPACE)"
  - "A.19:0 — First use: choose the coordinates and decide whether to add a state predicate"
line_start: 40542
line_end: 40567
dependencies:
  - "A.10"
  - "A.15"
  - "A.17"
  - "A.18"
  - "A.19.CHR"
  - "A.19.CPM"
  - "A.19.SelectorMechanism"
  - "A.19.ULSAM"
  - "A.19.UNM"
  - "A.2.6"
  - "B.1"
  - "C.16"
  - "C.2.1"
  - "E.24"
  - "F.17"
  - "F.9"
  - "G.11"
  - "G.4"
  - "U.ClaimScope"
  - "U.ContextSlice"
keywords:
  - "CharacteristicSpace"
  - "CharacteristicSpacePredicate"
  - "U.Dynamics.stateSpace"
  - "coordinatewise comparability"
  - "declared Characteristics and Scales"
  - "embedding"
  - "product"
  - "reusable state conditions"
  - "state trajectories"
  - "structural overlays"
  - "subspace"
  - "system-role–Method–Work assertions stay outside A.19"
---

### A.19:0 - First use: choose the coordinates and decide whether to add a state predicate

Begin with the conclusion or action for which someone needs the space. Identify the subject. Which facts does the rule or argument for that conclusion or action depend on? If the grounds are unclear, trace the conclusion back through its premises or the action to what must make it possible and appropriate. Use the applicable rules, design or records of the work. If a link is still missing, ask a practitioner how they would justify that step and check the proposed grounds. For a joint result, trace the required contributions, transfers and shared constraints in the design or the work (C.39.SA §4). Try changing what the conditions of use leave open. Which differences could change the answer or its grounds? Propose characteristics that would reveal them (A.17). When the question concerns a whole, a part, or their interaction, decide which of those subjects each proposed Characteristic describes. A total can answer a question about the whole while leaving the distribution among its parts undetermined. If the question relates several kinds of holon, choose the relevant span of parts and wholes for each kind. Decide what the model at each scale must distinguish. To explain a relation between scales or a joint result, identify what connects the models and which conditions must hold across them. A model of each part can suffice for a local decision while omitting a condition on their joint operation.

**Choose the coordinates.** For each proposed slot, try leaving it out. If the user already compares or calculates something, try doing it with the remaining coordinates. For a new use, walk through the work with that slot hidden. Vary its value as far as the remaining facts allow and trace what the user could still establish or do (A.3.1 §4.1). If you can do without that slot, try the remaining set before dropping another. Two readings may each supply the same missing fact. To check the collection, hold all the proposed coordinates fixed. Look for two configurations possible in the intended use that agree on every coordinate yet call for different conclusions or different grounds. If you find them, trace the difference back to a property or relation that would settle the question. Include it in the account or narrow the use. An applicable rule can also establish directly that the retained coordinates suffice. Specify each chosen Characteristic, its subject or input roles, its Scale and admissible values. Shared constraints can make combinations of individually admissible values unreachable.

**Does the user have to tell whether a state qualifies?** Recording the values may be enough. To compare two states, choose a rule for comparing them (A.19.CPM). To tell which states qualify individually, write a predicate. A *predicate* here assigns a truth value to each state in its declared domain (§5.1.8). Suppose `true` means that the configuration qualifies. If a rule already states which configurations qualify for this use, work from that rule. Otherwise follow the work to a step that depends on the configuration. Try that step with different settings or arrangements. Compare what would let the user proceed with what could prevent it. Propose a way to tell the two apart and check it against the work. State the range over which you can justify the distinction.

For each way to qualify, show how to read or derive each varying quantity or category from the coordinates. State the grounds for each limit, including what happens at equality. Combine the conditions for one way with `and`. Combine alternative ways with `or`. The connectives tell you which states qualify. To decide what to measure next, find the states that still fit what you know. If some qualify and others do not, trace the disagreement to the inputs of the tests that differ. Consider the readings you can obtain in time, singly or together. For each possible result, check whether the states still compatible with it agree on qualification. Where they disagree, repeat the search with the remaining states and the time left. If no further observation or argument settles the question, report what is still open. A separate instruction to take a measurement can apply even when you already know the verdict.

Check that every configuration covered by your rule in this use maps to a state in the predicate’s domain. Look for a configuration that qualifies on the original grounds but fails the predicate, then one the predicate admits but the rule excludes. To claim agreement, rule out both discrepancies. Establish separately what action, if any, the observations warrant. Add order, topology, distance or a map when the use calls for it.

**Applying a declared space.** Trace a reported verdict to the tests and inputs used. Check the subject, observation points and period. Could the observations hold separately but never together? For partial readings, check whether any state fits them jointly. If so, test the predicate on the possible states. A single verdict follows if all agree. For an action, also check whether a further prerequisite can vary at that same verdict (§5.5).

**Add only what the next use needs.**

- If the Characteristic, Scale, or measurement chain is not sound yet, start with A.17, A.18, or C.16.
- Use A.19.UNM for normalization, A.19.UINDM for indicator choice, A.19.USCM for scoring, A.19.ULSAM for scale aggregation, A.19.CPM for comparison, and A.19.SelectorMechanism for selection. Use B.1 for a separate holonic-composition claim. G.0 checks whether the numeric operation is admissible.
- Use A.3.3 when the space types a dynamics model.
- Use A.19.CHR when a characterization task needs shared suite contracts; add A.15.3 for typed planned fillings of independently declared positions, and E.18 when the selected flow structure is needed. Use E.20 when an FPF change introduces or revises mechanism or suite semantics or their governing definitions.
- Use the evaluation, gate, evidence, or assurance pattern for that separate use.

If none of those questions is current, stop with the space and any predicate you chose to add.

**Boundary.** A.19 defines the space and reusable predicate. A subject binding, partial observation, evaluation, result, comparison, gate, evidence use, view, or publication remains a separate value or occurrence under its pattern.

