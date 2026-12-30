---
chunk_kind: "child"
pattern_id: "C.39.SC"
pattern_title: "Track Structural Coordinates in Reasoning"
section_id: "C.39.SC:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/C.39.SC/C.39.SC__012_sota-echoing.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "C.39.SC — Track Structural Coordinates in Reasoning"
  - "C.39.SC:11 — SoTA-Echoing"
line_start: 98463
line_end: 98474
dependencies:
  - "A.17"
  - "A.18"
  - "A.6.3.RT.OE.LR"
  - "C.39"
  - "C.39.MC"
  - "C.39.PAR"
keywords:
---

### C.39.SC:11 - SoTA-Echoing

**What must correspond?** Adapt [Gentner’s systematicity principle](https://groups.psych.northwestern.edu/gentner/papers/Gentner83.2b.pdf#page=3). In §§4.1–3 follow connections among relations even when the same participants appear on both sides. Matching each participant separately costs less and suffices if the claim needs no connection between the matches. A structural analogy suggests what to check. Establish the correspondence in the subject, especially when the rule of comparison changes.

[Sowa and Majumdar, *Analogical Reasoning*, §3, Figs. 3–7](https://www.jfsowa.com/pubs/analog.htm) compare differently organised descriptions by finding transformations that work at several places. Section 4.3 uses that idea to propose a translation. A procedure that works repeatedly can also repeat an omission. Try reconstructing the connections each use requires (§5.1). Use a direct match when the descriptions already supply those connections.

**Could the steps hold together?** Adopt the reachable path test of [Clarke and colleagues, §4.3.1](https://cse.usf.edu/~haozheng/lib/verification/abstraction/cegar-smc.pdf#page=21) for a fixed finite sequence. [König and colleagues](https://arxiv.org/abs/2504.08617) use counterexamples to refine predicates for graph transformations. Adapt the return from a failed path to a missing distinction. In §4.3 we choose from distinctions the practitioner can actually establish, paying for a search only when a simpler check fails. Checking adjacent steps separately can admit an impossible path. Neither source determines the intended reasoning or which observations can settle it. Revisit the separation when a newly admitted transition crosses it.

**What survives a change of branch?** Adapt [de Kleer’s distinction between a justification and the assumptions supporting it](https://dekleer.org/Publications/An%20Assumption-Based%20TMS.pdf#page=18). A single verdict saves work but loses the conditions for using two results together. Section 4.4 tracks where the grounds apply. To reproduce a derivation keep its steps as well. [Bourgaux and colleagues, pp. 3, 6–7](https://proceedings.kr.org/2022/10/kr2022-0010-bourgaux-et-al.pdf#page=3) distinguish all derivation trees, those of minimum depth and those in which every subtree must also have minimum depth. Section 4.4 uses the difference when deciding which alternative grounds to keep. Those calculations concern specified rules. Check the inference again when the rules change or an exception defeats an earlier conclusion.

**Where do I return?** Adapt [Grosz and Sidner’s distinction between purpose, attention and linguistic structure](https://aclanthology.org/J86-3001.pdf#page=6). In §4.4 follow the purpose of the interruption, then check for additional questions depending on the same finding. Following the most recent question alone misses those uses. Which decision can wait depends on the work, beyond the discourse analysis.

