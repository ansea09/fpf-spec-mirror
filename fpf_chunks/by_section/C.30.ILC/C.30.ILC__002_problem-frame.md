---
chunk_kind: "child"
pattern_id: "C.30.ILC"
pattern_title: "Cross-Scope Architecture Residual Triage"
section_id: "C.30.ILC:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/C.30.ILC/C.30.ILC__002_problem-frame.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.30.ILC — Cross-Scope Architecture Residual Triage"
  - "C.30.ILC:1 — Problem frame"
line_start: 86244
line_end: 86299
dependencies:
  - "A.10"
  - "A.22"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.28"
  - "C.29"
  - "C.30"
  - "C.30.ASV"
  - "C.31.ASAP"
  - "C.32"
  - "C.32.MLAO"
  - "C.32.PAD"
  - "D.3"
  - "D.4"
  - "G.5"
  - "G.6"
keywords:
  - "conflict across holon scales"
  - "cross-scope residual"
  - "declared scope"
  - "first architecture move"
  - "frustration"
  - "interlevel conflict"
  - "local repair"
  - "residual-bearing locus"
  - "structure kind"
---

### C.30.ILC:1 - Problem frame

Use this pattern to decide **whether and where to intervene when results needed across parts or uses seem incompatible**. Does the loss follow from the way contributions fit together? Can a different local choice recover both results within the present architecture? Or is there a particular connection to reconsider?

**Follow the effect.** For a proposed or observed change, start with the result it could affect. With only a report of a loss, trace how the report was made. Compare the reported outcome with what the recipient needed and check what actually reached them. Work back from the shortfall or suspected shortfall to what each step needed and where it came from. Compare with a successful attempt, the design or the conditions for accepting the result. A difference suggests a connection to investigate. Where the outcome depends on composition, trace how the contribution of a constituent reaches the whole. Where a contribution, resource or piece of information has several uses, ask what each use draws on and under what conditions. Follow whichever dependencies can change the answer. A constituent can serve several wholes. A single use can draw on several constituents. The resulting account can cross both scales of a holon and the boundaries of particular uses.

These questions often arise when practitioners say things like:

```text
"Optimization at the component scope breaks the wider holon."
"We added modularity, but integration exceptions grew."
"Local agent autonomy conflicts with the control or policy scope."
"At one scale window the architecture is stable; at the next, bespoke bridges appear."
"The team optimizes latency, but the evidence or assurance scope becomes unrepairable."
"We may need to add, split, or mediate a constituent or encompassing whole, a declared scope, a control layer, interface grammar, work scope, or evidence scope, but it is not clear which architecture move is admissible."
```

Follow each result back to the choices that could affect it. Look for a choice common to both or a step that uses what the other supplies or consumes (§4). [See how to separate a design limit, the cause of an incident and a change in the evidence available to a second user](https://fpf.tools/C.30.ILC:5.1).

Name the affected composition scales or scopes and the dependency that links the results. Explain which choice remains possible within the present arrangement. If the arrangement prevents the combination, identify what would have to change and why. An ordinary explanation can finish the work. Use `CrossScopeArchitectureResidualTriageRecord@Context` when a comparable record would help the recipient.

The primary `EntityOfConcern` is the remaining loss across scales of a holon or across other declared scopes in the described holon or holon family for a named architecture concern and intended use. The described holon may be an admitted system, organization-as-system, episteme, method, work occurrence, discipline, or another admitted holon kind. Publication-family material uses the episteme and publication patterns. A MethodDescription is an episteme; a Method uses `A.3.1` and the relations claimed for it.

A phrase in a description, a diagram label, or a mathematical-lens output may make the residual visible, but it is not the residual itself and does not become the center of this pattern.

**What is in conflict?** A `CrossScopeArchitectureConflict@Context` concerns an arrangement of one holon or family in which improving one result impairs another across scales of composition or across the scopes in which those results matter. It can also concern a combination of results that the arrangement rules out. Trace the dependence through the actual structure. It might concern what can pass through an interface, how a resource is allocated, the timing of an action or what evidence is accessible. The grounds can differ. A physical limit constrains what can happen. An acceptance rule identifies what a recipient will take. A hypothesis about what the recipient needs is open to correction.

**Composition** tells you which parts constitute a whole and, with the way they interact, what their contributions can achieve together. **Scope** tells you where a claim holds or a condition applies. Determine both wherever the inference needs them. For a contribution to several wholes, find out whether they can use it on the same terms. Even at a single scale, two uses may compete for one resource. Different purposes can also be served together.

For each use find which contribution has to be shared. Could a change to who sees it, or to what each recipient receives, let both uses continue? [Try this where the same information serves different purposes](https://fpf.tools/C.30.ILC:5.1).

Keep a conflict confined to one scale and scope with its subject method. Where the connection across scopes is still a conjecture, state what observation or design fact would settle it.

Use `FrustrationResidual` for a loss that persists as one result improves at another’s expense. State which local changes have been tried and what remains, or give a reason why changes of that kind cannot suffice. [Why can changing the shared export still leave one use unsupported?](https://fpf.tools/C.30.ILC:5.1)

`ComplexityGrowthPressure` is admitted only as conditional architecture pressure: resolving a persistent conflict may require adding, splitting, mediating, or stabilizing a constituent at an identified composition scale, declared scope, aggregation scope, interface grammar, control loop, evidence scope, work-method scope, abstraction scope, source-return scope, or System constituent when System composition is at issue. It is not a claim that complexity is good or that complexity necessarily grows.

**Where to begin.** Start with a result at risk and the proposed or observed change. If the connection is still unknown, use §4 to look for it. For a completed diagnosis identify

- the affected parts and wholes or the scopes in which each result matters,
- the feature of the arrangement that couples those results,
- whether a local choice can secure the results together and, if a loss persists, what prevents a local correction, and
- the first change worth considering and its grounds, or why the architecture can stay as it is (`noArchitectureMove`).

If no connection across scales or scopes emerges, take the question back to its subject method. An unresolved question can remain in ordinary problem framing or `ProblemCard@Context` until the grounds for a `CrossScopeArchitectureResidualTriageRecord@Context` are available.

What goes wrong if C.30.ILC is missed: a local improvement, control layer, scale label, interface grammar, or evidence reuse is treated as whole-holon architecture adequacy while the residual moves to another composition scale or declared scope.

The practitioner can now say what connects the results, which local choices are sufficient or where a persistent loss gives grounds for changing the architecture. A sufficient local choice can warrant `noArchitectureMove`.

When a source calls the difficulty an *interlevel conflict* or *frustration*, recover the affected outcomes and the structure that couples them. Which change helps one use, what does it cost another, and where does that loss remain?

Locate the loss. Follow a change through the affected parts and wholes, uses, working conditions and limits on evidence. It may change how participants can group observations, divide resources, coordinate controls or exchange results. If the loss concerns a publication, find the passage the reader uses and what would require going back to the source. For a composition scale, identify the kind of whole, its constituents and the relation the residual depends on. A system, a body of knowledge or an occurrence of Work can each have relevant constituents. Comparing a service model with a less detailed model of the same service raises a different question. Which relevant distinctions does the second model still carry? Use B.5.MR if the comparison is one of refinement.

Use the subject pattern when the issue under repair is only ethical value framing, ethical conflict structure, ethical mediation or decision use, measurement, scale relation, coarse-graining relation, mathematical-lens validation, candidate generation, residual-reducing candidate-set work, final selection, causal outcome, evidence, or assurance. Return to C.30.ILC when a dependence across composition scales or scopes raises a question about the arrangement itself.

