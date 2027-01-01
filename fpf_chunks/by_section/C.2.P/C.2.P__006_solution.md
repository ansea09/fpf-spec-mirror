---
chunk_kind: "child"
pattern_id: "C.2.P"
pattern_title: "Clarify Episteme, Publication, and Source Wording (Epistemic Precision Restoration)"
section_id: "C.2.P:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.2.P/C.2.P__006_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.2.P — Clarify Episteme, Publication, and Source Wording (Epistemic Precision Restoration)"
  - "C.2.P:4 — Solution"
line_start: 59787
line_end: 60035
dependencies:
  - "A.10"
  - "A.15"
  - "A.15.4"
  - "A.20"
  - "A.21"
  - "A.6.3.CR"
  - "A.6.3.CSC"
  - "A.6.3.RT"
  - "A.6.A"
  - "A.6.F"
  - "A.6.P"
  - "A.6.P.WMR"
  - "A.7"
  - "B.3"
  - "C.11"
  - "C.16.P"
  - "C.16.Q"
  - "C.2.1"
  - "C.30.P"
  - "E.10"
  - "E.10.ARCH"
  - "E.12"
  - "E.17"
  - "E.17.0"
  - "E.17.AUD"
  - "E.17.EFP"
  - "E.17.ID.CR"
  - "E.19"
  - "E.2"
  - "E.24.PUB"
  - "E.6"
  - "E.7"
  - "E.8"
  - "E.9"
  - "F.18"
  - "F.19"
keywords:
---

### C.2.P:4 - Solution

Repair episteme-publication-heavy wording by epistemic precision restoration, not by dictionary replacement.

A successful rewrite satisfies these field-validity constraints:

1. the head kind and sentence function are recoverable under `E.10`;
2. a stable reusable name has an `F.18` naming result;
3. a relation, comparison, dependency, support, sameness, grounding, mapping, or endpoint claim has `A.6.P` relation precision, with use-boundary and project-side reliance questions split into their own fields;
4. a claim-bearing episteme has a recoverable `C.2.1` identity; dependent-kind membership, such as `U.View`, uses its defining pattern. A project-side object or relation keeps its own kind, applicable reference, and declared use;
5. publication, view, face, and carrier distinctions satisfy the applicable `E.17.0` view-conformance, `E.17`/MVPK publication-face, and `E.24.PUB` publication-occurrence, form, and carrier rules;
6. the repaired text satisfies `E.2` Pillars, especially `P-2 Didactic Primacy`, by preserving or restoring the action, judgement or explanation this reader needs. A recognition reason or a reference to a pattern can supply the part of that work it actually supports.

   When both Tech and Plain registers are current, the Plain or didactic line maps back to the recovered Tech kind, relation, or FPF pattern application under `E.10:6.2`.

   Ordinary Plain wording and intentional didactic metaphor stay light when they carry no FPF-governed use, but ontological, evidence, causal, assurance, bridge, gate, work, decision, or use-boundary claim in a more expressive Plain line must be recoverable through the repaired Tech fields.

   Across the accessible explanation keep the situation and first useful move recognizable (`E.2`, `P-2`, `E.12`). A worked passage can focus on a single difficulty.
7. the final phrase preserves the distinction without adding another claim;
8. unrecoverable meaning, kind, register mapping, or remaining reader use fails closed.



#### C.2.P:4.0a - Progressive recovery products

An ordinary application ends with the repaired sentence. Add a reason or non-use boundary only when it changes interpretation or action; no record is required.

Use a compact row only when another reader must later inspect the recovery:

```text
Compact epistemic precision-restoration row:
  exactSpanOrSentence:
  sentenceFunction:
  recoveredKindOrRelation:
  selectedWordingOrDisposition:
  remainingReaderUse:
```

Add a source identity, publication occurrence, carrier relation, declared-use boundary, project-side reference, naming decision, evidence relation, or assurance reference only when that claim is live. Optional fields do not become a common schema.

Use a full check only when several unresolved fields interact, the source-to-FPF use is contested, or a reusable ontological or naming decision is being made. Record the original sentence, its function, the selected kinds and relations, the neighboring-pattern contributions, selected wording, remaining reader use, and reopen condition. Record competing interpretations or rejected overreads only when they are independently grounded, plausible for the intended reader, and consequential under F.19. Omit unused fields.

