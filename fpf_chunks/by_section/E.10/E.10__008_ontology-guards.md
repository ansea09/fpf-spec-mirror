---
chunk_kind: "child"
pattern_id: "E.10"
pattern_title: "Unified Lexical Rules for FPF"
section_id: "E.10:6"
section_title: "Ontology Guards"
source_path: "FPF-Spec.md"
output_path: "by_section/E.10/E.10__008_ontology-guards.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "E.10 — Unified Lexical Rules for FPF"
  - "E.10:6 — Ontology Guards"
line_start: 124519
line_end: 124703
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

### E.10:6 - Ontology Guards

#### E.10:6.1 - Tech register ontology guards

> **Purpose.** This section stabilises the Tech register of the kernel lexicon by enforcing head-anchored naming, explicit kind naming, EntityOfConcern and Description-episteme boundaries, specification-use morphology, guarded use of bare *role*, exact `SystemRole` compounds, and subject-specific recovery of Domain wording. It aligns with **E.10.D1**, **F.4 SystemRoleKindDescription**, **A.2.5 SystemRoleAssignmentStateRelation**, **A.2.7 SystemRoleKindRelationStructure**, **F.11 Distinguish Method, MethodDescription, Work and Outputs**, and **F.17 UTS**. **Scope:** Guidance is register-agnostic and applies across the FPF. Apply Minimal Generality and Domain Anchoring (MG-DA, §7) to proposed names.
>
**Onto1 — Head‑anchoring**  *(use Kernel heads + pass LEX.TokenClass, EntityOfConcern and Description-episteme boundary, and specification-use gates)*
* **Rule:** The **head noun names the recovered object or relation and makes its kind or use clear**. A kind head such as `System`, `Holon`, `Work`, `Episteme`, `Characteristic`, `Method`, or `TransformationFlowStructure` requires its governing membership basis. `Description` can name an independently identified episteme in descriptive use; `Spec` can name that episteme when specification use is admitted. Neither suffix admits a new kind. `Profile`, `Card`, `Pack`, and `Dashboard` retain the object or form defined by their applicable pattern. `SystemRole` is allowed only as the common compound inside one concrete local system-role-kind designation such as `ReviewerSystemRole`; bare *role* remains a recovery trigger rather than a kind head.
* **Figurative heads** with obvious overload (“Tradition”, “family”, “process”, “function”) are not admitted in the kernel. Plain twins are admitted only with a one-to-one Tech mapping and declared **`LEX.TokenClass`** for the Tech token. They appear in the Plain register as one-to-one mappings to a Tech token, not in the Tech register.
  * **Do:** `IncidentDashboard`, `MethodSpec`, `TraditionProfile`, `TransformationFlowStructureDescription`.
  * **Don’t:** `IncidentBoard`, `TDD Tradition`, `Production Process` (kernel), `Service Function` (kernel).

 **Onto2 — EntityOfConcern and Description-episteme boundary and specification-use morphology**  *(ref. E.10.D2)*
* **Rule:** A term for the EntityOfConcern uses the bare head for the FPF kind under concern: `Method` or `Characteristic`. **`…Description`** may name an independently identified episteme in descriptive use under C.2.1 and E.10.D2. The suffix creates no generic Description kind; a specialized dependent kind additionally needs its own membership rule.

  In particular, a claim-bearing episteme is `U.MethodDescription` only when its EntityOfConcern is one admitted `U.Method` and it makes at least one substantive claim about that method as a way of doing. `Algorithm`, code, pseudo-code, recipe, procedure, diagram, or other expression form first remains source wording, a representation under its applicable pattern, or a publication expression; C.29 applies only when mathematical-lens use is current; none establishes that membership.

  A qualifying Description episteme appends **`...Spec`** only after a named specification-use gate grants that use. Thus `MethodSpec` is available only when the same episteme passes both A.3.2 membership and the E.10.D2 specification-use gate; formal language, pseudo-code, or bundled tests alone settle neither condition.
