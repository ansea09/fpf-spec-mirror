---
chunk_kind: "child"
pattern_id: "A.3.4"
pattern_title: "U.Transformation: Actual Bounded Change Under Conditions"
section_id: "A.3.4:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/A.3.4/A.3.4__013_sota-echoing.md"
commit_sha: "166b04736f760725f4d95c82e80434f0702da4b2"
heading_path:
  - "A.3.4 — U.Transformation: Actual Bounded Change Under Conditions"
  - "A.3.4:11 — SoTA-Echoing"
line_start: 14777
line_end: 14789
dependencies:
  - "A.1"
  - "A.10"
  - "A.11"
  - "A.14"
  - "A.15.1"
  - "A.15.2"
  - "A.15.PROD"
  - "A.22"
  - "A.3"
  - "A.3.1"
  - "A.3.2"
  - "A.3.3"
  - "A.6.1"
  - "A.6.RCD"
  - "A.6.REL"
  - "A.7"
  - "B.2"
  - "B.3"
  - "C.13"
  - "C.2.1"
  - "C.27"
  - "C.27.TA"
  - "C.29"
  - "C.32.P2S"
  - "E.18"
  - "E.18.1"
  - "E.24"
  - "E.24.UK"
  - "F.18"
  - "G.11"
keywords:
  - "actual bounded change"
  - "actual subject facts"
  - "changed referent"
  - "continuity and reidentification"
  - "occurrence boundary"
  - "transformation composition"
---

### A.3.4:11 - SoTA-Echoing

The first four sources concern how to identify a change. The last two address what we can learn about an earlier change from observations.

| Source and practice answer | Use in A.3.4 | Contribution and limits |
| --- | --- | --- |
| Marletto, Deutsch, and Vedral, ["Tests of constructor theory"](https://arxiv.org/abs/2606.07352v1), 2026, arXiv edition `2606.07352v1`, reviews the experimental-test branch of constructor theory in terms of possible and impossible tasks and constructors rather than ordinary program execution. | A.3.4:4.1 and 4.7 require an independently grounded actual bounded change even when a constructor-theory task or formal transformation is used; case 5.4 keeps the proof term or morphism expression as representation. | Use the task/constructor distinction to discipline possibility and governing conditions. A task, its description, a constructor label, or a formal expression does not establish the actual occurrence, project-world realization, evidence, or permission. |
| Deutsch and Marletto, ["Constructor theory of time"](https://arxiv.org/abs/2505.08692v3), 2025, arXiv edition `2505.08692v3` revised in 2026, shows within that branch why duration and dynamics need an account distinct from task possibility. | A.3.4:4.1 identifies the occurrence through its extent or formal ordering boundary and actual subject facts; 4.4-4.5 use `C.27.TA` for temporal aspects, `C.27` for temporal-claim adequacy, and `A.3.3` for dynamics; case 5.1 keeps the control-law episteme separate from the cooling-loop change. | Preserve the separation among task, duration, dynamics, and actual occurrence without importing constructor theory as FPF temporal ontology. Duration, a dynamics model, or a task specification alone leaves actual occurrence identity unresolved. |
| Guizzardi, Benevides, Fonseca, Porello, Almeida, and Sales, ["UFO: Unified Foundational Ontology"](https://doi.org/10.3233/AO-210256), 2022, develops the UFO account through distinct micro-theories that include events, situations, participation, causation, and change. | A.3.4:4.1 and 4.3-4.5 keep actual-change identity, subject facts, participation or work-to-change facts, causation, assertion, and representation as separate questions; case 5.6 applies that split to a system in a flow. | These distinctions help formulate separate participation, causation and change claims. Event mereology requires its own construction basis. Identify one `U.Transformation` at the resolution needed by the use; open participation, causation, work, or representation only through the pattern for that claim. |
| Borgo and Righetti, ["Towards Applied Constructional Ontology"](https://doi.org/10.3233/FAIA250480), 2025, argues that applied constructional ontology requires explicit choices about mereology, dependence, identity, and application concerns. | A.3.4:4.2 and the PumpSkid case 5.7 independently identify the local changes, reject composition by timing or representation, and return the missing basis for a positive composition claim. | Temporal inclusion, graph adjacency, a shared referent, a construction label, or a selected structure supplies neither transformation composition nor part identity. |
| In [Estimation and Verification of Partially Observed Discrete-Event Systems](https://doi.org/10.1002/047134608X.W8400) (2019, Proposition 3 and Algorithm 4), Xiang Yin combines estimates from earlier and later observations. | §4.1.1 uses this construction to recover conditions at an earlier boundary. | To count occurrences, retain the relevant history even when different counts lead to the same present state. |
| In [A Uniform Framework for Diagnosis of Discrete-Event Systems With Unreliable Sensors](https://doi.org/10.1109/TAC.2023.3266021) (2024), Weijie Dong, Xiang Yin and Shaoyuan Li model constraints on sensor behavior over sequences of events. | §4.1.1 asks which instrument histories can accompany a proposed change and what a later test can still distinguish. | In the gate example the wiring persists until reconnection. A different assumption can change the inference. The finite test concerns this occurrence and makes no claim that every fault can eventually be identified. |

