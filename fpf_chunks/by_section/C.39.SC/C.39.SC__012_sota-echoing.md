---
chunk_kind: "child"
pattern_id: "C.39.SC"
pattern_title: "Track Structural Coordinates in Reasoning"
section_id: "C.39.SC:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/C.39.SC/C.39.SC__012_sota-echoing.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.39.SC — Track Structural Coordinates in Reasoning"
  - "C.39.SC:11 — SoTA-Echoing"
line_start: 100664
line_end: 100681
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

[Sowa and Majumdar, *Analogical Reasoning*, §3, Figs. 3–7](https://www.jfsowa.com/pubs/analog.htm) compare differently organised descriptions by finding transformations that work at several places. In [Figs. 4–7](https://www.cs.auckland.ac.nz/research/groups/ssg/papers/sowa03analogical.pdf#page=9), one account gives pairs and another identifies the relation and its participants. Section 4.3 uses the transformation to find a match, then asks what each direction preserves. A repeated transformation can repeat an omission. Use a direct match when the descriptions already supply the connections you need.

[Evans, *Domain-Driven Design*, ch. 14, pp. 247–249](https://fabiofumarola.github.io/nosql/readingMaterial/Evans03.pdf#page=247) uses different names in Fig. 14.5 and the code. Apply §4.3 to match the operations by use. One supplies the input to a search. The other needs both its answer and further records.

Section 4.3.1 uses [Nash, Segoufin and Vianu, Proposition 5.1](https://dbucsd.github.io/paperpdfs/2010_3.pdf#page=21) for conjunctive queries without constants. Their Theorem 5.2 shows that reports can determine the answer even when no conjunctive query over them computes it.

**Could the rules supply what a report omits?** In §4.3.2 we **adapt** the [chase and backchase of Deutsch, Popa and Tannen, §§2–4](https://cs.uwaterloo.ca/~david/cs448/chase-backchase.pdf) and the use of [two related constructions in Benedikt and colleagues, Algorithm 1](https://proceedings.kr.org/2024/11/kr2024-0011-benedikt-et-al.pdf#page=5). Testing only the uncompleted rows can reject a recovery guaranteed by the field. We pay for full application of the rules to derive an exact test for the stated existence questions. The proof here depends on both completions finishing. Reconsider the method when the rules or the permitted language change.

**Could the steps hold together?** Adopt the reachable path test of [Clarke and colleagues, §4.3.1](https://cse.usf.edu/~haozheng/lib/verification/abstraction/cegar-smc.pdf#page=21) for a fixed finite sequence. [König and colleagues](https://arxiv.org/abs/2504.08617) use counterexamples to refine predicates for graph transformations. Adapt the return from a failed path to a missing distinction. In §4.3 we choose from distinctions the practitioner can actually establish, paying for a search only when a simpler check fails. Checking adjacent steps separately can admit an impossible path. Neither source determines the intended reasoning or which observations can settle it. Revisit the separation when a newly admitted transition crosses it.

**What survives a change of branch?** Adapt [de Kleer’s distinction between a justification and the assumptions supporting it](https://dekleer.org/Publications/An%20Assumption-Based%20TMS.pdf#page=18). A single verdict saves work but loses the conditions for using two results together. Section 4.4 tracks where the grounds apply. To reproduce a derivation keep its steps as well. [Bourgaux and colleagues, pp. 3, 6–7](https://proceedings.kr.org/2022/10/kr2022-0010-bourgaux-et-al.pdf#page=3) distinguish all derivation trees, those of minimum depth and those in which every subtree must also have minimum depth. Section 4.4 uses the difference when deciding which alternative grounds to keep. Those calculations concern specified rules. Check the inference again when the rules change or an exception defeats an earlier conclusion.

**Where do I return?** Adapt [Grosz and Sidner’s distinction between purpose, attention and linguistic structure](https://aclanthology.org/J86-3001.pdf#page=6). In §4.4 follow the purpose of the interruption, then check for additional questions depending on the same finding. Following the most recent question alone misses those uses. Which decision can wait depends on the work, beyond the discourse analysis.