* **Formal descriptions.** A mathematical or physical theorem can serve a bounded specification use. Identify its checkable claims and name a means capable of checking them in the intended use (C.2.1 §6). Establish separately when those checks govern acceptance.
* **Extension:** Apply the same morphology to non-method EntitiesOfConcern where appropriate: `TransformationFlowStructureDescription`, `TransformationFlowStructureSpec`, `SystemDescription`, and `SystemSpec`.
* **Do:** `SamplingMethod` - `SamplingMethodDescription` - `SamplingMethodSpec`.
* **Don’t:** `SamplingAlgorithm` (when the passage only states the sampling goal), `SamplingProcessSpec` (head not signalling kind).

**Onto3 — System-role kinds, assignments, and carrier-relation separation** *(ref. E.10.ROLE, A.2, A.2.1, F.4, F.5, C.2.1, C.2.P, E.17, E.24.PUB, A.10, and C.35)*
* **Positive distinction:** A system role is an exact local kind for entities already admitted under A.1 as `U.System`. C.3 recovers it through the candidate domain, operative work-facing membership condition, intended member/non-member boundary, and continuity rule. A practice or source reference locates the definition or signals a comparison; it does not identify the kind. Its Tech designation ends in `...SystemRole`, for example `ReviewerSystemRole`. The name creates no admission, assignment, agency, capability, or Work.
* **Assignment rule:** A system-role assignment is an obtaining occurrence of one directly declared species under `U.SystemRoleAssignment`. The species declaration defines `HolderSystemSlot`, the exact local system-role-kind domain of `AssignedSystemRoleKindSlot`, any other participant meanings, its predicate, applicability, and occurrence-identity rule. The occurrence supplies the actual holder System, assigned-kind value, any other participant values, and extent. A source, interpretation, taxonomy, scheme, description, or display is not automatically an assignment participant; name it separately only when the assignment claim depends on it.
* **Readable example:** `Under the JournalReview practice, TeamAlpha is classified under ReviewerSystemRole because it can supply the substantive review judgment required by that practice.` Add `ReviewAssignment-42` only when the assignment matters and both its directly declared species and obtaining occurrence are recoverable.

  If performed Work is current, point first to its independently complete A.15.1 occurrence basis. Add F.6 only for a separately claimed precise assignment-bound attribution. For such a precise assignment-bound attribution, the performer, Method, time, containing System, assignment occurrence and F.6 attribution must be recoverable. A short sentence can omit an identifier its recipient does not need.
* **Carrier rule:** **Carrier** is not a free holon or system kind. Recover the direct carrier relation: under E.17 and E.24.PUB, identify the physical or digital carrier independently and recover its actual `PublicationExpressionBearingRelation` to the particular expression; identify any reusable form and its expression-conformance relation separately.

  If a reusable carrier-relation declaration is separately current, `PresentationCarrierSlot` remains the declaration-local `SlotKind` of one A.6.5 `SlotSpec` and is not the carrier or relation. Other exits are a file, transport, rendering, front-end, or access-carrier relation under E.17; evidence or source-currentness carriage under A.10 or G.11; generated or produced carriage under C.35; or a named episteme-symbol carrier relation independent of any system-role assignment.
* **Source-word rule:** Job titles such as *reviewer*, *owner*, and *lead* remain Plain or quoted wording until the current claim is recovered. Use `E.10.ROLE` for an ambiguous claim-bearing *role*. Use `...SystemRole` only for an exact local system-role kind, and preserve *owner* when an actual architectural, organizational, policy, source, or responsibility ownership relation is what the sentence states.
* **Do:** `ReviewerSystemRole`; `ReviewAssignment-42 : U.SystemRoleAssignment`; `LeanTraditionCarrier` only when its direct episteme-symbol carrier relation is declared.
* **Don’t:** `Reviewer` as a U-kind, `ReviewerCarrier` for an assigned system, an unqualified `...Role` Tech head, or `Carrier` as an unstated system kind.

