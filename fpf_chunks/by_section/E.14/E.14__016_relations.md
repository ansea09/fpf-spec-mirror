---
chunk_kind: "child"
pattern_id: "E.14"
pattern_title: "Human-Centric Working-Model: Readable Claims and Recoverable Assurance"
section_id: "E.14:13"
section_title: "Relations"
source_path: "FPF-Spec.md"
output_path: "by_section/E.14/E.14__016_relations.md"
commit_sha: "4f2ece17f0a03994781037126715cf2840540941"
heading_path:
  - "E.14 — Human-Centric Working-Model: Readable Claims and Recoverable Assurance"
  - "E.14:13 — Relations"
line_start: 117800
line_end: 117821
dependencies:
  - "B.3.5"
  - "C.13"
  - "C.2.3"
  - "E.10"
  - "E.7"
  - "E.8"
keywords:
---

### E.14:13 - Relations

**Builds on:**

* **E.8 Authoring Conventions & Style Guide** — section order, style principles, and mandatory safety subsections used here.
* **E.7 Archetypal Grounding** — helps an author show readers how to apply a relation warranted in the practice. In E.14:6.1 an installed configuration supports a claim about this skid. In E.14:6.2 the asserted knowledge relation determines which mapping, argument or observation the reader needs.
* **C.2.3 Formality of an Episteme (F)** — governs assessment of expression properties and any local ordered summary. The assessment establishes neither readability nor assurance; a notation change preserves it when the relied-on properties and interpretation remain unchanged.

**Coordinates with.**

* **CT2R-LOG — Working-Model Relations and Grounding** — supplies the optional elected profile that adds `validationMode` and, for covered structural assertions, `tv:groundedBy`; direct relations outside the profile need neither field.
* **Compose-CAL (Constructional Mereology)** — supplies the `sum`, `set`, and `slice` trace content when construction assurance is selected; the trace does not define the Working-Model relation or its identity.
* **E.10 Unified Lexical Rules for FPF** — supplies naming and register rules when the human-facing Working-Model is published.

**Constrains:**

* All architectural patterns that publish relations **SHALL** present the readable Working-Model claim first. A direct relation outside an elected assurance profile needs no E.14 assurance field. When `B.3.5` or another named current requirement applies, attach only its required support below the claim while preserving relation-family separation and notational independence. (Template conformance as per E.8.)

**Informs.**

* Part F unification practices (context of meaning, bridges, fit levels) by reinforcing the preference for human‑readable labels with explicit alignment notes rather than silent formal substitutions.

