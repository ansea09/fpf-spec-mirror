---
chunk_kind: "child"
pattern_id: "E.10"
pattern_title: "Unified Lexical Rules for FPF"
section_id: "E.10:8"
section_title: "Morphology and Lexical Form (LEX.Morph)"
source_path: "FPF-Spec.md"
output_path: "by_section/E.10/E.10__010_morphology-and-lexical-form-lex-morph.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "E.10 — Unified Lexical Rules for FPF"
  - "E.10:8 — Morphology and Lexical Form (LEX.Morph)"
line_start: 126349
line_end: 126610
dependencies:
  - "A.10"
  - "A.15"
  - "A.15.2"
  - "A.15.PROD"
  - "A.19.SPR"
  - "A.2"
  - "A.2.1"
  - "A.2.8"
  - "A.2.8.PER"
  - "A.2.9"
  - "A.3.2"
  - "A.6.0"
  - "A.6.5"
  - "A.6.6"
  - "A.6.P"
  - "A.6.P.WMR"
  - "A.6.RCD"
  - "A.7"
  - "B.1"
  - "B.3"
  - "C.2.1"
  - "C.2.P"
  - "C.29"
  - "E.10"
  - "E.10.ARCH"
  - "E.10.D1"
  - "E.10.DEV"
  - "E.10.LRN"
  - "E.10.MOVE"
  - "E.10.ROLE"
  - "E.17"
  - "E.24"
  - "E.24.CD"
  - "E.24.PUB"
  - "E.5"
  - "F.17"
  - "F.18"
  - "F.19"
  - "F.5"
  - "F.6"
  - "F.9"
  - "U.SystemRoleAssignment"
keywords:
---

### E.10:8 - Morphology and Lexical Form (LEX.Morph)

> **Principle.** Form follows the **FPF kind being named**. A token's morphology (suffix, prefix, and casing) expresses **what kind of thing** it names, respects **MG-DA** (Minimal Generality and Domain Anchoring), and passes **LEX.TokenClass** gates:
> `LEX.TokenClass(token) ∈ {KernelToken | ContextToken | DiscriminatorToken}`.
> Morphological choices never override **EntityOfConcern, Description episteme, specification use, publication faces, publication forms, `PublicationUnit`s, carriers, renderings,** or **CHR\:ReferencePlane** semantics.

#### E.10:8.0 - Casing and basic forms

**M‑0 (Casing and categories).**
Kind names and exact local system-role-kind labels: **UpperCamelCase** (`IncisionOperatorSystemRole`, `MethodDescription`).
Relations and verbs: **lowerCamelCase** (`performedUnderAssignment`, `isExecutionOf`, `bindsMethod`).
IDs and instances: **flat with delimiters** chosen by the exact local naming scheme or project profile, but never colliding with kind-name or system-role-kind-label forms (e.g., `W#Seam134`, `ctx:Hospital.OR_2025`).
**Register discipline:** normative tokens use the Technical register; Plain synonyms are allowed in prose only, never in constraints.

#### E.10:8.1 - Reserved suffixes (gated by LEX.TokenClass, EntityOfConcern and Description-episteme boundary, and specification use)

> **Use tables as a whitelist.** Rows indicate **when** a suffix is permitted and **what it means**. The EntityOfConcern and Description-episteme boundary and specification-use gate prevents EntityOfConcern, Description episteme, specification use, and publication-relation confusion; “Examples” are illustrative.