**Onto4 — Recover what *domain* means in this use**  *(ref. E.10.D1 and F.17)*
* **Rule:** The word *domain* does not create a kernel kind, catalogue mark, family, bundle, or inheritance relation by spelling. Recover what *domain* names in the current claim—for example, a DPF subject, discipline, source-defined field, model domain, market, physical region, or policy extent—or keep it as ordinary prose when it carries no FPF-governed use.
* **Local-meaning rule.** When a durable domain expression carries source-local meaning, identify its exact source edition, effective `ReferenceScheme`, local expression, local-sense claim, and any obtaining basis relation. Create an F.17 `SchemeSenseCell` only when a named receiver needs a stable address. Use F.9 only for an independently obtaining Bridge between distinct exact cells; state any proposed use separately.
* **Discipline boundary.** Use `U.Discipline` only when the claim satisfies the pattern that defines that kind. A domain label, shared vocabulary, or UTS row does not establish discipline identity.
* **DPF boundary.** A DPF states its domain subject, intended audience and use, source basis, scope, and qualification window under `E.4.DPF`; it need not invent `DomainFamily`, `DomainBundle`, or a list of Context identifiers.
* **Do:** “The Clinical Safety DPF addresses adverse-event analysis and device-labelling decisions for the stated audience and scope.”
* **Don’t:** infer `ClinicalSafetyDomain`, `DomainFamily`, or `DomainBundle` as a kind from that wording.

**Onto5 — Always state what the term names**
* **Rule.** The definition or first line of a gloss states the FPF kind or object named by the term—for example, a `U.Holon`, `U.System`, `U.Episteme`, `Profile`, exact local system-role kind, `U.Work` as the admitted kind or a Work occurrence admitted under it, `Characteristic`, or direct carrier relation.
* **Do:** “**Kind named:** `ReviewerSystemRole` — the exact local kind for systems admitted under A.1 that can supply the substantive judgement the JournalReview practice calls for. Its member/non-member boundary and continuity rule are recoverable under C.3; the named review practice locates that definition. A concrete assignment names its directly declared species and one separately obtaining occurrence under `U.SystemRoleAssignment`.”
* **Don’t:** “Reviewer — a person who …” (blurs the kind named).

**Onto6 — Bans and ontology recovery hints**  *(mirror E.10 § 9 L-rules; do not duplicate tables; not a substitution table)*
* `process`, `procedure`, `workflow`, `function`, or `activity` -> first recover the wording family: change-situation wording applies `A.3.4.P`; function-like wording applies `A.6.F`. Possible recovered values include `U.Method`, `U.MethodDescription`, `U.WorkPlan`, one dated Work occurrence admitted under `U.Work`, a separate episteme about it, `U.Transformation`, and `TransformationFlowStructure`. Choose among them only after naming the object, any obtaining method-side or other relation and its participants, the relevant declaration or representation use, or the claim kind and the pattern that defines it.
* `tradition` or `lineage` -> recover the exact historical-continuation, source-use, method, edition, derivation or provenance claim under its subject pattern. Under C.20 these may remain ordinary auxiliary values or C.3 project-local kinds; the label alone admits no public U-kind or Tech designation.
* `domain` -> apply Onto4: name the actual domain subject, source or practice boundary, effective scheme, discipline claim, DPF scope, or ordinary use that matters here. Do not infer `DomainFamily`, `DomainBundle`, `ContextId`, or a UTS row from the word.
* `…CarrierRole` used for an assigned System -> start with `E.10.ROLE`; recover the holder System, local `...SystemRole` kind, A.2.1 assignment occurrence, and its declared species only when the passage asserts those facts. Recover carrier, source relation or source-local meaning, interpretation, publication, evidence-use, and Work claims through their own relations.
* ambiguous *owner* wording -> recover the precise relation or other claim being made—for example, an architectural, organizational, policy, source-maintenance, responsibility, authority, commitment, or work-facing claim. Keep *owner* when that precise ownership relation is current; use a `...SystemRole` designation only when the recovered object is an exact local system-role kind.
* job titles (`owner`, `lead`, `champion`) in the Kernel -> keep them in Plain or quoted wording until the claim is recovered; use exact `...SystemRole` designations only for admitted local system-role kinds.
* **Do:** `ReturnsTransformationFlowStructureDescription`; `LedgerTeam is classified under LedgerCustodianSystemRole`, with any exact assignment, responsibility, authority, source-maintenance, or interpretation relation stated separately when current.
* **Don’t:** `Returns Process`, `TDD Tradition` (kernel), `Ledger Owner` (underspecified).

**Worked mini-examples across arenas.** These names illustrate morphology only. Every `...MethodDescription` presupposes one claim-bearing episteme whose EntityOfConcern is one independently admitted `U.Method` and whose claims pass A.3.2; every `...Spec` also presupposes its subject-specific specification-use gate. The label establishes neither condition.

