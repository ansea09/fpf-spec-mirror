---
chunk_kind: "child"
pattern_id: "E.10.ARCH"
pattern_title: "Architecture for Recovering Ontological Meaning in Wording"
section_id: "E.10.ARCH:6"
section_title: "Admission and extraction criterion"
source_path: "FPF-Spec.md"
output_path: "by_section/E.10.ARCH/E.10.ARCH__012_admission-and-extraction-criterion.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "E.10.ARCH — Architecture for Recovering Ontological Meaning in Wording"
  - "E.10.ARCH:6 — Admission and extraction criterion"
line_start: 126267
line_end: 126285
dependencies:
  - "A.10"
  - "A.15.1"
  - "A.15.2"
  - "A.15.PROD"
  - "A.17"
  - "A.18"
  - "A.19"
  - "A.19.SPR"
  - "A.22"
  - "A.3.1"
  - "A.3.2"
  - "A.3.3"
  - "A.3.4"
  - "A.6.0"
  - "A.6.1"
  - "A.6.3.CSC"
  - "A.6.5"
  - "A.6.F"
  - "A.6.P"
  - "A.6.P.WMR"
  - "A.6.RCD"
  - "C.16"
  - "C.2.1"
  - "C.2.P"
  - "C.2.P.DR"
  - "C.25"
  - "C.27"
  - "C.27.TA"
  - "C.29"
  - "C.30"
  - "C.30.ASV"
  - "C.30.P"
  - "C.30.STRAT"
  - "E.10"
  - "E.10.DEV"
  - "E.10.MOVE"
  - "E.11"
  - "E.19"
  - "E.2"
  - "E.20"
  - "E.21"
  - "E.24"
  - "E.24.CD"
  - "E.24.PUB"
  - "E.8"
  - "F.18"
  - "F.19"
keywords:
---

### E.10.ARCH:6 - Admission and extraction criterion

Add or retain a `WordingUseRestorationApplicabilityRow` when it meets all these conditions.

- the wording recurs across FPF-governed texts or project text deliberately using FPF-governed terms, pattern references, relation names, or conformance claims;
- the hidden primary-EntityOfConcern use field set is stable;
- the recovery apparatus or field set is stable enough to teach;
- repeated in-place repair distracts from the subject pattern's primary EntityOfConcern and first useful move;
- a useful remaining reader use survives the repair and the row helps recover it;
- no existing subject pattern carries the row without duplicating repair-only doctrine inside subject patterns.

Use an existing subject pattern when it already supplies the rule and practical guidance needed for the recovered object or claim. Record its PatternID as `subjectPatternLocator` and state what the rule defines, constrains or tests.

**Does the recovery Method need its own pattern?** The criteria above concern a shared table entry. Apply [E.4.CM §4.5](https://fpf.tools/E.4.CM:4.5) to the work a reader selects. If a practitioner can recognise a recurring ambiguity and choose a distinct way to resolve it, teach the whole Method in its own pattern. Reuse or complete one that already covers this job. That choice can arise even when every operation is known, the combination is explained and no text has to be repeated. A row can direct readers to that pattern. If only the application of a known rule is at issue, show how to find and apply that rule.

Extract material from a subject pattern when it consists solely of wording-recognition lists, false-friend rows, anti-umbrella prose, or repair fields that must run before the subject pattern can state its own invariant. Leave a narrow first-use cue or subject-pattern relation in the subject pattern.

Keep material in the subject pattern when it states the subject pattern's own invariant, worked case, conformance condition, characteristic construction, structural construction, mathematical lens, source-return condition, or user action.