| **Suffix**              | **Kind named by suffix**                   | **EntityOfConcern and Description-episteme boundary and specification-use gate**                       | **LEX.TokenClass gate**         | **Examples**                                      | **Typical inadmissible uses**                                       |
| ----------------------- | ------------------------------------------ | ------------------------------------ | ------------------------------- | ------------------------------------------------- | --------------------------------------------------------------------- |
| **`SystemRole`** (compound ending) | **One exact local system-role kind** | The kind is independently admitted under C.3 and A.2 through its `U.System` candidate domain, operative work-facing membership condition, member/non-member boundary, and continuity rule. Practice or source provenance only locates or prompts comparison of the definition. The name supplies no assignment, agency, capability, or Work. | ContextToken | `TransformerSystemRole`, `ApproverSystemRole` | Bare `...Role`; participant, declaration, representation, evidence, status, standard, source, constraint, commitment, or publication-use readings. |
| **`Method`**            | **One semantic way of doing** | EntityOfConcern side | KernelToken or ContextToken | `SteriliseInstrumentMethod` | Attaching an episteme edition or carrier version to the Method. When one exact method-description edition matters, use a separate governed `U.EpistemeRef` and only the narrow edition selector defined by A.3.2; keep tooling and carrier versions separate. |
| **`MethodDescription`** | **Claim-bearing episteme about one exact admitted method** | Description episteme only when its claims make at least one substantive statement about that method as a way of doing | KernelToken or ContextToken | `SteriliseInstrumentMethodDescription` | Admission by recipe, procedure, algorithm, code, diagram, document form, or label; calling it "process"; encoding runtime actuals; embedding an edition or carrier version in the conceptual name. |
| **`...Spec`**             | **Specification** under E.10.D2 | Description episteme admitted for specification use                              | KernelToken or ContextToken        | `MethodSpec`, `TransformationFlowStructureSpec`, `SystemSpec`            | Inferring specification use from notation, a test or a run result. |
| **`Work`** | **Work occurrence kind or an occurrence classified under it** | `U.Work` is the admitted world-side kind; one Work individual is a dated occurrence. A run log, ticket, assertion, description, or record about it is a separate `U.Episteme`. | KernelToken for the kind; ContextToken for an individual or record with an explicit distinguishing head | `U.Work`; `W#Seam134WorkOccurrence`; `W#Seam134WorkRecord` | Plans and schedules; design-time recipes; using a run record as the occurrence; defining a Work subkind by an act label; storing actual relations as occurrence fields. |
| **`WorkPlan`** | **Claim-bearing episteme coordinating possible future performed work** | Same-individual dependent kind of `U.Episteme` only when A.15.2 recovers one present EntityOfConcern, one horizon, at least one `PlanItem`, and substantive coordination claims | ContextToken after membership | `MaintenanceWorkPlan_Q3` only after the A.15.2 gate | Admission by schedule, window, planned item, ticket, calendar, or plan-record form alone; logging actuals; claiming execution. |
| **`Service`** (recovery trigger only) | **No kind is named by this suffix before recovery; afterward use the head that names the recovered object or relation** | Apply L-SERV and A.6.P:4.11a to recover the promise content, commitment, bearer, Method, Work, acceptance, publication or API description, or direct relation used; preserve the EntityOfConcern/Description-episteme boundary and specification-use gate under the pattern for that claim. | Trigger wording only; any retained ContextToken must already name the recovered object or relation and its use | object-storage service promise; passport-issuance service-access claim | Using `Service` as a final durable head-kind; naming teams or APIs as Service; treating the possible readings as one bundle. |
| **`Capability`**        | **System ability**                         | EntityOfConcern side                              | KernelToken or ContextToken        | `ScheduleGenerationCapability`                    | Mislabeling system-role kinds, assignments, or methods as capabilities.                         |
| **`Dynamics`** | **Claim-bearing episteme stating a state space and transition law** | Same-individual dependent kind of `U.Episteme` under A.3.3; the changing subject is its EntityOfConcern | KernelToken or ContextToken after membership | `LotkaVolterraDynamics` | Admission from a change label alone; confusing the model with the changing subject, a Capability or a Method. |
| **`Observation`** | **Observation record or an explicitly defined observation kind** | When naming a record, identify the episteme separately from the observed subject and any observation Work. That record may be the EntityOfConcern of another account. | ContextToken or DiscriminatorToken | `VibrationObservation` | Conflating the observed subject, observation record and observing Work. |
| **`Evaluation`**        | **Evaluation episteme or evaluation record**        | Description episteme or Description episteme admitted for specification use              | ContextToken or DiscriminatorToken | `CalibrationEvaluation`                           | Using to name system-role kinds, assignments, or methods.                                       |
| **`EvidenceRole`** (retired trigger only) | Source evidence-role wording; recover evidence-use, source-use, status-use, assurance-use, gate-use, or publication-use relation. | Trigger wording, not a system-role kind | Trigger wording | evidence-use, status-use, source-use, or publication-use relation named by its direct pattern | Using as a system-role kind, `U.SystemRoleAssignment`, or generic evidence. |
| **`Episteme`**          | **Epistemic knowledge unit** (structural)  | Description episteme or Description episteme admitted for specification use                            | KernelToken or ContextToken        | `TraceabilityEpisteme`                            | Colliding with CHR **ReferencePlane** (never suffix “Plane”).         |
| **`System` or `Holon`** | **An independently admitted System or constructive whole** | Apply A.1 and the particular holon-kind rule; an Episteme, Method or Work can be a Holon without being a System. | KernelToken or ContextToken | `AnesthesiaSystem`, `OrderFulfillmentHolon` | Inferring membership from a source, record, scheme or other label alone. |
| **`Boundary`**          | **System boundary**                        | EntityOfConcern side                              | KernelToken or ContextToken        | `SterileFieldBoundary`                            | Using as a system-role kind or method.                                            |
| **`Objective`** | **Target state** | Identify the state sought in the work or the account that specifies it, according to the claim. Either can be discussed in precise notation. | KernelToken or ContextToken | `HemostasisObjective` | Encoding acceptance tests in the objective. Put tests in the specification governed by their subject; use `MethodDescription` for an account that meets A.3.2 and describes one admitted `U.Method`. Use `MethodSpec` only when that account also qualifies for specification use under E.10.D2. |
| **`Requirement`** (trigger only) | **No FPF-wide suffix meaning.** Check what the term refers to in the work (§0.2b.1). If a term names a request, aim, preference, proposal or undertaking, identify whose it is and what it concerns. Check the same point after a rewrite using *condition*. For a calculated limit, recover the assumptions and derivation. Where applicable, identify the constraint, commitment, completeness condition, result expectation, dependency, sufficiency condition, availability or relevance state, or coverage constraint. | Trigger wording; a durable local-use token exists only after its lexical admission rule is satisfied. | Trigger wording or a ContextToken named for the recovered construction | latency constraint under its constraint pattern; `U.Commitment` when accountable undertaking is current | Publishing `Requirement` as a general head or suffix; treating unlike constructions as one kind. |
| **`Context` or `BoundedContext`** (trigger or established source term only) | **No FPF-wide kind or card is named by this suffix** | Apply E.10.D1. For the established DDD term, use A.1.1 and name the exact model-use relations or selected `BoundedModelUseStructure`; for another use, name the actual source, scheme, scope, situation, frame, or local practice that changes the action. | Trigger wording or an already admitted local-use token | quoted DDD bounded context; source label retained as source wording | Minting `U.BoundedContext`, a mandatory Context Card, or a generic identity container. |
| **`surface`** (trigger only) | Not a durable Tech head by itself; recover publication face, form, unit, carrier, rendering, UI face, physical surface, geometric surface, or another FPF object named by value. | publication availability or ordinary source wording | Trigger wording | publication face, interop publication form, carrier relation | StructureSurface, MechanismSurface, PortfolioSurface |
| **`Card`**                 | UTS or record unit (episteme)               | Description episteme, Description episteme admitted for specification use, or publication-unit use, depending on FPF kind named by value       | ContextToken                     | MethodCard, ExternalIndexCard            | Using a card's form to identify the described Work occurrence or another subject; treating its label as a Service kind  |

