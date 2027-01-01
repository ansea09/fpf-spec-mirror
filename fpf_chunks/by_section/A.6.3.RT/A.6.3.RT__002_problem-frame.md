---
chunk_kind: "child"
pattern_id: "A.6.3.RT"
pattern_title: "Representation Transition: Change Representation of the Same EntityOfConcern"
section_id: "A.6.3.RT:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.3.RT/A.6.3.RT__002_problem-frame.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "A.6.3.RT — Representation Transition: Change Representation of the Same EntityOfConcern"
  - "A.6.3.RT:1 — Problem frame"
line_start: 22785
line_end: 22818
dependencies:
  - "A.1.1"
  - "A.10"
  - "A.13"
  - "A.15"
  - "A.15.1"
  - "A.20"
  - "A.21"
  - "A.3.3"
  - "A.6.2"
  - "A.6.3"
  - "A.6.3.CR"
  - "A.6.3.CSC"
  - "A.6.3.NAR"
  - "A.6.4"
  - "A.7"
  - "B.3"
  - "B.5.2"
  - "B.5.2.0"
  - "C.2.1"
  - "C.2.7"
  - "C.26"
  - "C.27"
  - "C.29"
  - "E.10.D2"
  - "E.17.0"
  - "E.17.EFP"
  - "E.17.ID.CR"
  - "E.18"
  - "E.24.PUB"
  - "F.6"
  - "F.9"
keywords:
---

### A.6.3.RT:1 - Problem frame

Use this pattern when changing the representation language or the reasoning medium helps someone inspect, compare or calculate using the same material. A table shown in time order and the same table aligned by component can use one language while supporting different comparisons. Exporting the chosen table to another file can leave both the language and the reasoning medium unchanged.

What does the user want to do by changing the representation of the same subject? Start with the source, even if it gives only constraints and a partial construction. What does the new form enable, make easier, hide or suggest without support? Exact episteme identities matter only for some uses.

Plain starting vocabulary:

| Term | Plain meaning |
| --- | --- |
| `source material` | The source claims, table, prose, diagram, model, record, publication, or other material being re-represented. In an exact case, distinguish the source episteme from its form, carrier, world-side concern, and additional inputs. |
| `content to survive` | The claims, relations, commitments, uncertainty, source pins, or distinctions the target representation must still support for the declared use. |
| `target representation` | The table, diagram, symbolic expression, sequence of signs or other representation made for the receiving task. Its visible form or carrier does not by itself identify a receiving episteme. |
| `representation language` | The conventional system that admits the expressions and gives them readings. A change in layout can preserve the language while changing what its user can inspect or compare. |
| `reasoning medium` | What the representation lets a user inspect, compare, infer, traverse, or replay more or less easily. |
| `representation delta` | What changed in shape, notation, salience, topology, ordering, interaction, or another representation factor. |
| `loss and recoverability` | What becomes harder to see or is omitted, and how the user can recover it when it matters. |
| `use and return` | What the target supports, what it does not support, and when and where to return to source material. |
| `representation worker` | The person, team or system doing the conversion. A dated Work claim follows A.13 and independent A.15.1 admission; use F.6 only when precise assignment-bound attribution matters. Doing the conversion grants no authority over the represented claims. |

**First useful move.** Work back from the answer or action the user needs to what they must do with the source material (§4.1). Which distinctions must survive? Use the supplied representation or arrange the required inputs in a form the user can read. From the conventions and skills available to the user, show how to perform the operation and what follows. For a question about actual use, check existing evidence first (§4.1).

**What can go wrong.** A neat row or edge can hide uncertainty, shift attention to a different subject or suggest a relation the source never established.

**Practical gain.** You can decide what the new form supports and where to recover a missing distinction.

**Ordinary use.** For inspection, comparison, finding sources, discussion or reversible planning, a target and a short note usually suffice.

**Exact claim identity.** Independent citation, a change of scheme, disputed support or reliance on a decoder may require exact claims or a proof of preservation. Recover the two epistemes and the construction `v : X -> Y` with its dependencies and limits (§4.1.a).

**Actual transition.** Use `RepresentationTransitionRelation@Context` when the Work and all six participants matter (§4.1.b). Showing how to construct the diagram leaves open who did it.

**Not this pattern when.** Use A.6.3.CR for faithful restatement or translation when the receiver needs the same claims in other words or another language, A.6.3.NAR when reader-useful narrative ordering is primary, E.17.EFP when explanation adequacy is primary, A.6.4 when the EntityOfConcern changes, A.7 for carrier work or extraction that has not yet constituted a receiving episteme, and A.6.3.CSC when a narrower-use coarsened receiving episteme is primary.

