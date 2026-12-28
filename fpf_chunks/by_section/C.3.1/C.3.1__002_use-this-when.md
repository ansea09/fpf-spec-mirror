---
chunk_kind: "child"
pattern_id: "C.3.1"
pattern_title: "Kind Identity and Subkind Relations (U.Kind and U.SubkindOf)"
section_id: "C.3.1:0"
section_title: "Use This When"
source_path: "FPF-Spec.md"
output_path: "by_section/C.3.1/C.3.1__002_use-this-when.md"
commit_sha: "e63a5140c4c2a88a604bbf739677adb742bd0ecc"
heading_path:
  - "C.3.1 — Kind Identity and Subkind Relations (U.Kind and U.SubkindOf)"
  - "C.3.1:0 — Use This When"
line_start: 62246
line_end: 62259
dependencies:
  - "A.1"
  - "A.11"
  - "A.2"
  - "A.2.6"
  - "A.6.0"
  - "A.6.5"
  - "A.6.REL"
  - "A.8"
  - "C.2.1"
  - "C.2.3"
  - "C.29"
  - "C.3"
  - "C.3.2"
  - "C.3.3"
  - "E.24.UK"
  - "F.5"
  - "F.8"
keywords:
  - "U.SubkindOf direct relation"
  - "classification equivalence"
  - "closed finite domain"
  - "continuity"
  - "criterion entailment"
  - "kind identity"
  - "membership criterion"
  - "participant-determined occurrence"
  - "preorder"
---

### C.3.1:0 - Use This When

Use this pattern when work must recover one reusable kind, decide whether one kind is a subkind of another, or decide whether the same kind continues across a changed `KindSignature` edition.

**What goes wrong if missed.** A source or practice label becomes an identity key, `U.SubkindOf` carries dependency or construction, a finite sample is mistaken for a universal order, mutually classifying kinds are silently merged, or a changed declaration is treated as automatically new or automatically harmless.

**What this buys.** The user gets an operational kind-continuity test, a replayable subkind test, and a preorder of subkind facts distinct from declaration identity, current extension, evidence, bridging, and public naming.

**Primary EntityOfConcern.** One `U.Kind` individual recovered through its candidate domain, operative membership condition, intended member/non-member distinction, and continuity rule; or one proposed `U.SubkindOf` relation between kind participants within declared applicability.

**First useful move.** What can qualify, what makes it qualify, and which changes preserve that distinction? For inclusion, write both criteria. If this plant defines a cooling pump as a pump that circulates coolant through a heat exchanger, anything meeting that criterion already meets the pump criterion. Establish that both uses of “pump” have the same meaning. Introduce an occurrence identifier or a formal equivalence grouping only when the receiving use needs it.

**Not this pattern when.** Use C.3.2 for a declaration, admissibility result, candidate classification, or extension; C.3.3 only for a claimed correspondence between independently identified distinct kinds; and `E.24.UK` when admitting another durable public kind rather than using an already admitted `U.Kind` individual.

