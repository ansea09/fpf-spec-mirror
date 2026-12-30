---
chunk_kind: "child"
pattern_id: "C.3.4"
pattern_title: "KindUseAdaptationDeclaration — Tailor the Use of an Existing Kind"
section_id: "C.3.4:6"
section_title: "Norms and Invariants"
source_path: "FPF-Spec.md"
output_path: "by_section/C.3.4/C.3.4__008_norms-and-invariants.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "C.3.4 — KindUseAdaptationDeclaration — Tailor the Use of an Existing Kind"
  - "C.3.4:6 — Norms and Invariants"
line_start: 63254
line_end: 63283
dependencies:
  - "A.2.6"
  - "C.2.1"
  - "C.3.1"
  - "C.3.2"
  - "C.3.3"
  - "C.3.A"
  - "F.9"
keywords:
---

### C.3.4:6 - Norms and Invariants

#### C.3.4:6.1 - Definition and Shape

**KUA-01 (Definition).** A `KindUseAdaptationDeclaration` SHALL be a named, versioned C.2.1 declaration episteme with exact base kind as EntityOfConcern, effective scheme, pinned base signature, receiving use, adaptation type, candidate constraints, vocabulary bindings, applicability, dependencies, intended guard use, and separate scope expectations. Its formality characterizes the episteme.

**KUA-02 (Not a new kind).** A declaration MUST NOT introduce a kind or subkind fact. Claiming a new subkind requires an independently identified kind and the C.3.1 test for inclusion.

**KUA-03 (Admissibility before judgment).** Fixed candidate, kind, base-signature edition, adaptation-declaration edition, and slice must support a finding of `admissible` or `not-applicable`. Leave unresolved applicability open. Only an admissible request yields `true`, `false`, or `unknown`; implicit `latest` and guard-result coercion are forbidden.

**KUA-04 (Adaptation type).** A vocabulary declaration preserves the base judgment. For a constraint or composite declaration, evaluate the combined criterion for the admissible candidate. Return `true` when the grounds establish the conjunction, `false` when they exclude it and `unknown` when they leave it unsettled. Use known individual conditions and any established joint constraints.

#### C.3.4:6.2 - Separation of Channels

**KUA-05 (Scope versus candidate).** Conditions of the candidate may enter the adaptation judgment. Claim- or Work-scope conditions remain under A.2.6. A declaration may cite both, but a guard routes them separately.

**KUA-06 (Guard use).** A guard MAY designate a declaration only when its exact edition, base signature, dependencies, applicability, and candidate conditions are recoverable. For a candidate-bearing use, it checks admissibility before the judgment. It makes its use decision separately.

#### C.3.4:6.3 - Stable Refinement and Catalog Representation

**KUA-07 (Stable refinement).** When repeated uses may require one stable membership distinction, review whether another kind would serve them. If that kind and an obtaining subkind fact are established, retain the adaptation declaration for any remaining local use or retire it. Reuse of a vocabulary binding alone adds no membership distinction. Declaration reuse or labeling performs no kind admission and establishes no subkind fact.

**KUA-08 (Addressability).** Every guard-addressable adaptation declaration resolves to its exact edition, base signature, dependencies, applicability, and intended use. A correspondence declaration also resolves its source declaration as EntityOfConcern, target declaration, direction, deterministic rule, effective scheme, definedness, and loss. A catalog represents those references; it is neither the declaration episteme nor ontology, and consolidation does not merge kind identities.

#### C.3.4:6.4 - Cross-local Use

**KUA-09 (Identity check before bridge).** Compare exact base-kind definitions on a locality change. For the same kind, use the receiving declaration. For distinct kinds establish any `KindBridge` the use depends on. In either case establish any required correspondence between the constraints or bindings. For a candidate, decide what the earlier grounds establish under the receiving conditions. Check additional constraints when they can change the answer. If a separate rule or commission calls for new independent work, establish who must check what and carry it out on those terms. Justified bridge consequences affect R only.

**KUA-10 (Definedness and fail-closed use).** Outside adaptation applicability, return `not-applicable` and form no judgment. For an admissible request, return `unknown` when an unavailable dependency leaves the conjunction unsettled under KUA-04; a known false conjunct still gives `false`. Outside correspondence definedness, the guard declines that cross-local use without rewriting an independently evaluated receiving result.

