---
chunk_kind: "child"
pattern_id: "E.4.PFR"
pattern_title: "Pattern-Framework Relation and Edition Discipline"
section_id: "E.4.PFR:3"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/E.4.PFR/E.4.PFR__005_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "E.4.PFR — Pattern-Framework Relation and Edition Discipline"
  - "E.4.PFR:3 — Solution"
line_start: 121125
line_end: 121360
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

### E.4.PFR:3 - Solution

Select the lightest form that answers the receiver’s question or supports the next action. Use §3.1 to establish the assertion, §3.5 to identify a premise or criterion actually used, and §3.6 for the specified questions about possible bases.

#### E.4.PFR:3.1 - Lane 1: ordinary subject assertion

Name the subject or claim, identify the relation function and the ClaimGraph that defines or constrains it, and state the assertion’s polarity and the current facts or constituting history.

A pattern identifier, heading, field, file or other carrier may help locate that ClaimGraph. None of these determines who can change the rule.

**When two passages seem to define the same relation**, compare the participants, what makes the relation hold, what counts as the same occurrence and the use at issue. What does each passage settle? Distinguish a description from what it describes, a record format from the claim it carries, and the choice of a method from the result of applying it. For a specialization, identify the inherited rule and the narrower conditions. Follow a quotation to its source.

If both still appear to set the rule for this use, suppose the passages diverge (E.9 §4.1). Under each proposal, which passage would guide a correction to the other? Where could a change to the rule originate? When would it take effect and which cases would a maintainer have to reconsider? If the two claims about what determines the rule cannot both hold, resolve that conflict in the architecture decision. Today's answers can agree while that dispute remains open. Defer only the change that depends on its resolution. If the rules themselves could require incompatible answers in an application, use A.7.2 §4.1.

Use Lane 3 (§3.5) for a claim about actual use of a formal premise or selection of a criterion. A request to establish which bases could suffice (§3.6) can stand on its own. When neither question arises, stop after the subject assertion unless a maintenance task needs a record (§3.2).

Create no PFR row, actual-use predicate assertion, candidate universe, basis analysis, scope/time placeholder, edition pin, witness wrapper, evidence or assurance result, accepted-use record, or relation occurrence merely to make the sentence look complete.

#### E.4.PFR:3.2 - Lane 2: optional relation-specific maintenance row

Choose the smallest stable form the named receiver consumes.

Use `PatternFrameworkRelationRecord` when a cross-relation comparison or maintenance index needs common endpoint, relation-function and use fields.

Use `FrameworkEditionDependencyRecord` when an edition-impact or refresh receiver needs the relied-on content, dependency reason, direction, and refresh fields.

Choose one by default. Either form faithfully represents an already identified assertion and creates no relation.

Choose each view for the task that consumes it. One practitioner may need both views, or different practitioners may need one each. Both cite the same `subjectAssertionRef` and derive their overlapping values from it. Use `genericRelationRecordRef` when the consumer needs to follow the dependency record to the generic row.

Rebuild both views when the assertion changes. Never maintain duplicate facts independently.

```text
PatternFrameworkRelationRecord@Context:
  relationId
  sourceRef
  targetRef
  relationFunction
  governedUse
  subjectAssertionRef?
  relationFunctionClaimRef?
  dependencyOrEditionEffect?
  preservationOrAdmissionRef?
  blockedStrongerReading?
  sourceReturnCondition?
  refreshOrSupersessionCondition?
```

`relationFunctionClaimRef`, when present, resolves the defining or constraining ClaimGraph used by the subject assertion. It is not an owner field, pattern-authority assertion, provenance claim, or actual-use predicate.

`subjectAssertionRef` is present only when the receiver needs stable reference to the C.2.1 assertion that the row represents.

Source and target remain the endpoints for this relation function. Row order creates no direction.

Dependency, specialization, publication, source reuse, quality, access, preservation, admission, and refresh retain their existing semantics. A PFR row translates none into derivation, evaluation, evidence, assurance, permission, authority, Work, or relation occurrence.

Use these companion forms only for their named maintenance receivers:

```text
FrameworkEditionDependencyRecord@Context:
  subjectAssertionRef
  dependencyPredicateClaimRef
  directionConstraintClaimRef
  genericRelationRecordRef?
  dependentEditionRef
  reliedOnEditionRef
  reliedOnContentRefs
  namedUse
  dependencyDirection
  dependencyReason
  refreshConditionRefs
  compatibilityClaimRefs?

FrameworkPackageManifest@Context:
  frameworkEditionRef
  selectedPatternSetResultRef
  relationRecordRefs
  dependencyAndEditionRecordRefs
  editionStatus
  deprecationOrSupersessionRefs?
  sourcePackRefs
  qualityEvidenceRefs
  refreshPlanOrCurrentnessRefs
  firstEntryCarrierRefs
  blockedRuntimeOrBuildReading?
```

