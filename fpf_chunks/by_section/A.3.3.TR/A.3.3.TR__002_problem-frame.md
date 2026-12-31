---
chunk_kind: "child"
pattern_id: "A.3.3.TR"
pattern_title: "Construct a Rule for State Change"
section_id: "A.3.3.TR:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/A.3.3.TR/A.3.3.TR__002_problem-frame.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "A.3.3.TR — Construct a Rule for State Change"
  - "A.3.3.TR:1 — Problem frame"
line_start: 14605
line_end: 14616
dependencies:
  - "A.22.CGUS"
  - "A.3.3"
  - "A.3.3.CC"
  - "B.5.FM"
  - "B.5.MPC"
  - "B.5.MPC.R"
  - "C.11.DUA"
  - "C.29.1"
  - "C.29.2"
keywords:
---

### A.3.3.TR:1 - Problem frame

Use this pattern when you can describe a state and need to construct or revise a rule for how it can change. Where several parts contribute, how do their operations and interactions determine the change? Which changes must hold together and which are alternatives? To work backwards from observations, find out which intervening changes would fit them on the same run (§4.4). To check a guarantee, distinguish preserving a property from reaching a goal (§§4.4–4.5).

**First useful move.** Take one change. What must hold for it to happen? Which values enter it, when are they taken and what can change in between? Write what the change determines and what stays fixed. For motion, start with the forces on the body whose acceleration you need ([§5.2](https://fpf.tools/A.3.3.TR:5.2)). For a program, find which value each instruction actually uses ([§5.1](https://fpf.tools/A.3.3.TR:5.1)).

The Method constructs a rule relating states or describing their continuous evolution under stated inputs. “Allowed” means permitted by that model. The resulting rule can support a conditional calculation, reveal competing continuations or identify a missing interaction, operation or input. A.3.3 supplies the criteria for a U.Dynamics episteme and connects its state space, transition law and observation account.

The finite examples use ordinary arithmetic and conditions. The mechanical example in §5.2 also uses derivatives and Newton’s equation. For your own subject, supply the laws or operation rules that govern its change.

If a suitable state-change rule already answers the question, apply it directly. When only compatible arrangements are needed, A.3.3.CC can supply that result before a rule of change is available. Use the present Method to construct or revise the rule.

