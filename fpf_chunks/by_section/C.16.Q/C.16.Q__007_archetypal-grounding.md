---
chunk_kind: "child"
pattern_id: "C.16.Q"
pattern_title: "Quality-Term Precision Restoration"
section_id: "C.16.Q:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.16.Q/C.16.Q__007_archetypal-grounding.md"
commit_sha: "4d41bbdc142b072a3c0d57bd3ada09f3f6e63333"
heading_path:
  - "C.16.Q — Quality-Term Precision Restoration"
  - "C.16.Q:5 — Archetypal Grounding"
line_start: 63070
line_end: 63281
dependencies:
  - "A.10"
  - "A.16"
  - "A.17"
  - "A.18"
  - "A.19"
  - "A.2.6"
  - "A.6.A"
  - "A.6.P"
  - "A.7"
  - "B.3"
  - "B.4.1"
  - "B.5.2.0"
  - "C.16"
  - "C.16.P"
  - "C.2.1"
  - "C.25"
  - "E.10"
  - "E.10.ARCH"
  - "E.21"
  - "E.8"
  - "F.18"
  - "F.9"
  - "F.9.1"
keywords:
---

### C.16.Q:5 - Archetypal Grounding

#### C.16.Q:5.1 - Tell

When a draft says that *quality* improved, what improved for whom, and what comparison would establish it? Identify the subject and the property at issue before choosing the FPF terms for the claim.

**A completed ordinary repair.** An architecture team is deciding which edition of a description supplies the dependency information it needs. Its report says “architecture quality improved.” Both describe the same system and serve the same three decision questions. AD1 supplies the required dependency information for two questions; AD2 supplies it for all three. The same coverage rule is applied to both descriptions. The supported statement is: “AD2 supplies the dependency information for all three declared decision questions; AD1 supplied it for two.” This can finish the wording repair. If the commission instead concerns the system's availability or security, report this finding about the description and identify the evidence still needed for the system claim. If the decision questions change, compare both descriptions against the new question set before repeating the improvement claim.
A conforming rewrite publishes either the form for one known endpoint or one explicit `qualityTermAscription(...)` transitional record with bearer, one `QualitySense`, effective ReferenceScheme, its probe/model frame and its A.19.CPM frame or `none`, the assessing system when attributed, a separate `U.ViewpointRef`, ClaimScope, admissible normal form, `endpointPatternLocator` or endpoint source relation, and explicit boundaries among result claim, witnesses, evidence use, empirical grounding, Bridge, bounded-use claim, optional Card, and optional stance note.

#### C.16.Q:5.2 - Show (Latent fit and control adequacy)

The following pairs make alternative interpretations of each draft inspectable. Use these transitional ascriptions only while selecting the intended reading; once it is known, publish its endpoint form directly.

The examples stipulate their named objects and source relations. Each non-`none` `comparisonFrameRef` identifies an A.19.CPM comparison of two admitted profiles under an applicable comparator. Each non-`none` `viewpointRef` resolves one E.17.0 viewpoint episteme.

A named result claim is not assessment work, witness refs do not establish an A.10 evidence-provenance path, and neither witnesses nor a result label establish the grounding relation cited beside them. In the model and architecture improvement examples, the cited result claim asserts the improvement under its named comparison frame; the ascription record refers to that claim.

**Draft:** “The model quality improved.”

What must the reader be able to choose on the strength of this sentence? A developer choosing a representation may need the model to distinguish two kinds of input that its earlier version confused. An operator choosing a deployment may need a policy using that model to control the process more reliably. The first question directs an investigator to a probe of the representation and a comparable baseline. The second directs them to the behaviour of the policy and model together under the intended operating conditions. Find out which comparison the claim actually describes before filling either record.

**Repair A — latent representation line**
```text
qualityTermAscription(
  bearerTuple = {Model_v5},
  qualitySense = QS.LatentFit,
  effectiveReferenceScheme = RepLearningScheme_5,
  probeOrModelFrameRef = ProbePack_PP2,
  comparisonFrameRef = LatentFitComparison_CF2,
  evaluatorRef = RepLearningReviewBoard,
  viewpointRef = none,
  normalForm = SignalPack,
  claimScope = U.ClaimScope({RepresentationLearningSlice_RL5}),
  gammaTime = Window_W5,
  qualityResultClaimRef = LatentFitResultClaim_22,
  witnessRefs = {ProbeSeparationRun_22, AliasRiskCard_9},
  evidenceProvenancePathRefs = {LatentFitEvidencePath_22},
  empiricalGroundingRelationRef = EGR_LatentFitResult_22,
  endpointPatternLocator = C.16.Q:4.5,
  admissibleUse = interpret the supplied latent-fit comparison under ProbePack_PP2
)
```

Here `EGR_LatentFitResult_22` denotes a separately established relation between the exact result episteme and exact grounding holon under the governed probe or measurement relations. The run and card alone would not establish it.

**Repair B — closed-loop control line**