When the wording exposes a field defined elsewhere, name the `contributingPattern` and the concrete definition, constraint, or test it supplies.

**Carrier-specific recovery.** Words such as `carrier`, `file`, `dashboard`, `screen`, `front-end`, and `rendering` are recognition cues. First say what the carrier is being used for. If the next pattern is not already clear, use the compact category-to-contribution route in §4.1.3 for publication, evidence or currentness, generated results, framework packages, Work or reliance, architecture or structure, and base or support questions. Do not close on the word `carrier` alone.

#### C.2.P:4.1 - General Recovery Check

Check the distinctions still blocking use. Resolve dependent ones together.

1. **Name the sentence function.** State what the sentence would let a reader claim or do.
2. **Recover the blocking distinction.** Read the expression using its governing conventions. In a filled table, use the headings, units and applicable key to recover what one row asserts. If a phrase such as “another check” leaves the choice unclear, look in the procedure or ask its maintainer which checks it allows, what each tests and when a repeat is due. Would the readings call for a repeat measurement, a different procedure or just a fresh calculation? Check what the reader could still report, justify, classify or do. Resolve consequential differences from the source or the decisive facts, or retain the readings still open. A.6.P can resolve a remaining question about the relation. If the assertion answers the reader’s question, stop. When the question concerns what someone checked, use §4.1.3. Use C.2.P.DR when someone infers a further classification, operation or result from how the expression looks.
3. **Select the next result.** Rewrite directly, write the compact row, perform the full check under its material conditions, or return a non-use result. If another pattern now supplies the needed definition, constraint, or test, name that contribution and stop C.2.P for that distinction (§4.6).

Withhold the affected claim when you cannot recover its kind, relation or use. A technically exact rewrite that loses the reader’s way into the work remains incomplete (§4.6).

##### C.2.P:4.1.1 - Slash Discipline
In conventional abbreviations, source titles, mathematical notations, standards, URLs, file paths, and ordinary notations, a slash can be part of an accepted designation rather than a hidden FPF kind. In FPF-facing episteme and publication ontology, a slash is still a recovery trigger before it is a synonym marker unless the mark is part of such accepted notation, carrier syntax, or conventional designation.

Before leaving a slash expression in current prose, classify the expression as one of these cases:
- accepted notation or conventional designation: keep established names, mathematical and unit notation, file paths, URLs, and quoted source tokens whose slash belongs to the designation or carrier syntax. Examples include `ISO/IEC`, `ISO/IEC/IEEE`, and `1/2`;
- a plain-language synonym pair with no ontology, authority, evidence, or use-boundary claim;
- an unresolved `and/or`-style join that must be split or recovered before FPF-governed use;
- a proposed composite kind: establish its meaning under the kind’s subject pattern; use `F.18` only for a durable reusable name and `A.6.P` for an unresolved relation;
- a relation claim: recover the direct predicate, its participants, and its defining pattern; use `A.6.P` only while one of these remains unclear, then use the direct subject pattern. Add declaration, occurrence-identity, qualification, or representation detail only when the receiving use needs it;
- a tuple-like record: state the record’s purpose and component meanings; use `A.6.5` SlotSpecs only for a reusable typed declaration that needs them;
- a failed ontology signal where the sentence lists unlike values because the FPF kind under repair, relation record, relation phrase, tuple-like record, alternative-case disposition, or not-triggered disposition has not yet been recovered.

If the expression is not one of the safe notation, conventional-designation, carrier-syntax, quoted-source, or plain-language cases, do not keep the slash as final wording. Do not repair it by replacing the slash with one equally vague grouped word.
Write the recovered FPF kind, relation record, relation phrase, tuple-like record, alternative-case disposition, or not-triggered disposition by value.

##### C.2.P:4.1.2 - Unclear Source Meaning and FPF Extension Candidates

First distinguish two difficulties. Can you recover the claim from the source in context, using the applicable kinds and conventions? If so, can you find the kind, relation or Method the intended use requires in FPF? Guessing the author's intention cannot settle the first question. Giving a clear claim a broader label cannot fill the second gap.

Choose the result that describes this use.

