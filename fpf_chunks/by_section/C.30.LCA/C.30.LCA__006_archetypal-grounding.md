---
chunk_kind: "child"
pattern_id: "C.30.LCA"
pattern_title: "Control Structure View Adequacy (LCA)"
section_id: "C.30.LCA:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.30.LCA/C.30.LCA__006_archetypal-grounding.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.30.LCA — Control Structure View Adequacy (LCA)"
  - "C.30.LCA:5 — Archetypal Grounding"
line_start: 85262
line_end: 85278
dependencies:
  - "A.10"
  - "A.20"
  - "A.21"
  - "A.22"
  - "A.3.3"
  - "B.2.5"
  - "B.3"
  - "C.27"
  - "C.28"
  - "C.29"
  - "C.30"
  - "C.30.AD"
  - "C.30.ASV"
  - "C.30.LCA"
  - "C.30.STRAT"
  - "C.30.TFS-REL"
  - "C.32.LCA"
  - "E.17.0"
  - "E.18"
  - "E.18.2"
  - "G.6"
keywords:
  - "control-structure view"
  - "controller"
  - "feedback closure"
  - "layered control architecture"
  - "observer"
  - "plant"
  - "rate band"
  - "supervisor"
---

### C.30.LCA:5 - Archetypal Grounding

| Archetype | Without C.30.LCA | With C.30.LCA |
|---|---|---|
| System | A plant, controller, or supervisor diagram is treated as if the drawing itself established the controlled system's behavior. | The controlled system, controller, observer, planner, supervisor, boundaries, rate bands, control relations, and selected control structure remain separately recoverable. For a tank with a level sensor, “the shutdown controller samples once a second” states a timing condition. To establish shutdown before overflow, start from a reliable level reading and its uncertainty. Establish that the shutdown threshold will trigger action on the rising trajectories of concern and that the valve will stop inflow within the assumed interval, including sampling, command delay and valve travel. Compare the least free volume consistent with the reading with an upper bound on the increase in stored volume at any time from that reading through shutdown. The final volume alone can hide an earlier peak. Free volume strictly above the bound rules out overflow throughout that interval. |
| Episteme | A control-description publication is read as structure, `U.View`, or proof because it uses familiar control labels. | The description episteme has one selected-structure EntityOfConcern; it is a view only through E.17.0 conformance. Representation, publication, and proof-like claims stay separate. |

“Supervisor S is to send allowed-mode commands to controller C and receive its status.” The drawing can warrant that account of the proposal. To establish how an executable drawing affected the plant, trace the version and branch the interpreter ran (§4.1), the resulting command and its delivery. Establish the response at the plant and check competing explanations for it (C.28). The drawing prepared for review can look the same even if a different revision ran (§4.1).

In a view of control at pump and station scales, identify the pump quantity and the station quantity, which observation and intervention serve each, and how the pump participates in station delivery. One controller may regulate both. In a view of the functional layers regulating one pump, identify the functions grouped for observation, planning or regulation and the estimates, targets or commands they exchange. Name an inter-layer control relation where a decision in one layer can actually constrain or redirect a decision in another. [C.43 §5.7](https://fpf.tools/C.43:5.7) shows how pump pressure can rise with no increase in delivery.

**What does the display show?** A safety note claims that a plant is safe because the supervisor monitors the lower controller. A display can show measurements even while commands run on a timer. For feedback between the supervisor and the lower controller in one episode, establish what the supervisor observed about the lower controller, how the rule or judgement in use depended on that observation, and which resulting influence reached the lower controller. A timestamp can fit both a fixed schedule and an observation-dependent rule. Look for a record of which rule the controller executed or how the supervisor made the decision. Knowing the reading and the resulting command can still leave both rules possible. A claim about the physical effect of that command needs evidence of the plant response. To extend the feedback claim to another operating mode, check the signals available in time, the rule enabled in that mode and the return to the controller. To assess safety, identify the hazard and establish how the response addresses it under the conditions at issue.

**Which update could first affect the drive?** A source calls the arrangement a control stack. For a timing view, record the pressure sensor’s sampling interval, the regulator’s command-update period and the planner’s target-update period when those quantities are periodic. For an event-triggered command, identify the trigger and any specified timing for applying the command at the drive after detection. To find when the command can still take effect in time, work back from when the physical effect is needed. Allow for the delay from application to effect and check whether reaching the limit exactly counts. Follow a pressure change just after sampling. Which sample could first cause the regulator to act, and at which update could the drive use that command? Can a later update replace the request before the drive acts? A target change can alter both timing and response. Check the remaining phases or establish a bound covering them before promising a response time. Compare the two schedules in [C.43 §5.7](https://fpf.tools/C.43:5.7).

**Can we attribute a mode change?** A subsystem is supervised by an external controller System. The C.30.LCA note cites the observation and returned-influence relations together with B.2.5's compound assertion and its coupling basis. Suppose the log identifies the system that changed the mode and the rule it ran. The assignment records are missing for the interval in question. We can trace the intervention to that system. To attribute it to a particular duty holder we still need evidence of which assignment was in force (§4.1).

