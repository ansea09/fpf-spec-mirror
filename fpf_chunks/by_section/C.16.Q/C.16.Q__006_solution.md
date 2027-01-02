---
chunk_kind: "child"
pattern_id: "C.16.Q"
pattern_title: "Quality-Term Precision Restoration"
section_id: "C.16.Q:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.16.Q/C.16.Q__006_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.16.Q — Quality-Term Precision Restoration"
  - "C.16.Q:4 — Solution"
line_start: 68612
line_end: 68977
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

### C.16.Q:4 - Solution

Recover the intended claim first. Use a known endpoint directly; retain a transitional ascription only for unresolved interpretation that the receiving work needs to inspect.

#### C.16.Q:4.0 - Trigger rule

Inspect quality wording when its sense, bearer, comparison or consequence is unclear, especially in a claimed improvement, admission or cross-tradition use. Familiar phrases such as *quality score*, *model quality* and *quality requirement* are cues to that question. Their appearance alone does not require a new ascription or a repeated repair of an already explicit endpoint.

#### C.16.Q:4.0a - Operational repair sequence

1. **Read the whole assertion.** Recover what the sentence claims or asks. When you replace a quality term, read the entire claim again. If it asserts a change, sequence or dependence, what establishes that relation? Keep any unresolved part of the claim in view (§5.3). Retain its wording when an inspectable before/after comparison is needed.
2. **Recover the subject being described or evaluated.** Distinguish the EntityOfConcern being described from its description, publication face or carrier when that distinction changes the claim. If the question could concern a component, the operation of several components together or the encompassing whole, identify the kind of whole and the relation the judgement depends on. A Method can prescribe what its parts must do together. A record of Work can establish which parts were performed together on this occasion. Keep the component result fixed and vary the others or their arrangement. If the requested conclusion can change, restore the relation between the assessed subject and the subject of the original question. An applicable common rule or a direct assessment of the required whole can settle the question. Keep ordinary non-governed wording ordinary.
3. **Distinguish the plausible interpretations.** For an account of an experience or a signal, look for the occasion and what was noticed or registered (§4.5). If it led to the choice of a measure, check what the measure is supposed to tell you and how it relates to that occasion (§4.7). For an evaluation, what did the assessor examine and what did they ask of it? Look for their question, examples or criteria and any comparison they made. Use what you find to test possible readings of the words. For each reading of an evaluation, state what could change the judgement. Could the same subject receive a different appraisal if only its description, the assessor’s purpose or the comparison rule changed? Would a change in the subject show up under that rule? Recover which differences the assessment actually used and which matter to the recipient. Use a sufficient existing explanation directly. Keep a short Candidate-Set Note only when unresolved alternatives have to remain inspectable.
4. **Follow the recovered question.** For action-oriented wording, a relation, evidence, a gate or another non-quality question, apply its subject rule. Use A.6.A, A.6.P, C.16.P or another recovery pattern only while the corresponding meaning is still unclear. An adequately expressed question can finish without a `QualitySense`.
5. **Choose a sense when a transitional ascription is needed.** Select the applicable `QualitySense` and retain consequential rival interpretations while they remain unresolved. Explain a rejected alternative only when that distinction helps recover the intended claim.
6. **State the supported interpretation.** Use ordinary language when it suffices. For a known endpoint use its form. To keep rival readings inspectable in the transitional form use one ascription per represented reading (§4.1). Add result, evidence, grounding or cross-local references only for independently established relations used by that reading.
7. **Apply conditions for a further use.** A clarified quality statement can contribute to a decision, evidence claim or other result. Establish the connection to that result under its own rule.