##### E.10:8.1.1 - Suffix conventions and retained-family boundaries

| **Suffix** | **Lexical class** | **Meaning and ontology** | **Where it lives** | **Examples and notes** |
|--- |--- |--- |--- |--- |
| **Space** | EntityOfConcern-side kind | A space whose construction is defined by its subject pattern; an A.19 `CharacteristicSpace` is a finite product of declared Scale value sets. The suffix implies no procedure | A.19 for CharacteristicSpace; the governing subject pattern for another space | `CharacteristicSpace`, `CreativitySpace`. Any episteme that defines or describes the Space remains separately identified. A selected definition edition is one exact `U.Episteme`; the Space is not editioned. |
| **SpaceRef** | Pointer | Governed reference to one exact Space | Direct reference pattern; data fields and UTS | `CharacteristicSpaceRef` resolves to the exact Space. When a use depends on one exact Space-definition episteme, carry a separate governed field typed by `U.EpistemeRef` whose referent is that episteme; only its direct reference pattern may define a narrow edition selector. |
| **Map** | EntityOfConcern-side kind (method) | One exact mapping `U.Method` from subjects to coordinates in a declared Space | A.3.1 and the method-family pattern; Description epistemes remain separate | `DescriptorMap` names the method only after A.3.1 admission. A claim-bearing episteme about that exact method may separately qualify as `U.MethodDescription`; a representation, record, or file does not. |
| **MapRef** | Pointer | Governed reference to one exact mapping `U.Method` | Direct method-reference pattern; data fields and UTS | `DescriptorMapRef` resolves to the method. If the use depends on one exact method-description episteme, carry a separate governed field typed by `U.EpistemeRef`; do not attach an edition selector to the method reference. |
| **Def** | Registry-local alternate token | A direct CG-Spec registry may use **...Def** for one exact governed definition or specification item; the suffix alone does not decide whether that item is an episteme, formal object, method, formula, or publication form | Exact CG-Spec registry | `DistanceDef` is admissible only inside the registry that defines its referent kind and use. Prefer **...Spec** in new normative prose when an exact Description episteme has been admitted for specification use; do not generalize **...Def** as an FPF-wide suffix. |
| **DefRef** | Pointer | Registry-local reference whose exact referent kind and RefKind are defined by the direct CG-Spec registry | Exact CG-Spec reference pattern; data fields and UTS | `DistanceDefRef` is admissible only when that registry says what it resolves to. If a use must pin one exact CG-Spec episteme, carry a separate governed field typed by `U.EpistemeRef` and use only a selector defined by that registry's direct reference pattern for that episteme edition. Do not treat **...DefRef** as a global synonym for **...SpecRef**. |
| **Spec** | Description episteme admitted for specification use | Checkable claims and a named means capable of checking the claims for the stated use (C.2.1 §6) | E.10.D2 and the applicable specification rule | Check this basis even for normative calculi, scoring and normalization specifications. |
| **Slot** | Relation-declaration suffix | Declaration-local **SlotKind** inside one exact A.6.5 `SlotSpec` of a reusable `RelationSignature`; it distinguishes one relation-participant meaning and is neither the actual participant nor a representation place | A.6.0 `RelationSignature`; A.6.5 `SlotSpec` declaration | `EntityOfConcernSlot`, `GroundingHolonSlot`. When using a mathematical expression to represent a declaration, show how the argument places correspond to the declared participant meanings. The operands and places retain their roles in the expression (C.29). Use A.6.1 for operation argument and result declarations. `Position` and `place` are not alternate FPF names for a declaration slot. |
| **Ref** | Pointer | **Reference or identifier** whose RefKind is admitted by its direct reference pattern; a receiving assertion or relation-occurrence-description episteme may carry a field typed by that RefKind to designate an actual participant, but the reference, field, and participant remain distinct | Direct reference pattern; receiving episteme fields and UTS | `U.EntityRef`, `U.HolonRef`; episteme fields `…Ref : U.EntityRef`. `…Ref` never carries content and is never a ValueKind, SlotKind, or actual participant. |
| **Series** | Conditional collection or structure label | Not an edition mechanism. Several exact `EpistemeEditionRelation` occurrences may be selected as a lineage structure only when one named receiving use depends on their organization; any selected edition collection and its membership remain separate | C.2.1 with A.22 for the selected structure and A.14 for any collection | Do not mint `U.EditionSeries`; order, shared title, or collection membership establishes no edition continuity. |
| **edition selector** | Reference selector defined by its direct pattern | Optional only on a governed reference whose referent is one exact `U.Episteme` and whose direct reference pattern defines the selector; it selects an already recoverable edition and establishes neither episteme identity nor historical continuity | Direct reference pattern and C.2.1 | `signatureRef.edition` is admissible where A.6.0 defines that narrow selector. Do not infer a universal `<Thing>Ref.edition` property. |

