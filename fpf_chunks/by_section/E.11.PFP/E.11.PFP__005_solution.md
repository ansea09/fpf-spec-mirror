---
chunk_kind: "child"
pattern_id: "E.11.PFP"
pattern_title: "Framework Publication Form Profile for Markdown"
section_id: "E.11.PFP:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/E.11.PFP/E.11.PFP__005_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "E.11.PFP — Framework Publication Form Profile for Markdown"
  - "E.11.PFP:4 — Solution"
line_start: 131472
line_end: 131564
dependencies:
  - "A.3.2"
  - "C.29"
  - "E.11"
  - "E.17"
  - "E.2.DA"
  - "E.21"
  - "E.24.PUB"
  - "E.4"
  - "E.4.DPF"
  - "E.4.DPF.DA"
  - "E.4.FPF"
  - "E.4.PFR"
  - "E.8"
  - "G.11"
keywords:
  - "& Search Queries"
  - "Dependencies"
---

### E.11.PFP:4 - Solution

Apply common reader-facing publication-form rules to construct or inspect a particular expression of one FPF, DPF, or LPF edition. This profile states requirements for the selected reusable rules and their realization in the expression. Keep the expression, its reusable form, the independently identified presentation carrier whose actual state yields it, the expressed edition, and the publication occurrence distinct under E.24.PUB.

#### E.11.PFP:4.1 - Preserve the compact product opening

For an all-in-one Markdown publication, preserve the product-declared compact opening and use this H1 route:

1. `# <product-declared publication title>`;
2. `# Table of Contents`;
3. the exact product-declared Readme H1;
4. the exact product-declared Architectural Reference H1;
5. the pattern bodies or pattern collection in the order selected by that edition; and
6. reference and maintenance material under headings declared by the product pattern.

The title and Readme H1 are separate product declarations. A checker receives both exact strings; it does not derive the Readme H1 by concatenating `Readme` to a longer carrier title.

The common profile does not insert a metadata block, edition record, warning, or other lines into a compact predecessor opening merely to make products look alike. A product-specific builder may pin a compact front shape, including the line at which the ToC begins, when that shape protects an established reader entry.

Between the title and ToC, retain only the shortest public cues already justified by product use. An exact edition designation or locator belongs there only when its possible values change the reader's next use, reliance, return, language, dependency, or access choice.

When such a cue is present, project it from one product-owned edition or relation record; do not maintain a second editable copy. Add authorship, credit, date, dependency, language, access, or a product-declared maintenance status, support window, or currentness window only under the same next-working-move test.

A date is a cue, not edition identity, and a visible status or window is not evidence of acceptance, currentness, maintenance, availability, access, or authorization.

When readers copy, adapt, translate or redistribute a framework publication, its copyright-license notice tells them what permission the rights holder grants. Identify the covered material, rights holder and chosen license, and make the license text reachable from a standalone copy. Project a compact notice from the product's chosen licensing terms; retain applicable attribution and mark any third-party or differently licensed material.

For an independently created DPF or LPF, use the licensing terms selected by its rights holder or the party empowered to choose them. The author may hold that authority. Where copyright permission is needed, reuse of another framework's protected expression is governed by that material's terms; applicable copyright exceptions remain available. Adopting its methods or publication form does not impose that framework's license on the new work.

Reader front matter extends from the opening title through the Readme and architectural reference up to the first pattern-body collection H1. It must not contain campaign keys; candidate, review, or result identifiers; local disk or repository paths; source or candidate digests; Git commits or blobs; generated comments; build commands; machine warnings; or "do not edit" instructions. Detailed edition, provenance, rebuildability, and maintenance records remain adjacent maintainer evidence or product-declared reference-tail material unless a separately selected public use justifies a reader-facing projection.

#### E.11.PFP:4.2 - Put public units into the established Table of Contents

Immediately after the single `# Table of Contents` H1, continue the product's established ToC grammar. Represent the exact Readme and architectural-reference unit before the logical pattern index using the same kind of labelled segment and rows already used for non-pattern units in that product.

When an established ToC already represents the whole-account unit and pattern groups, add Readme there; do not invent a generic `Publication route`, a second mini-menu, or a new table shape.

A non-pattern publication unit receives no fabricated PatternID. Its product-declared entry remains mechanically recognizable and, when the carrier supports links, resolves to the exact unit. The unit's public title follows E.4's `<name of the explained whole> Architectural Reference` rule; its declared section key is a separate address choice.

Place the one authoritative logical pattern index after those public-unit entries. It may be one table or several ordered, uniquely labelled Part or placement segments. Every authoritative segment uses:

```text
| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
```

Across all segments, every published pattern body has exactly one row, every current `PatternRef` row resolves to exactly one complete body, and no PatternID or reserved locator appears twice.