- **Recovered by value.** Name the object or relation, its defining or constraining pattern and the declared use. If a project reference matters, identify the actual kind and reference (`projectSideFPFRef`, §§4.2.0–4.2.1). Stop here if this settles the question. Use the defining pattern for any remaining check.
- **Understandable FPF extension candidate.** State the problem, the missing contribution and the first action it would improve. Propose a new or amended kind, pattern, relation record or method guidance, or raise the question in the relevant campaign. Rely on the proposal as FPF guidance only to the extent an accepted architecture decision, DRR or pattern supports it. Establish evidence and applicability on their own grounds.
- **Source wording without FPF-governed use.** Retain the wording in its original setting without relying on it for authority, evidence or a use boundary.
- **Reduced-use cue.** Keep only the recognition aid or anti-case.
- **Blocked use.** Withhold the affected architecture, pattern or project claim until its meaning, kind or relation is recovered.
- **Rewrite incomplete.** The reader still lacks the recognition grounds, remaining action, applicable pattern or required link between Plain and Tech (§4). Repair the passage or limit its use before relying on it.

These outcomes settle wording here. A proposed reading alone settles none of them. Apply F.19 before adding a rejected interpretation.

##### C.2.P:4.1.3 - Keep source, return, work, and next-pattern questions separate

Recover the source expression and the selected episteme. Add the publication occurrence if availability matters. How did a claim from it enter the receiving work?

**What did “checked against the original” establish?** Start with the premise the recipient needs. What could still be wrong if the reported check succeeded? Recover the actual comparison (A.10 §§4.2–4.3). Whose choices determined the inputs and rule? Who implemented the rule and who ran the comparison (A.15 §4)? From the inputs and operations, did the check cover signs, interpreted quantities or claims? To credit a decision, find what the decision maker used (A.10 §4.6). State just the check you can establish.

**How far back must we go?** Apply the receiving rule under each reading still compatible with what was checked. Compare the readings at the first step that gives different answers or depends on different grounds. For a decision, try the same action under every remaining reading. One action warranted throughout can settle a request for any acceptable action. If a choice is to remain open, can the chooser still recognise and take each promised option when the time comes, after the same preparation? For a report, check what the source actually says about the requested fact. Where readings differ in a way that still matters, trace the difference to the condition in the rule. For a threshold on a difference, hold a known term fixed and solve the inequality for the missing term. If both vary, try moving them together as their source permits. A shared error may cancel. To settle that threshold alone, ask which side the difference falls on if both sides remain possible. Count equality on the side the rule specifies. Reporting the original value or explaining a past choice may still require a return to the source.

For the inspection decision, see §5.3. There the heading determines whether a second reading matters. Even then a bound can suffice.