**Notes.**
- See §8.2 for inadmissible KernelToken suffixes and §8.3 for reserved prefixes.
- **CHR naming rule.** For the framework distinction among world, concept and episteme, use **CHR:ReferencePlane**. Name other framework classifications by the distinctions they make. In a worked explanation, a Euclidean plane or a plane of incidence keeps its geometric meaning.
- **Axis and dimension metaphors** are not selected FPF heads; use **Characteristic** only for one declared measured aspect. For an enumeration, name its closed value set, classified kind, and classification rule; use **CharacteristicSpace** only when that enumeration is the declared CSLC scale of the named Characteristic (see § 7).

**Guards beyond suffixes**
* Suffix choices **should** pass the MG-DA tests for the kind being named.
* Other morphemes also respect kinds. Use **Space** for a space construction defined by its subject pattern; an A.19 `CharacteristicSpace` is a product of declared Scale value sets and need not have a geometric overlay. Prefer **Set**, **Kind** or **Kit** when only membership is intended.

**L-EPI-PUB — episteme, publication, view, carrier, direct-relation, representation, and authority-reference discipline**
* Use `U.Episteme` for the claim-bearing unit. `U.EpistemePublication` is a rejected kind name: when the selected edition is available as a published episteme, name or make recoverable its exact `EpistemePublicationRelation` occurrence, particular expression, bounded use, and actual carrier, with a reusable publication form and conformance relation identified when its rules matter under `E.24.PUB`. The rejected spelling may remain only in an explicit rejection explanation or a negative test, never as a positive object, kind, reference, or field.
* Name reusable publication-form rules separately from the particular expression and episteme. Such rules can govern a `PreArticulationCuePack`, an expression of a `U.AbductivePrompt` account, a typed bounded projection, a partial normal form, or an endpoint-specific record. Identify the filled expression when its content is being supplied or compared. A publication form is not itself the governing FPF source.
* Name the episteme-level `U.View`, reusable MVPK face rules, and constructed face expression separately. `PlainView`, `TechCard`, `InteropCard`, and `AssuranceLane` designate publication forms under E.17. A particular expression follows the selected form; its source or receiving episteme has `U.View` membership only under the exact E.17.0 conformance predicate. Neither the face designator nor the expression is the SCR or RSCR carrier.
* Name the carrier or rendering relation separately. A document file, screen or card can supply a physical or digital carrier when its independently identified actual state or realization yields the particular expression; a dashboard or transport format must be recovered under its own use before that bearing is asserted. Bearing alone establishes neither the `U.Episteme` nor the claim or effect being relied on and supplies no rule for that claim.
* Name source-finding cues separately from source epistemes. A cue, badge, credential view, dashboard tile, heading, signature-looking mark, or generated explanation may help find a source; it does not by itself create an `authoritySourceRef` target, evidence relation, gate decision, assurance claim, exact `U.SystemRoleAssignment` occurrence, status assertion, Work occurrence, deontic permission, or Work authorization.
* Use an ordinary PatternID reference when a reader only needs to find the rule. Add `relationFunctionClaimRef` and the defining or constraining `ClaimGraph` only when admissible interpretation, comparison, migration, publication, or reuse depends on that exact rule identity. Use `authoritySourceRef` when a non-pattern target such as an external standard, editioned register, DRR, gate decision, policy record, system-role-assignment register, or status register carries the relevant authority. Do not use generic sign, source, project-work, or container-placement wording as solution terms.
* When the current claim depends on a particular method, plan or Work identity, name the relevant P2W element: intended method family, selected method or method of work, one exact `U.WorkPlan` baseline, planned work, or one actual Work occurrence admitted under `U.Work`.

  For an admitted Work occurrence, name any separate claim-bearing episteme about that occurrence. Name any separately current direct resource-use, affected-referent, operation-application, measurement, evaluation, decision, delivery, acceptance, or receiving-use relation under the pattern that defines it; when a production-work, entity-inception, or production-completion claim is current, name one local A.15.PROD claim instead of implying a universal production relation.

  Apply `A.6.P.WMR` only while one such Work-to-Method boundary relation remains hidden after generic relation recovery. Do not let generic `action`, `use`, `material`, `work result`, or `result measurement` hide that distinction.
