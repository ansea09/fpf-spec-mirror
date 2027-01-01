---
chunk_kind: "child"
pattern_id: "A.6.M"
pattern_title: "Module and Interface Claim Repair"
section_id: "A.6.M:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.M/A.6.M__006_archetypal-grounding.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "A.6.M — Module and Interface Claim Repair"
  - "A.6.M:5 — Archetypal Grounding"
line_start: 28223
line_end: 28234
dependencies:
  - "A.10"
  - "A.20"
  - "A.21"
  - "A.6.5"
  - "A.6.B"
  - "A.6.F"
  - "A.6.P"
  - "B.3"
  - "C.11"
  - "C.28"
  - "C.30"
  - "C.30.ASV"
  - "C.30.TFS-REL"
  - "C.31"
  - "C.31.RSA"
  - "E.18"
  - "E.20"
  - "G.5"
keywords:
  - "component"
  - "interface"
  - "interface specification"
  - "layer"
  - "module relation"
  - "open architecture"
  - "platform"
  - "port"
  - "stack"
  - "substitutability"
---

### A.6.M:5 - Archetypal Grounding

A module claim concerns a holon as a structural unit of a larger whole under a boundary, interface specification and applicable conditions. Replacement needs a substitution policy; separate change needs a change policy.

A software package, neural-network block, chiplet, power converter, document template or organizational unit may be a module candidate. In the explanation in [A.6.P.WMR §5.7](https://fpf.tools/A.6.P.WMR:5.7), suppose we propose a change to the technical argument. Which use relies on the revised argument and which has independent support? Check each limit and recover the policy before judging the proposed substitution. For each candidate identify the whole, boundary and interface specification, and the policies required by the replacement or separate-change claim. The claim remains distinct from an independently obtaining direct relation.

A port or endpoint label, flow edge or function name may help locate relevant content. Evaluate that content under the applicable interface, correspondence or evidence rule; presence of the label alone establishes no compatibility.

Holon, relation, and episteme: the candidate module and whole retain their admitted holon kinds. A `ModuleInterfaceClaim` is content in a C.2.1 claim episteme and may concern the module holon, one selected dependency structure, or an independently admitted direct module relation occurrence; it is not that relation. The `InterfaceSpecification` is another independently identified episteme, and `interfaceSpecificationRef` only resolves it.

Framework and module-description epistemes, authoring Work, publication occurrence, publication form, carrier, effective reference scheme, ClaimScope, and optional model-use structure retain separate identities and direct relations. Method descriptions enter as epistemes; method values enter through their Method pattern. Stratification and architecture-operation labels named by `C.30.STRAT` remain source labels unless `C.30.STRAT` recovers module-interface claim content that A.6.M can repair.

