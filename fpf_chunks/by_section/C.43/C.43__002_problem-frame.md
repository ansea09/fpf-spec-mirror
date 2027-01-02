---
chunk_kind: "child"
pattern_id: "C.43"
pattern_title: "Control a Process: Coordinate Planning and Correction"
section_id: "C.43:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/C.43/C.43__002_problem-frame.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.43 — Control a Process: Coordinate Planning and Correction"
  - "C.43:1 — Problem frame"
line_start: 112664
line_end: 112683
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

**First useful move.** Start from what is still possible given the observations and earlier actions, or from the allowed starting conditions before the first observation. Follow what the process could do under commands already issued, including those still taking effect. For a short list, try each possibility. For a range, use the process dynamics to bound how far it could move over the period you need to cover. A bound can cross a limit even if the process never does. If the limit must hold in every allowed case, one allowed course of events that breaches it refutes the guarantee. If the probability of a breach must be at most a stated value, compare the probability with that cap. A justified upper bound within the cap suffices. A lower bound above it proves the risk too high. An upper bound above it leaves that question open on its own. To report an actual breach, establish what happened. If there is no controller yet, consider what could happen without intervention. Allow for disturbances. Compare these courses of events with the required behaviour, limits and reserves (§§4.1–4.2, 4.5).

Work back from each threat to when a correction could still take effect (§§4.1.5, 4.5). Check whether you can revise the plan and put it into effect within that time. If you might be too late, try what the present controller can do. If there is none, look for an intervention you can still arrange or a way to prevent the threatened situation (§4.5). Follow any proposed action up to the next choice. Account for any reserve it spends, any change to the estimate and any planned move it puts out of reach before issuing the next command.

If there is time for one decision, work out what to do with what you can know by then (§4.2). If several decisions have to run at different rates, work out what each can leave to the others (§4.1.5). Check what you can guarantee. If the decision permits risk, compare the consequences and their chances (§§4.4, 5.1).

**What do you have to deliver?** To [explain a control response](https://fpf.tools/C.43.EX), establish how the regulator could have produced it and which alternatives the evidence rules out. To [design a control architecture](https://fpf.tools/C.32.LCA), settle how observations, decisions and means of intervention will work together. To [change controllers in service](https://fpf.tools/C.43.CT), establish how to get from the present arrangement to one that can take over. Here the job is to **steer**. Use those results where needed, act from the state you have reached and revise the course as you learn what your actions did. [The control mantra](https://fpf.tools/C.43:4.9) brings these decisions together.

Practitioners and researchers can use this method with control distributed among participants as well as with a single controller. Claims about machines, organizations and organisms need the corresponding subject knowledge and evidence.

Use an adequate controller, plan or established response directly. Apply **A.15.7** to select the next action within an understood working Method. Use **C.32.LCA** to construct or alter the arrangement. Return with the proposed change to §4.5 when you also need to get there from the present one. You can often restore a missing connection in the explanation while keeping the arrangement in place.

When explaining how a person, animal or organization acts, treat an attributed goal or internal model as a hypothesis. Deciding what they ought to do takes a further judgement.