* Use `C.2.P` only while an unresolved episteme, publication, source-to-use, carrier or use-disposition distinction prevents selecting or safely using the direct pattern. It returns the needed concrete object, relation, claim or disposition. When that question is already clear, use its subject pattern directly or keep the sufficient ordinary sentence.

**Publication face, form, unit, and carrier discipline - `surface` as trigger wording**
* **Definition.** `surface` is trigger wording, not a durable FPF Tech head by itself. When it has FPF-governed use, recover whether the sentence means publication face, publication form, publication unit, carrier, rendering, UI face, front-end face, physical surface, geometric surface, companion publication, projection material, carrier relation, or another FPF kind or relation named by value.
* **Allowed final heads:** publication or carrier terms named by value, or deliberately ordinary physical or geometric `surface` when no FPF-governed use is carried.
* **Inadmissible final heads:** `StructureSurface`, `MechanismSurface`, `PortfolioSurface`, and any `...Surface` that hides a structural, mechanistic, measurement, review, assurance, explanation, comparison, or publication-unit object.
* **Preferred alternatives:** name publication face, form, unit, carrier, and rendering; use `...Boundary` for a system boundary. For other wholes identify what delimits the whole under its own construction rule (A.1 §4.2). Use `...View` for episteme and view relations, and `...Card` for a UTS or record unit. Retain E.17’s `TechCard` and `InteropCard` for its declared publication forms.

**L-Space - Disciplined use of *Space***
* Use *Space* for a measurement, state or other formal space whose construction is defined by the applicable subject pattern, including an A.19 `CharacteristicSpace`. Do not infer a Space from a set, portfolio or publication form. Publish a portfolio or archive in the set, view or card form its use needs.
* **Field-name and direct-declaration guard.** In A.6.0 and A.6.1 declarations, write `SubjectKind` and `RangedValueKind` as direct content fields. Add `ResultKind`, `SliceSet`, and `ExtentRule` only when their distinctions are current. A heading that merely wraps these fields is presentation, not another declaration component, and receives no Tech name. Use *Space* only when the governed value has the space construction stated by its subject pattern. Let the referenced C.3 kind, admitted durable U-kind, Concept-Set row, or imported signature symbol carry `...Space` where appropriate; use `...Set` for an ordinary set-valued universe.
* A.19 topology and distance are separately declared overlays. Their absence does not disqualify a CharacteristicSpace. For a portfolio, publication form or ordinary set, use the name of that construction rather than adding *Space* without its defining basis.

**L‑ROLE — guarded recovery from *role***
* Bare claim-bearing *role* is a lexical trigger with no default Tech reading. Apply `E.10.ROLE`, write the ordinary sentence with its recognizable object and action or relation, and stop as soon as one exact object or relation and its direct pattern are clear.
* Use `SystemRole` only as the common compound inside one concrete local system-role-kind designation such as `ReviewerSystemRole`. Recover the kind through C.3's candidate domain, operative membership distinction, member/non-member boundary, and continuity rule. Practice or source provenance is a locator and comparison cue; the spelling creates no system admission, assignment, agency, capability, responsibility, participation, Work, evidence use, or status.
* A participant meaning or actual participant remains under its direct relation; a reusable declaration place remains an A.6.5 `SlotKind` or A.6.1 declaration; a tuple, table, formula, graph, diagram, schema, or call position remains under its representation pattern and explicit correspondence. None becomes a system-role kind by wording.
* Preserve ordinary or quoted *role* when no FPF claim relies on it. Preserve *owner* when a precise ownership relation is current—for example, an architectural, organizational, policy, source, or responsibility relation. This rule forbids lexical cleansing as well as default formalization.

#### E.10:8.2 - Inadmissible suffixes and the DevOps, Data Governance and Repository-Workflow Lexical Firewall

**M-F (Inadmissible in Kernel tokens).** KernelToken names do not use *...Function*, *...Process*, *...Task*, or *...Activity*. These are ambiguous or vacuous; recover the object through section 6 before naming it: one `U.Method`, one qualifying `U.MethodDescription`, one Work occurrence admitted under `U.Work`, or another accepted recovered value. The source suffix alone selects none.

**M-FW (Tool and file markers).** Abstract Kernel names do not acquire incidental tool or file suffixes such as *…API*, *…JSON* or *…YAML*. Keep those implementation designations in their local glossary or operational source. A rule governing a named concrete publication form, protocol or grammar may quote its necessary designation or syntax under E.5.1, with the edition/use boundary. Such a quoted subject designation is not thereby a new universal KernelToken. This distinction preserves exact subject rules without importing a data-management ontology.

#### E.10:8.3 - Prefix discipline

**M-P1 (Reserved prefixes).** `U.` is reserved for U-kinds admitted under E.24.UK; `Γ_` for algebraic operators (for the established time-selector use of `Γ_time`, see A.2.6 §8.2 and E.10.P); `CAL, LOG, and CHR` for **pattern packages**. A local glossary, scheme, source label, or use never mints `U.*`.