`blockedStrongerReading` and `blockedRuntimeOrBuildReading` are optional. Include a rejected reading only when it passes F.19:4.4's independent-ground, plausible-reader and contribution test, and state the smallest clear correction. Leave the field absent when no such correction is needed. A tabular consumer may keep an empty column.

The dependency record mirrors one already stated direct dependency and cites that assertion through `subjectAssertionRef`. It names one dependent edition, one relied-on edition, the exact content from that relied-on edition, the named use, direction, reason, and refresh conditions as one unit.

If one edition has several direct dependencies, write one record per dependency, distinguishing uses and relied-on content for the same edition pair or use a keyed collection of those records. Never pair parallel edition and content lists or read them as a cross-product. A useful aggregate is only a projection over those direct records, not a second maintained truth.

The record contains no compatibility boundary. `compatibilityClaimRefs`, when present, points only to a separately stated pairwise compatibility claim because a named maintenance receiver needs that connection. The reference does not create or complete the compatibility claim.

Populate `genericRelationRecordRef` when a receiving task requires a link from the dependency record to the generic row. When both views exist, derive their overlapping values from `subjectAssertionRef` and refresh them together.

Deprecation and supersession likewise remain separate assertions. A package manifest may index them when its named maintenance use needs those refs.

The manifest is a package-like index for a domain principle framework or local practice framework when authors need one. It indexes whichever generic relation rows or dependency-specific records its named operation consumes. Either list may be empty, and one indexed form never requires its duplicate. When the operation needs both linked views, the manifest may index both without making either a second semantic source.

The form of FPF uses E.4.FPF and its `FPFEditionRebuildabilityRecord`. A manifest entry, relation row, identifier, citation, or file path creates neither the referenced object nor any relation.

#### E.4.PFR:3.3 - Relation functions keep their own semantics

| Relation function | Admissible use | Exact defining or constraining locus |
| --- | --- | --- |
| Pattern-use recommendation | Recommends or sequences a candidate pattern use for a concern. Actual application remains separate. | `E.11.PUR` |
| Specialization | Narrows parent content through exact inherited content plus child delta and stated use boundary. | parent content and `E.8` |
| Framework-architecture answer: initial pattern-relation choices | Asserts each direct relation among selected initial patterns whose truth changes the selected architecture answer or its stated consequences, using the predicate that defines that relation. In the `E.9` DRR, state which relations were selected and why. Add a PFR row only when a named maintenance use needs a stable representation. | the pattern that defines or constrains each asserted relation, `E.9` for the selected answer, and `E.4.PFAD` for its framework-specific profile |
| Publication relation | Makes selected content available through a publication occurrence, form, unit, view, carrier, readme, preface, card, or table of contents. | `E.11`, `E.17`, `E.24.PUB` |
| Access relation | Describes bounded access to selected framework content or guidance through a skill pack, MCP-backed service, retrieval route, or assistant integration. | `E.24.PUB` for the exact availability claim, `E.11` for entry and `E.17` for what the presentation carries. Use `C.35`, `A.15`, `A.10`, `B.3`, `E.9`, or `G.11` only when their distinct output is current |
| Framework edition dependency | States that one dependent edition's content or result for a named use requires exact content from one relied-on edition. Removing that content or changing it in a way relevant to the use would invalidate the dependent content/result or require that use to be reopened. The dependency assertion makes no compatibility claim. | E.4.PFR:3.4 for the defining predicate, `E.5.3` only for allowed direction and Core acyclicity, and `G.11` only for currentness and refresh |
| Framework edition compatibility | States whether the two editions in the pair support a named overlapping use across a stated difference or interface, with its impact and reopen condition. If the basis is insufficient, make no positive compatibility claim. | C.2.1 assertion identity and E.4.PFR:3.4 |
| Preservation relation | States which parts, relations and constraints in the source the reader can recover from the carrier, edition, profile or projection, and which conclusions that match warrants in each direction for the licensed use. If a step requires approval, can the reader still tell whose approval it requires? | `C.34`, with `C.33` for local carrier loss |
| Generated-result architecture-use admission | States whether an exact generated or discovered result may enter the intended architecture use, with its truthful kind, the organization concerned and the status of the actual or proposed claim, including any unresolved basis, next-use condition, and limit and return. | `C.35` |
| Quality framing, evaluation, or improvement | Frames a question, evaluates FPF/DPF/pattern adequacy, or records repeated improvement. | `E.22`, `E.2.DA`, `E.4.DPF.DA`, `E.21`, `E.23` as selected for the object being framed, evaluated or improved |
| Selected-set result declaration | States the selector-facing result kind, exact scope, selection or inclusion conditions, members, ordering, named use when required, and basis pins. It establishes no availability occurrence. | Use `G.5` for this declaration. If publication is separately current, use `E.17` for a source-backed face and return to source and `E.24.PUB` for the publication occurrence and audience availability. |
| Source or decision reuse | Uses an exact source line, SoTA pack, DRR, selected answer, accepted decision, or evidence/source claim by value for a bounded use. | the exact source contribution and its bounded use; `G.2` when that contribution comes from a SoTA pack; `E.9` for the DRR and selected answer; the exact separate acceptance decision plus its authority relation or local rule for accepted-decision reuse; `A.10` only for an evidence-use claim |
| Direct subject relation | States one exact relation or classification under its defining predicate and current case facts. | the exact subject pattern and C.2.1 assertion identity |

