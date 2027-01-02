---
chunk_kind: "child"
pattern_id: "C.3.A"
pattern_title: "Typed Guard Macros for Kinds + USM (Annex)"
section_id: "C.3.A:intro"
section_title: "Intro"
source_path: "FPF-Spec.md"
output_path: "by_section/C.3.A/C.3.A__001_intro.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.3.A — Typed Guard Macros for Kinds + USM (Annex)"
  - "C.3.A:intro — Intro"
line_start: 64318
line_end: 64338
dependencies:
  - "A.15"
  - "A.15.1"
  - "A.2.6"
  - "C.2.2"
  - "C.2.3"
  - "C.3"
  - "C.3.1-C.3.5"
keywords:
  - "ESG"
  - "Method-Work"
  - "assurance"
  - "declaration compatibility"
  - "exact candidate judgment"
  - "guard refusal"
  - "regulatory"
  - "true/false/unknown"
---

## C.3.A - Typed Guard Macros for Kinds + USM (Annex)

> **Use this when** a typed claim, candidate or piece of work needs an admission decision. Check the declaration without inventing a candidate. For an actual candidate establish whether you can judge it and on what grounds. If an earlier refusal is being reconsidered, which checks ran and which, if any, did the refusal prevent? If every eligible case must be covered, could every submission pass while a case you need never reaches the check (§7, D5)?

**Normativity:** Normative for macro obligations, evaluation order, three-valued/fail-closed discipline, and the conformance checklist; informative for decision trees, examples, and implementation-like skeletons.

> **Status:** Stable

**Audience:** engineering managers, editors, reviewers, assurance leads, and authors of regulatory, evidence, ESG, and Method–Work checks.

**Depends on.**

- **A.2.6 USM:** `U.ContextSlice`, Claim/Work scope, `Gamma_time`, scope bridges, and SpanUnion.
- **C.3/C.3.1:** local kinds and obtaining `U.SubkindOf` relations.
- **C.3.2:** `KindSignature`, admissibility and the four-input judgment.
- **C.3.3:** the directional `KindBridge`, its separate assertion and any justified `CL^k` consequence.
- **C.3.4:** for a local use, recover the `KindUseAdaptationDeclaration` and any required `KindUseAdaptationCorrespondenceDeclaration`. The judgement `J_kindUse` takes five inputs (§4.4).
- **C.3.5:** KindAT is a planning facet, never used in guards.
- **C.2.2/C.2.3 and Part B:** F–G–R, formality on the owning episteme, bridge consequences, and scope congruence.
- **A.15/A.15.1:** the separation of capability, plan, actual Work occurrence, and every episteme about it.

