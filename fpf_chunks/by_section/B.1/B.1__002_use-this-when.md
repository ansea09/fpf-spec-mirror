---
chunk_kind: "child"
pattern_id: "B.1"
pattern_title: "Holon Aggregation and Part-Whole Construction"
section_id: "B.1:0"
section_title: "Use This When"
source_path: "FPF-Spec.md"
output_path: "by_section/B.1/B.1__002_use-this-when.md"
commit_sha: "61422ebbcebd40e5d5b9b37b3e800fb8c12d4802"
heading_path:
  - "B.1 — Holon Aggregation and Part-Whole Construction"
  - "B.1:0 — Use This When"
line_start: 43197
line_end: 43223
dependencies:
  - "A.1"
  - "A.14"
  - "A.15"
  - "A.15.1"
  - "A.2.7"
  - "A.22"
  - "B.2"
  - "B.3.5"
  - "C.13"
  - "C.16"
  - "C.29"
  - "C.30"
  - "E.10.ROLE"
keywords:
---

### B.1:0 - Use This When

Use this pattern when a project needs to say how several admitted objects are considered as a whole, or when a claim about the whole depends on parts, collection belonging under the collection's own rule, component structure, constructional grounding, or a selected aggregation rule.

Typical moments:

- a product, research paper, or collection is discussed as a whole;
- a dashboard rolls part measurements into a characteristic of the whole;
- a team calls a role arrangement, method structure, or graph a decomposition, and its part-whole meaning is unclear;
- a collection needs characteristics of the whole without becoming an acting collective system;
- an aggregation claim is being used for architecture, assurance, evidence, or MHT reasoning.

**First useful move.** Start with the decision the recipient must make and the evidence already available about its subject. An accepted measurement of the identified whole can settle a question about its value. When the inference depends on constituents or their arrangement, identify whether the claim concerns part-whole construction, collection belonging under its own rule, or collection-as-whole grounding. For other meanings of composition, use the distinctions and supplying patterns in B.1:4.2. If claim-bearing source wording still says only “role,” use `E.10.ROLE` before choosing a branch.

**What goes wrong if missed.** Composition vocabulary and notation can conceal different relations. A role or Method may then be mistaken for a part, a Method structure for evidence of performed Work, a graph for the represented structure, or a collection for an acting whole.

**What this buys.** Use B.1 to identify a proposed whole and the relations and construction rule that ground a claim about the whole. Sections B.1:4.1–B.1:4.5 connect the required relations, evidence, and representations to their supplying patterns.

**Not this pattern when.**

- If the question is the local relation word, use `A.14`.
- If the question is constructive part-whole grounding, use `C.13`.
- If a publication choice or named current requirement elects the Working-Model assurance profile for the relation claim, use `B.3.5`.
- If the question is a relation among local system-role kinds, use `A.2.7`; if it is classification, assignment, or a participation relation, state that fact through its own pattern and predicate. Send unresolved claim-bearing “role” wording through `E.10.ROLE`. Use the Method patterns for method relation structure and `C.29` when a separate mathematical representation-choice, transfer or reliance question remains unresolved.
- If the question is performed-work occurrence parts, use `A.15.1`.
- If the question is whole reidentification or emergence-family wording, use `B.2` or `B.2.P`.