Use this reading if the team's question concerns the policy and model operating together. The same model can produce different control outcomes with a different policy. A supported improvement of the tested pair can settle a choice between the tested deployments. To attribute that improvement to the model, establish its contribution under comparable policies and conditions or use other evidence that distinguishes the contributions.

```text
qualityTermAscription(
  bearerTuple = {PolicyModelPair_PM5},
  qualitySense = QS.ControlAdequacy,
  effectiveReferenceScheme = ClosedLoopControlScheme_5,
  probeOrModelFrameRef = Horizon_H × EnvClass_E,
  comparisonFrameRef = ControlBaselineComparison_CF5,
  evaluatorRef = ControlReviewBoard,
  viewpointRef = ControlViewpointRef_7,
  normalForm = Bundle,
  claimScope = U.ClaimScope({ControlDeploymentSlice_7}),
  gammaTime = RunWindow_RW,
  qualityResultClaimRef = ControlAdequacyResultClaim_41,
  witnessRefs = {ClosedLoopTraceSet_41},
  evidenceProvenancePathRefs = {ControlEvidencePath_41},
  empiricalGroundingRelationRef = EGR_ControlAdequacyResult_41,
  endpointSourceRelationRef = ClosedLoopCriterionBundleDefinition_5,
  admissibleUse = interpret the supplied control-adequacy result within Horizon_H and EnvClass_E
)
```

`ClosedLoopCriterionBundleDefinition_5` identifies the control criteria applied over Horizon_H in EnvClass_E. The comparison with the baseline uses the admitted controller profiles and comparator identified by ControlBaselineComparison_CF5.

#### C.16.Q:5.3 - Show (Preconceptual fit and explanatory merit)

**Draft:** “Quality matters before definition.”

First recover what remains undefined and how quality is said to affect the work. For one constructed reading, suppose EpisodeNotes_3 states that participants noticed a felt mismatch, used it to revise the problem framing, and only then articulated the criterion for that mismatch. The ordinary repair is: “During PF3, the participants used a felt mismatch to revise the problem framing before they stated the criterion for that mismatch.” Once this is the intended account, the sentence can finish the repair without a transitional record. The records below show partial sense resolutions while the intended claim remains open.

**Partial interpretation A — preconceptual fit**
```text
qualityTermAscription(
  bearerTuple = {ProblemFramingEpisode_PF3},
  qualitySense = QS.PreconceptualFit,
  effectiveReferenceScheme = FeltFitArticulationScheme_3,
  probeOrModelFrameRef = ExemplarPack_EP3,
  comparisonFrameRef = none,
  evaluatorRef = ReviewerGroup_A,
  viewpointRef = none,
  normalForm = SignalPack,
  claimScope = U.ClaimScope({ProblemFramingSlice_PF3}),
  representationSubstrate = embodied-kinesthetic,
  qualityResultClaimRef = PreconceptualFitClaim_PF3,
  witnessRefs = {EpisodeNotes_3},
  evidenceProvenancePathRefs = none,
  empiricalGroundingRelationRef = none,
  endpointPatternLocator = C.16.Q:4.5,
  admissibleUse = inspect the articulated felt-fit account without treating it as a measured Characteristic
)
```

Here ExemplarPack_EP3 records the episodes the participants compared and what felt different to them. That is enough to discuss the change in problem framing. The episode notes witness the articulation. No profile comparison or empirical measurement was made.

**Partial interpretation B — explanatory merit**
```text
qualityTermAscription(
  bearerTuple = {Explanation_N5},
  qualitySense = QS.ExplanatoryMerit,
  effectiveReferenceScheme = ExplanationCriticismScheme_5,
  probeOrModelFrameRef = CriticismBundle_CB4,
  comparisonFrameRef = none,
  evaluatorRef = TheoryReviewPanel,
  viewpointRef = none,
  referencePlane = episteme,
  normalForm = Bundle,
  claimScope = U.ClaimScope({ExplanationReviewSlice_N5}),
  qualityResultClaimRef = ExplanatoryMeritResultClaim_14,
  witnessRefs = {CritiqueSheet_14, CounterexampleSet_2},
  evidenceProvenancePathRefs = {ExplanationEvidencePath_14},
  empiricalGroundingRelationRef = none,
  endpointSourceRelationRef = CriticismBundleDefinitionSource_CB4,
  admissibleUse = compare the stated explanatory-merit heads against the named rivals
)
```

In CritiqueSheet_14 the panel compares explanations N5 and N4 against the counterexamples. N5 accounts for the response after the input was removed, which N4 predicts should end immediately. This finding concerns that response under the stated conditions. `CriticismBundleDefinitionSource_CB4` cites the supplied definition of the explanatory-merit Bundle. Its criticism criteria determine that endpoint; the shared word “Bundle” does not make C.25 the governor of explanatory merit.

This record identifies an explanatory-merit reading. What is to be defined, how that merit affects the work, and in what sense it precedes the definition remain unresolved until the criticism account supplies them. Preserve those parts of the draft; the sense ascription alone does not complete its repair.

#### C.16.Q:5.3a - Show (System quality and architecture-description fitness)

