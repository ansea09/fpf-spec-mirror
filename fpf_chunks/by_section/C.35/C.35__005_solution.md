---
chunk_kind: "child"
pattern_id: "C.35"
pattern_title: "Assess Generated or Discovered Results for Architecture Use"
section_id: "C.35:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.35/C.35__005_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.35 — Assess Generated or Discovered Results for Architecture Use"
  - "C.35:4 — Solution"
line_start: 95707
line_end: 95752
dependencies:
  - "A.22"
  - "A.6.M"
  - "C.16"
  - "C.18"
  - "C.19"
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
  - "C.32.ACS"
  - "C.32.ADR"
  - "C.32.P2S"
  - "C.32.PAD"
  - "C.33"
  - "C.34"
  - "E.18"
  - "G.5"
keywords:
  - "DSM"
  - "LLM"
  - "NAS"
  - "candidate input"
  - "discovered result"
  - "generated result"
  - "modal architecture proposal"
  - "structural discovery"
  - "structural synthesis"
---

### C.35:4 - Solution

**What qualifies?** Before interpreting a search result, compare the question put to the tool with the job. Trace the proposed use to the effects the recipient relies on. For each effect, check whether and how the search represents it. For quantities, check the variables, scales and units used. Find out whether the search excludes designs that fail to produce it, favours designs that do better, does both or ignores that effect. Check the constraints and the objective together against the work. If two activities can call on the same machine, separate bounds on their durations can leave a collision undetected. Compare what each candidate would require during the overlap with what the machine can deliver. One design meeting every applicable constraint can settle feasibility within the model. An unfinished search may still supply a feasible design or a record of alternatives examined. A claim that none qualifies needs grounds covering every admissible alternative, such as an exhaustive search or a proof of incompatible constraints. When searching a simplified model, map the allowed starts, changes and finishes into it. If every qualifying sequence would still qualify in the model, proving that the model has none excludes them in the original task. The converse can fail even if each change is possible in isolation. To carry out a proposed sequence, [recover the corresponding changes in the original task](https://fpf.tools/C.34:4).

**Which designs qualify by comparison?** To test a feasible design for dominance by another, start with the feasible alternatives. Under the Pareto rule, a rival dominates this design exactly when it does at least as well on every criterion and better on at least one. Set a rival aside for this test if it is worse or incomparable on any criterion, or if all criteria tie. Distinguish incomparability under the rule from missing evidence. For unresolved comparisons, check what values are possible together. Establish that at least one completion fits the evidence. If none fits, revisit the evidence and assumptions before judging dominance. One established instance of dominance refutes the claim that the design is nondominated. The evidence may already rule out the claim without identifying a particular rival. Try to complete the missing facts consistently so that every feasible rival falls short of dominance. If the evidence admits completions but none of that kind, some rival dominates in each, possibly a different one each time. To establish nondominance, rule out every completion in which a feasible rival dominates. If both kinds of completion remain possible, the claim is open. For a large set, seek a solution to the original constraints with these comparison conditions added. For the entire nondominated set also show that every feasible design left out is dominated by some feasible alternative. State the set searched and the set covered by the argument. Two designs with identical values can both qualify. Say if you keep one representative per value vector. To keep developing them, [which changes can the retained design support](https://fpf.tools/C.40:4.12.1)?

To call a design best, establish that under the applicable preferences it ranks at least as high as every admissible alternative. A verified bound may suffice. When minimising a single quantity, compare the value achieved by a feasible design with a proved lower bound on all feasible values. If the permitted scale admits no value at or above the bound and strictly below the one achieved, that design is optimal. If costs must be integers, round the lower bound up to the least integer at or above it. Equality with the achieved cost then certifies optimality. Where the scale leaves room for improvement, the bound alone settles neither the existence of a better design nor its absence. Check the units, any rounding, the question the solver ran and the limit on how far it may stop short (§11). With incomparable alternatives there may be no greatest design. Selecting one may require a further preference or a choice by the authorized recipient. A unique optimum excludes ties for best. A unique feasible design excludes every other feasible design regardless of preference.

**Who contributed what?** If any verified solution meets the brief, you can accept a design on those grounds regardless of who proposed it. To credit a participant with designing the organization, compare what their instructions, examples, tools and available sources supplied with the choices the design required. For each consequential choice, look in proposals, work records or observations for the step that settled it. Establish who made it and what help they had then. A participant given the organization can still have designed the check. Distinguish what a run returned, what the recipient adopted and what was installed. Look for the decision and installation evidence when those facts matter.

Use the smallest sufficient path:

1. Try the next use with the short account in §1. Check the facts that the reader must rely on. Stop if these already warrant the requested answer or action and any required checks are complete.
2. When organization status affects use, distinguish an obtaining structure, a refuted or unestablished claim about existing organization, and a proposal. Apply A.22's four discriminators to a positive structure claim. Add C.30 claim identity when the receiving use needs independent reidentification. Distinguish the representation when correspondence or representation operations matter; use C.29 for a remaining mathematical-representation choice, transfer, or reliance question.
3. When the receiving use relies on how the result arose, select the branch for that claim. A complex result may need separate accounts for claims arising through different operations; do not infer one branch's basis from another.

   - **Transformation.** Identify the source and result and trace the operation. Take a relationship, constraint or choice the recipient depends on. Check how the source establishes it and find what would do that work in the result (C.34 §4). Distinguish what was left out from what you have yet to verify.
   - **Discovery.** Follow a reported connection back to the observation or extraction rule and the material examined. Separate what was seen from what was inferred. Check how the finding was validated and what remains uncertain. To assess an apparent absence, check whether part of the relevant system lay outside the examination and how the procedure could miss a connection inside the region examined (C.33 §4). State what was covered and what is still unexplored.
   - **Proposal.** Trace the proposed arrangement from what its users need to what its parts would have to supply. Compare their joint demands with the available means. State the constraints, known omissions and checks still needed. Identify the source of each input the commissioning decision depends on. If the proposal promises that a feature will still work, start from the existing arrangement. For example, trace how a user can obtain a service or connect two components. Repeat with the proposed arrangement under every condition the promise covers (C.34 §4). Check any requirements on the parts themselves, such as the location of mounting holes.
4. When reliance depends on how the result arose, establish the operation and the history facts material to that use. Add the Method, independently admitted dated `U.Work`, and production, discovery-use or Work-to-change relation only when those claims are being made; retain the premises and evidence each requires. A rule can allow several results. To identify what a run returned, recover its output or establish the inputs and all conditions that determined it, including tie resolution and any random draws that mattered. If different outputs remain possible, a successful rerun can establish admissibility while leaving the original result open.
5. Add bearer feasibility, realized structure, publication, archive or front policy, evaluation, measurement, decision, reusable-generator, or next-claim references only when the intended use relies on that claim. Use the pattern for that claim rather than copying its dossier into C.35.
6. Stop when the intended user can derive from the available grounds which next move the result supports, with any unresolved condition, material limit or required return (§1, Adoption test). Materialize the optional full note only when those facts or their relied-on branch details need an independently reidentifiable result.

Use these patterns when their questions arise:

| Pattern | Question or use |
| --- | --- |
| `C.32` | Candidate-palette use. |
| `C.32.ACE` | Eval programs and results. |
| `C.16` | Measurement. |
| `C.29` | An unresolved mathematical-representation choice, transfer, or reliance question. |
| `C.30.AD` or `C.30.ASV` | Descriptions and views. |
| `G.5`, `C.18`, and `C.19` | Selected-set, archive, front, and pool claims. |
| [C.40 §4.2.10](https://fpf.tools/C.40:4.2.10) and [§4.2.1](https://fpf.tools/C.40:4.2.1) | Did generation or selection exclude a proposal? What can the next designer change? |
| `E.24.PUB` | Publication occurrence, form, and carrier. |
| `E.17` | A publication that is an episteme projection. |
| `C.32.PAD` and `C.32.ADR` | Project architecture decisions and their ADR-like publication, respectively. |
| `E.20`, `G.1`, `G.10`, or `G.11` | Only when the current question concerns a reusable generator or mechanism suite. |

**When the result describes a process or shows one sequence.** Compare what it shows with the choices and ordering rules of the proposed or existing process. To look for a different route, start where an alternative is allowed and test whether it can still lead to an acceptable finish (C.34 §4). To rule out every alternative, cover all possible departures from the route shown. A demonstration of one successful run can still be useful on its own. C.35 assesses the result for the declared architecture use. Cite an A.22.CGUS structure only when its positive A.22 and A.22.CGUS basis already obtains; retain an unestablished claim about an existing organization as unresolved, and a proposal as modal claim content.

The structure itself, when it exists, remains with `A.22.CGUS`, `E.18.3`, `C.32.P2S`, `E.23`, or another pattern defining the structure. If the encountered item is only a route card, narrative sequence, demonstrative slice, generated publication form, or presentation carrier, recover its claim-bearing result and represented object before making any positive structure claim.

When the encountered item is a narrative sequence, `A.6.3.NAR` governs only the selected-source carry-through, ordering and connective account, loss, reader use, and return.