**M-P2 (Edition and version markers).** Use a model-use marker only when A.1.1's direct model-use relations or a selected `BoundedModelUseStructure` require it. Select one exact episteme edition only through a typed reference whose referent is that `U.Episteme`, with a narrow selector defined at its reference-pattern locator. Do not attach an edition selector to an EntityOfConcern-side `Method`, Space, system, bare `Service`, or their references.

When a use depends on a defining, describing, CG-Spec, service-description, or service-offer episteme, reference that episteme separately. A service-access publication, publication occurrence, publication form, and carrier retain their own references and do not inherit the episteme selector.

Tool and carrier versions remain separate. Authors may annotate local service labels for didactics only after every named value is recoverable.

**Norms (edition, release, and version).**
1) **edition** — one exact `U.Episteme` with its own C.2.1 identity. A later episteme is related to an earlier one only when the exact `EpistemeEditionRelation` predicate obtains; shared label, order, file version, or selector value establishes none. `PhaseOf` may describe one unchanged episteme over a proper interval but never connects different episteme identities.
2) **release** — a separately governed publication or release occurrence, or the exact Work that performs it when that Work claim is current. Publication occurrence, publication form, and carrier remain distinct; release establishes neither episteme identity nor `EpistemeEditionRelation`.
3) **version** — a tooling or carrier identifier for a file, package, code object, rendering, or other carrier-specific use. Such an identifier does not establish an episteme edition, publication occurrence or release. Keep it out of Core EntityOfConcern names. When a rule uses “version” for the content to be judged, recover that content under the rule. For instance, `DRRVersionRef` in E.9.DA §4.1 designates the decision record as an episteme.

**Property discipline.** There is no universal `<Thing>Ref.edition` property. A direct reference pattern may define a narrow edition selector only for a governed reference whose referent is one exact `U.Episteme`. A Space, `U.Method`, formula, system, publication form, or carrier reference remains a reference to that object; pair it with a separately governed episteme reference when one exact defining or describing edition matters. A selector value identifies neither an edition relation nor historical continuity.

#### E.10:8.4 - Morphology tests (apply with § 7 MG-DA)

**M-1 (Kind and participation test).** Establish the named entity's kind and the participation or use asserted in this sentence under their direct rules. EntityOfConcern names a participant, not a kind disjoint from epistemes or carriers: an episteme can concern another episteme or itself. Preserve the distinction among the subject, the account about it and its expression or carrier in the relation being asserted. Rename or split only where the designation hides that distinction.

**M-2 (Classified-kind anchoring).** The head noun names the classified FPF kind or exact subject construction: exact local system-role kind, `U.SystemRoleAssignment` occurrence, Method, Work, Characteristic, Capability, constraint claim, `U.Commitment`, publication form, service-access relation, service-offer record, exact source or practice boundary, local-use designation, or another direct FPF value. Bare *role* first uses `E.10.ROLE`; no free-floating metaphor, bare `Service`, bare `Context`, or bare `Requirement` head passes by lexical shape.

**M-3 (Family congruence).** Where eligibility clarity is needed, add the exact subject-specific characteristic or `SystemRoleAssignmentStateRelation` as a separate qualifier for the current value; do not hide either in a system-role-kind name. Do not turn standards, requirements, evidence, or status labels into `...SystemRole` names, and do not fake families with bare metaphors such as `RowPlane`, `senseFamily`, or `...Lane`.

**M‑4 (Run and description split).** Use **`U.Work`** for the admitted kind. To identify a particular execution, establish the occurrence under A.15.1. Treat `recipe`, code, diagram step, procedure, or document form as recognition evidence only: classify a claim-bearing episteme as `U.MethodDescription` only when its EntityOfConcern is one admitted `U.Method` and its claims pass the A.3.2 substantive-description threshold; keep the method, representation, publication form, plan, and Work occurrence separate.

**M-5 (Kernel parochiality).** `KernelToken` names carry **no domain nouns**. Recover domain markers under the objects and rules that define them. Use `ContextToken` only after the exact local source, practice, scheme, meaning, and receiving use are recovered; use A.19 `CharacteristicSpace` only after its named `U.Characteristic`, declared CSLC scale, and exact receiving use are current; use A.2.5 `SystemRoleAssignmentStateRelation` only when that direct predicate obtains. Lexical shape establishes none of them.

**M‑6 (Vacuity ban).** Avoid vacuous heads (*Thing, Event, Process, Resource*). Use established U-kind heads such as `U.Holon`, `U.Work`, and `U.Method`.

**M-7 (Notation independence).** Show how to identify the subject and apply the defining rule independently of incidental notation or tools. Try another suitable notation or tool where available (§7.2, E.5.2). If a distinction is no longer visible, check the original or another source for it before applying the name. Distinguish a loss in the new display from a change to the definition.

**M-8 (Collision and uniqueness).** Before admitting a token, perform **full-text** and **Reserved-Names** checks; a token colliding with another FPF meaning is not admitted (cf. MG-DA-T5).