**Draft:** “The architecture quality improved.”

**Repair A — quality of the system-side bearer**
```text
qualityTermAscription(
  bearerTuple = {PaymentPlatform_v4},
  qualitySense = QS.EngineeringQualityFamily,
  effectiveReferenceScheme = PlatformEngineeringQualityScheme_4,
  probeOrModelFrameRef = Q_Bundle_AvailabilitySecurityEvolvability_3,
  comparisonFrameRef = PlatformVersionComparison_CF4,
  evaluatorRef = ArchitectureReviewBoard,
  viewpointRef = ProjectSystemEngineeringQualityViewpointRef_4,
  referencePlane = world,
  normalForm = Bundle,
  claimScope = U.ClaimScope({PaymentPlatformEngineeringSlice_4}),
  qualityResultClaimRef = PlatformQualityResultClaim_8,
  witnessRefs = {AvailabilityReport_8, CouplingCheck_3, EvolvabilityNote_2},
  evidenceProvenancePathRefs = {PlatformQualityEvidencePath_8},
  empiricalGroundingRelationRef = EGR_PlatformQualityResult_8,
  endpointPatternLocator = C.25,
  admissibleUse = compare the stated engineering-quality heads for PaymentPlatform_v4
)
```

**Repair B — quality of the architecture description**
```text
qualityTermAscription(
  bearerTuple = {ArchitectureDescription_AD12},
  qualitySense = QS.ArchitecturalDescriptionFitness,
  effectiveReferenceScheme = ArchitectureDescriptionFitnessScheme_12,
  probeOrModelFrameRef = ArchitectureDescriptionProbeFrame_AD12,
  comparisonFrameRef = DescriptionEditionComparison_CF12,
  evaluatorRef = ArchitectureReviewBoard,
  viewpointRef = ProjectArchitectureDescriptionFitnessViewpointRef_12,
  referencePlane = episteme,
  normalForm = Bundle,
  claimScope = U.ClaimScope({ArchitectureDescriptionReviewSlice_AD12}),
  qualityResultClaimRef = DescriptionFitnessResultClaim_7,
  witnessRefs = {CoverageMatrix_4, CorrespondenceCheck_7, ViewConsistencyNote_2},
  evidenceProvenancePathRefs = {DescriptionFitnessEvidencePath_7},
  empiricalGroundingRelationRef = none,
  endpointSourceRelationRef = DescriptionFitnessDefinitionSource_AD12,
  admissibleUse = compare description fitness under the supplied viewpoint and decision questions
)
```

`ArchitectureDescriptionProbeFrame_AD12` is one project-local probe frame: it may cite `DecisionQuestionSet_DQ7`, an architecture-description result under `C.30.AD`, structural-view adequacy under `C.30.ASV`, and the retained `U.ViewpointRef` members resolved from a constituted E.17.1 catalogue. It is neither a viewpoint-family value nor a substitute for the selected viewpoint.

`DescriptionFitnessDefinitionSource_AD12` cites the supplied definition of the description-side Bundle, including decision-question coverage and correspondence soundness. C.25 supplies a Q-Bundle only when its engineering-quality conditions apply; the architecture-description and viewpoint patterns supply their own checks.

The shared evaluator does not collapse the two repairs: their bearers, schemes, probe/model frames, scopes, viewpoint references, result claims, and evidence paths differ.

#### C.16.Q:5.4 - Show (QD or selector lane)

**Draft:** “Quality in our QD loop.”

Suppose the selector's operator asks how Candidate_7 was valued under its objective. That selects the candidate as the bearer in the example. If the operator instead asks whether the archive covers the required behaviours or the search produced better candidates, identify the archive or search and the coverage or comparison that would answer that question (C.18). One candidate's objective value can contribute to such a conclusion when the relation is established.

**Repair**
```text
qualityTermAscription(
  bearerTuple = {Candidate_7},
  qualitySense = QS.UseValue,
  effectiveReferenceScheme = QDUseValueScheme_9,
  probeOrModelFrameRef = CG_Frame_9,
  comparisonFrameRef = none,
  evaluatorRef = none,
  viewpointRef = none,
  normalForm = Objective,
  claimScope = U.ClaimScope({QDSelectionSlice_9}),
  gammaTime = SelectionWindow_SW,
  qualityResultClaimRef = UseValueResultClaim_9,
  witnessRefs = {ObjectiveCard_9, AcceptanceSpec_4},
  evidenceProvenancePathRefs = {QDSelectionEvidencePath_9},
  empiricalGroundingRelationRef = none,
  endpointSourceRelationRef = ObjectiveDefinitionSource_CG9,
  admissibleUse = interpret the supplied objective value under SelectorPolicy_P4
)
```

`ObjectiveDefinitionSource_CG9` cites the objective definition in `CG_Frame_9`. That frame identifies `SelectorPolicy_P4` as the rule for the supplied value. The record can be interpreted while the identity of the system that calculated it remains open. C.17 can characterize the candidate’s value under the stated objective.

