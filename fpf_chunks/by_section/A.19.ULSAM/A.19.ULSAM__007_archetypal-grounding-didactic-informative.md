---
chunk_kind: "child"
pattern_id: "A.19.ULSAM"
pattern_title: "Unified Lawful Scale Aggregation Mechanism"
section_id: "A.19.ULSAM:5"
section_title: "Archetypal grounding (didactic, informative)"
source_path: "FPF-Spec.md"
output_path: "by_section/A.19.ULSAM/A.19.ULSAM__007_archetypal-grounding-didactic-informative.md"
commit_sha: "a1ed050288356d765c1c80dc576692cf127b65a8"
heading_path:
  - "A.19.ULSAM — Unified Lawful Scale Aggregation Mechanism"
  - "A.19.ULSAM:5 — Archetypal grounding (didactic, informative)"
line_start: 40354
line_end: 40381
dependencies:
  - "A.19.CPM"
  - "A.19.SelectorMechanism"
  - "A.19.UINDM"
  - "A.19.ULSAM"
  - "A.19.USCM"
keywords:
  - "CG-Spec.SCP"
  - "CG-Spec.Γ_fold"
  - "MinimalEvidence"
  - "fold_Γ?"
  - "lawful aggregation"
  - "scale-lawful fold"
  - "tri-state guard (pass\\"
  - "ΓFoldRef"
---

### A.19.ULSAM:5 - Archetypal grounding (didactic, informative)

#### A.19.ULSAM:5.1 - Tell

- What does the recipient need to know about the whole, and how do the proposed contributions determine that quantity? In CHR the optional aggregation stage `fold_Γ?` makes this operation explicit: if a pipeline wants folding, it invokes `ULSAM.Fold_Γ`; otherwise it skips the stage. Folding MUST NOT be smuggled into `USCM.Score`, `CPM.Compare`, or `SelectorMechanism.Select`.
- For a `U.System` decision: ULSAM folds the admitted measures about the named System, under the declared grouping or membership basis and CG-Spec fold policy, only when that aggregate result is needed.
- For a `U.Episteme` assessment: ULSAM folds the admitted evidential or measurement set about that episteme into an aggregate coordinate, using an aggregation model justified for that quantity and support dependence; reliability-like wording alone supplies no weakest-link law.

#### A.19.ULSAM:5.2 - Show

**Does adding the reported counts answer the readiness question?**
1. A CHR pipeline produces a set of admitted measures (post-`USCM` or directly from characteristic measures):
   `MeasureSetSlot = {m₁, m₂, …, m_k}`.
2. The team wants a single “readiness” measure `m_ready` to be used as an input to later comparison/selection.
   Define the question this aggregate would answer and its acceptance or comparison use; a readiness label supplies no aggregation law.
3. Before folding, answer:
   - **Admissibility:** Is the fold admissible under `CGSpecSlot.SCP` (units/scale) and `CGSpecSlot.Γ_fold` (declared fold kinds)?
   - **Evidence:** Is the evidence posture sufficient under `MinimalEvidence`? If not, do we `degrade` or `abstain`?
   - **Policy identity:** What is the identity of the fold (which ΓFoldRef, which edition)?
4. When those conditions hold, the application computes:
   `Fold_Γ(MeasureSetSlot, CNSpecSlot, CGSpecSlot, GammaFoldSlot, MinimalEvidenceSlot?) → (AggregatedMeasureSlot, ContributorSetSlot?)`.
   The audit records ΓFoldRef and makes the actual contributors recoverable, with the optional contributor output when needed. If no justified fold answers the readiness question, retain the separate measures and their criteria.

Suppose the dispatch supervisor asks how many parcels are ready at the cutoff. The two packing stations cover the complete dispatch, apply the same readiness criterion at that cutoff and report 18 and 12 ready parcels. Their checked lists identify disjoint parcels. The station counts are additive contributions to this dispatch total under the declared count scale and membership rule, so the supervisor can report 30 ready parcels. If three parcel identifiers occur on both lists and all other entries are distinct, the same question asks for 27.

**Do the proposed contributions have a common basis for aggregation?**
- A project tries to fold measures with different bearers, membership rules, scales, comparison bases, or reference planes. ULSAM first checks whether one admitted set and lawful fold can be stated. If the conclusion relies on an F.9 Bridge, kind relation, aggregation or membership relation, or plane relation, the project cites that obtaining relation and its loss. If a required relation is absent or unresolved, keep independently supported folds separate or abstain from the dependent fold.

