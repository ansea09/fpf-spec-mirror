---
chunk_kind: "child"
pattern_id: "E.4.PFR"
pattern_title: "Pattern-Framework Relation and Edition Discipline"
section_id: "E.4.PFR:4"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/E.4.PFR/E.4.PFR__006_archetypal-grounding.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "E.4.PFR — Pattern-Framework Relation and Edition Discipline"
  - "E.4.PFR:4 — Archetypal Grounding"
line_start: 121361
line_end: 121455
dependencies:
  - "A.10"
  - "A.6.0"
  - "A.6.5"
  - "A.6.6"
  - "A.6.P"
  - "A.6.RCD"
  - "B.3"
  - "C.2.1"
  - "C.32.PAD"
  - "C.33"
  - "C.34"
  - "C.35"
  - "E.11"
  - "E.11.PUR"
  - "E.17"
  - "E.2.DA"
  - "E.21"
  - "E.22"
  - "E.23"
  - "E.24.PUB"
  - "E.4"
  - "E.4.DPF.DA"
  - "E.4.FPF"
  - "E.4.PFAD"
  - "E.5.3"
  - "E.9"
  - "F.0.2"
  - "F.1"
  - "F.18"
  - "G.11"
  - "G.2"
  - "G.3"
  - "G.5"
keywords:
---

### E.4.PFR:4 - Archetypal Grounding

#### E.4.PFR:4.1 - Ordinary subject assertion without PFR

For example, suppose that `selectedConstituentRef` at a CGUS locus points to `result-42`. Check the locator, the membership of that result in the selected structure and its use at this locus under A.22.CGUS §4.2. To check whether it qualifies as a `ChoiceResult`, use C.11 §§4.2.3–4.2.5. Suppose a buyer asked for all nondominated offers, those for which no other offer is at least as good on every criterion and better on at least one. The chooser recorded `choose now` and explained, under the stated comparison rule, why exactly two offers qualify. One reference can point to the result of that comparison with both offers retained.

Correcting a misplaced reference leaves the comparison rule intact. Both judgements about `result-42` can stand as ordinary assertions. No owner field, PFR row, formal derivation claim or basis analysis is needed.

If a later Core relation-function maintenance replay must enumerate every CGUS position whose constituent-kind assertion cites a defining ClaimGraph, add one compact row for this position with the governed use, subject assertion ref, and exact C.11 definition ClaimGraph ref. The named replay receiver needs a PFR row. The importance of the relation alone does not require one.

**Example of a conflict about revision.** Consider a shortlist based on price and delivery. Suppose two teams each propose their own pattern as the sole place to define which offers to remove. Both would remove an offer if another costs no more, arrives no later and improves on at least one of those terms. Of two offers at the same price with delivery in two and three days respectively, buyers would retain only the two-day offer. Suppose only the first definition is amended to require improvement on both. For those same offers, buyers following the first proposal would now keep both. Those following the second would still keep only the two-day offer. The proposals already disagree on the effect of that single amendment.

**Example with joint publication.** Suppose the rule takes effect only when the teams publish both passages together. One draft requires improvement on both terms. The other requires improvement on at least one with no loss on the other. The first team says to correct the second from the first. The second says to correct the first from the second. The editors face a conflict even while every buyer continues to use the previous edition.

**Resolving the conflict.** Suppose the teams agree to define the rule in the first passage, use the second as an illustration and approve each revision jointly. Before joint publication, bring the illustration into line with the agreed definition. When the amendment takes effect, reconsider any shortlist that must meet the revised rule. A comparison made under a specified earlier edition can remain correct for that edition.

#### E.4.PFR:4.2 - Framework edition dependency

Start with the readable dependency assertion. The edition labels below are illustrative. `FPF@C1` contains the cited Core claims:

> `CodexProcessFramework@L1` depends on `FPF@C1` for local process authoring: its revision guidance applies E.8:4.1.2, item 6, which requires repair of stale direct consumers in the same authoring increment; its evaluation guidance applies E.21:4.3's rule for an adjacent-value rationale in each coordinate result. Removing or materially changing either claim reopens the corresponding local guidance. Changing the selected FPF edition also requires checking these dependencies.

A local review manual uses the evaluation guidance to judge scores. If the direct-consumer repair rule changes, revisit the local revision guidance. The manual's score judgement can still use the adjacent-value rule if its grounds hold. If that rule changes, trace the change through the local evaluation guidance to the manual. Adopting a different pinned Core edition still calls for the edition checks specified above.

Suppose the manual accepts either a signed assessment under the named edition or an independently validated repeat assessment on the same scale. Either can support the score decision while it remains valid. Withdrawal of the signed assessment matters immediately if the repeat is only planned. If both assessments use the same faulty scale, agreement between them cannot rescue the score. A request specifically for the signed assessment under that edition still needs the signed assessment.

Choose the representation from the receiver's job. A cross-relation comparison may use one generic PFR row. An edition-impact or refresh receiver may use one dependency-specific record. This receiver needs the relied-on content and refresh fields, so it uses only the dependency record:

```text
FrameworkEditionDependencyRecord@CodexProcessFramework:
  subjectAssertionRef: CodexProcessFramework-CoreDependencyAssertion
  dependencyPredicateClaimRef: E.4.PFR:3.4-framework-edition-dependency-predicate
  directionConstraintClaimRef: E.5.3-local-to-Core-direction-and-Core-acyclicity
  dependentEditionRef: CodexProcessFramework@L1
  reliedOnEditionRef: FPF@C1
  reliedOnContentRefs: ["FPF@C1 E.8:4.1.2 item 6", "FPF@C1 E.21:4.3 adjacent-value rationale rule"]
  namedUse: local_process_authoring
  dependencyDirection: CodexProcessFramework@L1 -> FPF@C1
  dependencyReason: the selected Core rules are required constraints on the affected local guidance; removing or relevantly changing them invalidates or reopens that guidance
  refreshConditionRefs: [FPF_edition_change_or_material_change_to_either_relied_on_claim_as_stated_above]
```

When a cross-relation task needs the generic view as well, add one `PatternFrameworkRelationRecord` and give both forms the same `subjectAssertionRef`. The two tasks may have different recipients. Set `genericRelationRecordRef` if the dependency task must follow the link to the generic row.

In the generic row, `relationFunctionClaimRef` points to the E.4.PFR:3.4 dependency predicate, `dependencyOrEditionEffect` states the E.5.3-constrained direction, and `refreshOrSupersessionCondition` cites the G.11 refresh condition.

Derive the two records’ shared endpoints, use, direction/effect, and refresh condition from the subject assertion. A change to that assertion refreshes both views together. Neither carries an independently maintained copy of the dependency fact.

If this same pair also has a supported compatibility result for an overlapping use, state that C.2.1 assertion separately. Add its ref to `compatibilityClaimRefs` only when the named edition-impact receiver must traverse from this dependency record to that claim.

The dependency record proves neither dependency nor compatibility, and E.5.3 does not own either edition.

#### E.4.PFR:4.3 - Source and decision reuse

Suppose a maintainer needs to find the nutrient-monitoring guidance to reconsider after a source-pack selection changes. The following row indexes its bounded source use for that maintenance task:

```text
PatternFrameworkRelationRecord@HydroponicCucumberDomain:
  relationId: PFR-HC-SRC-001
  sourceRef: G2-HC-nutrient-source-pack
  targetRef: HC.NutrientMonitoringPattern@draft
  relationFunction: Source or decision reuse
  governedUse: the solution uses selected source-pack claims by value for nutrient-monitoring guidance
  subjectAssertionRef: HC-NutrientSourceUseAssertion
  relationFunctionClaimRef: exact G.2 bounded source-use ClaimGraph
  preservationOrAdmissionRef: C.33-source-pack-summary-loss-note
  sourceReturnCondition: reconsider when including an omitted rival horticulture tradition could change the selected source answer or bounded nutrient-monitoring use
```

A hydroponic framework may separately carry a dependency on Core content in an FPF edition, publication relation to its all-in-one carrier, access relation to a grower-assistant skill pack, specialization relation for a narrowed authoring pattern, and quality relations for evaluated drafts. Each remains a different assertion and optional row.

#### E.4.PFR:4.4 - Genuine overlap conflict

For the same assessment and value 70, one rule gives a pass from 70 upwards, another only from 80. The automated recipient requires the two bases to be checked for compatibility. Each is exact, accepted, witnessed and independently sufficient for a verdict under its own rule. If the rules apply to different periods there may be no conflict. Where both govern the same verdict within the same scope at the same instant, they yield opposite answers. Lane 1 can state the conflict but cannot give that receiver a stable closed family-plus-pairwise result.

The basis analysis retains both alternatives, records the exact pairwise conflict, returns `established-conflict`, and leaves unrelated work available. It selects no winner, grants no permission, and changes no actual-use fact.

#### E.4.PFR:4.5 - Establishment, minimality and a total answer

Can the advertised premises yield the requested conclusion, and would a smaller set also suffice? Consider two independent propositions p and q in ordinary propositional logic, with no further assumption fixing p. Both `{p}` and `{p,q}` yield p by using the premise p directly. Both bases can be established when the other conditions their use requires are met. Remove p: q could be true while p is false, and with no premises p could also be false. Thus `{p}` is inclusion-minimal, while `{p,q}` contains a sufficient proper subset. If the receiver requires a minimal family and that additional search is incomplete, the minimal-family answer stays qualified while establishment of these two bases survives.

| Bounded cell case | Exactly one disposition and retained distinction |
| --- | --- |
| Closed universe {{p},{p,q}}, required axes true, both yield p and their required pair is compatible | `established-compatible`; removing either base can leave that disposition intact. Removing both loses it. Removing either changes the reported family. |
| Closed universe with one otherwise sufficient candidate and an unknown witness required by this receiver | `open-no-established`; the missing witness leaves the conjunction unresolved. |
| Closed universe with one candidate whose exactness is false and required witness unknown | `closed-insufficient`. False exactness defeats the candidate. |
| One established candidate in an open universe | `established-with-open-candidates`; retain the candidate while admitting further alternatives may matter. |
| Two independently sufficient, established bases with known incompatible consequences for the same overlapping use | `established-conflict`, even if another candidate is unresolved; neither established basis is deleted. |
| Closed empty universe and an exact supported absent-needed-content claim | `missing-candidates`. |
| Closed empty universe with no supported claim that content is needed | `closed-empty-unresolved-need`. |

In evaluate mode, criterion “value ≥ 80” and an applicable exact value 70 suffice to obtain `fail` under that evaluation rule. With the other required axes true, the candidate is established even though the evaluated object fails.

The criterion/value set's sufficiency says nothing about whether a particular evaluation selected and used it. Lane 3's actual-use predicates need their own facts.

