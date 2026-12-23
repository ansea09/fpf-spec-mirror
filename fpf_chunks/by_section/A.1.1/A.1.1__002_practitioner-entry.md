---
chunk_kind: "child"
pattern_id: "A.1.1"
pattern_title: "Bounded Model-Use Structure: Applicability, Use and Expression Coherence (DDD Bounded Context)"
section_id: "A.1.1:0"
section_title: "Practitioner entry"
source_path: "FPF-Spec.md"
output_path: "by_section/A.1.1/A.1.1__002_practitioner-entry.md"
commit_sha: "760d0c01aff92ffc95d8926d197f55f120b5b4d2"
heading_path:
  - "A.1.1 — Bounded Model-Use Structure: Applicability, Use and Expression Coherence (DDD Bounded Context)"
  - "A.1.1:0 — Practitioner entry"
line_start: 3527
line_end: 3569
dependencies:
  - "A.1"
  - "A.14"
  - "A.15.1"
  - "A.15.PROD"
  - "A.2"
  - "A.2.1"
  - "A.2.6"
  - "A.22"
  - "A.3.1"
  - "A.3.4"
  - "A.6.0"
  - "A.6.5"
  - "A.6.REL"
  - "C.2.1"
  - "C.2.P"
  - "C.29"
  - "E.17.0"
  - "E.24.PUB"
  - "F.17"
  - "F.18"
  - "F.9"
keywords:
---

### A.1.1:0 - Practitioner entry

**Working reader and current decision.** Use this pattern when deciding whether to treat several facts about one model together. What is the model applicable to, who actually uses it under which assignment, and which expressions still agree with it? A decision about one use can depend on just one of those facts. A decision about changing the model, releasing a new expression, assigning ownership or coordinating different uses can depend on how they fit together. Start with the difference that could change your decision.

**Governed object in plain language.** A.1.1 governs the selected organization of where one model applies, how it is actually used in assigned Work, and whether concrete expressions still agree with it. The Tech name is `BoundedModelUseStructure`; the familiar Plain retrieval name is **bounded context**. It is a `U.Structure`, not a container for systems, teams, Work, documents, or publications.

**First useful move — take the smallest branch.**

1. Identify the model edition and the subject of the decision. For a proposed application, state the intended use and conditions. For a claim of actual use, identify where the model entered the activity in question.
2. Ask what the present decision needs.
   - If applicability alone answers it, recover `ModelApplicabilityRelation` and stop.
   - If the question is whether the model was actually used, look for its contribution to that activity. A calculation trace can establish which model the program applied even if the commissioning assignment is unknown. For a claim of assignment-bound use, recover the performer under A.13, admit the Work under A.15.1 and establish F.6 for the assignment. These grounds and actual use concerning the named holon support `ModelUseRelation`.
   - If maintained expression content is current, recover the fixed model content, fixed expression content, declared coherence predicate, and comparison scheme, then decide `ModelExpressionCoherenceRelation` and stop.
3. Recover the remaining direct relations only when their joint organization matters to the decision. To select `BoundedModelUseStructure`, establish all its constituents, obtaining relations, applied constraints and selection-use frame. To decide whether that selection is available, check whether the grounds exclude any required relation or their coexistence in the same selection-use frame. Either finding rules out the structure. If joint satisfaction remains open, a decision requiring positive grounds can still be deferred.
4. Keep every boundary crossing separate. A proposed source, target, direction, required fit, permitted loss, and claim scope is useful planning content, but it is not an occurrence and cannot identify either endpoint structure.

**Entry case.** A press-control team must decide whether a controller-code change may be handled as a local code edit or must enter the independently governed release review together with model applicability and operating use.

1. `PressControlModel-5` is the claim-bearing model edition, `Press-3` is the use locus, and the model applies within `SafetyControlClaimScope`; this is one `ModelApplicabilityRelation` occurrence.
2. A.13 first recovers `Operator-12 : U.System` as the performer through obtaining `OperatorAssignment-8`, and A.15.1 independently admits `PressOperationWork-91 : U.Work`. The shift order assigns this press operation to Operator-12 under Assignment-8, and the work log identifies Work-91 as the execution of that order while the assignment was active. On those grounds F.6 `performedUnderAssignment(PressOperationWork-91, OperatorAssignment-8)` then obtains. The case also supplies a separate fact about how Operator-12 used `PressControlModel-5` for `Press-3` during that Work (§5.1). Together these facts establish one `ModelUseRelation` occurrence.
3. `ControllerImplementsControlModelPredicate` checks the fixed baseline contents of `PressControlModel-5` and `PressControllerCode-17` under `PlantControlReferenceScheme`. It returns true, so one `ModelExpressionCoherenceRelation` occurrence obtains. The predicate is the test value, not the occurrence or an evaluation procedure.
4. Because independently governed `PlantReleaseRule-3` needs model applicability, operating use, and fixed-content coherence together when each is material, select their organization and present those three facts jointly to the release review. This gives the baseline for review. For `PressControllerCode-18`, test the new contents and recheck applicable scope and use (§5.1). Establish release authority separately.

| Named selection-use frame | Question | Admissible action | Stop or return condition |
|---|---|---|---|
| `PressControlReleaseFrame` | Must this change be considered as code alone, or together with current applicability, operating use, and fixed-content coherence? | Give the three exact occurrences and applied constraints as the joint subject matter of the independently governed release review. | Return to the three direct relations if `PlantReleaseRule-3` is absent or does not require their joint review. |

The named selection-use frame is developed in section 5.1. If the decision asks only whether the model applies to `Press-3`, stop after step 1. If `PlantReleaseRule-3` is absent or does not require the three facts together, stop at the direct relations. No crossing is asserted.

**Three quick recognition situations.**

| Situation | First direct result | When the structure becomes current |
|---|---|---|
| Industrial control | Applicability, assigned-Work use, or fixed-content coherence for one control model and machine. | Their exact three-relation organization, exact applied constraint claims, and a filled selection-use frame change an engineering decision. |
| Clinical and billing terminology | Separate F.6 attributions, A.1.1 use occurrences, and A.2.6 scopes for diagnosis and billing Work. | Each positive structure has its own complete three-relation organization, applied constraints, and selection-use frame; a shared model does not merge them. |
| Published classification model | Actual assigned-Work use of one published model concerning an organization. | Applicability, use, coherence, constraints, and one classification-use frame jointly change the classification decision; publication alone is insufficient. |

**Short glosses.** A **model episteme** is one claim-bearing model edition. A **model-use holon** is one already admitted holon, such as a system, a performed Work occurrence or an episteme, about which the model applies or is used; it is not a context container. **Work** (`U.Work`) is one exact dated doing, not its method, plan, or result. A **claim scope** (`U.ClaimScope`) is the set-valued boundary of context slices for one claim. A **relation occurrence** is a world-side relation actually obtaining under its predicate. A **reference scheme** is the interpretation basis for claim content. A **structure** here is a selected organization of already governed constituents, obtaining relations, applied constraints, and one exact selection-use frame; it is not another whole.

**Adoption test.** What does the receiving rule allow on the established facts? For a positive selection, identify the exact organization and what difference it makes. When a necessary condition fails or remains unresolved, state which selection that affects and which decisions the established direct relations can still support.

**Names for retrieval.** The Plain label is **bounded context** and the Tech label is `BoundedModelUseStructure`. Use F.18 for designation settlement and lineage, and F.17 for the public terminology row and its refresh evidence; A.1.1 keeps only the names needed to apply this pattern. Authors **MUST NOT** publish `U.BoundedContext` as a U-kind.