#### E.10:8.5 - Alias hygiene

Aliases are permitted only in one named local source or practice glossary under an effective scheme and explicit local meaning claim. Each alias points to one Tech designation; it does not assert semantic equivalence or a Bridge. No global aliases.

#### E.10:8.5a - Entry lexeme support and lexical-query discipline

Public first-entry scenario text, ToC query rows, local Problem-frame recognition text, or worked entry comparisons in `E.11` may use one compact **entry lexeme cue** block when the lexical issue changes the first useful FPF entry.
That cue block should not be copied into every pattern body by default.
Keep it instead in:

* FPF `readme` section,
* `E.11` public-entry positions,
* worked entry comparisons in `E.11`,
* `Table of Contents` query rows,
* or one bounded lexical-query record governed by `F.17`, `UTS`, or `F.18`.

This block remains one editorial lexical-query set.
It does not mint names, aliases, durable U-kinds, bridges, or semantic equivalences
by itself.
When visible, it should distinguish at least:

* canonical label,
* plain-language twin,
* domain alias,
* lexical-query cue,
* rejected cue,
* false friend or inadmissible synonym.

Minimal visible lexical-query shape may therefore use one compact field set such
as:

```text
canonical
noncanonical_visible (mark each plain twin or domain alias)
domain_query_examples (search cues)
forbidden_aliases (distinguish rejected cues and false friends)
```

Ordinary lexical-query support should stay compact:

* ordinary `Table of Contents` rows: prefer `2-5` query phrases;
* ordinary `README` scenario or `E.11` entry-distribution cues: try phrases from the work before the reader knows the pattern name. What other task might the same words suggest? Compare the visible entries with and without each cue. Keep the phrases and warnings about false friends that best help distinguish the results readers need (E.11 §§4.6.1–4.6.3).
* fuller lexical sets belong under `F.17, F.18, and E.10` only when one
  naming, alias, bridge, or collision claim exists.

Lexical support should increase entry precision, not maximize keyword recall.
The same boundary should be kept explicit in lexical support:

* `lexical_hook` is not one alias;
* one alias is not one canonical name;
* one search cue is not one semantic equivalence;
* one `entry_orientation_label` is not one `RelationKind`.

Language-specific query cues may be added as entry-lexeme support.
They do not become canonical names, aliases, or semantic equivalents unless
an accepted F.18 naming settlement admits that use; otherwise keep the phrase as ordinary
local query wording. Such a practitioner phrase may help recover a
canonical FPF pattern while remaining lexical-query support only.

#### E.10:8.6 - Compatibility with USM (acts and tokens)

**Token class and use.** Determine the class of the token, the setting of its use and the applicable `AllowedScopes` policy. A claim made by a LexicalAct has its own claim scope. A capability to perform the Work can have a work scope.

For an individual use, test the slice for that use. For a standing permission, check coverage as set out in §7.5.

Example: use of a `KernelToken` in a locally scoped constraint is admitted only under the exact scheme and allowed-scope rule; an alias adds no Bridge. Keep logged performance assertions separate from the MethodDescription's method-side claims, even when one file presents both.

#### E.10:8.7 - Acceptance and regression checks (LEX and USM)

* **SCR‑MOR‑S01 (Suffix whitelist).** Every normative token with a reserved suffix matches § 8.1 row semantics and passes EntityOfConcern and Description-episteme boundary and specification-use gates.
* **SCR-MOR-S02 (Kernel exclusions).** KernelToken names contain none of the inadmissible suffixes from section 8.2.
* **SCR-MOR-S03 (Prefixes).** Reserved prefixes obey § 8.3; no local glossary, source, scheme, or use mints `U.*`.
* **SCR-MOR-S04 (Run and description gate).** `U.Work` names the kind. A claim that a particular performance occurred needs the occurrence basis under A.15.1. Actual participants and results retain their own assertions and relations; they do not become MethodDescription fields or the Method.
* **SCR‑MOR‑S05 (Collision).** Full‑text + Reserved‑Names checks pass (no other sense of the token elsewhere).
* **SCR‑MOR‑S06 (Object‑of‑talk).** Heads pass M‑2; no bare metaphors as heads.
* **RSCR-MOR-E01 (DevOps firewall).** Tool and file suffixes stay in local glossaries or operational configurations; none leak into KernelToken names.
* **RSCR‑MOR‑E02 (USM compliance).** Apply §7.5 to the proposed use in its register and setting.

#### E.10:8.8 - Autonomy lexicon (L‑AUTO )
**Recovery cues in FPF-governed autonomy claims:** unresolved “validity”, “actor” or “agent”, “kill switch”, “process” for behavior, and “envelope” used **as scope**. Apply the relevant recovery only when the claim is unclear; ordinary and already precise uses remain available.

**Recovered values when the claim needs them:** *Scope (G)* for epistemic scope; *WorkScope* for capability bounds; an independently admitted `U.System` when an actor's systemhood matters. When a precise Agent or performed-Work claim is current, use A.13 for the exact local agential kind and criterion, classification, obtaining assignment, any scope, working situation and window required by the use, and adequate core evidence; require a characteristic profile only when its Grade, autonomy, criterion-dependent, profile, or assurance use consumes it.

