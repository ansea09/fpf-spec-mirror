---
chunk_kind: "child"
pattern_id: "G.5"
pattern_title: "Method-Family Registry, Dispatch and Selected-Set Result Declaration"
section_id: "G.5:8"
section_title: "Common Anti-Patterns and How to Avoid Them"
source_path: "FPF-Spec.md"
output_path: "by_section/G.5/G.5__010_common-anti-patterns-and-how-to-avoid-them.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "G.5 — Method-Family Registry, Dispatch and Selected-Set Result Declaration"
  - "G.5:8 — Common Anti-Patterns and How to Avoid Them"
line_start: 160032
line_end: 160066
dependencies:
  - "A.19.SelectorMechanism"
  - "C.11"
  - "C.18"
  - "C.19"
  - "C.22"
  - "C.23"
  - "C.24"
  - "C.32.P2S"
  - "C.35"
  - "E.17"
  - "E.24.PUB"
  - "E.4.PFR"
  - "G.0"
  - "G.11"
  - "G.2"
  - "G.4"
  - "G.5"
  - "G.6"
  - "G.9-G.11"
  - "G.Core"
keywords:
  - "JointUseSet"
  - "RankedShortlist"
  - "SelectorOutcomeKind"
  - "Shortlist"
  - "ShortlistId"
  - "SpecialistHandoff"
  - "abstain/escalation result"
  - "are forbidden in registry"
  - "assurance"
  - "basis pins"
  - "dispatcher"
  - "eligibility"
  - "generator-family registry"
  - "in core registry and eligibility fields"
  - "method-family registry"
  - "no hidden scalar winner"
  - "or selector‑kernel obligations (E.5.*)"
  - "selected-set result declaration"
  - "set-result outcome"
  - "tool choices are outside the core"
---

### G.5:8 - Common Anti-Patterns and How to Avoid Them

* **Anti‑pattern: “Selector as a shadow spec.”**
  *Symptom:* local acceptance or admissibility rules appear in selector prose or code, diverging from CN, CG, and CAL.
  *Repair.* Cite `CNSpecRef` and `CGSpecRef` for the constraints. Where CAL gates apply, cite the exact CAL records through the matching `TaskMapRef` and its edition (§4.2 S2). Leave these definitions out of the G.5 core.

* **Anti‑pattern: “Implicit crossings.”**
  *Symptom:* reuse across distinct source-local meanings is claimed from a shared label, Bridge or CL pin, registry row, policy, DRR or SCR line, `GateCrossing`, or `CrossingBundle` without the required relation, use, and reliance facts.
  *Repair.* Resolve the exact F.17 endpoint senses. Establish the F.9 Bridge. State the separate C.2.1 claim affirming or denying that the Bridge is suitable for this use under the specified conditions (`<u,d,r,t,polarity>`, S1) and require the matching A.10 disposition or B.3 assurance branch. Check authorisation and actual selector use separately. Materialize or cite a bundle only when its named downstream use requires that durable package.


* **Anti‑pattern: “Hidden scalarisation.”**
  *Symptom:* partial orders are flattened into single winners “for convenience”.
  *Repair.* Return declared sets and make dominance regimes explicit. Report telemetry separately unless an explicit policy promotes it.

* **Anti‑pattern: “Method specifics in the selector head.”**
  *Symptom:* QD, OEE, or preference models become mandatory for basic dispatch.
  *Repair.* Refer to method-specific rules through `G.5:Ext.*` blocks with explicit pins and `Uses`.

* **Anti‑pattern: “Churn by meaning.”**
  *Symptom:* a continuing family id silently resolves different members, grouping basis, or selection pins after a row changes.
  *Repair.* Keep the lineage id only for the continuing declared grouping, publish a new immutable row edition, and carry its exact row ref through selection, result basis, refresh, and deprecation notices.

* **Anti‑pattern: “Result declaration hidden in upstream reasoning.”**
  *Symptom:* the recipient needs an explicit selector result but the retained alternatives or joint membership appear only as an implication inside `C.11`, `C.19`, or `C.24`, while `G.5` never names the declared result kind.
  *Repair.* Declare the selected-set result directly, with its result kind, applicable members or keyed entries, ordering, named use where required, and basis pins instead of leaving it implicit upstream.

* **Anti-pattern: “Shortlist used for complementary members.”**
  *Symptom:* every named member is needed for one use, but the result calls them alternatives in a `Shortlist`.
  *Repair.* Use `JointUseSet`, name the joint use and key one entry per exact member. Establish direct relations among members or an actual selection separately when claiming them.

* **Anti‑pattern: “Declared result missing required content.”**
  *Symptom:* a result is named but omits its ordering status, basis or information required for its kind, such as the members of a shortlist, the keyed entries and use of a joint-use set, the content of a handoff, or the reason for abstention.
  *Repair.* State the result kind, ordering status, basis pins and next use (or `none`), with the members, named joint use, handoff content or blocking condition required for that outcome.

