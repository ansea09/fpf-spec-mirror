---
chunk_kind: "child"
pattern_id: "C.3.A"
pattern_title: "Typed Guard Macros for Kinds + USM (Annex)"
section_id: "C.3.A:5"
section_title: "Evaluation semantics and order (normative)"
source_path: "FPF-Spec.md"
output_path: "by_section/C.3.A/C.3.A__006_evaluation-semantics-and-order-normative.md"
commit_sha: "c908946d226420652e76fedf91c15df0fa47c439"
heading_path:
  - "C.3.A — Typed Guard Macros for Kinds + USM (Annex)"
  - "C.3.A:5 — Evaluation semantics and order (normative)"
line_start: 60092
line_end: 60105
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

### C.3.A:5 - Evaluation semantics and order (normative)

**E-01 (Order).** Check declarations and compatibility, then Scope. For an actual candidate check admissibility and, only if admissible, evaluate the judgment. Apply R consequences, freshness and policy thresholds before allowing use. Reuse checks with unchanged inputs for the same use and apply each justified bridge consequence once on the receiving R path. A decisive refusal can stop further checks unless those checks are themselves required. Preserve which ones ran.

**E-02 (Determinism).** Fix the use, policy, available grounds, candidate if any, declaration and bridge assertion editions, dependencies, slices and time selectors. Judgments and guard predicates MUST be reproducible on those inputs. Never assume “latest”.

**E-03 (Admissibility and three values).** Retain the §3 result for every classification consumed. Keep `not-applicable` outside the three values. Missing support or an unavailable dependency does not itself mean `false`.

**E-04 (Refusal).** Refuse if a required check returns `false`, `unknown` or `not-applicable`, if a required admissibility check remains open, or if any required declaration, obtaining relation, bridge assertion or Scope coverage is lacking. Refusal alone cannot establish how the candidate classifies or whether a relation obtains.

**E-05 (Composition).** For a chain apply C.3.3 KB-10. Establish joint definedness and preservation of the needed distinctions across the intermediate interpretations. A minimum of comparable ranks summarizes only the links. On the receiving R path record each bridge and assertion used and apply §3 item 7.

**E-06 (Separation).** Keep declaration compatibility, admissibility, classification, Scope, freshness, bridge applicability, capability fit and disposition separately inspectable.

