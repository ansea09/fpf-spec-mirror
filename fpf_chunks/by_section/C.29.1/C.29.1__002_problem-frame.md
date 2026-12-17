---
chunk_kind: "child"
pattern_id: "C.29.1"
pattern_title: "Mathematical Result Transfer"
section_id: "C.29.1:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/C.29.1/C.29.1__002_problem-frame.md"
commit_sha: "9c74e95a15bf8619eb75c05ceeaf1ebd1f13cd49"
heading_path:
  - "C.29.1 — Mathematical Result Transfer"
  - "C.29.1:1 — Problem frame"
line_start: 74163
line_end: 74178
dependencies:
  - "A.3.3"
  - "A.6.3.RT"
  - "B.5"
  - "B.5.MPC"
  - "C.29"
keywords:
---

### C.29.1:1 - Problem frame

**Use this when** you have two mathematical accounts of a working situation, or a proposed change of representation, and want to carry a result from one to the other. The difficulty is whether the correspondence preserves the operation, distinction or condition on which that result depends. For example, can you tell from a stock total whether you can reserve an item? Can you calculate a route’s cost from its summary? Would a change of coordinates simplify a coupled calculation while preserving the result?

Mathematical Lens Use, C.29, covers choosing a mathematical account and returning its consequence to a working question. Within that broader use, this pattern develops transfer of a mathematical result: construct the correspondence, compare the relevant operations, and obtain a consequence that survives the change. The work is to establish when a result obtained in one account can serve as an answer or premise in the other.

**What changes in practice.** Identify what the inputs to a familiar formula represent and check whether its conclusion still holds after the change. A first useful result can be an equality, a sufficient bound or two allowed cases that look the same in the new account yet give different answers. To answer the original question in both cases, you have to tell them apart. How much more would you need to know? A single comparison may suffice. You may also be able to answer a narrower question with the information you have.

For example, suppose there is one item on hand. Can you reserve it? That depends on whether someone has already reserved it. The stock total is one in either case. With any number of items on hand, you can tell whether you may reserve one more by comparing the quantity reserved with the total. If you keep just the total and the yes or no, can you update the answer as reservations come in? Section 5.1 shows how to tell when you need to know how many items remain available.

**Ordinary non-use boundary.** Use a familiar result directly when the correspondence and its conditions are already established for the present use. A symbol rename or conversion under an established notation rule normally needs only A.6.3.RT. If the mathematical object or result is still missing, construct it in the relevant mathematical practice; C.29 helps choose the account and B.5 helps organize the missing reasoning. Transfer cannot provide an absent theorem by itself. If the mathematical relation is established but its physical interpretation or execution remains unresolved, use B.5.MPC to connect those contributions.

Be able to identify what the source quantities mean and follow the operation being transferred, or obtain its explanation from a suitable mathematical contributor. The worked cases explain their elementary constructions.

Start with the proof, calculation, model, summary or proposed mapping you have. You can use it directly without repeating the choice of lens or filling in a full lens card.

