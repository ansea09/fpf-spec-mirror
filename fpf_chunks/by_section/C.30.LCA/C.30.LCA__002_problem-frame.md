---
chunk_kind: "child"
pattern_id: "C.30.LCA"
pattern_title: "Control Structure View Adequacy (LCA)"
section_id: "C.30.LCA:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/C.30.LCA/C.30.LCA__002_problem-frame.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "C.30.LCA — Control Structure View Adequacy (LCA)"
  - "C.30.LCA:1 — Problem frame"
line_start: 84945
line_end: 84988
dependencies:
  - "A.10"
  - "A.20"
  - "A.21"
  - "A.22"
  - "A.3.3"
  - "B.2.5"
  - "B.3"
  - "C.27"
  - "C.28"
  - "C.29"
  - "C.30"
  - "C.30.AD"
  - "C.30.ASV"
  - "C.30.LCA"
  - "C.30.STRAT"
  - "C.30.TFS-REL"
  - "C.32.LCA"
  - "E.17.0"
  - "E.18"
  - "E.18.2"
  - "G.6"
keywords:
  - "control-structure view"
  - "controller"
  - "feedback closure"
  - "layered control architecture"
  - "observer"
  - "plant"
  - "rate band"
  - "supervisor"
---

### C.30.LCA:1 - Problem frame

Use this pattern when a control diagram, control-language source, or selected control structure changes the next architecture move. Start with a change the device or team is supposed to bring about or prevent. Trace the proposed or actual intervention back to who or what chooses it and which observations, targets or supervisory decisions could affect that choice. For feedback, follow the response forward to a later choice. If all you have is the drawing, follow one signal from where it originates to what the receiver is meant to do with it. A label such as controller, plant, observer, planner, supervisor, or policy loop is only a cue; identify the relation and what each participant does in it before relying on the diagram.

A participating System, local system-role kind, System-classification judgment, assignment, Method, or Work is a separate fact. Add it only when it independently obtains and changes the use of the control-structure result.

A first result can state what the drawing specifies about the participants and the direction and purpose of their exchanges (§5). To describe the installed arrangement, establish the inputs the enabled rule uses in the mode of interest and where its commands can reach. For a particular update, trace the input used and the command that followed. Establish the physical response when the question concerns what that command achieved. A failed actuator can receive a command without acting. A short architecture claim can retain the proposal. Use the note below for an identified control relation and its participants. If the source gives only a label such as `layer`, `level`, `tier` or `stack`, C.30.STRAT helps recover the intended relation.

What goes wrong if C.30.LCA is missed: a control diagram is treated as the control structure, `U.View`, or proof; stratification labels bypass `C.30.STRAT` and carry undeclared scope; and `B.2.5`, E.18 transformation-flow prose, or Layered Control Architecture prose is overread as control adequacy.

Trace which observations could affect the command in this mode and which actually did (§4.1). This lets you say what the drawing proposes, what the installation permits and how far you can account for a particular response. You can keep useful controller, plant, observer, regulator, supervisor, feedback, rate, and control-layer language while recovering a selected control structure, one description episteme, its possible E.17.0 view conformance, and the pattern used to state or test each proof or claim.

When the question is how to construct or change the cooperation of observations, decisions and interventions, use `C.32.LCA`. It develops alternatives with their information, timing, authority and continuation conditions. Supply the recovered control account to that construction; return here when a candidate's description or view needs qualification. An adequate arrangement needing only a clearer account can finish with C.30.LCA.

Do not use C.30.LCA when the issue under repair is generic stratification or source-label repair, only an E.18 transformation-flow path slice, function description, module boundary, measurement head, causal intervention, or safety case. Use `C.30.STRAT`, `C.30.TFS-REL`, `A.6.F`, `A.6.M`, `C.16`, `C.28`, or the assurance or evidence pattern to state or test the claim at issue.

The primary EntityOfConcern for a full C.30.LCA description or view is one selected control `U.Structure`. The description, selected structure, controlled holon, architecture relation, architecture claim, viewpoint, conformance occurrence, control relations and their participants, any participating Systems, classifications, assignments, Methods or Work, diagram, representation, proof claims, and publication remain separate. For a proposal, state what each participant would send and use. For an established relation, the following note can suffice:

```text
ControlStructureViewNote ordinary minimum:
  controlledHolonRef:
  selectedControlStructureRef?:
  structureGap?:
  selectedControlRelationRef:
  controlRelationParticipantRefs:
  feedbackClosureState: closed | oneWay | unclear
  nextPatternUseRef?:
  stopCondition:
```

Use either `selectedControlStructureRef` or a `structureGap`. A positive control claim also names at least one obtaining control relation and its participants. This note is enough when it establishes what the recipient needs to know or do. Its fields do not turn it into a C.2.1 episteme or `U.View`.

Add a described holon, an architecture-relation occurrence or claim, rate bands, control-layer relations, boundaries, view and viewpoint-conformance facts, source return, representation, or publication only when they change the intended use. Add participating Systems, local classifications, assignments, Methods, Work, and F.6 attribution only when those neighboring facts are independently current.

A control diagram can show who receives a reading or sends a command without asserting that anyone performed Work. For each claim of actual Work, establish the performer System, its qualification for the local role and the assignment that held at the time (A.13). Establish the occurrence and the Method followed under A.15.1. A label on a diagram cannot supply these grounds.

What the view displays is a separate choice. Include `assignmentRows` when the view needs to show assignments. Use `actualControlWorkAttributionRefs` for precise attribution of a contribution to an assignment. Resolve each such reference through F.6 to the same assignment established under A.13. Both fields can be absent in a view that relies on independently established Work. Failure to establish an F.6 attribution alone leaves that Work intact. Failure to establish a required performer assignment calls the Work claim itself into question.

If the same finding invalidates an admission premise, recheck that premise and the conclusions that used it. The note or view creates none of these facts.

Use full `ControlStructureView` only when an independently identified architecture-description episteme about the selected control structure satisfies the fixed E.17.0 predicate for one viewpoint. Full use is justified when control-participant meanings, direct relations, rates, recovered control-layer labels, boundary refs, source return, representation or publication, or the patterns used for claims matter beyond the note.

Control can be ineffective or harmful. Describe the command, observation and response, including their delays. To distinguish `oneWay` from `unclear`, find out which signals the active rule could use before the decision. A fixed schedule with no provision for a return signal can establish one-way control for that choice. A missing entry in the log can also result from a recording failure. Leave feedback open if the evidence cannot settle it. A controller whose feedback amplifies a deviation still has feedback. Assess that behaviour for the receiving use. **C.43:4.1.1–4.1.3** connects the description to the control decision. To [explain the response](https://fpf.tools/C.43.EX:4.2), establish which signals could have arrived before each decision. Where would the proposed mechanisms issue different commands? [What difference could still be observed](https://fpf.tools/C.43.EX:4.5) after the other corrections? Bring back any evidence that settles a previously unknown relation. **C.32.LCA** develops a new arrangement when one is needed.