Explicit `PlannedCatalogEntry` rows reserve future locators under E.8 H-10; they are outside the current-pattern row/body bijection and supply no available pattern or current dependency. A Part label groups rows for navigation; it is not a pattern row, a semantic parent, or another index.

What does `Status` tell readers here? Explain what each label means in this edition and where its value comes from. Where reliance depends on a status, identify whose decision or rule gives it that effect and when it applies (F.10 §§1, 4). Try keeping the title and method fixed and changing the status. What could the reader open, use or be obliged to check first? A publisher may release a pattern for trial use only. The release tells readers which text to open. The restriction tells them how far they may rely on it. If the distinction affects the reader’s choice, explain the conditions or point to them in time for that choice. For limits shared by the whole edition, one explanation can suffice if it reaches readers who need it even when they receive a row on its own. A blank cell by itself makes no claim.

PatternID, title, Part, and `§` position remain separate even when one row displays them together. PatternID supplies the stable public address within the named framework; the title explains the pattern; Part and `§` show where the current edition places it. Within each Part, the ToC rows and pattern bodies follow the same order. That order need not ascend by PatternID, and moving or retitling a pattern does not by itself change its PatternID.

For a portable reference, apply `E.8` H-10 to retain the complete PatternID or SectionRef and enough context to recover the publication set and document. Add a qualifier only where that identification is not already unambiguous.

A publication may declare a short `DocID` beside its full document title. State the publication set in which the declaration is unambiguous. The declaration identifies the whole document, not its embedded Readme, Architectural Reference or pattern collection.

A framework's existing reference code may be declared as that DocID without changing any PatternID; a standalone Architectural Reference may declare its own document qualifier. A document without a DocID remains referable by its full title within the named set.

Keep the document, the framework it publishes, the selected edition, its publication units and its carrier distinct. Several units can share one document; one framework can have several edition documents or carriers. A reference to an exact edition names that edition separately. A current-carrier catalogue derives its document identities from their declarations and full titles; it does not confer framework membership, pattern identity or authority.

Keep document identity recoverable from cross-document link labels and their accompanying context; add a qualifier when the complete address does not already supply it. The hyperlink may still provide a convenient carrier. An extracted passage retains the complete local address and any identifying context it needs.

For a DPF, `E.4.DPF:4.0.3` supplies the reference-code, local-locator and continuity decisions; this profile makes the selected distinctions visible.

Use E.8:4.2.2.2 to distinguish a source citation from an invitation to apply another contribution. Keep that purpose and any use-changing condition clear in ordinary prose. If an extract loses the heading that supplied this meaning, retain it in the extract; preserving the address alone does not preserve the intended reading. No repeated labels are needed when the wording is already clear.

Reserve `Support index — <lookup job>` for a secondary pattern lookup. Its exact header is:

```text
| PatternID | Pattern title | Lookup use |
```

Ordinary relation, source-return, maintenance, and reference tables may cite PatternIDs under truthful headings and other complete headers. Do not infer that they are indexes from their cell values. Reject a second `# Table of Contents`, a `Pattern Index` heading for the same job, an authoritative header outside the authoritative ToC region, or a support heading and header that do not occur together. Public-unit entries are navigation inside the one ToC, not another pattern catalogue.

#### E.11.PFP:4.3 - Choose the form of a practical entry

A practical entry gives readers a way to approach a recurring question. Such entries are selectable examples of how to use the publication. They can work without telling a story or solving a particular case. When the Readme offers them, start its body with `## Practical entries`. Use one product declaration. Assign each entry key one form and one occurrence, H3 for an ordinary entry or H4 for a Practical-Use Card. Compact locators help readers find material. Where locators or direct answers suffice, the section can be omitted.

The Readme explains what each entry helps the reader decide, establish or do and where to find the grounds for it. In the opening, invite the reader to start from the work and question they bring. Apply E.11:4.1 when showing how to use an entry, including one that sounds familiar but answers only part of the question. Keep the index, direct patterns or another finding aid available. Use F.19:4.4 when the reader also needs help interpreting the scope of the catalogue.

Tell readers that they can ask an assisting agent for an explanation or comments in ordinary language. For example, a reader commissioning a method could ask, “I need to decide who will design this way of working. Explain how the method helps me make that decision and how to make any choices the worked case has already made for me.” Adapt the wording to the reader’s own question and work under F.19.

Choose the form by what the reader needs to recover (E.11:4.1). Use either or both as warranted.

- An ordinary entry leads to a direct answer without a `Mantra` field. It can include a local reminder.
- A Practical-Use Card shows a recurring complex difficulty whose useful answer spans several direct pattern contributions and whose long dependency is easier to retain with a mantra.

The `First useful result or blocker` value gives the result of the action the entry supports, or a condition preventing that action. When several actions could be meant, name the relevant action in the value.

Use this ordinary-entry form:

```text