The direct assertions, not a PFAD or PFR row, state the architecture-bearing relation facts. The `E.9` DRR records their selection and rationale. `E.4.PFAD` adds no relation or second decision result.

An optional PFR row may point to the assertion it represents for maintenance, but it neither creates that relation nor becomes a condition for accepting the answer.

There is no `Subject-pattern relation`.

When earlier prose says that one pattern contains the defining content for or governs a value, claim, boundary, relation, record form, or use, recover the subject assertion and identify its relation function. Preserve genuine non-pattern ownership, legal or institutional authority, source attribution, evidence, and other direct relations.

#### E.4.PFR:3.4 - Edition and package discipline

A local practice framework may depend directly on a domain framework, on Core claims in an FPF edition, or on both. A domain framework may depend on Core claims. Identify each supplier for the work that actually uses it.

Identify that FPF edition and its required Core claims separately, as E.4 specifies. E.4.FPF governs the FPF edition.

Core does not depend on domain or local frameworks. Incorporate an accepted transdisciplinary contribution through a deliberate Core amendment whose content no longer depends on those frameworks.

Framework-edition dependency obtains for one dependent edition, one relied-on edition, exact content in the relied-on edition, and one named use only when the dependent edition's current content or result for that use requires the relied-on content. Removing it or changing it in a way relevant to the use would invalidate the dependent content/result or require that use to be reopened.

Name the decision, calculation or other use that requires the supplying claim. In a chain of editions, trace the particular content through each use. If an intermediate edition uses the changed rule only for a different operation, the chain alone gives no reason to revise the final user's operation. If the intermediate result needed by that user relies on the rule, check whether the result still serves that use. Honor any separate commitment to check a new edition when adopting it.

Several grounds may support the same decision. Establish which grounds must hold together and which can each support the decision on their own. If either of two accepted routes suffices, losing one leaves the result available through the other. Losing both reopens it. If the user has to justify the decision again, what could they tell in time about which route survived? If they cannot tell, can they still justify the decision by covering both cases? Trace any premise they share. When planning a revision, take each way the decision can still be justified and ask what the proposed changes would take away from it. If the changes together remove a required ground from every way, look for a further basis or reopen the decision. Find these ways from the reasoning itself. Neither of two interchangeable suppliers need appear as individually indispensable in the dependency records. A proposed substitute becomes a ground for the decision once it is qualified for this use and in effect. A separate promise of conformance to a named edition still requires checking that edition.

> `Domain@D` uses selected Core relation semantics in `FPF@C` as required constraints on framework review. Without those semantics, or after a relevant change to them, the affected review guidance cannot remain current without recheck. `Domain@D` therefore depends on `FPF@C` for that content and use. The edition labels are illustrative. An actual assertion identifies the claims used, as in §4.2.

E.5.3 tests the permitted direction and acyclicity of the identified imports. G.11 governs the edition pin, currentness and refresh condition. A permitted direction, joint publication or a shared use of two editions is insufficient to establish a dependency.