For a performed-Work claim, use A.15.1 after A.13 to independently admit the dated Work on the basis of its actual performer, Method, time, and containment facts. Add F.6 only when the wording or receiving use expressly consumes precise assignment-bound attribution through the same obtaining A.13 assignment; F.6 identifies neither assignment nor performer.

A missing or failed attribution alone leaves independently admitted Work intact; recheck any A.13 or A.15.1 premise invalidated by the same finding under A.15.1:4.1. Use a `...SystemRole` designation only when that classification matters. Name an override *SpeechAct* under the applicable protocol (E.16 S4). Distinguish the means of requesting a stop from the response. Use *SafeStop* only for the stop defined by the applicable rule. When reporting its effect, check what activity ceased and what continued.

**Named prefixes (policy and registry):**
* `aut:` for AutonomyBudgetDecl fields (e.g., `aut:action_tokens`, `aut:risk_bands`);
* `guard:` for guard checks bound to `AdmissibilityConditionsId`;
* `ovr:` for override SpeechActs (`ovr:PauseAutonomy`, `ovr:ResumeAutonomy`, …).

**Notes.**
1) Scope-sensitive guards preserve every selector declared for their admission use. Add a **Gamma_time** point, interval or policy when time changes membership; do not invent a temporal selector for an atemporal slice.
2) Proper names of patterns and components that already include “Agent” or “Agency” (e.g., *The Agential Role & Agency Spectrum* in A.13 and *C.Agent-Tools-CAL* in C.24) are permitted as **titled terms**; recover a bare “agent” when its precise agency claim is unresolved.

#### E.10:8.9 - LEX-CHR-STRICT — Reserve *Characteristic* for CSLC-measurable aspects

**Intent.** Prevent calling **non-measurable** objects (sets, statuses, scopes, policies, bridges, contexts, guards) “characteristics”.

**Rule L-CHR-S1 (Reservation).** Use **Characteristic** for a declared measured aspect with its CSLC Scale and admissible values. State a Unit where applicable. Declare a preference rule when the use evaluates desirability; describing or comparing magnitudes needs no preference rule (C.16 and A.17–A.18).

**Rule L-CHR-S2 (USM).** `U.Scope`, `U.ClaimScope (G)`, and `U.WorkScope` are **USM scope objects**, not Characteristics or CHR components of a `CharacteristicSpace`.

**Rule L-CHR-S3 (Status).** Episteme statuses, `SystemRoleAssignmentStateRelation` occurrences or assertions, deontic statuses, and epistemic statuses are not Characteristics by label alone; each remains governed by its direct pattern.

**Rule L-CHR-S4 (Lexical classifiers).** Keep a lexical classifier or tag under its classification rule: a local classification function and value set, source wording, representation element under its direct pattern, example or alternative set, status or state-frame value set, local kind or classifier, or another construction defined for that classifier. Call it a `U.Characteristic` only when that characteristic and one CSLC scale are declared. Do not default the residue to `Facet`, attribute, or another umbrella kind.

**Checks.**
- **CC-L-CHR-1.** `scope characteristic(s)` is banned in Kernel and local-use Tech wording.
- **CC-L-CHR-2.** `CharacteristicSpace` near `Scope` is a cue to inspect the claimed relation. Reject wording that treats a scope as a CHR component. A scope may qualify use of a characteristic space while remaining a distinct USM scope object.
- **CC-L-CHR-3.** Kind-preserving repair: `F–G–R characteristics` → `F–G–R components` only when the recovered kind is component rather than characteristic.

#### E.10:8.10 - LEX-QA-1 - Using terms with the `-ility` and `-ilities` suffixes

**Rule.** For a term ending in **-ility** or **-ilities**, first check what the practitioner means. *Probability*, *admissibility* and *ability* can concern a mathematical value, a condition or what someone can do. Use the rule for that subject. In an engineering quality claim, start with **Availability**, **Reliability**, **Security**, **Safety**, **Scalability**, **Maintainability** or **Usability** as a **Quality‑Family label**. Establish which aspects the claim depends on before naming a CHR **Characteristic**.

**Authoring choice:**
- Keep ordinary praise or quoted wording ordinary when it carries no FPF-governed claim; use C.16.Q if the evaluative meaning remains hidden.
- Use one named `U.Characteristic` and its declared CSLC Scale when that one measure carries the engineering quality claim.
- Use C.25 Q-Bundle-shaped claim content when the claim, its required grounds or its use depend on several contributors together. Preserve their distinct roles even when they use the same scale. Include only the load-bearing measures, scopes, windows, mechanisms, statuses and evidence.

**Rationale.** Scope is **set-valued** (USM) and **not** a CHR measurement. Q-Bundle mechanism and status fields carry mechanism references, control presences, certification states, or other status values admitted by their specific patterns; they are not generic governance records or measurements. Claim scope, work scope, CHR measures, qualification window, mechanisms, status values, and evidence keep their own kinds even when one Q-Bundle authoring structure coordinates them. (A.2.6 § 6.2; A.6.1; C.16, A.18, and C.25).

