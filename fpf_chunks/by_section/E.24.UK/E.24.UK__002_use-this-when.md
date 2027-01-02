---
chunk_kind: "child"
pattern_id: "E.24.UK"
pattern_title: "U-kind Admission and Ontic Settlement"
section_id: "E.24.UK:0"
section_title: "Use This When"
source_path: "FPF-Spec.md"
output_path: "by_section/E.24.UK/E.24.UK__002_use-this-when.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "E.24.UK — U-kind Admission and Ontic Settlement"
  - "E.24.UK:0 — Use This When"
line_start: 147359
line_end: 147393
dependencies:
  - "A.1.1"
  - "A.11"
  - "A.2.6"
  - "A.22"
  - "A.6.0"
  - "A.6.3.RT"
  - "A.6.5"
  - "A.6.RCD"
  - "A.6.REL"
  - "A.8"
  - "C.2.1"
  - "C.29"
  - "C.3"
  - "C.3.1"
  - "C.3.2"
  - "E.10"
  - "E.17.0"
  - "E.24"
  - "E.24.CD"
  - "E.24.PUB"
  - "F.17"
  - "F.18"
  - "F.8"
  - "U.Kind"
  - "U.SubkindOf"
keywords:
---

### E.24.UK:0 - Use This When

Use this pattern when a public FPF expression proposes a `U.*`, type, kind, or subkind and the author must decide its status. When the grounds support a decision, the four choices are to reuse an admitted durable kind, declare a bounded C.3.2 local kind, admit a new durable kind that the use needs, or recover a non-kind object under the rule that defines or tests it. A title, filename, ToC row, table, or source spelling raises that question without settling it.

Typical moments:

- a direct relation family has stable occurrence identity and patterns for the next questions need one common kind for those occurrences;
- a proposed `U.*` name appears in a pattern title, host filename, monolith heading, or ToC row;
- a current pattern uses type, kind, or subkind wording and the governed object is unclear;
- a structural name looks useful for search, but may advertise a false root kind;
- a `RelationSignature` SlotKind, an assertion or description field, a `C.29` representation element, or an `E.24.PUB` reusable form has acquired a `U.*` spelling;
- a single E.24 ontic settlement appears to govern one root U-kind plus several dependent durable U-kinds.

**Primary EntityOfConcern.** Identify the object the admission decision is about before filling the shared E.24-family decision: an already recoverable C.3 `U.Kind`, the proposal episteme for an unadmitted distinction, or the source-construct entity being translated.

Put the proposed criterion, candidate individuals, intended extent and non-member boundary, spelling, and dependent claims in the decision's ClaimGraph. If no decision subject is identifiable, keep the inquiry open. An extension, member list, rule bundle, title, or spelling cannot fill this position.

**Primary working reader.** The first reader is an FPF pattern author or reviewer deciding whether a public FPF name should remain `U.*`. The downstream reader is the practitioner who uses public pattern titles, headings, ToC rows, and names as orientation cues and needs those cues to point to the real governed object.

**First useful move.** Establish which distinction the practitioner needs and what turns on classifying the proposed individuals. Identify the local kind, proposal episteme or source construct to which the admission question applies. If the distinction is still hard to name, try the next step in the work. What would change if two descriptions were of the same individual? What if they described different individuals ([E.24 §4](https://fpf.tools/E.24:4))? For the same individual, could a change of circumstances alter membership? What would that change in the work? An inquiry with no identifiable subject remains open.

Then recover the proposed governed individuals, identity or membership rule, intended extent and non-member boundary, and the action-facing claim that needs the kind. Test whether existing U-kinds, direct relations, declaration SlotKinds, C.3 local kinds, or selected structures already preserve that distinction. Judge the public spelling only after the admission disposition is stable.

**What goes wrong if missed.** Treating a `U.*` spelling as admission creates a second ontology. A slot label is treated as a kind, a publication form as an ontic, and type and kind wording can compete with the settled ontology. A searchable title can survive even if it names the wrong object.

**What this buys.** Readers can trace an admitted public `U.*` name to its governing rule. A new public U-kind must pass the explicit test for its root or dependent form. If an existing rule covers the distinction, its PatternID serves only to locate that rule; no umbrella kind is introduced. If the grounds settle neither branch, the inquiry stays open.

**Not this pattern when.**

- If the question is whether FPF needs a durable ontic at all, use `E.24`.
- If the question is only detecting an ontic candidate before the durable decision, use `E.24.CD`.
- If the question is the difference among an ontic, its description episteme, publication, and publication form, use `E.24.PUB`.
- If the question is wording with no durable name pressure, use `F.19`; open `E.10`, `E.10.ARCH`, or the direct subject pattern only for meaning that remains unresolved.
- If the current governed object is already recovered and only its public label must be chosen, use `F.8`, `F.5`, `F.18`, or `F.17` according to the naming use.