Compatibility answers whether the two editions in the pair can support an overlapping use despite a stated difference or interface. Trace the operation for which compatibility matters. Are the editions to be used together or is one to replace the other? In the latter case, try the same job with each, keeping the required result fixed. What does each supply, require or permit at their point of contact? Vary what the difference leaves open. For joint use, trace what each edition supplies to the operation that uses both. Check whether the meanings, timing and limits of use there allow the practitioner to use both contributions together. For replacement, compare what the practitioner can still do or justify with each edition. Can they obtain the intended result throughout the claimed range while keeping any agreements that apply? To refute a guarantee try a permitted case where they cannot. State the compatibility claim separately and only when current:

> `Domain@D` and `FPF@C` are compatible for framework review across relation-semantics interface I. Difference X changes no admitted review operation within boundary B; reopen when I, X, B, or either edition changes.

If that basis is insufficient, state the unresolved pair, overlap, or impact and make no positive compatibility claim. A dependency record may cite the independently stated compatibility claim only when a named maintenance consumer needs the link.

Both claims may obtain for the same pair. Neither is shorthand for the other. Deprecation and supersession are also separate claims and are indexed only when current.

Do not import binary compatibility, runtime import, build, module-call, API permission, or performed-work semantics. An edition label alone establishes no dependency, compatibility, deprecation, supersession, or refresh result.

Keep these neighboring objects distinct:

- a selected pattern-set result and its stable public identity when one is needed;
- a publication occurrence and an access carrier;
- a relation row, a dependency pin, and an edition status;
- a source-pack pin, a quality result, a refresh plan, and a first-entry carrier.

They are not members of one type. Listing an access means—for example, a skill package, MCP endpoint, API route, or assistant integration—records only the exact access claim that obtains. It creates no framework dependency, method order, tool permission, or authority.

Use G.5 for selector-facing set-result declaration, E.17 for a source-backed publication face and return to source, E.24.PUB for the publication occurrence and audience availability, G.11 for currentness, and C.33 or C.34 when a carrier is used as architecture or preservation evidence.

#### E.4.PFR:3.5 - Lane 3: exact actual rule-content use

Use `derivedUsingRuleContent(dependentContent, baseContent)` only when one identified derivation claim used the exact nonempty base subgraph as a formal premise under a declared inference rule or application to produce the exact dependent ClaimGraph.

Use `evaluatedAgainstRuleContent(dependentContent, baseContent)` only when one identified criterion-selection claim selected the exact base for one bounded evaluation claim concerning that dependent ClaimGraph.

`RuleContentBasisFindingDefinition@R7` declares both predicates. Definition, constraint, applicability, consultation, influence, source use, evidence, evaluation Work, result, sufficiency, assurance, reliance, permission, and publication are independent.

For a derivation, find the inference and the premises it used. For an evaluation, find which criterion was selected in the assessment or the record governing it (A.6.0 §4.6a). A different criterion may have given the same result. If the evidence leaves actual use open, say so. Each positive or negative actual-use assertion is an ordinary C.2.1 episteme. It names exact subject `S`, dependent graph `U`, base subgraph `B`, mode, exact derivation or evaluation-and-selection claim identity, bounded receiving use, effective scheme, and only independently current scope, time, interpretation, source, or witness qualifications.

A same-scheme use invents no Bridge. The serialized form is a representation, not a relation occurrence or new kind.

#### E.4.PFR:3.6 - Optional high-cost basis analysis

Open a basis analysis only for a named automated candidate comparison, reproducible cross-edition replay, same-subject conflict whose resolution can change the cell disposition, named receiver action, requested family or grounds, or bounded reliance/assurance receiver.

One analysis is one C.2.1 episteme identified by `<AnalysisClaimGraph, BasisAnalysisQuestion@QGroup, effective ReferenceScheme>`.

The question includes every independently current discriminator: `S`, `U`, derive/evaluate mode, bounded receiving use, the identities of the actual-use claims, the effective scheme, optional exact ClaimScope, and the exact temporal-policy branch. Include the receiving edition whenever changing it can change candidate applicability, cell disposition, receiver’s action, requested family or grounds.

The analysis ClaimGraph carries a finite candidate universe for the requested result. If you must find candidates, start with a rule that could yield the conclusion or a criterion that could decide the evaluation. Work back to its premises and look for those claims in the permitted sources. Try other applicable rules and combinations. When the task calls for all candidates, account also for sufficient extensions within the declared range (§4.5). Keep bases that matter individually or jointly to the disposition, action or requested family and its grounds. Check proposed exclusions together. It carries a closure claim only when the enumeration rule, source boundary, completeness evidence, qualification window, and exclusion argument are exact.

Each candidate is a finite nonempty set of semantic-base subgraphs used conjunctively. Each `CandidateEvaluation` keeps exactness, applicability, acceptance, witness, sufficiency and minimality independent, with supporting claim refs and a reconsideration condition for every unresolved or negative axis.