**Can we compare the versions for the work the recipient needs to do now?** Follow that work to what the recipient needs from each version. Recover the criteria in force today and check whether meeting them would suffice for that use. Where possible, compare both versions on that use under the same criteria. For coverage, take each required question in turn. Hold the recipient’s prior knowledge, help and time available fixed. Derive an answer from each version using only the premises and operations available by then. A derivation establishes a way to answer on those grounds. Does the wording also license a mistaken conclusion? For an exact answer, two situations that fit everything available at the time and require different answers defeat the guarantee. If any suitable recommendation will do, try ruling out each proposal in turn with a situation that still fits. One proposal the recipient can justify and use throughout may suffice even when the exact facts remain in doubt. Failure to find a way leaves its existence open. If the recipient must still be free to choose the question later, check that one preparation leaves all the promised answers within reach. If the recipient must discover what to ask, keep the sources and help they would have in ordinary work. Could they recognise the need and formulate the question before any selection or hint settled that choice for them ([B.5.PI §4.1](https://fpf.tools/B.5.PI:4.1))? Access to every answer need not supply that first move. Retain newly answerable questions and losses separately. A higher count can conceal the loss of a required answer. If the intended use or criteria have changed since the earlier assessment, check which earlier findings still answer today’s questions. Where results are missing, compare only the part the evidence covers or establish bounds on what the missing answers could change.

#### C.16.Q:4.1 - Transitional repair frame: quality-sense interpretation anchored by `qualityTermAscription(...)`

A transitional ascription makes an unresolved quality interpretation explicit under one effective ReferenceScheme and a named endpoint pattern or source relation. It records the intended characterization without asserting a result or evidence relation merely through its fields.

`qualityTermAscription(...)` is the canonical transitional quality-term repair form when the endpoint choice is not yet fixed. The form is not a relation kind by default and does not replace the endpoint source.

Use of `qualityTermAscription(...)` presupposes enough articulation explicitness to name the bearer, effective scheme, probe/model frame, A.19.CPM profile comparison frame or explicit `none`, ClaimScope, and at least one candidate quality-sense family. Closure degree may remain low while `qualityTermAscription(...)` is transitional, but content that is still only a cue pack, forwarded cue, or open explanatory probe stays in `A.16.1`, `B.4.1`, or `B.5.2.0`. If a published record later loses an interpretation-bearing scheme, frame, scope, or direct source relation required for its stated use, retreat via `A.16.2`; changed witnesses, evidence use, or grounding reopen only the neighboring result or reliance claim they bear on.

The transitional form is:

```text
qualityTermAscription :=
{
  bearerTuple: exact bearer designator(s),
  qualitySense: QualitySense,
  effectiveReferenceScheme: EpistemeInterpretationScheme,
  probeOrModelFrameRef: exact domain-local probe or model frame,
  comparisonFrameRef: exact A.19.CPM-governed comparison frame | none,
  evaluatorRef: exact assessing system ref | none,
  viewpointRef: U.ViewpointRef | none,
  referencePlane?,
  representationLanguageRef?: U.EntityRef with referent satisfying RepresentationLanguage (E.5.2.L:4.3),
  normalForm: SignalPack | Characteristic | Bundle | Objective,
  claimScope: U.ClaimScope,
  contextSliceRefs?: exact U.ContextSlice refs,
  gammaTime?,
  representationSubstrate?: embodied-kinesthetic | latent-distributed | symbolic-local | hybrid,
  qualityResultClaimRef?: exact separately constituted result-episteme ref,
  witnessRefs?: exact witness refs,
  evidenceProvenancePathRefs?: refs to exact direct relations in an A.10 path,
  empiricalGroundingRelationRef?: exact EpistemeEmpiricalGroundingRelation occurrence ref | none,
  bridgeOccurrenceRef?: exact F.9 Bridge occurrence ref | none,
  bridgeUseClaimRef?: exact F.9 bounded-use claim ref | none,
  bridgeCardRef?: exact F.9 Bridge Card ref | none,
  bridgeStanceNoteRef?: exact F.9.1 stance-episteme ref | none,
  endpointPatternLocator?: pattern ref for the endpoint,
  endpointSourceRelationRef?: exact direct source or publication relation ref,
  admissibleUse,
  nonAdmissibleUse?
}
```

`effectiveReferenceScheme`, `probeOrModelFrameRef`, `comparisonFrameRef`, and `claimScope` are explicit. Use the probe or model frame for the domain procedure, including any qualitative comparison it makes. Reserve `comparisonFrameRef` for a comparison of admitted profiles under A.19.CPM. It identifies the `CG-Spec`, comparator edition, comparison scope, reference plane and interval. Set it to `none` when the claim uses no such profile comparison.

The record designates, but does not embed, a viewpoint. A non-`none` `viewpointRef` is one `U.ViewpointRef` whose governed resolution yields an exact viewpoint episteme; the reference, the viewpoint episteme, and the evaluator remain different objects.

`qualityResultClaimRef` is not assessment work, while witness refs and an A.10 evidence-provenance path establish neither a result nor empirical grounding. Cite `empiricalGroundingRelationRef` only for a separately obtaining C.2.1 relation between the identified episteme and exact holon through the observations, interventions, measurements or tests named in C.2.1 §4.3. Count an evaluation here only when the mapping specifies its use in that test.

Likewise, cite an F.9 Bridge occurrence and bounded-use claim only when each independently exists. Cite a Card only when that optional package exists. Cite a stance note only when its reference resolves a C.2.1 episteme whose `EntityOfConcern` is that exact use claim.

At least one of `endpointPatternLocator` and `endpointSourceRelationRef` is required. The locator identifies the pattern passage that defines or tests the endpoint. A separate assertion or `ClaimGraph` is required only when a named later use depends on that rule identity.

For a use whose quality meaning remains consequentially ambiguous, “X has quality” is insufficient. State the supported interpretation, use the known endpoint, or retain the unresolved alternatives in the transitional form when its entry conditions are met.

**Discipline note.**
`QualitySense` is a slot value inside the transitional repair form; it is not a replacement for the endpoint FPF pattern or explicit endpoint source reference. The sense token refines the intended quality sense while the endpoint source, applicable pattern, or EntityOfConcern remains explicit.

**Separation note.**
`evaluatorRef` identifies the party credited with the assessment, for example a specialist, a software agent, a service provider or a board. State the assessment rule or policy in the `probeOrModelFrameRef` frame. A value can follow from the rule with the assessor unspecified. To say that a service calculated it or a board adopted it, establish the relevant act and, for adoption, the board’s authority. `viewpointRef` designates a `U.Viewpoint` episteme. Its resolution identifies the viewpoint used.

The checked bearer, any dated assessment work, the resulting claim episteme, witness carriers, an A.10 evidence-provenance path, and an optional `EpistemeEmpiricalGroundingRelation` remain independently governed. A filled `qualityTermAscription(...)` may refer to each, but record completion, a result label, or stored witnesses makes none of the neighboring relations obtain.

#### C.16.Q:4.1b - Polarity discipline (bearer-centred; no silent inverse)

`qualityTermAscription` is bearer-centred.
Keep the subject of the evaluation in the bearer position. Publish `evaluatorRef` and `viewpointRef` separately, using `none` when the corresponding reference is absent. When an existing account names a policy as evaluator, establish whether the reference identifies a service acting in the case or the policy that supplies the rule. Put the rule in the assessment frame and identify an assessing system only on evidence for that attribution. A known endpoint retains its own form and the same participant distinctions.

Compare the assessments attributed to a board in §5.3a with the value reported under a policy in §5.4. In the latter case, can you establish who assigned it?

There is no inverse token that silently makes the evaluator the bearer.
If inverse wording is used in Plain prose, rewrite it into the bearer-centred form, or use the explicit inverse form supplied by the applicable pattern.

#### C.16.Q:4.1c - Endpoint-first discipline

When the endpoint pattern or explicit endpoint source relation is already known, publish the form it defines directly. Keep `qualityTermAscription(...)` only when preserving the transitional ambiguity is itself informative.

Typical direct endpoints are:

* engineering quality claims expressed by a `Characteristic` or `Bundle` under §4.5,
* the selector’s evaluative Q head expressed as an `Objective` under `QS.UseValue` unless explicitly overridden,
* architecture-description uses published under the description-side evaluative head already selected by the viewpoint bundle,
* explanatory-merit uses published under the explicit merit bundle when that bundle head is already known.

#### C.16.Q:4.2 - Core construct: `QualitySense`

Every transitional ascription SHALL identify an explicit **`QualitySense` token**. A known endpoint can express the intended claim directly without adding this token or record.

A `QualitySense` token publishes at least:

```text
QualitySense :=
  ⟨
    senseId,
    bearerArity,
    articulationMode,
    representationSubstrate,
    defaultNormalForm,
    admissibleNormalForms,
    probeOrModelFrameKind,
    comparisonFrameRequired,
    admissibleEvidenceModes,
    admissibleChangeClasses,
    bridgePolicy
  ⟩
```

Where:

* **`articulationMode`** ∈
  `{ preconceptual, exemplar-grounded, proxy-grounded, characteristic-bound, bundle-bound, objective-bound }`
* **`representationSubstrate`** ∈
  `{ embodied-kinesthetic, latent-distributed, symbolic-local, hybrid }`
* **`defaultNormalForm`** ∈
  `{ SignalPack, Characteristic, Bundle, Objective }`
* **`admissibleNormalForms`** is the explicitly declared set of admissible normal forms for the sense.
  `defaultNormalForm` names the primary normal form; any additional endpoint forms MUST be declared here rather than inferred ad hoc. `probeOrModelFrameKind` constrains only the domain-local probe/model configuration, while `comparisonFrameRequired` states whether the endpoint calls for two admitted profiles and their A.19.CPM comparator. `bridgePolicy` can require F.9 recovery or forbid silent reuse, but it cannot establish a Bridge. If the quality ascription is published, handle publication face, form, unit, carrier, and rendering questions under E.17, E.8, or the applicable publication pattern.

#### C.16.Q:4.3 - Normative starter set of sense families

A declared local vocabulary under one effective ReferenceScheme MAY add local senses, but the following starter set is normative as the initial disambiguation menu:

| `QualitySense` token               | Use when “quality” means…                                                                                      | Default normal form | Typical substrate                | Must **not** be silently collapsed into                                    |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------: | -------------------------------- | -------------------------------------------------------------------------- |
| `QS.PreconceptualFit`              | preconceptual fit, felt rightness, “quality before definition”, kinesthetic or embodied salience                |         `SignalPack` | `embodied-kinesthetic` or `hybrid` | Characteristic, utility, fitness score                                     |
| `QS.PhenomenalCharacter`           | phenomenal character, qualia, or felt characteristic when the experienced quality itself is described          |         `SignalPack` | `embodied-kinesthetic` or `hybrid` | `QS.PreconceptualFit`, engineering quality, utility                        |
| `QS.LatentFit`                     | distributed fit or tension in learned representations, world models, probes, prediction structures              |         `SignalPack` | `latent-distributed` or `hybrid` | `QS.PreconceptualFit`, engineering quality, explanatory merit              |
| `QS.ExplanatoryMerit`              | epistemic merit of an explanation, conjecture, problem frame, or theory                                      |             `Bundle` | `symbolic-local` or `hybrid`     | engineering `-ilities`, use-value                                          |
| `QS.ArchitecturalDescriptionFitness` | task-fit and compression merit of an architecture description, architecture model, or viewpoint bundle as a description of structure for downstream reasoning |             `Bundle` | `symbolic-local` or `hybrid`     | `QS.EngineeringQualityFamily`, `QS.ExplanatoryMerit`, publication polish   |
| `QS.EngineeringQualityFamily`      | reliability, availability, security, maintainability, evolvability, usability, and related engineering families                                |             `Bundle` | `symbolic-local` or `hybrid`     | function or capability statements, preconceptual fit                          |
| `QS.UseValue`                      | usefulness of a candidate under a declared goal or CG-frame; the “Q” head in NQD or QD by default                  |          `Objective` | `symbolic-local` or `hybrid`     | engineering quality family, explanatory merit                              |
| `QS.ControlAdequacy`               | adequacy of a policy, model, or controller in a closed action loop                                                |             `Bundle` | `hybrid`                         | bare model “quality”, felt fit                                             |

**Default-form note.**
`QS.EngineeringQualityFamily` and `QS.ControlAdequacy` default to `Bundle`.
A declared local use under one effective ReferenceScheme MAY operationalize one explicit head as a `Characteristic`, but that is a declared operationalization, not a second default normal form.

**Normative interpretation rules.** Choose the family from the claim; a domain label alone does not determine its sense.

* In NQD, QD or selector use, the evaluative Q head defaults to `QS.UseValue` unless another sense is explicitly declared.
* Resolve an engineering quality claim to an explicit `U.Characteristic` with its CSLC Scale or a `Bundle` (§4.5).
* Description of experienced phenomenal character uses `QS.PhenomenalCharacter`; preconceptual fit or felt rightness uses `QS.PreconceptualFit`.
* A claim about distributed fit in a learned representation uses `QS.LatentFit`. For `QS.ControlAdequacy`, identify what the model helps the controller distinguish and what the policy can do with that distinction. Does it change a choice, including revision of a plan, in time to affect the controlled result ([C.43 §4.1.1](https://fpf.tools/C.43:4.1.1))? Two representations can lead to identical actions despite different assessments of fit. To compare control, establish the consequences for the closed loop over the required horizon. To attribute a change in control to the model, establish what changing the model would do under comparable policies and conditions, or obtain other grounds that distinguish its contribution (C.28, §5.2). The phrase “model quality” alone selects neither claim.
* Evaluation of an explanation's epistemic merit uses `QS.ExplanatoryMerit`. A different claim, such as readability of its presentation, retains its own subject and criteria.
* For architecture wording, distinguish the bearer first. Engineering quality of the system and fitness of its architecture description use different subjects and criteria; the latter uses `QS.ArchitecturalDescriptionFitness`. For each intended question trace the connections needed for an answer through the description and the rules for reading its views (C.30.AD §0). Could two arrangements fitting that account and the available evidence give different answers (§4.0a)? For a claim about actual performance, trace the events in scope to evidence of their outcomes. Could a failure also prevent an event from being recorded (§5.3a)?

#### C.16.Q:4.4 - Required slots for a conforming `qualityTermAscription`

A conforming `qualityTermAscription` SHALL make explicit:

1. **Bearer tuple.**
   Name the exact subject designator or tuple and its arity. A description, carrier, evaluator, or result claim cannot silently replace that bearer.

2. **`QualitySense`.**
   Name the intended quality-sense family; retain the evaluative criteria when the claim evaluates that subject.

3. **Effective ReferenceScheme.**
   State the effective reference scheme by value in the C.2.1:4.1.2 range `EpistemeInterpretationScheme`: supply the designation and interpretation rules with their semantic dependencies so every designator and local sense in the ascription is interpretable. The name of a context or representation language alone leaves those rules unspecified.

4. **Probe or model frame.**
   Name the exact domain-local exemplar pack, probe pack, test or criticism pack, Q-bundle definition, CG-frame, acceptance specification, control horizon, or other governed probe/model configuration.

5. **Comparison frame.**
   For a comparison of profiles under A.19.CPM, name the admitted profiles and the applicable comparator and comparison scope. If the claim needs such a comparison and an input is missing, say which conclusion is still open. For a domain comparison that uses a different operation, describe what was compared and on what grounds in the probe or model frame and in the claim. Use `comparisonFrameRef = none` whenever the claim uses no CPM comparison. When both operations are used, identify the grounds for each.

6. **Evaluator and viewpoint reference.**
   Identify any attributed assessor and the rule used. Name the rule in the probe or model frame and the assessing system in `evaluatorRef`. Give the independent `U.ViewpointRef` or `none`. A non-`none` viewpoint reference resolves to one exact viewpoint episteme under E.17.0.

7. **Normal form and result boundary.**
   State whether the ascription uses `SignalPack`, `Characteristic`, `Bundle`, or `Objective`. If separately performed assessment work produced a result claim, cite that exact C.2.1 episteme through `qualityResultClaimRef`; do not identify the work, result, bearer, or transitional record with one another.

8. **ClaimScope, selected slices, and time.**
   State one `U.ClaimScope` and its exact `U.ContextSlice` membership when the members matter. State `Γ_time` when omission changes meaning. `U.WorkScope` and `U.PublicationScope` remain with their own work or publication claims rather than substituting for this claim scope. Keep freshness, qualification, and evidence-decay windows with the evidence, capability, or currentness claims they qualify, instead of treating them as *quality*.

9. **Reference plane when relevant.**
   Name the plane when the same trigger phrase could concern the EntityOfConcern being described, its description, a carrier, or a publication face.

10. **Representation language and substrate when relevant.**
    When it matters to this use, identify the representation language of the selected expression of the quality-term ascription. If the use depends on reading a source expression or a separately obtained result claim, identify the language of that expression in its own right. Retain the effective interpretation rules of the ascription. A viewpoint-specific decoding convention or an embodied-kinesthetic, latent-distributed, symbolic-local or hybrid substrate may also matter. Name each when omission changes interpretation.

11. **Witnesses, evidence use, and empirical grounding when relied on.**
    Name the witnesses relied on for this use. If an evidence-provenance path is relied on, use A.10 for its descriptive account and cite each obtaining direct relation under the pattern that defines it. When empirical grounding is at issue, independently cite an obtaining `EpistemeEmpiricalGroundingRelation`, or state `none` if no such reference is supplied. Say when the relation itself remains unestablished. A witness or record alone does not create that relation.

12. **Cross-local and endpoint boundaries.**
    Cite an exact F.9 Bridge occurrence and bounded-use claim only when they independently exist. Cite a Card only when that optional package exists, and cite an F.9.1 stance note only when its `EntityOfConcern` is that claim. State the endpoint pattern or endpoint source relation, the admissible use, and necessary applicability or stop conditions. Add an explanatory non-admissible-use guard only under F.19:4's independent-ground, plausible-reader, contribution, and smallest-clear-correction test.

#### C.16.Q:4.5 - Normal-form discipline

A `QualitySense` SHALL declare one admissible **default** normal form and MAY declare additional admissible normal forms explicitly.

The normal forms in this section express the recovered quality sense. They are not publication forms by themselves. Publication face, publication form, publication unit, carrier, rendering, export, and front-end questions remain with `E.17`, `E.8`, or the applicable endpoint-publication pattern.

**QNF-1 - `SignalPack`.**
Use for `QS.PhenomenalCharacter`, `QS.PreconceptualFit`, and many cases of `QS.LatentFit`.

A conforming `SignalPack` contains:

* exemplar or contrast set or probe set,
* articulation notes,
* the source episode and the signal, report or carrier that preserves it. For a claim about someone’s felt experience, distinguish the experiencer from anyone who reported or assessed it. A recorded model signal can be available before anyone examines it.
* optional ordinal or thresholded summaries,
* the signal use it supports and the additional declaration needed before treating a proxy as a `Characteristic`.

**QNF-2 - `Characteristic`.**
Use only when the sense is one measurable characteristic on one declared scale.
This uses **A.17, A.18, and C.16** and inherits full scale legality.

**QNF-3 - `Bundle`.**
Use when the sense is composite.
Typical for `QS.ExplanatoryMerit`, many engineering quality families, and `QS.ControlAdequacy`.

A conforming bundle contains:

* member heads,
* whether each head is Characteristic, status, mechanism, scope, or test,
* aggregation policy if any,
* prohibition on hidden scalarisation.

**Engineering note.**
For a composite engineering claim, which contributors must hold together for the same occurrence, configuration or interval? Keep **Measures[CHR]**, **ClaimScope and WorkScope**, **Mechanisms and Status** distinct. Where the claim depends on several such contributions, state their required connection in a **`Q-Bundle`** (C.25 §4.1). Ordinary prose can do this.
`Q-Bundle` is a **C.25-governed bundle endpoint** rather than a fifth normal form beside `SignalPack | Characteristic | Bundle | Objective`.
Do not use a free-floating bundle with hidden metric semantics.

**QNF-4 - `Objective`.**
Use for `QS.UseValue` in selection, generation, or search contexts.

A conforming objective contains:

* CG-frame or objective endpoint source reference,
* admissible comparators,
* acceptance or selector policy,
* reference plane and window,
* relation to novelty, diversity, and constraints.

#### C.16.Q:4.6 - Functional vs quality-family discipline

C.16.Q SHALL prevent the collapse of **function or capability** claims into **quality-family** claims.

* A statement about **what a system does** uses `A.6.F` first when function-like wording hides the FPF kind, relation, or claim, then applies the pattern for the recovered capability, Method, Work, system-role kind or assignment, `A.6.M` module-interface, architecture, mathematical, evidence, assurance, gate, decision, or release claim.
* Choose the sense of **how well** by the bearer and the evaluation. Maintaining the controlled quantity under a stated class of disturbances over a given horizon uses `QS.ControlAdequacy`. Evaluating a system's maintainability under stated service conditions uses `QS.EngineeringQualityFamily`.
* “Quality characteristic” and “functional characteristic” SHALL NOT be used as interchangeable labels.
* Does an engineering term such as `availability` name a quality family here? A word ending in `-ility` can also concern what a system can do (`A.2.2`) or when a rule applies (`A.2.6`).
  Resolve a quality-family claim to one explicit `U.Characteristic` or `Bundle` (§4.5).
* Cross-references are allowed; category collapse is not.

#### C.16.Q:4.7 - Local repair stances and cross-local Bridge discipline

Within one exact `<ReferenceScheme, LocalSenseClaim>` interpretation basis, lexical restoration may choose a local sense or rename without asserting an F.9 Bridge. When a use depends on semantic correspondence between two quality senses with different interpretation bases, resolve both exact F.17 `SchemeSenseCell` values and test the direct F.9 Bridge predicate. Source-local description or separate citation of the two senses needs no such correspondence. Scheme difference, shared spelling, an analogy, a loss note, or a quality record establishes no Bridge.

If the Bridge obtains, cite its exact occurrence and state any proposed comparison, substitution, operationalization, or projection as a separate F.9 bounded-use claim. That claim names the direction, rule, tolerated loss, polarity, and effective ReferenceScheme. Apply A.10 or B.3 only for the reliance branch involved in the proposed use. A Bridge Card remains optional reusable packaging.

Add an F.9.1 stance note only when a short interpretive cue helps a reader understand that exact bounded-use claim. The note is a separate C.2.1 episteme whose `EntityOfConcern` is the claim. Its optional label may be, for example:

* **`localRename`** — read this use as near-renaming within its declared local boundary; do not infer cross-local identity.
* **`operationalizes`** — read the receiving expression as a procedural or measurable aid for this use; do not infer work, implementation, permission, or suitability beyond the cited claim.
* **`partialAnalogy`** — read the stated correspondence as partial; do not infer substitution.
* **`projection`** — read this use as a deliberate reduction of the source reading; the F.9 claim still carries its rule and tolerated loss.
* **`nonEquivalent`** — treat this as a warning against equivalence and silent substitution; the label alone asserts neither `Disjoint`, negative polarity, nor an evidence score.

These tokens are optional reading labels inside a stance note. They are not Bridge kinds, direct relations, result claims, or substitutes for the Bridge, bounded-use claim, evidence, or loss account.

**Which distinctions must survive a change of use?**

* `QS.PreconceptualFit` and `QS.LatentFit` are usually only candidates for partial correspondence. If the proposed use depends on correspondence between their exact cross-local F.17 cells, test an F.9 kind such as `Partial-overlap`; an optional `partialAnalogy` note may help read the resulting bounded-use claim but cannot establish identity.
* A progression from `QS.PreconceptualFit` to `QS.PhenomenalCharacter` needs its exact direct relation or bounded-use account; shared articulation history does not make the senses identical.
* A felt cue can prompt a choice of engineering measure without asserting that the measure represents that cue. Locate the occasion in the participant’s account or other available records. If what they noticed still matters and remains unclear, invite them to recall where they noticed a difference (B.5.EA). Follow the work through that point. What must the user be able to do there? Identify an observable change that would show whether they can do it. If the observation is meant to indicate the experience itself, what evidence connects the two? Compare it with the participant’s own reports where available. Where could they diverge? If the claim proposes a cross-local operationalization or projection, establish its Bridge, bounded-use rule and tolerated loss separately from the measurement result. Add a stance note only if it improves the reading.
* An engineering measure can be selected as an objective under a declared CG-frame. That use does not identify the whole engineering family with selector value. When it depends on a cross-local correspondence, state the F.9 use and any demonstrated loss; selecting an objective alone establishes no loss.
* An obtaining F.9 Bridge between `QS.ExplanatoryMerit` and `QS.UseValue` does not by itself establish identity. An F.9.1 `nonEquivalent` note may help read an existing bounded-use claim but cannot replace the Bridge finding or claim polarity.
* Pirsig-style **dynamic quality** may locally cue `QS.PreconceptualFit` or sometimes `QS.LatentFit`. Within one exact interpretation basis this may be a local rename; a proposed correspondence across bases needs exact F.17 cells and F.9 treatment. A source-local account can retain its own meaning. The label alone supplies neither identity nor empirical grounding.
* Pirsig-style **static quality** usually cues a `Characteristic` or `Bundle` publication under another declared sense; it is not identical with dynamic quality.
* `QS.ArchitecturalDescriptionFitness` and `QS.EngineeringQualityFamily` have different bearer lanes. Any cross-local correspondence must keep the exact description-side and system-side cells, Bridge occurrence, bounded-use claim, and losses separate and must name which description-fitness heads, if any, are proposed to proxy which system-side characteristics.

#### C.16.Q:4.8 - Change lexicon

Changes to a transitional ascription SHALL preserve the distinctions in this change lexicon. Ordinary wording is sufficient when it makes the changed value or reference clear; the tokens below can support a reusable record:

* **`declareQualityTermAscription(...)`** — create a new explicit quality-ascription record.
* **`withdrawQualityTermAscription(...)`** — retire a prior record.
* **`retargetBearer(...)`** — retarget the bearer ref or tuple while keeping the repair-form schema.
* **`reviseSense(...)`** — change the value in the `qualitySense` slot.
* **`reArticulate(...)`** — change `articulationMode` while preserving the sense family.
* **`reProxy(...)`** — change proxy, probe, or operationalization details.
* **`reBundle(...)`** — change bundle members or aggregation policy.
* **`reScale(...)`** — change characteristic scale or scale type.
* **`reProbeOrModelFrame(...)`** — change the exact domain-local probe or model frame.
* **`reComparisonFrame(...)`** — change the independently governed A.19.CPM comparison configuration.
* **`retargetEvaluator(...)`** — change the system to which an assessment is attributed. Give any change in assessment policy in its probe or model frame. The viewpoint can remain the same.
* **`retargetViewpointRef(...)`** — retarget the governed `U.ViewpointRef`; resolution yields another exact viewpoint episteme only when the new reference resolves.
* **`reReferenceScheme(...)`** — change the effective ReferenceScheme explicitly; because that changes interpretation, re-check C.2.1 identity for any published claim episteme.
* **`rescopeClaim(...)`** — change `U.ClaimScope` or its exact `U.ContextSlice` members.
* **`retime(...)`** — change `Γ_time`.
* **`refreshWitnessRefs(...)`** — refresh witness bindings without silently changing an evidence-provenance path or grounding relation.
* **`replaceEvidenceProvenancePath(...)`** — replace the cited A.10 path of exact direct relations; replacing the path does not by itself constitute a quality result.
* **`replaceEmpiricalGroundingRelationRef(...)`** — cite another independently obtaining C.2.1 grounding occurrence; a record edit cannot make it obtain.
* **`retargetBridgeOccurrenceRef(...)`** — retarget an exact F.9 occurrence ref; it does not retarget a bounded-use claim, optional Bridge Card, or optional stance note by implication.
* **`exitQualityAscription(...)`** — end use of the quality-ascription form and continue with the pattern for the recovered non-quality claim; never silently retype the old record.

A silent **sense rewrite** is a breaking semantic change.
If the record no longer expresses a quality ascription, close it with `exitQualityAscription(...)` and publish the recovered claim in the form needed for its use.

**A.6.P rewrite note.**
`retargetBearer(...)` is the family-specific form of `retargetParticipant(BearerSlot, …)`. It, `retargetEvaluator(...)`, `retargetViewpointRef(...)`, and `retargetBridgeOccurrenceRef(...)` are reference-retargeting moves and SHALL preserve the A.6.5 distinction between a reference and the object it resolves. `reviseSense(...)`, `reArticulate(...)`, `reProxy(...)`, `reBundle(...)`, `reScale(...)`, `reProbeOrModelFrame(...)`, and `reComparisonFrame(...)` refine `reviseByValue(...)`. `reReferenceScheme(...)` and `rescopeClaim(...)` change interpretation-bearing values and require an identity check for any published C.2.1 episteme. Witness, evidence-path, result-claim, grounding-relation, Bridge, bounded-use-claim, Card, and stance-note refs change independently; no edit silently rewrites another.

#### C.16.Q:4.8a - A.6.B boundary classification template for quality-term repair

When a repaired quality statement carries a boundary claim, preserve its A.6.B classification. A local sentence with one recoverable logical job needs no separate Claim Register or publication form. For a reusable boundary account, distinguish:

* **L** — `qualityTermAscription` repair-form skeleton, `QualitySense` semantics, normal-form admissibility, cross-local routing, and the rule that any F.9.1 stance note remains a separate optional episteme about an already constituted bounded-use claim;
* **A** — admissibility conditions for using the ascription in selector, gating, and publication lanes (required qualifiers, witnesses, thresholds, qualification windows);
* **D** — publication requirements (lexical firewall, mandatory rewrites, publication duties);
* **E** — carrier-anchored evidence and work effects (measurements, traces, critique sheets, probe packs, selector logs).

Where this family is published as a reusable boundary publication, stable `L-Q*`, `A-Q*`, `D-Q*`, and `E-Q*` claim ids SHOULD be published (or the reused L/A/D/E-classified claim set should be cited by location), and paraphrase drift across quadrants SHALL be avoided.
Do not let the bare word *quality* carry L/A/D/E claim by itself.

#### C.16.Q:4.9 - Lexical guardrails

In **Tech and normative prose**:

* before relying on a quality claim you MUST resolve any ambiguity that affects that use. While it remains open, retain an early cue if that is all you have. Use an explicit `QualitySense` for each transitional ascription (§§4.0a–4.1);
* **high-quality, low-quality, quality metric, quality score, quality requirement, model quality, architecture quality, and solution quality** cue inspection of the intended claim;
* **quality characteristic** MAY appear only as:

  * a source-local term whose cited standard or tradition supplies its meaning, with F.9 used only for a needed semantic correspondence, or
  * a family label immediately resolved to one explicit `U.Characteristic` or `Bundle` under §4.5.
* a claim using **quality requirement or quality requirements** SHALL identify what is being judged and how the judgement is made. A named Characteristic, Q-Bundle head or objective can supply the evaluated content. Distinguish a proposed target and its grounds in use from a limit imposed by a rule or agreement. For a claim about acceptance, identify the applicable criterion. To say it was met or missed, give the grounds for that finding.
* **architecture quality or architectural quality** MUST NOT appear without an explicit bearer lane (`EntityOfConcern being described`, `description` or another `episteme`, publication face, or carrier when the carrier itself is described or evaluated) and, when omission changes meaning, an explicit `referencePlane`;
* when **quality** denotes a QD or NQD selector's Q head, use **`QS.UseValue`** by default. For wording about the reliability of a recorded input, recover what the recording procedure established;
* preconceptual uses MUST NOT be presented as if they were already Characteristics;
* latent and distributed fit MUST NOT be presented as if it were automatically explanatory merit;
* if the occurrence is primarily **action-invitation** talk, the text MUST NOT assign a `QualitySense`; use the recovered subject rule directly, or `A.6.A` while the action meaning remains unclear, with source-tradition `affordance` wording retaining its cited meaning when used;
* scope words (*applicability*, *envelope*, *generality*, *validity*) MUST NOT be used as hidden substitutes for `U.ClaimScope`, `U.WorkScope`, `U.PublicationScope`, or another exact governed scope;
* quoted metalinguistic uses of the token *quality* are allowed, but SHALL be marked as **token-under-discussion**, not as a boundary-bearing term.

#### C.16.Q:4.10 - Progressive elaboration

A transitional ascription can be elaborated as its interpretation becomes clearer. Changed grounds can also require revising or withdrawing earlier content; elaboration is not necessarily monotone:

1. Select a **`QualitySense`** and retain rival candidates while the intended sense remains unresolved.
2. Name the exact bearer, effective ReferenceScheme, `U.ClaimScope`, and any meaning-changing `Γ_time`, reference plane, language of the selected expression, or substrate.
3. Identify the rule or model frame for the assessment. Give a separate A.19.CPM frame for a comparison of admitted profiles under a declared comparator, or `none` otherwise. Name the assessing system when the claim identifies one, and the `U.ViewpointRef` independently.
4. Choose an admissible **normal form** and identify any separately constituted quality-result claim.
5. Add exemplars, probes, characteristic heads, bundle members, objective pins, witness refs, and exact A.10 evidence-provenance paths as needed. Cite empirical grounding only through an independently obtaining relation.
6. If the use depends on cross-local correspondence, resolve exact F.17 cells, the obtaining F.9 Bridge, and the separate bounded-use claim. Add a Card only as optional packaging and an F.9.1 stance note only as optional reader help about that claim.
7. Preserve any boundary claim and its material dependencies under A.6.B; add stable hooks only when the receiving use needs them.
8. Never move between sense families, frames, schemes, scopes, result claims, or neighboring relations silently.

