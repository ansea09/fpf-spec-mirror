---
chunk_kind: "child"
pattern_id: "A.2.8"
pattern_title: "U.Commitment — Individual Duties to Act or Refrain"
section_id: "A.2.8:10"
section_title: "Consequences"
source_path: "FPF-Spec.md"
output_path: "by_section/A.2.8/A.2.8__013_consequences.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.2.8 — U.Commitment — Individual Duties to Act or Refrain"
  - "A.2.8:10 — Consequences"
line_start: 10117
line_end: 10132
dependencies:
  - "A.10"
  - "A.15.1"
  - "A.2"
  - "A.2.1"
  - "A.2.3"
  - "A.2.6"
  - "A.2.8.PER"
  - "A.2.9"
  - "A.6.B"
  - "A.6.C"
  - "A.6.RCD"
  - "A.7"
  - "C.3"
  - "F.6"
keywords:
  - "actual bearer"
  - "constitutive rule"
  - "do not identify an individual bearer or institute a duty"
  - "individual duty"
  - "instituting basis"
  - "obligation"
  - "prohibition"
  - "recommendation-as-duty"
  - "validity interval"
---

### A.2.8:10 - Consequences

**Benefits**

- Generic policy content and actual duty no longer collapse.
- Practitioners can trace a duty to the actual bearer where the rule and facts identify one.
- The reader can identify the modality, scope, referents and validity.
- Assignment and responsibility independence is explicit.
- Assurance is added for a named claim that needs it.

**Costs and mitigations**

- An individual-duty assertion must establish the applicable rule and actual instituting basis. A generic policy statement can remain sufficient when no individual duty is being asserted.
- Domains with another instituting basis need the pattern that defines that basis. Until then, return the `missing-governor` result.
- Conflict resolution remains outside this pattern. Preserve each current commitment plus the exact source, independently obtaining authority relation, and selecting rule required by the named conflict or choice use; apply D.3/D.4 for an ethical conflict, C.11 for an explicit choice among available options, or return `missing-governor[commitment conflict resolution]` when no direct result rule exists.

