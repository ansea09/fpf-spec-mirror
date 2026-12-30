---
chunk_kind: "child"
pattern_id: "B.5.QD.CF"
pattern_title: "Reformulate a Problem by Examining Its Conflicting Assumptions"
section_id: "B.5.QD.CF:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.QD.CF/B.5.QD.CF__012_sota-echoing.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "B.5.QD.CF — Reformulate a Problem by Examining Its Conflicting Assumptions"
  - "B.5.QD.CF:11 — SoTA-Echoing"
line_start: 56420
line_end: 56439
dependencies:
  - "B.1.5.EW"
  - "B.5.FM"
  - "B.5.QD"
  - "B.5.RA"
  - "B.5.TC"
  - "C.11.DUA"
  - "C.40.CD"
keywords:
---

### B.5.QD.CF:11 - SoTA-Echoing

For the question **“How can incompatible demands reveal an alternative means?”**, **adapt** the Theory of Constraints move from a required outcome to its assumed necessary means. Against choosing a side before examining that necessity, the selected method asks for a replacement that supplies the retained outcome. Sections :4.2–:4.4 and :5.2 carry this difference. Goldratt's [Letter #5](https://www.toc-goldratt.com/index.php?cont=787) gives the original method argument; the [ProConCloud account](https://www.goldrattresearchlabs.com/proconcloud-method) includes conditional and alternative changes. They are method proposals, not independent evidence of this pattern's effectiveness.

**How can I construct the replacement?** [Rizzo](https://www.metodolog.ru/triz-journal/archives/1997/05/a/index.html) proposes using the assumptions exposed in a conflict to direct an invention search. **Adapt** [Altshuller, ARIZ‑85C, steps 2.1–2.3, 3.3 and 5.3](https://matriz.org/wp-content/uploads/2025/09/Altshuller_ARIZ-85-C_en.pdf#page=9) and [Table 2, items 1–5](https://arvindvenkatadri.com/teaching/1-play-and-invent/modules/1000-triz-documents/TRIZ-related/ariz85c_en.pdf#page=32). In §4.3 locate the demands in time, in the paths through which an effect reaches its users, and in the relation between parts and whole. For a physical change look for a means available where the conflict arises. For a division of work, the ability and agreement to take over can decide whether the separation works.

**Which gain?** [Ge et al.](https://doi.org/10.1017/S0890060425100097) found more proposals with brainstorming and greater elaboration with TRIZ in their design comparison. [Čok et al., §§5–6](https://doi.org/10.1017/pds.2026.10409) found no consistent improvement in solution quality on difficult problems from adding language model assistance to the TRIZ contradiction matrix. These comparisons do not isolate the moves above. Compare arrangements on what the recipient can actually do under the same constraints. When the proposed change creates extra work, compare what it displaces with the gain.

**Reject** a guarantee of preserving every demand and a mandatory experiment for every case. Checking the complete proposed arrangement against its intended uses and limits can cost more than choosing a side, but is warranted when another construction could change that choice. Reopen this comparison if a stronger method finds such constructions with less burden or reveals a missing class of consequential assumptions.

For **“What does a diagnosed formal conflict establish?”**, **adopt** the distinction between an inconsistent subset and a correction subset from Gamba, Bogaerts and Guns, [*Efficiently Explaining CSPs with Unsatisfiable Subset Optimization*](https://arxiv.org/html/2303.11712v2), Definitions 1–3. Against treating a returned correction as the practical repair, :4.2 and :4.4 preserve its narrower meaning: removing those constraints permits consistency in that formal problem. **Adapt** the distinction to optional diagnosis here; subset minimality and optimization are required only when their extra result matters.

The source's algorithms concern constraint problems, and their performance does not transfer to arbitrary disagreements. Reopen when a different constraint semantics changes what the diagnostic result means or a cheaper explanation suffices.

For the fewest releases in §4.3, adapt [Chandrasekaran, Karp, Moreno-Centeno and Vempala, *Algorithms for Implicit Hitting Set Problems*, §2](https://arxiv.org/pdf/1102.1472#page=6). Each conflict gives a set of ties. The feasibility test either supplies a construction or identifies a set the proposed releases missed. This lets the designer start before enumerating all conflicts. A method for finding a small inconsistent explanation answers a different question. Here the size to minimize is the number of ties released across conflicts. A different cost for each change calls for a different comparison.

For **“How should attempted construction change the problem?”**, **adapt** the problem–solution co-evolution account in Parsons and Shukla, [*Beyond Problem Solving: Framing and Problem–Solution Co-Evolution in Data Visualization Design*](https://arxiv.org/html/2508.07058v1), §§4–5 and 6.4. Against fixing the problem once and testing only proposed solutions, :4.3–:4.5 return a failed construction to the consequential premise and then to the original need.

Their study of eleven selected experts supplies practice-specific observations, not a universal creative mechanism or a test of this method. The extra return is useful when the attempted construction changes the question; an adequate existing formulation needs no such work. Reopen when evidence or another practice reveals that the return loses a needed distinction or obstructs a better continuation.