Use Onto3 to distinguish eligibility from an actual assignment. In the table below, first cover the proposed names. What does the source cue let you establish about the performer? Compare your reading with the candidate labels. Their endings show how to name a distinction once established. Read each candidate System label and candidate local system-role-kind label separately. Before asserting classification, pass C.3 and A.2; before saying an assignment obtains, admit the holder System and establish both the A.2.1 occurrence and its declared species. A schedule, place, office, desk, title, source or practice cue, taxonomy, scheme, or interpretation episteme supplies none of those facts by wording.

| Arena | Morphology examples | Candidate system label | Candidate local system-role kind | Separate source cue or ambiguity | Avoid |
| --- | --- | --- | --- | --- | --- |
| Software engineering | `BuildTransformationFlowStructureDescription`, `CIHarnessSpec` | `RepoTeam` | `MaintainerSystemRole` | `RepoX` is a repository or source cue; name the exact maintenance practice or source edition only when it changes the claim | `Build Process`, `Repo Owner` |
| Applied research and experimentation | `SamplingMethodSpec`, `CalibrationLineageCarrier` | `ReviewPanel` | `ReviewerSystemRole` | `GrantCallY` is a source cue; name its edition and review practice when they matter | `Sampling Algorithm` (for a statement of the goal alone), `Lab Owner` |
| Production and service management | `ShiftWork`, `SafetyOfficerSystemRole` | `TeamAlpha` | `SafetyOfficerSystemRole` | name the exact plant-operations practice, source, or working situation if it changes the claim | `Safety Officer` as a U-kind, `SafetyDomain Governance` |
| Operations research and optimisation | `RoutingMethodDescription`, `CostCharacteristic` | `AnalysisGroup` | `ModelStewardSystemRole` | `ORProgram` is a source or practice cue; recover the exact use that changes the claim | `Routing Function`, `Model Owner` |
| Healthcare and clinical ops | `CarePathwayTransformationFlowStructureDescription`, `MedicationAdministrationWork` | `DrK` | `AttendingPhysicianSystemRole` | name the exact ward practice, source, or clinical situation if it changes the claim | `Care Process`, `Ward Owner` |
| Finance and accounting | `ReconciliationMethodSpec`, `JournalPostingWork` | `TreasuryTeam` | `TreasuryStewardSystemRole` | name the exact book, source edition, or treasury practice if it changes the claim | `Reconciliation Process`, `Account Owner` (underspecified) |
| Legal and compliance | `RetentionPolicySpec`, `InvestigationWork` | `PrivacyOffice` | `DataProtectionOfficerSystemRole` | name the exact policy source, organization practice, scope, and edition when they matter | `Compliance Function`, `Data Owner` (underspecified) |
| Cloud and IT operations | `IncidentTransformationFlowStructureDescription`, `RunbookMethodSpec` | `OnCallEngineerTeamSystem` | `OnCallEngineerSystemRole` | `OnCallRotation` is schedule or roster wording under L-SCHED, not a holder; name the exact service source, operating practice, or situation if it matters | `Incident Process`, `Service Owner` (underspecified) |
| Logistics and supply chain | `PickingWork`, `RoutingMethodSpec` | `DispatchTeamSystem` | `DispatcherSystemRole` | `DispatchDesk` is an ambiguous desk label, not a holder; name the exact hub practice or scope if it matters | `Picking Process`, `Fleet Owner` |
| Construction and civil engineering | `PermitAcquisitionTransformationFlowStructureDescription`, `InspectionMethodSpec` | `SiteInspectionTeamSystem` | `SiteStewardSystemRole` | `SiteOffice` is an ambiguous place or office label, not a holder; name the exact project lot or site practice if it matters | `Inspection Process`, `Site Owner` |
| Emergency response | `TriageMethodDescription`, `EvacuationTransformationFlowStructureDescription` | `ResponderSystem-17` | `IncidentCommanderSystemRole` | `IncidentLead` is title-like role wording, not a holder; name the exact incident situation or response practice if it matters | `Triage Function`, `Incident Owner` |
| Agriculture | `IrrigationTransformationFlowStructureDescription`, `SoilSamplingMethodSpec` | `FieldTeam` | `FieldStewardSystemRole` | name the exact plot, source, or field practice if it changes the claim | `Irrigation Process`, `Field Owner` |