Establishment follows `RuleContentBasisFamilyAlgebra@R8` in A.6.0 §4.6b. Exactness, applicability and sufficiency are required. Acceptance and witness are required only by the receiving contract. The candidate is established when all required axes are true. Any false required axis defeats it even if another is unknown. If no required axis is false and at least one is unknown, establishment is unresolved.

Optional minimality is a separate answer and never filters a sufficient candidate. Duplicate graphs under one scheme collapse to one semantic atom while retaining source qualifications. Independently sufficient bases remain separate alternatives; jointly necessary bases remain one conjunctive alternative.

Derive-mode sufficiency requires derivation of the exact proposition under the named inference rules without undeclared premises. Evaluate-mode sufficiency requires the criteria and facts needed to obtain the bounded result under the named evaluation rule, including a negative result.

These candidate tests establish neither R7 actual-premise use nor actual criterion selection. A minimal-family request adds a separately qualified minimality answer.

Compatibility is pairwise, not a candidate property. Every overlapping established pair whose resolution can change the cell disposition or the required family, its use or the grounds for either receives an exact result naming both alternatives, overlap, supporting claims, and, when conflicting, incompatible consequences. Open the bounded E.9 question for a conflict and record the decision when made.

Candidate axes, pairs, conflicts, and receiving-edition distinctions enter the analysis only under that same effect test.

The temporal partition is maximal and non-overlapping under the selected policy and this candidate set. A no-time-dependence policy yields one atemporal cell. Changes to scope, temporal policy, candidate inclusion, or applicability reopen only the assertions and cells whose disposition, use, requested family or grounds can change.

**Where can the answer change?** For finitely many changes, mark the start and end of the period in question and every time a relevant condition, basis or rule takes effect, changes or expires. Examine each intervening period and the boundary instants themselves. An ending and a beginning at the same time can leave a gap or an overlap there. Join adjacent pieces wherever the same applicability, grounds and required answers hold throughout and the policy permits it. If a condition can vary within a piece, establish the result across that variation or refine the division. A reading at a single instant settles only what it represents.

Apply conflict precedence, then exactly one disposition in each cell:

| Disposition | Truth condition |
| --- | --- |
| `established-conflict` | The established family is nonempty and a required pair has established incompatible consequences. |
| `established-with-open-candidates` | The family is nonempty and no conflict is established. At least one of these conditions holds: the universe is open, a candidate establishment is unresolved, or a required pair is unresolved. |
| `established-compatible` | The family is nonempty, the universe is closed, every candidate establishment is settled, and all required pairs are compatible. |
| `open-no-established` | The family is empty, and either the universe is open or at least one candidate establishment is unresolved. |
| `closed-insufficient` | The family is empty, the universe is closed/nonempty, and every candidate decisively fails. |
| `missing-candidates` | The universe is closed/empty and a supported absent-needed-content claim names the exact needed content, subject/use, search boundary and reconsideration condition. |
| `closed-empty-unresolved-need` | The universe is closed/empty without that supported needed-content claim. |

An unknown axis on a defeated candidate does not make establishment unresolved. Unknown optional minimality does not open the family disposition.

The compatibility conclusion concerns the required pairs. A further claim that three or more conditions can hold in one realization needs grounds for the joint realization. With no required pair, all required pairs are compatible by vacuous truth. The closed-empty branches differ in the supported need claim, not in how many candidates were found.

The basis answer is non-permissive. A downstream A.10 bounded-reliance claim or B.3 assurance result cites the exact analysis edition or cell-answer subgraph and supplies the evidence, attempted use and disposition required by its own rule. Include currentness and any live rival when they change that use or conclusion.

Neither the bounded-reliance claim nor the assurance result grants permission, gate passage, decision, Work, actual use, publication, or authority. When a reverse consumer lookup is needed, derive it without inserting it into the upstream ClaimGraph.

#### E.4.PFR:3.7 - Bootstrap and stopping rule

A direct C.2.1 assertion always precedes optional PFR representation. The selected generic row or dependency-specific record cites the assertion and its exact defining or constraining ClaimGraph only when the named maintenance receiver needs that form.

Neither representation can provide circular evidence for its own semantics.

After each assertion, check whether the question is answered, including any separate inquiry under §§3.5–3.6. Stop once it is answered and no further form is needed for the named use. At a stop there is no pattern for the next question. When reconsideration is needed, state the condition or question and name a candidate pattern whose entry accepts it. Do not model the pattern as receiver or destination.

