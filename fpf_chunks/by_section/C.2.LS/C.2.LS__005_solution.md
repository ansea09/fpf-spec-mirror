---
chunk_kind: "child"
pattern_id: "C.2.LS"
pattern_title: "Language-State Facet Profile: Publish Readings and Use Conditions Together"
section_id: "C.2.LS:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.2.LS/C.2.LS__005_solution.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.2.LS — Language-State Facet Profile: Publish Readings and Use Conditions Together"
  - "C.2.LS:4 — Solution"
line_start: 60922
line_end: 60963
dependencies:
  - "A.16"
  - "A.16.0"
  - "A.16.1"
  - "A.16.2"
  - "A.18"
  - "A.19"
  - "B.4.1"
  - "B.5.2.0"
  - "C.2.1"
  - "C.2.2a"
  - "C.2.3"
  - "C.2.4"
  - "C.2.4-C.2.7"
  - "C.2.5"
  - "C.2.6"
  - "C.2.7"
  - "E.18"
  - "E.24.PUB"
  - "F.9"
  - "F.9.1"
keywords:
  - "articulation"
  - "closure"
  - "facet profile"
  - "local thresholds"
  - "representation factors"
  - "source and use claims"
---

### C.2.LS:4 - Solution
For one episteme edition use C.2.2a §§0, 4.2–4.5 to obtain the readings and thresholds. Keep each Characteristic’s meaning, Scale, value, scope and grounds. Preserve the predicate, participants and grounds of separate source or use claims. Use a declared chart when you need a position in it. The following optional fields can point to existing results.

- `formalityRef` -> the expression-property assessment governed by `C.2.3`, including its selected basis and any justified local ordered summary
- `articulationExplicitnessRef` -> the articulation reading governed by `C.2.4`
- `languageStateClosureDegreeRef` -> the closure reading governed by `C.2.5`
- `languageStateAnchoringModeRef` -> the source, evidence, access or action-condition claims selected under `C.2.6`; cite their account or an explicitly defined local summary with its criterion
- `languageStateRepresentationFactorBundleRef` -> the selected representation-factor readings governed by `C.2.7`
- `thresholdRefs?` -> context-local threshold declarations over the named facets
- `routeNotes?` -> informative notes that help interpret routing or reopening decisions

A formality or representation profile may refer to several Characteristics. In an A.19 space give each its own slot. A reference supplies no Coordinate. For a local summary of a C.2.6 account apply C.2.2a §4.3. Use A.18/A.19 for Characteristics, A.16 for moves and E.18 for an independently selected TransformationFlowStructure.

#### C.2.LS:4.0a - Kind and profile-bundle boundary

The optional `LanguageStateFacetProfile` expresses an assessment under C.2.1. Its EntityOfConcern is the episteme edition assessed. E.24.PUB governs publication. No further individual or U-kind is needed.

**What can we reuse?** The selection identifies Characteristics and Scales, their chart slots where needed, and any separate C.2.6 questions. Many assessments can use it. The filled assessment states readings and relations about one edition in scope. A change to those claims changes its content even when all definition references stay the same.

For a new decision recover the applicable edition, scope, meanings, chart basis, readings, relied-on grounds and conditions, directly or by reference. Changing the predicate calls for a new evaluation (A.19 §5.1.8). The readings can stay the same. Rearranging the same account in a table can preserve both claims and predicate.

**Choose direct readings or a shared profile.**

Use direct readings when they suffice. To interpret several together, show which expression or component each concerns. State which facts each condition uses and whether it holds, fails or remains unresolved. A shared profile saves reassembly. It adds no warrant.

#### C.2.LS:4.1 - Contribution boundary
Use the definitions of F, AE, CD and representation factors in §4’s cited patterns. Keep C.2.6 relations separate. The profile supplies no universal rank, reopening or backoff rule, endpoint class or Bridge kind.

#### C.2.LS:4.2 - Threshold publication discipline
When the receiving use relies on a threshold, make its condition and input readings recoverable from the profile or an applicable cited source. Do not describe hidden sub-levels of `F` when the issue is articulation, closure, a source or use condition, or the representation-factor bundle. Test a required relation under its direct predicate. An A.19 `CharacteristicSpacePredicate` retains its declared space, Characteristic and Scale bindings, domain and test under A.19:5.1.8; only declared Characteristic readings supply its slot values.

#### C.2.LS:4.2.a - Local profile-reading witness
Starting with the profile and the applicable sources available to the reviewer, identify the assessed edition, scope, facet selection, readings, any chart and relied-on source or use claims. For each use trace the threshold and its inputs to those materials, including the dependencies needed to apply it (§4.3). Link informative notes and overlays to the explicit facets. Apply the governing test to each claimed move, Bridge, gate state or downstream result.

#### C.2.LS:4.3 - Composite readings
Begin with the judgement hidden in the description. Could someone recover the question and every proposed answer yet still have no grounds for choosing among them? Compare what the expression distinguishes with what the evidence excludes. For a diagnosis, derive what you could observe under each explanation. Rule out an explanation when no prediction it permits fits the observations at the available precision. A clearer question may leave the same explanations open. New evidence can settle the choice without changing the original message. Assess the revised account separately. If the judgement depends on how the signal was encoded, examine that encoding at its source. The symbols a reader sees can be produced from different internal codes.

**Can we use an earlier report under a changed rule?** Which inputs does the new rule use? Which of them can you recover from the old report and other sources? Hold the report and the recipient’s other information fixed. Vary the inputs they leave open within the applicable rules. Check whether the verdict or its required justification could change. If an action is due, try each permitted one and strike it out if a compatible case defeats it ([C.2.2a §4.10](https://fpf.tools/C.2.2a:4.10)). If the grounds or verdict can change, or no action remains, look for the missing distinction at its source. If the old rule also determined which cases were recorded, apply the comparison to the omitted cases too. Even a complete account of each selected case can leave it impossible to identify newly eligible ones. Use the [changes under consideration](https://fpf.tools/C.40:4.2.10) to derive what to capture before selection. Who can change what is captured there ([C.40 §4.2](https://fpf.tools/C.40:4.2))? See §13.1 for a change that divides the reported cases and another that admits previously omitted ones.

#### C.2.LS:4.4 - Corridor map note
For a map of the related language-state patterns, see `C.2.2a:15`.

