---
chunk_kind: "child"
pattern_id: "C.29.1"
pattern_title: "Mathematical Result Transfer"
section_id: "C.29.1:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/C.29.1/C.29.1__002_problem-frame.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.29.1 — Mathematical Result Transfer"
  - "C.29.1:1 — Problem frame"
line_start: 80724
line_end: 80739
dependencies:
  - "A.3.3"
  - "A.6.3.RT"
  - "B.5"
  - "B.5.MPC"
  - "C.29"
keywords:
---

### C.29.1:1 - Problem frame

**Use this when** you have two mathematical accounts of a working situation, or a proposed change of representation, and want to carry a result from one to the other. For example, an inventory total may give the number of items recorded as on hand. To tell whether you can reserve another item, you may also need to know how many have been promised. Check which operations you can perform in the new account and which conclusions you can still justify. Before losing the original inputs, decide what to keep for the next calculation or whoever may have to revise it next.

Mathematical Lens Use, C.29, covers choosing a mathematical account and returning its consequence to a working question. Within that broader use, this pattern develops transfer of a mathematical result: construct the correspondence and compare the operations to establish which results of one account can serve as answers or premises in the other.

**What changes in practice.** Identify what the inputs to a familiar formula represent and check whether its conclusion still holds after the change. A first useful result can be an equality, a sufficient bound or two allowed cases that look the same in the new account yet give different answers. If each case requires its own exact answer, you have to tell them apart. If any one of several actions will do, try finding one that works in both. To guarantee success, it must work in every case the performer still cannot distinguish (§4.4). How much more would you need to know? A single comparison may suffice. You may also be able to answer a narrower question with the information you have.

Will you need the answer only now, or again after an update? A summary that settles the question today may omit what you need to revise it. Try the same permitted sequence from two cases that look alike. If the same subsequent information can leave you needing different exact answers, distinguish the cases now (§4.4). [Section 5.1](https://fpf.tools/C.29.1:5.1) shows how the number of possible updates changes what you have to retain.

**Ordinary non-use boundary.** Use a familiar result directly when the correspondence and its conditions are already established for the present use. A symbol rename or conversion under an established notation rule normally needs only A.6.3.RT. If the mathematical object or result is still missing, construct it in the relevant mathematical practice; C.29 helps choose the account and B.5 helps organize the missing reasoning. Transfer cannot provide an absent theorem by itself. If the mathematical relation is established but its physical interpretation or execution remains unresolved, use B.5.MPC to connect those contributions.

Be able to identify what the source quantities mean and follow the operation being transferred, or obtain its explanation from a suitable mathematical contributor. The worked cases explain their elementary constructions.

Start with the proof, calculation, model, summary or proposed mapping you have. You can use it directly without repeating the choice of lens or filling in a full lens card.

