---
chunk_kind: "child"
pattern_id: "C.43"
pattern_title: "Control a Process: Coordinate Planning and Correction"
section_id: "C.43:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/C.43/C.43__002_problem-frame.md"
commit_sha: "471664ac441f48c38a36064dddaed493e9ed5740"
heading_path:
  - "C.43 — Control a Process: Coordinate Planning and Correction"
  - "C.43:1 — Problem frame"
line_start: 109843
line_end: 109860
dependencies:
  - "A.12"
  - "C.11"
  - "C.11.CRC"
  - "C.11.DBR"
  - "C.30.LCA"
  - "C.32.LCA"
  - "C.40.OD"
  - "C.43"
  - "C.43.CT"
  - "C.43.EX"
keywords:
---

### C.43:1 - Problem frame

Use this when you have to **control a process while it keeps changing**. What can you let the regulator correct between revisions of the plan? Which corrections must the planner hear about before committing to the next move? You may have to act again before you can see the result of your last command. [Find what must come back inside the controller](https://fpf.tools/C.43:4.1.5).

A forecast can be accurate and leave no time to act. A local correction can use the capacity needed for the next commitment. Even when you can explain the response so far, the next change of reference may defeat the regulator.

**First useful move.** Under the commands already in force, where could the process depart from the plan, exceed a limit or use up a reserve? Work back from each threat. How soon could we lose the means or the time to correct it (§§4.1.5, 4.5)? Could the next change of plan take effect in time? If not, what could the controller already in place do? Follow that action through to the next choice. Did the correction use up a reserve, change the estimate or make a planned move impossible? Use the answer before issuing the next command.

If there is time for one decision, work out what to do with what you can know by then (§4.2). If several decisions have to run at different rates, work out what each can leave to the others (§4.1.5). Check what you can guarantee. If the decision permits risk, compare the consequences and their chances (§§4.4, 5.1).

**What do you have to deliver?** To [explain a control response](https://fpf.tools/C.43.EX), establish how the regulator could have produced it and which alternatives the evidence rules out. To [design a control architecture](https://fpf.tools/C.32.LCA), settle how observations, decisions and means of intervention will work together. To [change controllers in service](https://fpf.tools/C.43.CT), establish how to get from the present arrangement to one that can take over. Here the job is to **steer**. Use those results where needed, act from the state you have reached and revise the course as you learn what your actions did. [The control mantra](https://fpf.tools/C.43:4.9) brings these decisions together.

Practitioners and researchers can use this method with control distributed among participants as well as with a single controller. Claims about machines, organizations and organisms need the corresponding subject knowledge and evidence.

Use an adequate controller, plan or established response directly. Apply **A.15.7** to select the next action within an understood working Method. Use **C.32.LCA** to construct or alter the arrangement. Return with the proposed change to §4.5 when you also need to get there from the present one. You can often restore a missing connection in the explanation while keeping the arrangement in place.

When explaining how a person, animal or organization acts, treat an attributed goal or internal model as a hypothesis. Deciding what they ought to do takes a further judgement.

