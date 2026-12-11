---
chunk_kind: "child"
pattern_id: "C.30.ILC"
pattern_title: "Cross-Scope Architecture Residual Triage"
section_id: "C.30.ILC:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/C.30.ILC/C.30.ILC__002_problem-frame.md"
commit_sha: "0ddb71c2e35f03633dfeccb6be32635bbc7c81ad"
heading_path:
  - "C.30.ILC — Cross-Scope Architecture Residual Triage"
  - "C.30.ILC:1 — Problem frame"
line_start: 78402
line_end: 78462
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

Use this pattern to decide **where to intervene when a local improvement impairs another result**. Does the loss follow from the way contributions fit together? Can a different local choice recover both results within the present architecture? Or is there a particular connection to reconsider?

**Follow the effect.** Start with the outcome at stake and the alternative being considered. Ask what the outcome depends on and what the alternative changes. Where the outcome depends on composition, trace how the contribution of a constituent reaches the whole. Where a contribution, resource or piece of information has several uses, ask what each use draws on and under what conditions. Follow whichever dependencies can change the answer. A constituent can serve several wholes. A single use can draw on several constituents. The resulting account can cross both scales of a holon and the boundaries of particular uses.

These questions often arise when practitioners say things like:

```text
"Optimization at the component scope breaks the wider holon."
"We added modularity, but integration exceptions grew."
"Local agent autonomy conflicts with the control or policy scope."
"At one scale window the architecture is stable; at the next, bespoke bridges appear."
"The team optimizes latency, but the evidence or assurance scope becomes unrepairable."
"We may need to add, split, or mediate a constituent or encompassing whole, a declared scope, a control layer, interface grammar, work scope, or evidence scope, but it is not clear which architecture move is admissible."
```

**Where to look first.** In an assembly cell, the motion of each arm contributes to the cell’s cycle. The controller also supplies records for an audit. An assembly team retunes the arm controllers. Individual arms finish faster, yet the team reports more cell stoppages and more audit exceptions. Which effect, if any, follows from the change?

- For the stoppages, compare the time the arm controller takes to acknowledge a request with the interval the cell controller allows. Use the active configuration and the recorded reason for a stop to distinguish a timeout from a shortage of material. To explain an increase across jobs, also check which jobs and operating conditions were compared.
- For the audit exceptions, compare the records the retuned controllers supply with the information the auditor needs to settle the question under review. Changed audit criteria can produce more exceptions even if the controllers supply the same records.

If the earliest possible acknowledgement comes after the cell’s deadline, that interface cannot support a cycle that depends on a timely reply. Where the cell can continue after a timeout, check the result of that alternative. If a particular stop prompted the inquiry, establish what triggered it. Counts of stops and exceptions tell the team where to investigate. The result of the investigation determines whether to change the exchange, the control functions, the evidence supplied for the audit or something else. Use C.30.ASV when a structural view helps establish that result.

Name the affected composition scales or scopes and the dependency that links the results. Explain which choice remains possible within the present arrangement. If the arrangement prevents the combination, identify what would have to change and why. An ordinary explanation can finish the work. Use `CrossScopeArchitectureResidualTriageRecord@Context` when a comparable record would help the recipient.

The primary `EntityOfConcern` is the remaining loss across scales of a holon or across other declared scopes in the described holon or holon family for a named architecture concern and intended use. The described holon may be an admitted system, organization-as-system, episteme, method, work occurrence, discipline, or another admitted holon kind. Publication-family material uses the episteme and publication patterns. A MethodDescription is an episteme; a Method uses `A.3.1` and the relations claimed for it.

A phrase in a description, a diagram label, or a mathematical-lens output may make the residual visible, but it is not the residual itself and does not become the center of this pattern.

**What is in conflict?** A `CrossScopeArchitectureConflict@Context` concerns an arrangement of one holon or family in which improving one result impairs another across scales of composition or across the scopes in which those results matter. It can also concern a combination of results that the arrangement rules out. Trace the dependence through the actual structure. It might concern what can pass through an interface, how a resource is allocated, the timing of an action or what evidence is accessible. The grounds can differ. A physical limit constrains what can happen. An acceptance rule identifies what a recipient will take. A hypothesis about what the recipient needs is open to correction.

**Composition** tells you which parts constitute a whole and, with the way they interact, what their contributions can achieve together. **Scope** tells you where a claim holds or a condition applies. Determine both wherever the inference needs them. For a contribution to several wholes, find out whether they can use it on the same terms. Even at a single scale, two uses may compete for one resource. Different purposes can also be served together.

For example, an auditor wants to reconstruct who acted. A public reader wants to compare counts. Those purposes are compatible. Ask whether both recipients need the same view of the controller log. Suppose the auditor can identify the operator only from a name in the export, and the publication rule excludes names. A single identical export cannot serve both uses under these conditions. Giving the auditor access to a separate view would let the publisher omit names from the public one. If the auditor can already consult the internal log, the proposed extra export may be unnecessary.

Keep a conflict confined to one scale and scope with its subject method. Where the connection across scopes is still a conjecture, state what observation or design fact would settle it.

Use `FrustrationResidual` for a loss that persists as one result improves at another’s expense. State which local changes have been tried and what remains, or give a reason why changes of that kind cannot suffice. With one shared export and the two conditions above, changing the name field alone always leaves one use unsupported.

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

It asks which declared composition scale, declared scope, aggregation scope, control layer, organizational scope, work scope, evidence scope, system scope, environment scope, scale window, interface grammar, allocation boundary, publication section, or source-return condition bears the residual. For a composition scale, identify the kind of whole, its constituents and the relation the residual depends on. A system, a body of knowledge or an occurrence of Work can each have relevant constituents. Comparing a service model with a less detailed model of the same service raises a different question. Which relevant distinctions does the second model still carry? Use B.5.MR if the comparison is one of refinement.

Use the subject pattern when the issue under repair is only ethical value framing, ethical conflict structure, ethical mediation or decision use, measurement, scale relation, coarse-graining relation, mathematical-lens validation, candidate generation, residual-reducing candidate-set work, final selection, causal outcome, evidence, or assurance. Return to C.30.ILC when a dependence across composition scales or scopes raises a question about the arrangement itself.

