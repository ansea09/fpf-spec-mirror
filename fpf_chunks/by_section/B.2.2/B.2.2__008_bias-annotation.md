---
chunk_kind: "child"
pattern_id: "B.2.2"
pattern_title: "Test the Proposed New Whole as a System"
section_id: "B.2.2:5.4"
section_title: "Bias-Annotation"
source_path: "FPF-Spec.md"
output_path: "by_section/B.2.2/B.2.2__008_bias-annotation.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "B.2.2 — Test the Proposed New Whole as a System"
  - "B.2.2:5.4 — Bias-Annotation"
line_start: 50699
line_end: 50708
dependencies:
  - "A.1"
  - "A.10"
  - "A.12"
  - "A.14"
  - "A.15"
  - "A.15.1"
  - "A.2.1"
  - "A.2.2"
  - "A.22"
  - "A.3.4"
  - "A.6.F"
  - "B.1.2"
  - "B.2"
  - "B.2.4"
  - "B.2.5"
  - "B.3"
  - "B.3.5"
  - "C.13"
  - "C.16"
  - "C.27"
  - "C.30"
  - "C.30.ASV"
  - "C.30.TFS-REL"
  - "E.24.UK"
keywords:
---

### B.2.2:5.4 - Bias-Annotation

| Bias risk | Failure | Mitigation |
| --- | --- | --- |
| Named aggregate as system | A fleet, platform, or cell name is treated as system recognition. | Apply B.2 to one candidate; require the A.1 criterion and the `U.System` criterion. |
| Component evidence transfer | Component certificates are read as assurance for the proposed new whole after its recognition under `U.System`. | Assess applicability to the result-system claim through the evidence or assurance relations; reuse a matching assessment, rather than transferring support by label. |
| Coordination as whole | A controller, protocol, or coordination relation is treated as automatic system MHT. | Recover the obtaining relation, then require B.2 whole reidentification plus A.1 and `U.System` recognition; keep any support separate. |
| Representation as represented system | A dashboard, simulation, model, twin, or bill is identified with the system it represents. | Identify what serves as the model. Trace the feature or entry you rely on to its basis, such as a measurement, design or simulation input. For a physical model, establish which changes you can reproduce on it and what the measurements there would tell you about the other system. Check which system and period it concerns and what warrants using it for this claim. C.2.1:4.0.3 distinguishes model use from episteme identity; apply the description or publication patterns to those separate claims. Any claim that the representing entity is itself a System needs its own A.1 test. |
| Transformation as containment | An external system changes a holon and is treated as its part or containing whole without a separately obtaining part-whole relation. | Use A.12 for the acting side, A.3.4 for the transformation, and A.15.1 for any claimed Work. Use B.2.5 when supervisor-subholon feedback is the question and a part-whole pattern when parthood is claimed. |

