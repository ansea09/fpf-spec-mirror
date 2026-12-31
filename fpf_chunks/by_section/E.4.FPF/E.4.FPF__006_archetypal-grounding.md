---
chunk_kind: "child"
pattern_id: "E.4.FPF"
pattern_title: "FPF Edition Assembly: Publication Forms, Carriers and Access Routes"
section_id: "E.4.FPF:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/E.4.FPF/E.4.FPF__006_archetypal-grounding.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "E.4.FPF — FPF Edition Assembly: Publication Forms, Carriers and Access Routes"
  - "E.4.FPF:5 — Archetypal Grounding"
line_start: 118250
line_end: 118290
dependencies:
  - "C.33"
  - "C.34"
  - "C.35"
  - "E.11"
  - "E.11.PFP"
  - "E.17"
  - "E.2"
  - "E.2.DA"
  - "E.21"
  - "E.22"
  - "E.23"
  - "E.24.PUB"
  - "E.4"
  - "E.4.DPF"
  - "E.4.DPF.DA"
  - "E.4.PFAD"
  - "E.4.PFR"
  - "E.9.DA"
  - "F.18"
  - "F.19"
  - "G.11"
  - "G.2"
keywords:
---

### E.4.FPF:5 - Archetypal Grounding

**Edition revision.** A later FPF edition updates its public front, Readme, Architectural Reference, ToC, and several pattern bodies. The FPF edition rebuildability record names one scoped edition, lists its Core pattern set, publication units and forms, exact presentation carriers, and access routes, records which entry text is only a projection, and points to `E.2.DA` for whole-FPF adequacy. It records Readme and Architectural Reference as publication units. Naming a presentation carrier requires the `PublicationExpressionBearingRelation` to its expression. When that expression conforms to the selected form, it also witnesses `PublicationFormBearingRelation`.

**Domain framework.** A domain principle framework for one practice depends on FPF Core and may cite architecture, representation, precision, and improvement patterns from FPF. Its publication units, forms, exact presentation carriers, and access routes belong to that DPF edition. Use `E.4.DPF.DA` to assess that package. FPF Core retains its transdisciplinary scope and its own amendment route.

**Skill-pack access.** An FPF skill pack exposes pattern lookup, first-entry guidance, and short-use prompts. A versioned skill-pack bundle can supply an access-facing carrier when its independently identified actual state or realization yields the selected expression. The service, endpoint, or assistant integration that returns it is an access route. Their descriptions name the FPF edition they expose and its refresh condition. Authority claims return to the named subject pattern and edition.

#### E.4.FPF:5.1 - Rebuild an edition and catch a boundary error

A steward is preparing **Cedar 2**, a fictional FPF edition for engineers who start from a working question. **Cedar 1** is its frozen predecessor. The example follows three changed bodies inside the full edition; all other bodies must carry forward unchanged.

The accepted complete sources are **DUA-2** for `C.11.DUA`, **PUR-2** for `E.11.PUR`, and **Ways-1** for `C.39`. DUA-2 replaces DUA-1 and includes continuing without optional advice. PUR-2 replaces PUR-1 and distinguishes applicability from recommendation. Ways-1 adds the method-development contribution between the existing `C.38` and `C.40` bodies.

The selected front texts **O2** and **R2** replace the complete opening and Readme of Cedar 1. R2 introduces the three patterns and O2 directs readers to R2. **Architectural Reference P1** remains unchanged.

The first useful result is rebuildability record **RC2**, which gives the assembler the following inputs and boundaries:

| Record content | Filled value |
|---|---|
| Edition and scope | Cedar 2; transdisciplinary FPF Core for the same reader and use as Cedar 1 |
| Predecessor | The complete Cedar 1 text, including opening O1, Readme R1, Architectural Reference P1, index I1 and body collection K1 |
| Selected complete sources | O2 and R2 replace O1 and R1 respectively. DUA-2 replaces the whole C.11.DUA body; PUR-2 replaces the whole E.11.PUR body; Ways-1 inserts the whole C.39 body after C.38 and before C.40 |
| Publication units | Opening O2, Readme R2, unchanged Architectural Reference P1, derived index I2 and body collection K2 |
| Publication forms | A book arrangement: compact opening, contents and index, Readme, Architectural Reference, then bodies; a standalone Readme arrangement using R2 |
| Planned expressions and carriers | Cedar-2-book-expression, the ordered Unicode text of the assembled Markdown, borne by managed file object Cedar-2-book-a; Cedar-2-readme-expression, the ordered Unicode text of the rendered HTML source, borne by managed file object Cedar-2-readme-a |
| Access carrier and route | None selected for this assembly |
| Reader-facing scope account | O2 names engineers and their working questions; R2 offers starting examples and returns to the bodies; P1 explains the wider reasoning practice |
| Source and adequacy results | Q-DUA-2, Q-PUR-2 and Q-Ways-1 cover the three accepted source editions. Cedar 1's whole-edition assessment A1 does not assess Cedar 2 |
| Reconsideration condition | A selected source, predecessor span, declared form or receiving use changes |

Use these arrangements to build both carriers. Recover their actual contents before recording that they bear the intended expressions. The standalone HTML should express R2 without becoming another independently authored Readme.

Assembly replaces the two bounded bodies, inserts Ways-1, and derives I2 from that same membership. I2 must contain one row each for C.11.DUA, E.11.PUR and C.39, with no duplicate C.39 row. C.39 is the only addition to the body inventory. All other membership and order stay as in Cedar 1.

A first candidate has exact copies of DUA-2, PUR-2 and Ways-1 and the expected index, yet fails the predecessor comparison. The Readme replacement ended two sentences inside P1 instead of at its boundary. The lost predecessor text was: “Start from your working question. Stop when the answer is sufficient; the entry list is not a required sequence.” The candidate has lost useful stopping guidance although every selected body matches its source.

The complete predecessor comparison exposes that unselected deletion. Stop the assembly at this failed preservation condition. Correct the Readme boundary and restore both sentences from frozen P1. Do not rewrite the accepted pattern bodies. Rebuild and repeat source correspondence, the full inventory and the complete publication comparison.

In the repaired candidate, DUA-2, PUR-2 and Ways-1 match their selected sources, I2 and K2 agree, the book opens with O2, R2 appears in both selected carriers, and P1 and every other unselected predecessor span are unchanged. The remaining differences are the two declared body replacements, one insertion and index row, R2 and its opening references. That is a completed construction with a stated preservation result under `E.4.PFIP`. Acceptance, publication and whole-FPF adequacy require their own conclusions.