**Checklist before minting a KernelToken**
* Head noun signals kind (Onto1).
* EntityOfConcern and Description-episteme boundary and specification-use morphology correct (Onto2).
* For a local system-role kind, identify its membership condition. For an assignment claim, establish its holder and the obtaining assignment. For a carrier claim, identify the applicable direct carrier relation (Onto3).
* Any action-changing Domain wording recovers its subject, use, and applicable pattern; a durable local expression uses F.17 only when its source-local meaning or public term row is current (Onto4, Onto6).
* Object‑of‑talk declared (Onto5).
* SCR-LEX rewrites checked for current system-role-kind, direct assignment-species, and carrier-relation separation (Onto6).
> **Note on registers.** A technical designation first names a value admitted under its own subject pattern. A Plain twin then names that same value under §6.2. Tradition or lineage wording follows C.20's exact-subject and relation recovery; the words alone identify neither an episteme about epistemes nor a public kind.

**Onto‑Deon — Deontic lexicon guard (Core register)**

**Rule.** Recover what **standard** names before choosing a Tech head: a normative document and its compliance use, a measurement reference, or another established subject. A speech act that institutes an obligation is a separate claim under its own pattern.

For interface and boundary invariants concerning things such as holons, interfaces, and ports, name the exact invariant, compatibility condition, compliance profile, acceptance specification, or interoperability profile by value—for example `InterfaceCompatibilityCondition`, `ComplianceProfile`, `AcceptanceSpec`, or `InteropProfile`. State any promise or commitment separately; naming does not make it a property of the thing.

