---
chunk_kind: "child"
pattern_id: "C.35"
pattern_title: "Assess Generated or Discovered Results for Architecture Use"
section_id: "C.35:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.35/C.35__005_solution.md"
commit_sha: "e63a5140c4c2a88a604bbf739677adb742bd0ecc"
heading_path:
  - "C.35 — Assess Generated or Discovered Results for Architecture Use"
  - "C.35:4 — Solution"
line_start: 93767
line_end: 93812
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

**Does any design qualify?** One design meeting every applicable constraint can settle feasibility within the model. An unfinished search can still tell the next designer which alternatives were examined. A claim that none qualifies needs grounds covering every admissible alternative, such as an exhaustive search or a proof of incompatible constraints. When searching a simplified model, map the allowed starts, changes and finishes into it. If every qualifying sequence would still qualify in the model, proving that the model has none excludes them in the original task. The converse can fail even if each change is possible in isolation. To carry out a proposed sequence, [recover the corresponding changes in the original task](https://fpf.tools/C.34:4).

**Which designs qualify by comparison?** To call a feasible design nondominated, exclude feasible alternatives that do at least as well on every stated criterion and better on one. For the entire nondominated set also show that every feasible design left out is dominated by some feasible alternative. State the set searched and the set covered by the argument. Two designs with identical values can both qualify. Say if you keep one representative per value vector. To keep developing them, [which changes can the retained design support](https://fpf.tools/C.40:4.12.1)?

To call a design best, establish that under the applicable preferences it ranks at least as high as every admissible alternative. A verified bound may suffice. With incomparable alternatives there may be no greatest design. Selecting one may require a further preference or a choice by the authorized recipient. A unique optimum excludes ties for best. A unique feasible design excludes every other feasible design regardless of preference.

**Who contributed what?** Where the commission accepts any verified solution, the design can qualify whoever proposed it. To credit a participant with designing the organization, identify the choices left open by the inputs and generation method and what shows who made them. A participant given the organization can still have designed the check. Distinguish what a run returned, what the recipient adopted and what was installed. Look for the decision and installation evidence when those facts matter.

Use the smallest sufficient path:

1. Give or reuse the sufficient account. If it lets the receiver make the intended next move, stop.
2. When organization status affects use, distinguish an obtaining structure, a refuted or unestablished claim about existing organization, and a proposal. Apply A.22's four discriminators to a positive structure claim. Add C.30 claim identity when the receiving use needs independent reidentification. Distinguish the representation when correspondence or representation operations matter; use C.29 for a remaining mathematical-representation choice, transfer, or reliance question.
3. When the receiving use relies on how the result arose, select the branch for that claim. A complex result may need separate accounts for claims arising through different operations; do not infer one branch's basis from another.

   - A transformation adds source and result objects, trace, preservation, and loss.
   - A discovery adds observation or extraction basis, what is observed, what is inferred, what remains unknown, the covered and unexplored region, uncertainty, and validation.
   - A generative proposal adds constraints, proposed organization content, known omissions, and validation needs; state the origin of any input on which the commissioning decision depends. For preservation, also identify the baseline and the relation to what is proposed.
4. When reliance depends on how the result arose, establish the operation and the history facts material to that use. Add the Method, independently admitted dated `U.Work`, and production, discovery-use or Work-to-change relation only when those claims are being made; retain the premises and evidence each requires. A rule can allow several results. To identify what a run returned, recover its output or establish the inputs and all conditions that determined it, including tie resolution and any random draws that mattered. If different outputs remain possible, a successful rerun can establish admissibility while leaving the original result open.
5. Add bearer feasibility, realized structure, publication, archive or front policy, evaluation, measurement, decision, reusable-generator, or next-claim references only when the intended use relies on that claim. Use the pattern for that claim rather than copying its dossier into C.35.
6. Stop when the receiver knows the supported next move and any unresolved condition, material limit or return. Materialize the optional full note only when those facts or their relied-on branch details need an independently reidentifiable result.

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

**Use concerning CGUS.** When a result is useful because it describes, compresses, or demonstrates a constraint-governed unfolding organization, C.35 admits only that result for the declared architecture use. Cite an A.22.CGUS structure only when its positive A.22 and A.22.CGUS basis already obtains; retain an unestablished claim about an existing organization as unresolved, and a proposal as modal claim content.

The structure itself, when it exists, remains with `A.22.CGUS`, `E.18.3`, `C.32.P2S`, `E.23`, or another pattern defining the structure. If the encountered item is only a route card, narrative sequence, demonstrative slice, generated publication form, or presentation carrier, recover its claim-bearing result and represented object before making any positive structure claim.

When the encountered item is a narrative sequence, `A.6.3.NAR` governs only the selected-source carry-through, ordering and connective account, loss, reader use, and return.


