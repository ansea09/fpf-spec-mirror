---
chunk_kind: "child"
pattern_id: "A.3.3.TR"
pattern_title: "Construct a Rule for State Change"
section_id: "A.3.3.TR:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/A.3.3.TR/A.3.3.TR__012_sota-echoing.md"
commit_sha: "b3afa1ddf451abe2dcc66e17bc6af88a787ced43"
heading_path:
  - "A.3.3.TR — Construct a Rule for State Change"
  - "A.3.3.TR:11 — SoTA-Echoing"
line_start: 14487
line_end: 14502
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

### A.3.3.TR:11 - SoTA-Echoing

**Which relations can we leave out?** Keep an existing executable update when its order and effects already describe what matters (§1). Choosing one order too early can hide interference in §5.1. Eliminating an internal force can simplify the prediction in §5.2 but lose the answer about the connector. Sections 4.1–4.4 show where to separate the alternatives and which relations to solve together.

**Discrete operations and proof.** Lamport’s [*Specifying Systems*](https://lamport.azurewebsites.net/tla/book-02-08-08.pdf), chapters 2–3 and §5.7, gives the before/after actions, unchanged values and distinction between reachability and inductive proof used in §§4.2–4.4. See [§14.3.1](https://lamport.azurewebsites.net/tla/book-02-08-08.pdf#page=259) for exploration by TLC. Sections 8.4 and 8.6 distinguish the fairness assumptions used in §4.5. In TLA+ apply them to steps of the indicated action that change the specified state expression. Stuttering leaves that expression unchanged.

**When can a recorded execution test the rule?** Cirstea et al., [*Validating Traces of Distributed Programs Against TLA+ Specifications*, §§3–4](https://arxiv.org/pdf/2404.16075), match recorded updates to allowed behaviors even when only some variables are logged. Howard et al. [§§6.4–6.5](https://www.microsoft.com/en-us/research/wp-content/uploads/2024/07/nsdi25spring-final392.pdf#page=8) could stop at one matching behavior for trace validation. To identify an unrecorded fact in §4.4, ask whether a different answer still fits. [MongoDB’s account of its trace experiment](https://www.mongodb.com/company/blog/engineering/conformance-checking-at-mongodb-testing-our-code-matches-our-tla-specs) shows why the step choice in §4.1 matters. The model combined the old leader stepping down and the new one taking over into one step. The code took the two steps in succession. A mismatch can call for revising the correspondence itself.

**Constrained interaction.** Tong’s [*Classical Dynamics*, §2.3](https://davidtong.org/teaching/classical-dynamics/dynhtml/S2) shows how to retain the constraint force or eliminate it using suitable generalized coordinates. In the Newtonian construction in §§4.2 and 5.2 we can eliminate the internal force for the motion. Restoring it also lets us decide whether a different connector can maintain that motion.

**Coupled equations and events.** The [Modelica 3.7 specification, chapter 8 and §9.2](https://specification.modelica.org/maint/3.7/MLS.pdf#page=137) supplies rules for initialization, simultaneous equations and connections. In ordinary physical connectors, connected potentials agree and signed flows sum to zero. The parts still need their own laws (§4.2). In the [DAE representation](https://github.com/modelica/ModelicaSpecification/blob/v3.7/chapters/dae.tex#L130-L161), integration stops at an event and resumes after its relations are resolved. The example in §5.4 uses this immediate switching convention (§4.3.1). Check the device’s actual timing before adopting this convention.

**How can earlier readings constrain the current choice?** LaValle, [*Planning Algorithms*, §11.2.2, equations (11.29)–(11.31)](https://lavalle.pl/planning/ch11.pdf#page=10), propagates a set of possible states through a transition and intersects the result with the states consistent with an observation. Section 4.3.2 applies this construction at the time each reading describes. The decision maker may learn that reading later. For repeated choices Fu, Dimitrova and Topcu, [*Abstractions and sensor design in partial-information, reactive controller synthesis*](https://arxiv.org/pdf/1405.1630), use a failed control guarantee to investigate sensing limits and the model abstraction. The direct argument in §5.5 assumes the possible changes and omissions are known. In a coarser model check that the histories used to rule out a schedule are possible in the system of interest.

Reconsider the construction if another one retains the same consequential continuations or interaction result at lower effort, or if an observed missing interaction, intermediate effect or event defeats the rule. Methods for efficient exploration, proof, differential-equation solution and protocol design can develop the result when the constructed rule requires that work.