For a normative document, identify the episteme, the criteria it states and the compliance use that gives them force. A metrological measurement standard can instead be a measuring system, material measure or reference material used to realize a quantity with a stated value and uncertainty ([VIM3:5.1](https://jcgm.bipm.org/vim/en/5.1.html)).

Rename a `…Standard` designation only when its head obscures the recovered subject or conflicts with the applicable naming rule. Keep that subject distinct from a description of it, any publication occurrence and any separately established duty.

**Rewrite hints (Tech → Tech).**
 `publication Standard` → `publication standard`;
 `frame Standard` → `frame standard`;
 `measurement Standard` → `measurement standard`;
 `Method Interface Standard (MIC)` → `Method Interface Standard (MIS)`;
 `Boundary-Inheritance Standard (BIC)` → `Boundary-Inheritance Standard (BIS)`.

**Rationale.** The same word can name a normative account, a measurement reference or another subject. Recover its kind and use before naming it. Analyse deontic acts through the Gov lens; `ReferencePlane` retains `{world | concept | episteme}`.

#### E.10:6.2 - Twin‑Register Discipline (Tech and Plain)

**Plain twin (LEX).** A registry entry pairing the **authoritative Tech designation** with a **display-only Plain designation** for one named value under one stated local meaning and effective `ReferenceScheme`: an admitted durable U-kind, C.3 `U.Kind`, Concept-Set row, imported signature symbol, or another value whose kind and definition are already known. The LEX registry checks the pairing under **PTG (Plain Twin Governance)** and identifies it by `Twin-Map ID (LEX)`. Create an F.17 `SchemeSenseCell` only when stable reuse or another named receiver needs an exact address. *“Plain twin” ≠ the **Plain register** (the register is where twins may be used; the twin is the 1:1 mapping).*
**Convention.** In this spec, **Plain** (capitalized) names the register; **plain twin** (lowercase) names the 1:1 mapping entry.

> **Rule R-0 (Registers).** Every Kernel and extension-pattern concept has a **Tech designation** used in testable semantic clauses and may have one **Plain designation** for a stated didactic use. The Plain designation is admitted only when it names the same value under the stated local meaning and effective scheme; it does not create another value, cell, kind, or relation.

##### E.10:6.2.1 - Choosing a plain twin

The rows offer candidates for distinct uses. Apply §6.2.2 before admitting a pair. Would the same things qualify in the reader’s inference? For `U.System`, *machine* or *team* can narrow the kind. Use those words to name the particular systems where appropriate. Give an admitted twin its required head and gloss on first use.

| **Tech (authoritative)** | **Plain (didactic)**                        | **Notes and guards**                                                                           |
| ------------------------ | ------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `U.System`               | system (system kind)                        | Bare “service” is **never** a safe Plain twin for `U.System`. Apply L-SERV only when a relied-on use hides the concrete subject or next route, then use `A.6.P:4.11a`. A quotation or example needs recovery if the reader’s inference turns on that meaning. Avoid “service-instance”; after recovery use “system instance”, “service access point”, “service offering”, or another head phrase supplied by the pattern for the recovered claim. |
| `U.Episteme`             | account (episteme) | For the local gloss identify the claims, their subject and the scheme for interpreting them (C.2.1 §4.1). A document, dataset or model may express a particular account. Check what the term would exclude before using it for the kind. A bound paper volume may be called a document, but its mass belongs to the carrier. For the claim its pages express, identify the content and its interpretation (A.7).                                              |
| `U.Method`               | way of working (method)                | Do **not** call this “process” (L‑PROC).                                                     |
| `U.MethodDescription`    | account of how one identified method is done | `recipe`, `SOP`, `playbook`, `code`, and `spec-text` are recognition cues, not automatic twins. Use this pair only after the claim-bearing episteme has one admitted `U.Method` as its EntityOfConcern and passes A.3.2's substantive-description threshold; call out **Spec** separately only after the E.10.D2 gate. |
| `U.Work`                 | work (work kind)                           | This plain twin names the admitted kind only. A run, execution, activity, job, or case can name one Work individual only after A.15.1 grounds that occurrence; show an explicit occurrence name and the head **work occurrence** rather than reusing the kind twin. |
| one exact local `...SystemRole` kind | reviewer (system role), maintainer (system role) | Local kind for entities independently admitted as `U.System`. On first use, say which systems can count, what work-facing condition separates members from relevant non-members, and what changes preserve that distinction. A practice or source reference may help readers find or compare the definition; it does not identify the kind. The Plain wording creates no system admission or assignment. |
| `U.PromiseContent`              | service promise clause (promise content), subject to §6.2.2         | Never equate to provider system or API (L‑SERV).                                             |
| Holder capability (A.2.2) | ability, capacity (within bounds) | The System's actual ability under stated work conditions and attained bounds. An account has that holder as its subject and states the ability proposition in its content. The assertion, its support and demand-fit remain separate; no additional capability kind is admitted. |
| `U.Dynamics` | account of change (dynamics) | Use the local gloss to identify a claim-bearing account that specifies both the state space and the transition law of the changing subject (A.3.3 §4.1). Someone may need just the law, the subject’s ability or the method of changing it. Name that separately. |

**R‑1 (Plain first-use).** Give the Tech label at first use in a section. Establish membership before applying a kind label. Where a Plain twin helps, introduce it under CC‑TWIN‑7.

**R-2 (No unpaired Plain in CC).** Conformance Checklists use **Tech labels** only.

A source or practice may use local aliases in its glossary. Each alias points to one Tech designation under an effective scheme and an explicit local meaning claim. Create a `SchemeSenseCell` only when a named receiver needs a stable address; use F.9 only when an actual relation between distinct exact cells is current.

A plain twin (reader-friendly label) preserves the named value, local meaning, scope, and reader expectations of the Tech designation; it is **display-only** and **local to the stated source, practice, scheme, and use**.

* **Tech name (tech)** — the canonical, kernel-conformant label used in **normative** clauses (for example `U.SystemRoleAssignment`, `TransformerSystemRole`).
* **Plain twin (plain)** — a didactic **display alias** permitted in **expository** prose and UI display only for the stated local meaning and use.

> **Principle:** *The Tech designation names the value; a Plain twin may not change that value or its stated local meaning.* Locality comes from the named source, practice, effective scheme, and use. A Bridge is added only when its F.9 predicate obtains.

##### E.10:6.2.2 - Plain Twin Safety constraints (normative)

**CC‑TWIN‑1 - One‑to‑one and local.**
Each Tech designation has **at most one** plain twin for one stated local meaning and didactic use; that plain twin points to at most one Tech designation in the same use.

**CC‑TWIN‑2 - Sense‑equivalence proof.**
A plain twin names the **same value under the same local meaning claim and effective scheme** as its Tech designation. If the naming decision cites an F.17 `SchemeSenseCell`, both designations must lead the reader to that sense under that scheme. When addressing each expression in its own right, retain its exact `LocalExpression` in the cell. Distinct expressions give distinct cells even for the same local meaning. The registry notes include at least one counterexample showing how the twin could be misread and why the stated use still passes.

**CC‑TWIN‑3 - Head‑term discipline (HND).**
The plain twin preserves the **head term** of the Tech name or appends an explicit bracketed head on **first use**:

* A Plain twin for one exact local system-role kind keeps **“(system role)”** and names its Tech designation on first use. Bare *role* is not a Plain twin for a universal kind. When *service* or *access* still hides its object or relation, follow L-SERV and A.6.P:4.11a; after recovery, keep that object's or relation's head. Methods keep **“(method)”**, `U.Work` as a kind keeps **“(work kind)”**, one Work individual keeps **“(work occurrence)”**, a separate episteme about it keeps **“(work record)”** only when its Tech name denotes that record, and Capability keeps **“(capability)”**.
  *Examples:*
  `TransformerSystemRole` → “**Transformer (system role)**”,
  `U.PromiseContent` → “**service promise clause (promise content)**”. Add “post-op monitoring” only to identify a particular promise. An exact access relation → “**service access (access relation)**”,
  `U.Work` -> **work (work kind)**; `PumpInspection_2026-07-22T0900` -> **inspection work occurrence**; `PumpInspectionRecord_2026-07-22` -> **inspection work record** only when that Tech name denotes a separate episteme.

**CC‑TWIN‑4 - Kind‑consistent.**
A plain twin does not map across **Kinds** (C.3). If its everyday interpretation can denote a different kind—for example, *Tradition* as organization, corpus, or field—it is admitted only with a bracketed head and a **first-use local gloss** (see CC-TWIN-7).

 **CC‑TWIN‑5 - Ambiguity stop‑list.**
The following base nouns are **reserved** and are not admitted as unqualified plain twins: *Tradition, service, process, function, model, system, method, standard, library, dataset, evidence, activity, task, action*.
They are allowed **only** with an explicit head per **CC‑TWIN‑3** and a **first-use local gloss** (CC-TWIN-7). *(This list may be extended in the registry.)*

**CC‑TWIN‑6 - No cross-local relation by label.**
Plain twins are **not portable by spelling**. Reuse under another local meaning first recovers that exact value, scheme, expression, and local-sense claim. Cite an F.9 Bridge only when its direct relation between distinct exact cells obtains; names alone carry no authority, equivalence, or substitution.

**CC‑TWIN‑7 - First‑use gloss.**
At first occurrence in a document or screen, show a plain twin as **“Plain twin [Tech designation] — local gloss”**, for example:
“**Transformer (system role)** \[**TransformerSystemRole**] — *one local kind for systems already admitted under A.1 and eligible for the stated transformer assignments in `OR_2025`; classification creates neither an assignment nor Work. An assignment claim names both an A.2.1 occurrence and its declared `U.SystemRoleAssignment` species*”.

**CC-TWIN-8 - Normative and didactic placement.**
Use Tech names in **Conformance Checklists, predicates, type signatures, and acceptance clauses**. Reserve Plain twins for didactic use.

**CC‑TWIN‑9 - Twin budget.**
**At most one** plain twin per Tech designation for one stated local meaning and didactic use. Synonym piles are non-conformant because they create uncontrolled vocabulary sprawl (see F.14).

**CC‑TWIN‑10 - Registry entry and DRR.**
Every admitted plain twin has a **registry entry** recording `tech`, `plain`, `referenceScheme`, `localSenseClaim`, `sourceOrPracticeBoundary`, `didacticUse`, `head`, `SenseFidelity`, ambiguity notes, counterexamples, and DRR id. For `SenseFidelity`, record the grounds for the equivalence required by CC‑TWIN‑2. Resolve each expression in its intended passage, including the first-use gloss. Which other reading could change what the reader identifies or believes they may do? Show what in the passage rules it out. If it remains possible, revise the wording or keep the Tech designation. A change opens a **DRR**.

**CC‑TWIN‑11 - Tests.**
Apply the [twin-register checks in F.15 §10](https://fpf.tools/F.15:10) to the expressions as readers encounter them. Check the head, kind, named value, local meaning, placement and conditions of reuse. Apply the stop-list and first-use gloss rules above. When a `SchemeSenseCell` is current, check the exact cell.

