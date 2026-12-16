---
chunk_kind: "child"
pattern_id: "E.11.DSG"
pattern_title: "Architectural Reference"
section_id: "E.11.DSG:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/E.11.DSG/E.11.DSG__012_sota-echoing.md"
commit_sha: "07202077edcab313f0f4e8643e0c6d3b1c7a3109"
heading_path:
  - "E.11.DSG — Architectural Reference"
  - "E.11.DSG:11 — SoTA-Echoing"
line_start: 114696
line_end: 114705
dependencies:
  - "C.2.1"
  - "C.2.P"
  - "C.20"
  - "E.11"
  - "E.11.PFP"
  - "E.11.PUA"
  - "E.11.PUR"
  - "E.17"
  - "E.24.PUB"
  - "E.4"
  - "E.4.PFAD"
  - "E.4.PFR"
  - "E.9"
  - "F.9"
  - "G.11"
  - "G.5"
  - "G.5-6"
keywords:
---

### E.11.DSG:11 - SoTA-Echoing

| Practice question | Best-known line | Serious alternative or default | Problem and selected response | Source roles and limits | Reopen condition |
| --- | --- | --- | --- | --- | --- |
| How should a reader with one cross-DPF question receive a truthful first answer without being forced through instruction or lookup machinery? | The best-known line currently available for this bounded FPF question combines `E.11`/`E.11.PUA` situation-first entry with the four independently governed returns from `E.8:4.1.3`, `A.3.2`, `A.10`, `A.15.1`, `A.15.PROD`, and `C.2.1`: an available result, a MethodDescription, direct-source evidence, or a named unavailable result. | Diátaxis [*How-to guides*](https://diataxis.fr/how-to-guides/) supplies goal-oriented directions for a competent user, including branching and judgement. It is a comparator for the problem-led entry; it does not supply the architectural-reference account or the distinctions among its cross-product contributions. | The architectural-reference account also needs to explain its arrangement and distinguish available results, Methods, source evidence and missing contributions. **Adapt:** the opening, `E.11.DSG:4.2–4.5`, cases, `CC-DSG.5`, and anti-patterns make the first answer short, progressive, source-returning, and explicit about gaps; **reject** a universal documentation taxonomy, mandatory detour, and co-listing as Suite or dependency evidence. | The FPF patterns supply the selected internal best-known line for this product boundary; the linked Diátaxis page is an external how-to comparator, not SoTA-bearing evidence; cross-domain cases are transfer and counterexample evidence, not authority. No external source validates the architectural-reference form as a whole. | Reopen if a serious current alternative gives a more truthful or lower-effort cross-product answer, if cold-reader evidence still classifies the Reference as instruction or lookup Work, or if the direct FPF return kinds and source/currentness boundaries change. |
| How much common explanation belongs to the public language rather than only to its development records? | E.11.PFP:4.7 already requires the substantive E.8 functions, shared rationale, source synthesis, alternatives and cases needed to understand and adapt a framework. E.4 applies the account to each language and to the larger languages it helps constitute. | A title index plus short question-led answers gives direct entry but can leave the architecture and shared use conditions outside the publication. | Preserve the complete public account in section 4.1.1 and use short entries as entrances into it; return full constituent explanations without requiring every reader to traverse the whole. | These FPF rules supply the internal content and architecture basis for this publication form. The decision does not claim an empirical advantage or a general taxonomy of all documentation. | Reopen when readers still need private development records to recover the architecture, when the account hides a missing Method, or when a different public arrangement preserves the same explanations with less unnecessary reading. |
| How can users understand an operative architectural decision well enough to apply or question it? | E.9's decision kernel and E.11.PFP's whole account supply the substantive construction; current [arc42 guidance on architecture decisions](https://docs.arc42.org/section-9/) supports stating choices, criteria and rationale in a form fitted to their use. | A mandatory ADR per decision supplies a repeatable form; unconstrained prose avoids repetitive fields but can hide the choice and its consequences. [Nygard's 2011 account](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions) is the historical source for a compact decision record with pattern-like balancing of forces. | Sections 4.1.1–4.1.2 preserve the author-to-user explanation, require recoverable questions, selected arrangement, grounds and consequences, and allow connected prose. Section 5.4 first tests practical understanding, then an informed challenge. A needed reusable architectural Method retains its complete pattern. | These are design and practice grounds, not evidence that one template is empirically best for FPF. Nygard addresses a future developer; that addressee is not transferred unchanged to the user-facing account. Arc42 permits several forms and discourages duplicated rationale; it does not settle the Reference's reader or subject. | Reopen when users cannot recover an arrangement's practical consequence or reasons, when a challenge requires private authoring knowledge, or when a different form preserves the same explanation at lower total effort. |

The composite discipline, Suite edition, constituent DPFs, external suppliers, Reference, answer, lookup Work, publication and availability remain governed by their direct FPF patterns. Compare their contributions to the actual reader question; identity evidence, source evidence and use evidence support different claims.

