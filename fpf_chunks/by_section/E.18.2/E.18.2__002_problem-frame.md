---
chunk_kind: "child"
pattern_id: "E.18.2"
pattern_title: "Transformation Flow Mathematical Description"
section_id: "E.18.2:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/E.18.2/E.18.2__002_problem-frame.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "E.18.2 — Transformation Flow Mathematical Description"
  - "E.18.2:1 — Problem frame"
line_start: 138552
line_end: 138602
dependencies:
  - "A.10"
  - "A.15"
  - "A.20"
  - "A.21"
  - "A.3.4"
  - "A.6.0"
  - "A.6.5"
  - "B.3"
  - "C.2.1"
  - "C.29"
  - "C.30"
  - "C.30.TFS-REL"
  - "E.17"
  - "E.18"
  - "E.18.1"
  - "E.18.3"
  - "E.18.NET"
  - "U.Episteme"
  - "U.Signature"
  - "U.Transformation"
keywords:
---

### E.18.2:1 - Problem frame

Use this pattern to describe exactly one selected subject mathematically. That subject is a transformation-flow structure or a network of such structures. The description may focus on an independently identified part of that subject. Section 4.2 distinguishes expression families by the structure and use they expose.

In a **graph representing selected creation relationships**, label each edge with its relation and direction where applicable. To trace an input to its source, read back along the link without reversing the relation. To show that the thing used or its supplier is a part, identify the whole and establish that relation separately. Choose the detail needed for the inquiry and state what a collapsed node retains. A graph whose nodes name only creator systems can describe a selected structure of those systems under A.22 and C.29. Use E.18.2 when the graph maps positions and relations in one selected transformation flow or network of flows. E.18.NET:1 shows what makes the commissioning and assembly flows members of such a network.

The primary EntityOfConcern of this pattern is the mathematical description `TransformationFlowMathematicalDescription@Context`: a `C.2.1 U.Episteme` specialization whose described ontic subject is exactly one selected `TransformationFlowStructure` under E.18 or one selected `TransformationFlowStructureNetwork@Context` under E.18.NET.

The one-TFS and network reference branches are mutually exclusive; `CandidateMathObject`, `ExpressionKind`, `MappingMode`, `PreservedStructure`, `LostStructure`, and `DeclaredUse` are fields of the description record. For instance, a drawing may show which cells the team calibrated yet leave out which rig it used on each (§4.1). The field `PublicationFaceRef?` references a separate E.17 publication face.

A single diagram can present several of the five values below. Identify which value the claim concerns.

| Value under concern | Pattern contribution used | Boundary |
|---|---|---|
| one selected compound structure of transformations and adjacent loci | E.18 defines one-TFS identity, allowed loci and relations, selection constraints, and local-value rules; apply those rules to select that structure | A graph or algebra can describe the structure. The structure and its expression have separate identities. |
| one selected network of independently identified TFS or nested-network members and cross-member relations | E.18.NET defines membership, boundary, and cross-member relation requirements; apply those rules to select the network and identify its obtaining cross-member relation occurrences | not a graph, record, view, or publication, and not several valuations or one internal subflow |
| mathematical description of exactly one selected TFS or network | `E.18.2` | records represented subject, expression kind, mapping mode, preserved/lost structure, declared use, and the boundary to stronger project claims |
| declared mathematical-lens use and its adequacy | C.29 defines the bounded adequacy test and returned lens-use result; apply it when adequacy, payoff, preserved/lost structure, or a stop condition is claim-bearing | Use the C.29 result here. E.18.2 does not define another adequacy test. |
| graph, table, equation or diagram as rendered | to check what can be read, inspect the expression on its carrier. Use `E.17` to construct or assess a publication face. For availability under `E.24.PUB`, establish that the intended audience can obtain the expression and recover the required content. Use the applicable view or architecture-description pattern when its membership or adequacy is at issue | the expression can convey the mathematical description. The selected TFS or network has its own identity |

For a constraint-governed unfolding structure (CGUS), use E.18.2 to describe the TFS or network it draws on. Use `E.18.3` to qualify the selected CGUS and `C.29` to assess a mathematical description of its own organization.

A graph, path expression, category object, algebra, tuple, or matrix may describe substrate positions, crossings, and condition labels, but the expression does not decide what claim or relation governs a continuation. A `GuardFail` event may supply facts for that judgement.

The expression may also describe preserved or lost structure, supporting relations to independently identified neighboring values, and stop or reconsideration questions; those claims remain in `TransformationFlowMathematicalDescription@Context` or a C.29 lens-use claim. The expression does not become the selected CGUS or its substrate and does not carry method, work, evidence, architecture, publication, or refresh authority.

#### E.18.2:1.1 - Use this when

- you need a mathematical description of one selected `TransformationFlowStructure` or one selected `TransformationFlowStructureNetwork@Context`, possibly focused on an independently identified part of that subject;
- a diagram or equation set helps compare composition, decomposition, coarser/finer partitioning, internal transfer, crossing, or refresh inside one TFS, or cross-member relations in one selected network, but the mathematical expression must not by itself authorize work;
- a source says "graph", "network", "path", "morphism", "algebra", "category", "workflow", "pipeline", "dataflow", or "functional diagram" and the claim being made is the mathematical description of one already selected TFS or TFS network;
- a reader needs to decide whether the visible object is one E.18 TFS, one E.18.NET network, an E.18.2 mathematical description, a C.29 lens-use claim, or only an E.17 publication face.

#### E.18.2:1.2 - What goes wrong if missed

A project source expression, source publication, or diagram can make a graph-shaped expression look like the flow structure itself. The team may then take mathematical neatness as evidence or as grounds for claims about work completion, gate readiness, architecture adequacy, or permission to act. The opposite error is also common: every graph-shaped structure is demoted to "just a diagram", so the selected structure, its slices, and its refresh boundaries disappear.

#### E.18.2:1.3 - What this buys

The practitioner can tell which inferences the mathematical expression supports. The record names exactly one represented E.18 TFS or E.18.NET network, the expression used, what the expression preserves, what it loses, the declared use, and the result returned after applying the pattern whose Solution answers any stronger claim.

#### E.18.2:1.4 - Not this pattern when

- one selected transformation-flow structure is the EntityOfConcern; use `E.18`;
- one selected network of independently identified TFS or nested-network members is the EntityOfConcern; use `E.18.NET`;
- one A.22-selected CGUS whose E.18.3 qualification uses an independently identified E.18 substrate is the EntityOfConcern; use `E.18.3`;
- one bounded transformation is the EntityOfConcern; use `A.3.4`;
- the claim is general mathematical-lens adequacy outside transformation-flow structures; use `C.29`;
- the question concerns the publication form, how the expression is presented to a reader or the publication of a view. Use `E.17` and the relevant view or architecture-description pattern;
- the claim is work planning, performed work, evidence, assurance, gate fit, gate decision, release, decision, or architecture adequacy; use the applicable row in §4.4 and keep the plan, Work, evidence relation, assurance result, gate result, release claim, choice, or architecture result returned there.