Follow the unresolved premise to the nearest source that preserved the needed distinction. If the recipient cannot recover it there, seek another observation, derivation or bound applying to the same conditions, or limit the conclusion ([C.2.1 §4.0.4](https://fpf.tools/C.2.1:4.0.4)). When the task was only to check the transcription, the match can finish it.

Reserve `source-return` for going back from a derivative to a named source, for example after a dispute, loss of detail, change in source validity or request for stronger use. In the forward direction name the relation or `source-to-use path`. Treat `source-use` as a cue. Call an endpoint `value` only for a declared value slot. Name a rule-bearing ClaimGraph when later comparison or reuse depends on that rule's identity.

For physical raw materials see §0. Use the direct pattern for the Method, Work, transformation, evaluation, transfer or receiving use. Use `A.6.P.WMR` only while the work relation or claim is hidden. Use `A.15.4` when reliance on a display, publication or other appearance still hides the project prerequisite for action. Once that prerequisite is clear, establish it under its own rule. A wording repair leaves the decision to proceed with whoever has that authority.

Once the remaining question is clear, stop C.2.P and choose the direct branch:

- `A.6.P` for relation precision;
- `F.18` for a reusable name;
- `C.30.P` for a hidden architecture or structure distinction;
- `C.16.P` or `C.16.Q` for a hidden characteristic, scale, or evaluative-quality distinction;
- the applicable episteme or publication pattern for an already identified episteme or publication question.

These branches are alternatives. C.2.P may expose a naming or authority question, but it neither renames an accepted FPF pattern nor admits a reusable head; use `F.18` and the applicable accepted decision source for that change.

Once a category is clear, use its row. Stop under §4.6.

| Recovered category | Use the contribution that answers the remaining question |
| --- | --- |
| Publication occurrence, form, face, presentation carrier, rendering, or availability | Use `E.17` to select a source-backed face of an already accepted account for a named reader and use; use `E.24.PUB` when publication-occurrence identity, form, carrier, audience, bounded use, or availability matters. If the claim is that access actually occurred, use the pattern for that access relation; availability alone does not establish access. |
| Evidence, provenance, or currentness | Use `A.10` for one claim-bound evidence-provenance path and bounded reliance. Use `G.6` only when later citation or replay needs an addressable path through several already established objects and relations. Use `G.11` when staleness or refresh of a source, edition, evidence set, dashboard, or carrier is the live question. |
| Generated or discovered result reached through a carrier | Use `C.35` to decide whether the exact result may seed architecture work. Use `E.24.PUB` for its publication occurrence and carrier, and `E.17` when publishing reader-facing forms of the accepted account. C.35 admits or rejects the result, not a generic "generated carrier". |
| FPF, DPF, or LPF edition, package carrier, or access carrier | Use `E.4.FPF` for FPF form and publication- or access-carrier assembly and `E.4.DPF` for DPF or LPF authoring and publication- or access-carrier assembly. Use `E.4.PFIP` only for accepted-source integration or predecessor-publication preservation, `E.4.PFR` only for a relation or edition maintenance claim, and `E.4.DPF.DA` only for whole-package adequacy. |
| Work or reliance prompted by a carrier or display | Use `A.15.2` for an identified WorkPlan and `A.15.1` for performed Work. Use `A.15` only while the system-role kind or assignment, Method, WorkPlan, and performed Work remain entangled. Use `A.15.4` only while the appearance hides the direct prerequisite for the intended Work or reliance use; once that prerequisite is known, use its direct evidence, gate, decision, permission, or assurance pattern. |
| Architecture or structure use | Use `C.30.P` while the architecture or structure claim is still hidden, `C.33` to test what selected structure a carrier or observation actually captures and what must return from source, and `C.34` only for a claimed correspondence or preservation between two exact structures. |
| Base or support wording | Use `A.6.6` only when the wording hides an actual basedness relation. Name the dependent, base, and direct predicate first and stop when that ordinary assertion answers the use. If the wording instead concerns evidence, assurance, or work enablement, use the pattern for that claim; leave navigation or ordinary help in ordinary language. |

#### C.2.P:4.2 - Core Glossary

##### C.2.P:4.2.0 - Cross-Side Fields That Must Stay Split

These fields are current episteme-publication precision vocabulary for `DRR`, architecture, and pattern-drafting work.
They exist to prevent one sentence from mixing FPF-side use-boundary, project-side records, actual work or action, method selection, carrier access, and authority records.
They are local recovery aids, not FPF kinds, not record kinds, and not a universal record ontology.
Close each field only by naming the FPF kind by value, relation record, relation phrase, project-side FPF kind and reference by value, or explicit non-use disposition at issue in the sentence.

The same local-aid rule applies to neighboring field names such as `sourceRelationClass`, `explanationSourceRelationClass`, `comparativeRelationClass`, `representationValidityUseBoundaryValue`, `allowedUse`, `misuseRisk`, and `worldContactPolicy`: they help record a local recovery or reader-use boundary, but they do not become kinds. These local fields do not instantiate evidence, gate, assurance, work, commitment, speech act, decision, release, authority, representation kind, world-contact kind, or policy kind. Read `allowedUse` as a local reader-fit field under `declaredUseBoundary`, not as permission, evidence relation, or authority.

| Term | Current interpretation | Must not mean |
| --- | --- | --- |
| `FPF` as episteme | The whole `FPF` is a claim-bearing episteme with publications, parts, patterns, pattern sections, `DRR`s, and companion publications and documents named for source, evidence, architecture, or review use. | A file, repository, taxonomy, pattern-language metaphor, or packet-local summary by default. |
| FPF pattern | A named pattern episteme that gives reusable action guidance for a problem situation. A practitioner applies its content in that situation. | A recurring arrangement, performed procedure, method call, cluster label, or document treated as a pattern merely from its name or appearance. |
| pattern section | Either a part of the pattern episteme or a bounded `PublicationUnit` of that pattern publication, depending on sentence function. State which one matters when the distinction carries a claim. | Independent pattern, file location, generic locus, or record with named authority-reference relation. |
| accepted campaign `DRR` | A campaign decision source that states accepted content decisions for one campaign. | A pattern, current-authority summary, open-ended plan, review log, or replacement for pattern text. |
| `relationClaimSlice` | An optional local note for a sentence whose direct predicate or participants still need `A.6.P` recovery. Name that problem, then recover the predicate, participants, and defining pattern. Add declaration, occurrence identity, qualifications, or representation detail only when the receiving use needs it. | A generic record-shaped relation, an invented umbrella kind, or a token or list used instead of the predicate and participants. |
| `declaredUseBoundary` | The use for which the statement or result is offered, with any excluded or unsupported use whose distinction changes interpretation or action. State a blocked use only when its governing rule blocks it. Use A.6.B when the boundary claim needs L-, A-, D-, and E-claim separation. | Permission inferred from the declaration, a display, or readability alone. |
| `projectSideFPFRef` | The project-side FPF kind and reference named by value when a publication, display, cue, or explanation is treated as a project-side source for work, evidence, gate, constraint, adjudication, decision, commitment, method, action invitation, assurance, or engineering justification. The field points to that kind and reference; use the relevant FPF pattern for the relation and its checks. | One slot accepting records, actions, methods, carriers, evidence, gates, decisions, assurance, and engineering justification interchangeably. |
| `rejectedOverread` | An optional local note naming an independently grounded reading that a plausible intended reader could take and that changes truth, selection, reliance, or action. State the recovered relation or subject-specific source, scheme, scope, practice, or use that rules it out; apply F.19’s contribution test. | A mandatory invented foil, risk slogan, review-finding kind, moralized defect class, or reusable FPF kind. |
| `useBoundaryTargetKind`, `useBoundaryTargetRef` | Source-local helper fields. Prefer `declaredUseBoundary`; if these fields appear in material being repaired, they name the kind and reference inside `declaredUseBoundary`, not an `A.6.P` relation slot. | A generic `supported use`, document capability, "claim outside the declared boundary", review permission, or untyped pattern assignment. |

##### C.2.P:4.2.1 - Episteme, Publication, and Carrier Distinctions

| Term | Current interpretation | Must not mean |
| --- | --- | --- |
| `U.Episteme` | A claim-bearing holon identified under C.2.1. A dependent episteme kind has its own membership condition for that same individual. Use this head when the selected object is the knowledge that can be described, viewed, grounded, revised, published, or relied on. | A file, display, or process state treated as knowledge merely from appearance. For a paragraph or status note, identify the claim-bearing whole it carries. |
| C.2.1 episteme constitution and neighboring relations | An exact episteme is identified through claim content, one exact EntityOfConcern, and one effective ReferenceScheme under `EpistemeConstitutionRelation`. Empirical grounding is a separate `EpistemeEmpiricalGroundingRelation`; describing-use viewpoint selection, E.17.0 conformance and same-individual `U.View` membership, representation and its explicit correspondence under the applicable pattern, with C.29 governing mathematical-lens use, and publication or carrier relations are also separate. SlotKinds occur only inside the exact reusable `RelationSignature` that declares their participant meanings. | One universal episteme-slot tuple, card, field family, or context container. |
| `EntityOfConcern`, `EntityOfConcernRef` | The EntityOfConcern participant under `C.2.1` and its applicable reference for a claim-bearing episteme or episteme-lane `U.View`. The participant may be an entity, relation, FPF pattern, FPF publication, project episteme, project publication, a project-side entity identified by its FPF kind and reference, work or action when that work or action is itself the entity of concern, or another explicitly typed EntityOfConcern referent. Use this when the text is about what the episteme is about. In publication-unit work, `EntityOfConcernRef` is used only through a claim-bearing episteme or episteme-lane `U.View`; it does not float as a free field on the unit. | Generic topic, local table subject, file title, reviewed publication, review packet, or review record, required project-side work, decision, action invitation, authoring work, or anything someone happens to talk about by default; the episteme's constitution must identify the exact entity as its EntityOfConcern before this reference is used. |
| wording such as `describedEntity`, `DescribedEntityRef`, `primary described entity` | Use the exact EntityOfConcern participant and its applicable reference under C.2.1 when a claim-bearing episteme is current. For the unit itself apply the next row. | A second C.2.1 slot family, a free publication-unit field, a generic topic, a second current name, or a new ontology beside `EntityOfConcern`. |
| `publicationUnitPrimaryEntityOfConcern` | Does the unit present the claims of an identified episteme or same-individual `U.View`? Is the unit mainly about that account's `EntityOfConcern`? Use this designation only if both hold (E.17.AUD §4.0). Recover the applicable `EntityOfConcernRef` from that account. Otherwise name the kind, topic or subject directly. | A topic label promoted to an `EntityOfConcernRef`, a title or a subject inherited from a citation alone. |
| `GroundingHolon`, empirical-grounding relation | The exact grounding holon and obtaining C.2.1 `EpistemeEmpiricalGroundingRelation` that maps named empirical claims of one exact episteme to the required direct observation, intervention, measurement, or test relations. | A constituent of episteme identity, a convenient source citation, an untyped entity mention, or the declaration-local `GroundingHolonSlot` used as the world-side value. |
| `U.View` | Same-individual dependent membership of one already identified episteme when an exact E.17.0 `EpistemeViewpointConformanceRelation` to at least one exact viewpoint episteme obtains. A.6.3 source-to-receiving construction, describing-use viewpoint selection, publication, form, and carrier remain separate. For an episteme published through an MVPK face, this membership requires the same E.17.0 conformance; the publication form remains separate under E.17. | A UI view, reader viewpoint, screen, generic publication face, projection by default, or new claim-bearing episteme by membership alone. |
| `Viewpoint` | One exact `U.Viewpoint` episteme used as the viewpoint participant of an E.17.0 conformance relation or selected for one named describing use. Selection does not prove conformance or `U.View` membership. If source wording says “system in role,” use E.10.ROLE and recover the exact concern, object, local system-role kind, classification judgment, participant relation, or assigned System by value. | A reader opinion, episteme-identity slot, pattern-application order, publication label, carrier label, or assignment manufactured by the viewpoint phrase. |
| publication | Depending on sentence function, recover the selected episteme, publication occurrence, particular expression, reusable publication form, publishing Work, or carrier under the direct pattern. | A public-looking file treated as proof that the claim is authorized. |
| `U.EpistemePublication` (rejected spelling) | No durable kind. Recover the claim as the selected `U.Episteme`, an `EpistemePublicationRelation` occurrence or reference when availability matters, particular expression, reusable publication form, or independently identified physical or digital carrier in an actual expression-bearing relation, according to sentence function. The spelling may remain only in this rejection explanation or a negative test. | A positive object, kind, reference, field, publication identity, or carrier identity. |
| publication expression | An independently identified sign construction under its expression domain's formation and equality rules. `PublicationExpressionRelation(E,X,U)` establishes which selected edition it expresses sufficiently for the bounded use; actual carrier bearing and form conformance remain separate. | The episteme, reusable formation rules, carrier, or publication occurrence. |
| publication form | An independently identified collection of reusable formation or arrangement rules, their application domains and imported dependencies. A particular expression conforms to it under `PublicationFormConformanceRelation`; form-mediated expression and bearing claims have actual conforming expression witnesses under E.24.PUB. An E.17 MVPK face names such reusable rules. | The particular expression, selected claim-bearing episteme, actual publishing Work, or physical or digital carrier. |
| generic publication face | Reader-facing publication projection or face. Keep it distinct from the selected episteme; `U.View` membership of that episteme requires exact `E.17.0` conformance. | `U.View` by default, carrier, UI face, front-end display, MVPK face under E.17 constraints, or claim-bearing episteme. |
| MVPK face under E.17 constraints | The reusable publication-form rules selected under E.17, with publication viewpoint, scope, pins and face kind when required. A constructed face expression follows those rules and expresses the selected source or receiving episteme; that episteme is a `U.View` only when exact E.17.0 conformance obtains. | Generic publication face, carrier, UI face, front-end display, filled expression by form identity alone, or proof of evidence, work, gate, or authority by presentation. |
| carrier, front-end, rendering | Recover the exact bearer or display relation. For publication under E.17 and E.24.PUB, identify the physical or digital carrier under its own domain identity rule and establish that its actual state or realization yields the selected expression. Otherwise name the file, transport, rendering, front-end, access or other carrier relation by sentence function. | Episteme identity, particular expression, reusable publication form, `U.View`, proof of evidence, or authority-reference relation. |
| `PublicationUnit` | `E.17.AUD`-cluster head for one bounded unit inside a publication that a reader inspects as one unit: a pattern body, section, table, note, card, sheet, screen block, or another bounded publication unit whose boundary is named. A card, sheet, or screen block counts only when its boundary is inside a named publication or generic publication face and the sentence needs that bounded unit as the inspected publication unit. It is part of or bounded by the publication face that renders or locates it, whether that face is generic or published under E.17 and MVPK constraints. It may carry or expose a claim-bearing episteme, view, record, cue, or local rendered content when that carried value and relation are named, but it is not identical with the carried value. | Authoring process, review work, file, carrier, front-end, UI behavior, dashboard behavior or export behavior, whole publication architecture, `U.Episteme`, `U.View`, publication form, generic publication face, MVPK face under E.17 constraints, or "anything written". |
| project-side FPF kind and reference named by value | The independently identified project object or relation, named by its FPF kind and an applicable reference: for example, a `U.Work`, `U.WorkPlan`, `GateDecisionResult`, A.10 evidence path, source `U.Episteme`, or the typed record actually referenced. Use an `EpistemePublicationRelation` occurrence reference only when availability matters. | An untyped label, carrier, or note used in place of the exact object and its reference. |
| source document | A document named for source-use, evidence use, architecture use, or review use. Name that document use directly. | A governing source by folder proximity, the EntityOfConcern carried or exposed by that source document, or the authority-reference relation unless that relation is explicit. |
| reviewed publication, review packet, or review record | The reviewed publication named by value, review packet, review record, or bounded publication unit sent or inspected in review. | The EntityOfConcern carried or exposed by that reviewed publication, review packet, or review record, the source relation behind it, or a packet-local summary. |

##### C.2.P:4.2.2 - Trigger Boundary

For FPF-governed wording, use `E.10:0.2`, `E.10:0.2a`, `E.10:0.2b`, `E.10:0.2c`, and `E.10:0.2d` for lexical cues within the connected `F.19` reading and for selection of an already known applicable pattern.

Apply the direct pattern as soon as its contribution is clear. Resolve any remaining ambiguity affecting use under §0.

When this pattern is applicable, do not restart from word taste. Keep any `E.10` cue or routing result as input and recover source-expression clarification, FPF-governed use, current episteme-publication relation set, use disposition, and remaining reader use.

#### C.2.P:4.3 - Current Preferred Vocabulary
Use `PublicationUnit` when the reader inspects a bounded unit inside a publication. For example, a person, an AI agent or a review team can perform that inspection.
Do not use it for UI behavior, carrier behavior, front-end behavior, file identity, dashboard behavior, or export behavior; use `A.7`, specific carrier or front-end wording, or the applicable named FPF pattern instead.

Use the current cluster names directly: `PublicationUnit Stability Discipline`, `Local Head Restoration`, and `PublicationUnit Primary-Subject Discipline`.
For authoring or editing, name the work directly.

Use `EntityOfConcern` and the applicable `EntityOfConcernRef` for the participant in C.2.1. For the subject of a publication unit apply §4.2.1. If earlier wording uses `publicationUnitPrimaryEntityOfConcern` for a topic, preserve the topic in ordinary words. Recover the claim and subject before treating it as a technical identification.

For `describedEntity`, `DescribedEntityRef`, `primary described entity`, `EntityOfInterest`, or `EoIClass`, use the exact EntityOfConcern participant, its applicable `entityOfConcernRef` or `EntityOfConcernRef`, `EntityOfConcernChangeMode`, `EntityOfConcernClass`, `publicationUnitPrimaryEntityOfConcern`, or the local FPF kind named by value.

Use `EntityOfConcernSlot` only while inspecting the exact reusable C.2.1 constitution `RelationSignature`; it is not an episteme field. If no claim-bearing episteme or same-individual `U.View` is current, use a non-claim-bearing kind named by value or plain `topic` or `subject` instead of inventing an `EntityOfConcernRef`.

**What is the section about?** Find the question the section addresses for its reader and trace what the section explains or establishes. Compare its main subject with that of the account it presents (§4.2.1). A section explaining when to schedule an inspection can use a claim about a pump (§5.3). A section explaining the pump’s behaviour can present that very claim about its main subject. An index entry may carry no such claim. Use `publicationUnitPrimarySubject` for the separate reading question in E.17.AUD.OOTD. It can designate the same entity under that pattern's conditions.

Use ordinary `topic`, `subject`, or `local referent` when those words preserve the distinction needed by the receiving use; use the defined technical designation when episteme constitution or another direct subject rule depends on it. Preserve the applicable register requirements of E.10.

Do not mint any other reusable FPF name from this pattern alone. The `E.17.AUD` cluster **PublicationUnit Stability Discipline** defines and constrains `PublicationUnit`; this pattern only recovers bounded-publication-unit wording into that head and points to the cluster for its tests. FPF-governed uses keep the nearby definition or explicit publication relation set.

##### C.2.P:4.3.1 - `PublicationUnit` use and non-use boundary

`PublicationUnit` means one named, bounded unit inside a publication that a reader inspects as one unit: for example, one pattern body, section, table, note, card, sheet, or screen block inside that publication.

Use it when the unit boundary matters to authoring, review, navigation, or a claim about what that bounded unit exposes. Do not use it for the underlying episteme, a view, publication form, whole publication, carrier, file, interface behavior, dashboard behavior, authoring Work, or review process. Name those objects and relations directly.

The bounded unit may carry or expose claim-bearing content, but it is not identical with that content. `PublicationUnit` keeps the inspected publication-side boundary visible without mixing the unit with authoring action or reader action.

#### C.2.P:4.4 - Epistemic Precision Restoration After E.10

Keep any E.10 cue or routing result as input. Apply C.2.P only while a source-expression, episteme, publication, carrier, or use-disposition distinction is still needed to select or safely use the direct receiving pattern. If the pattern and field are already known, apply them directly.

#### C.2.P:4.5 - Rewrite execution modes

##### C.2.P:4.5.1 - Direct repair

Use this mode for the ordinary case. Rewrite the sentence; add a reason or non-use boundary only when it changes interpretation or action. No row or note is required.

For navigation, name the destination the note helps the reader find (§5.0.1). Stop when that settles the request.

##### C.2.P:4.5.2 - Compact row

Use the five-field row in 4.0a when the recovered distinction must remain inspectable. Add only the optional fact that changes the current claim.

##### C.2.P:4.5.3 - Full check

Use a full check only when:

- several unresolved fields interact;
- the source-to-FPF use is contested; or
- a reusable ontological or naming decision is being made.

The full check records the exact span and function, selected kinds and relations, direct pattern contributions, final wording, remaining reader use, and reopen condition. Add competing readings or rejected overreads only when they pass F.19’s independent-ground, plausible-reader, and contribution tests. Pattern authorship or a source citation alone does not require this mode.

##### C.2.P:4.5.4 - Publishing the compact row as a local note

When the five-field compact row must remain beside the repaired text, publish that same row as a local note. This changes only its presentation.

#### C.2.P:4.6 - Completion and reopen boundary

The application is complete when the smallest selected product:

1. preserves any E.10 cue or routing result rather than restarting from word taste;
2. names the recovered kind, relation, or non-use disposition;
3. hands any remaining relation, naming, publication, evidence, work, decision, or assurance claim to the applicable pattern;
4. leaves the reader able to take the intended action or understand why the grounds stop short of it. When a sentence gives a result for one claim, extract or publication, retain the connection needed to use it for the original question (C.39.QR:4.1).

Reopen when a replacement head hides another umbrella, a later use adds a material field, the direct receiving pattern changes, or the repair becomes technically exact but hard to use.

Also reopen when an entry cue, summary, dashboard, retrieval snippet, or source note still carries the pre-repair reading. Do not reopen merely because a larger form could be filled.

