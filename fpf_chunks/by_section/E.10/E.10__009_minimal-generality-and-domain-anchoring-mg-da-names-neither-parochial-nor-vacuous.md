---
chunk_kind: "child"
pattern_id: "E.10"
pattern_title: "Unified Lexical Rules for FPF"
section_id: "E.10:7"
section_title: "Minimal Generality and Domain Anchoring (MG-DA) — names neither parochial nor vacuous"
source_path: "FPF-Spec.md"
output_path: "by_section/E.10/E.10__009_minimal-generality-and-domain-anchoring-mg-da-names-neither-parochial-nor-vacuous.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "E.10 — Unified Lexical Rules for FPF"
  - "E.10:7 — Minimal Generality and Domain Anchoring (MG-DA) — names neither parochial nor vacuous"
line_start: 127463
line_end: 127593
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

### E.10:7 - Minimal Generality and Domain Anchoring (MG-DA) — names neither parochial nor vacuous

> **Principle (MG-DA).** A minted name is **as general as necessary and no more**, and its **head noun is anchored to the FPF kind being named**. First classify the **NameToken** using **`LEX.TokenClass`**, then apply the guardrails corresponding to that class: kernel tokens unify **across domains**; discriminator tokens and existing `ContextToken` values make one recovered local source, practice, scheme, subject, or use legible from the name itself. `ContextToken` is the existing token-class identifier; it denotes no Context object. The name and its definition should let the intended reader distinguish the governed value from a plausible alternative at the scope where the term will be used.

#### E.10:7.1 - `LEX.TokenClass` (meta‑lexical; not a USM Scope)
**Definition.** `LEX.TokenClass : NameToken → {KernelToken | ContextToken | DiscriminatorToken}`.
This is a local lexical classification function on NameTokens with the closed value set `{KernelToken | ContextToken | DiscriminatorToken}`, used by the LEX registry and MG-DA checks. It is not thereby a `U.Characteristic` or a `CharacteristicSpace`; that CHR reading would require a separately named `U.Characteristic` with one declared CSLC scale.
It is **not** a USM scope and carries **no** truth or validity semantics.

#### E.10:7.2 - `KernelToken` — Minimal Generality (MG‑K)
**MG-K1 (Ground the shared meaning).** In the DRR or Glossary note, state what the candidate designates, where the designation will be used and which defining property or relation is preserved in those uses. Test an admissible variation that could change the meaning or the decision. The defining rule may itself establish the full reach. Where a different domain supplies a needed premise, show how it applies there. For an admission or placement decision about a universal-core U-kind, apply A.8:3 and E.24.UK, including their three-domain test or an applicable previous result. A designation for an already defined object retains that object’s admission basis. Use a `ContextToken` only after the exact local source, practice, scheme, meaning, and receiving use are recovered. Use an A.19 `CharacteristicSpace` only when one named `U.Characteristic`, one declared CSLC scale, and the exact receiving use make that construction current; an assignment-state relation remains under A.2.5.

**MG-K2 (No parochial nouns).** Kernel names contain no domain nouns such as *Ticket, Microservice, Patient,* or *Developer*. Domain-looking wording is a recovery trigger, not a destination: it may denote a C.3 local kind, exact system-role kind, system-role assignment, system or architecture object, episteme or record kind, declared Characteristic and scale, source wording, ordinary qualifier, recovered local-use `ContextToken`, or another value whose kind and use are already defined. Bare *role* has no default Tech reading. `SystemRole` appears only inside a concrete local kind designation admitted through C.3 and A.2; lexical shape alone creates neither that kind nor an assignment.

**MG-K3 (No vacuity).** Avoid vacuous heads such as *Thing, Event, Process,* or *Resource*. Use existing U-kind heads such as `U.Holon`, `U.Work`, and `U.Method`.

**MG-K4 (Intent after recovery).** U-kind names and labels for an exact local system-role kind or its F.4 `SystemRoleKindDescription` encode recovered semantic intent rather than notation, implementation, or local-realizer accidents. Algorithm, hardware-form, and recipe-flavor wording is a recovery trigger, not one ontological family: name one `U.Method`, qualifying `U.MethodDescription`, qualified holder-ability claim under A.2.2, `U.Mechanism`, system or architecture object, A.19 `CharacteristicSpace`, A.2.5 `SystemRoleAssignmentStateRelation`, representation under its direct pattern, formal substrate, source wording, or another value only when the predicate for that value is satisfied. Do not use Capability, CharacteristicSpace, assignment-state relation, or mechanism as disposal bins for unlike cases.

**MG‑K5 (Notation independence, SHOULD).** The EntityOfConcern-side kind criterion is separable from any one notation or toolchain.

**MG-K6 (Refactoring safety).** If a name fails MG, record a DRR and apply F.13 **Lexical Continuity and Deprecation** rather than mutating it silently.

#### E.10:7.3 - `DiscriminatorToken` and local-use `ContextToken` — Domain Anchoring (DA-D)
**DA-D1 (kind anchoring).** The head noun names the **FPF kind or exact local construction being classified**—for example *Sense*, *Bridge*, *Characteristic*, *SystemRole*, or another subject-specific head. A concrete local system-role-kind designation may use the `SystemRole` compound, for example `ReviewerSystemRole`; bare *Role* fails this test because it does not reveal whether the claim concerns classification, assignment, participation, declaration, representation, episteme use, or ordinary wording. Readers can answer “**X of what?**” without relying on an unstated container.

**DA-D2 (Enumeration rule, not axis).** An enumerated property is a CHR construction only when one named `U.Characteristic` is bound to one declared CSLC scale in a `CharacteristicSpace`. Otherwise recover the closed value set, classified kind, local classifier, state/status frame, source wording, representation under its direct pattern, example or alternative set, or another construction defined for that value. Avoid spatial metaphors (*axis, dimension, plane, lane, tier, layer*) unless the metaphor is a pattern-defined primitive in this spec.

**DA-D3 (Enum clarity).** If the term denotes an enumeration, the value set is **small and closed**, membership criteria are obvious from the definition, and the **kind being classified** is explicit in the name (e.g., `SenseFamily`, not bare *Family*, *RowPlane* or overly general *Facet*).

**DA-D4 (Anti-recipe).** Do not bake *how-to* or local methods into discriminator names. The way of doing belongs in one exact `U.Method`; a claim-bearing episteme belongs in `U.MethodDescription` only when that method is its EntityOfConcern and A.3.2's positive threshold is met. Use A.2.2 when the recovered claim concerns a holder's ability under stated conditions and bounds; that claim alone calls for no additional kind.

**DA-D5 (Mapping discipline).** A cross-local relation is not inferred from similar labels or token classes. Use F.9 only when its direct Bridge predicate obtains between exact distinct cells; discriminator names do not suggest global identity.

**DA-D6 (Register discipline).** Keep normative tokens stable; synonyms belong in the **Plain** register only and stay outside constraints and tests.

**DA-D7 (Ban generic combinators).** Reject vague composites like *NameUseMode*, *NamingScope*, `RowFacet`, `RowPlane`, or `RowLane`. Each candidate passes **DA-D1** and **DA-D3** for a kind-anchored head, explicit classified kind, and closed-value interpretation under its classification rule. Require a `CharacteristicSpace` only when one named `U.Characteristic` and its CSLC scale have independently been declared.

#### E.10:7.4  - Global tests (apply after 7.2 and 7.3)
**MG-DA-T1 (Reach of the designation).** For a `KernelToken`, check the grounds for the common meaning under MG-K1. For a local or discriminator token, check that the definition distinguishes its intended value under the relevant scheme. A contrast is useful when the alternative would change identification or use.

**MG-DA‑T2 (Object‑of‑talk).** Choose a head noun that identifies the subject area unambiguously. Avoid free-floating metaphors. Try the short name in the instruction or claim as each intended recipient will use it. If it could prompt action on the drawing when the equipment must change, or suggest a vertical rank when the question concerns what a whole includes, choose the noun, verb and necessary qualifier together (F.18:4.3.1).

**Test what the short form leaves open.** From the wording, the material available at that point and the preparation you can assume, work out which first operations and stopping points the instruction allows. For a familiar turn of phrase, also try the first operation it suggests. What would it act on and when might the reader stop? A prediction about which operation they will try first is a separate claim. Check it against evidence of actual attempts when it matters (C.45 §4.3). Read the words as covering every case they suggest, even without *all*. Look for a promise or burden that goes beyond the job. Then try to finish with just one convenient case. Check for anything left unproved or undone. With the cases fixed, try counting the most obvious sign of completion as success. Could that sign appear while the work still falls short, or could the work succeed without it? Use the job, the source or the applicable rule to settle what counts and who may choose. Show how the reader can tell in time where the difference matters. Keep a short form that already does the job. For an ordinary phrase use this comparison in [F.19 §4.3.1](https://fpf.tools/F.19:4.3.1). A local wording repair can end there.

**MG-DA‑T3 (Implementation-word recovery).** Do not relocate mechanism- or implementation-looking wording by lexical category. First recover the object and rule; remove accidental implementation wording from the candidate token only after that recovery. Use `U.Method`, qualifying `U.MethodDescription`, qualified holder-ability claim under A.2.2, `U.Mechanism`, a system or architecture object, A.19 `CharacteristicSpace`, A.2.5 `SystemRoleAssignmentStateRelation`, representation under its direct pattern, formal substrate, source wording, or another value only when its predicate is satisfied.

**MG-DA‑T4 (Enum clarity).** For an enumeration, list the closed value set, the kind being classified, and the rule that classifies it. Add a `CharacteristicSpace` only when the enumeration is one declared CSLC scale for a named `U.Characteristic`; list shape alone does not establish CHR membership.

**MG-DA-T5 (Collision and uniqueness).** Before merge, perform a **full-text search** over the corpus and the **Reserved-Names registry**. A candidate colliding with an existing token used in another FPF sense is not admitted; rename it or raise a DRR to deprecate the prior token.

**MG-DA‑T6 (Teaching swap).** In the stated didactic use under §6.2, the term can be swapped in **without caveats**. For a designation used across fields, test its meaning in a complete inference about a disciplinary subject. Say what carries to another field and which premise that field must supply (F.18:4.3.1). Before supplying an illustration, match each term to its role in the general argument. For a mathematical claim, check that the inference survives the change of wording. Where the claim concerns work, say what each substitution asserts about it. For a choice, identify who can use what and on what grounds. If several participants must act together, try following the instructions with each limited to what they can know when they must act. Can they do so together across the cases they must handle, however the choices left open are exercised (C.45 §4.2)? Where the inference depends on the occasion or the participants’ roles, try taking a value from another occasion or exchanging the roles. Check what each reading would allow the practitioner to infer or choose. At the first step that relies on matching entries, try obtaining the same entries in different ways. Identify the observation, choice, convention or assumption that warrants the step, even when the mathematics is entirely in words. Show how to establish which values belong together and what the inference warrants there ([C.29 §4.1.4](https://fpf.tools/C.29:4.1.4), F.19:4.3.1). When the publication teaches readers to investigate an unfamiliar case, E.7:4.1 and C.39.SA:4.3 show how to go from the recipient’s question to a general relation and use it to find the local participants and grounds. A name can pass the lexical test while its example gives the reader every participant in advance. An instruction for a specific job can use the established local name directly.

**MG-DA-T7 (EntityOfConcern ground).** The definition card states the EntityOfConcern-side kind criterion for membership; reviewers can check membership without consulting external narrative.

#### E.10:7.5 - Compatibility with USM (how tokens and scopes meet)
To check a mint, rename or use of a token, identify its class and the conditions of this particular LexicalAct, including the register and publication setting required by the policy. `AllowedScopes(c)` supplies the policy for token class `c`.
For one use, test whether its `U.ContextSlice` belongs to a scope admitted by that policy under A.2.6. To authorize use throughout a proposed scope, show that the policy covers every proposed slice. For a policy that explicitly requires registration of the exact scope, also check the corresponding registry entry. An unresolved test supplies no permission to use the token.

The LEX registry defines `AllowedScopes(c)` (for example, `KernelToken` use in normative kernel constraints is admitted; Plain-register use outside a glossary is restricted; a locally scoped use under another scheme requires its own valid designation rule and does not gain a Bridge by alias alone).

**Audit.** Violations are flagged as **SCR‑LEX‑Sxx** (see acceptance tests below).

#### E.10:7.5a - Lexical prerequisites for a durable token

Mentioning `LEX.TokenClass`, `LEX.Reserved-Names`, or `LEX.AllowedScopes` does not create the values needed to admit a durable token. Before a NameCard can become current, the selected `FPFCoreReferenceScheme` must resolve four things: (1) the `U.NameToken`; (2) its current TokenClass classification assertion; (3) the current reserved-name or other authoritative collision-set value and the collision result; and (4) the current allowed-scope policy and a passing use-scope assertion. A prose example, full-text absence, heading, registry-shaped table, or intended policy supplies none of them by implication.

**Worked near-miss.** Suppose `SelectedRuleContentSubgraphDesignation`, `derivedUsingRuleContent`, and `evaluatedAgainstRuleContent` are proposed as `KernelToken` candidates. Assembly-rule content can be a premise of a manufacturing derivation, protocol content a premise of a clinical derivation, and deployment-policy content a criterion for a cloud release decision. What would make a name travel across these uses is its defining relation: for example, a derivation used the selected content as a formal premise, irrespective of the field. Evidence for case facts, evaluation against a criterion and operational support have different relations. F.18:4.2d gives the three candidate meanings. Even if their spellings do not collide in the inspected corpus, corpus absence is not a reserved-name or allowed-scope result. Do not publish their F.18 NameCards or F.17 rows until all four prerequisites resolve; a placeholder card or row closes none of them.

Using these names as candidate designators in declaration content changes no predicate semantics and does not admit them as public names, enumerations, Characteristics, CharacteristicSpace values, relation kinds, or U-kinds.

#### E.10:7.5b - Role-Precision Token Classes and Allowed Uses

The eight selected names below are `KernelToken` values under `FPFCoreReferenceScheme`. Each names one value already defined or constrained by its subject pattern; the lexical rule admits no kind, relation occurrence, declaration, judgment, description, structure, NameCard, row, or publication occurrence.

| `U.NameToken` | `LEX.TokenClass` | Named value and subject pattern | Stable admitted use |
| --- | --- | --- | --- |
| `U.SystemRoleAssignment` | `KernelToken` | direct assignment family under A.2.1 | exact Core definition, directly declared species, typed reference constraint, conformance check, worked case for the same family, F.18 NameCard, or F.17 row |
| `KindUseAdaptationDeclaration` | `KernelToken` | C.3.4 declaration-episteme family | exact Core definition, typed declaration or constraint, conformance check, worked case for the same family, F.18 NameCard, or F.17 row |
| `KindUseAdaptationCorrespondenceDeclaration` | `KernelToken` | C.3.4 correspondence-declaration family | exact Core definition, typed declaration or constraint, conformance check, worked case for the same family, F.18 NameCard, or F.17 row |
| `KindUseAdaptationJudgment` | `KernelToken` | C.3.4 three-valued judgment family | exact Core definition, typed judgment or constraint, conformance check, worked case for the same family, F.18 NameCard, or F.17 row |
| `SystemRoleKindDescription` | `KernelToken` | F.4 description-episteme construction | exact Core definition, typed description or constraint, conformance check, worked case for the same construction, F.18 NameCard, or F.17 row |
| `SystemRoleAssignmentStateRelation` | `KernelToken` | A.2.5 direct relation kind | exact Core definition, directly declared relation use or typed constraint, conformance check, worked case for the same relation, F.18 NameCard, or F.17 row |
| `SystemRoleAssignmentStatePredicate` | `KernelToken` | A.2.5 predicate-value family | exact Core definition, directly declared predicate use or typed constraint, conformance check, worked case for the same family, F.18 NameCard, or F.17 row |
| `SystemRoleKindRelationStructure` | `KernelToken` | A.2.7 selected-structure construction | exact Core definition, typed structure use or constraint, conformance check, worked case for the same construction, F.18 NameCard, or F.17 row |

For all eight names, Plain wording that silently turns the token into a neighboring object is prohibited. Reuse under another local practice, source, scheme, or meaning uses that value's identity and designation rules; when two exact cells are compared, any Bridge and use claim remain separately admitted. A change to the named value, TokenClass classification, or stable allowed-use rule reopens only the affected NameCard and row. A collision or conformance result for one dated corpus or candidate is evidence for its publication decision; it is not a reusable lexical rule or a currentness participant in the public pattern.

`SystemRole` alone is not a universal token with its own FPF kind or a NameCard subject. It is common morphology inside a concrete local designation such as `ReviewerSystemRole`. C.3 and A.2 recover that kind through its system-candidate domain, operative work-facing membership condition, intended member/non-member boundary, and continuity rule; practice or source provenance only locates or prompts comparison of the definition. `AssignedSystemRoleKindSlot`, `SystemRoleAssignmentSlot`, and fields ending in `...SystemRoleKindRef` or `...SystemRoleAssignmentRef` remain declaration-local `ContextToken` uses; the token-class name adds no Context object, and the fields are typed by existing `U.KindRef` or `U.RelationRef`, not by newly minted RefKinds. `J_kindUse` remains local notation. None receives a public row merely because the spelling recurs.

#### E.10:7.6 - Metaphor guidance (informative heuristics)

Prefer **object‑anchored heads** to metaphors. If a metaphor is unavoidable, ensure it is (a) explicitly defined by a pattern here, and (b) unambiguous within the **NameClass**. Example families (use sparingly):
* For *level*, *degree*, *grade*, *rank*, *tier*, *hierarchy*, *ladder* or *rung*, identify what is ordered and by which relation. Does the reader need to identify a larger whole, change the distinctions made by a model of the same subject, group functions for analysis or establish who influences what? For a claim about control, distinguish the prescribed dependency from actual use. Trace the proposed source of the command through any override to the input actually used. If two sources could have supplied the same value, look for a record of the selection on that occasion. A new test with distinguishable inputs can tell you how the arrangement works under test. By itself it leaves the earlier choice open. C.30.STRAT:4.2–4.3 helps interpret source vocabulary. E.10.ARCH:4 lists the applicable rules. To test “higher” or “at least”, establish the relation (C.29.PO:4.1–4.3). For an inference across scales, follow the connection that matters to the answer (C.39.SA:4.1). Pearl’s *ladder of causation* keeps its disciplinary sense (C.28).
* When writing a passage that uses several orders, give each an intelligible local name and read the links across them as sentences. A functional layer can contain functions implemented in several devices; a drawing of those devices may be at one level of abstraction. For a method of naming the structure, a range, a position and what occupies it, use C.29.PO:4.3.1–4.3.2. For a peer explaining the reasoning, put the concrete subject and its more abstract role together. “This pump forms part of the engine. The engine is the whole relative to that pump and is itself a subsystem of the aircraft” lets the reader recover both relations. A short instruction to identify a unit in a store can use its ordinary name.

* Keep the object of the verb audible. A technician can reconnect a pump. A drafter can correct a symbol or show the same verified asset on a second sheet. A designer can specify a second pump for a proposed installation. Use *branch* and *step* for traversing a stated representation or carrying out a specified procedure. For the equipment, say which system incorporates the part. A.22:4.3a explains how to read orientation in a representation.
* **Separation metaphors** (*lane, track*): only where parallel, non‑interfering flows are enforced by rules.
* **Grouping labels** (*family, class*): name the classified kind or grouping and use its governing membership rule. For a closed enumeration, state its value set and classification rule; a kind or family governed by another membership condition is not limited to an enumeration.

#### E.10:7.7 - Short‑form and acronym discipline
**SF-1 (First expansion).** On first use, expand the term and place the short form in parentheses (e.g., “Minimal Generality and Domain Anchoring (**MG-DA**)”).

**SF-2 (Uniqueness).** Register short forms in the **Reserved-Names** list and perform the collision check (MG-DA-T5).

**SF‑3 (Form, SHOULD).** Prefer typographic separators (**MG-DA**) to fused acronyms (**MGDA**). Use the fused form only in code or identifiers where punctuation is disallowed, and only after registration.

#### E.10:7.8 - Examples (illustrative, canonical)
For *BusinessService* wording, use **`U.PromiseContent`** when the recovered claim concerns promised content; for *Function* wording, use **A.2.2** to state the qualified holder-ability claim when it concerns a System's ability; for *NaturalProcess* wording, use **`U.Dynamics`** for an account that specifies the changing subject’s state space and transition law (A.3.3). Each recovered claim must satisfy its subject pattern. Replace *ScheduleProcess* with `U.WorkPlan` only when one episteme passes A.15.2: one present EntityOfConcern, one horizon, at least one `PlanItem`, and substantive coordination claims about possible future performed work. Otherwise retain the schedule representation, planning cue, or other recovered construction.
Do **not** mint *ETLService* at kernel level. Recover the ETL claim first: the way of doing may be one `U.Method`; a separately identified claim-bearing episteme may be `U.MethodDescription` only when that method is its EntityOfConcern and the A.3.2 substantive-description threshold is met. An ETL label, pipeline diagram, code expression, mechanism, work plan, dated Work occurrence, or API publication establishes neither membership. If a relied-on *service* use still hides another subject or relation, apply L-SERV and A.6.P:4.11a and name the recovered claim; the suffix alone requires no promise, access, acceptance, Work, or publication branch.

#### E.10:7.9 - Acceptance and regression checks (LEX and USM)
**SCR‑LEX‑S01 (TokenClass declaration).** Every normative token has a declared `LEX.TokenClass`.

**SCR‑LEX‑S02 (Collision and uniqueness).** Full‑text + Reserved‑Names check passes (no other meaning in FPF).

**SCR‑LEX‑S03 (kind anchoring).** Heads name the FPF kind classified (DA‑D1).

**SCR‑LEX‑S04 (Enumeration rule gate).** Every enumeration names its closed value set, classified kind, and classification rule. Require a `CharacteristicSpace` only when one named `U.Characteristic` is bound to one declared CSLC scale; otherwise retain the local classifier, state/status value set, source wording or representation under its direct pattern, example or alternative set, local kind, or another construction defined for that classification.

**SCR‑LEX‑S05 (USM compatibility).** For each LexicalAct, apply the allowed-use test in §7.5 to the token class and the proposed use.

**SCR‑LEX‑S06 (Slot and Ref suffix discipline).** A token ending in **`…Slot`** names the declaration-local **SlotKind** inside one exact A.6.5 `SlotSpec` of one reusable `RelationSignature`. A token ending in **`…Ref`** names either a RefKind admitted by its direct reference pattern or a receiving-episteme field explicitly typed by that RefKind; the field remains designation or reference apparatus and does not become the participant or SlotSpec. No ValueKind or representation field may acquire either suffix by shape alone.

**SCR-LEX-S07 (Manifest `provides` follows exact signature claims).** If a `SignatureManifest` is present, its `provides` entry is used only when that signature's exact claim content G under C.2.1 states that the signature introduces public names for dependent use. The entry carries that claim content or visibly represents it; list membership alone establishes neither provision nor a consumer dependency. Include only names introduced by this signature under the patterns that define them, such as its own A.6.5 relation-participant SlotKinds and RefKinds whose direct reference patterns admit them. A RefKind defined elsewhere remains defined there, and membership in an A.6.1 operation-argument or result declaration list does not transfer its definition to the manifest. A mathematical operand, table column, tuple place, or other representation element becomes no provided SlotKind by shape; any reuse still needs its independently governed declaration and explicit correspondence.

**RSCR‑LEX‑E01 (Banned generics).** Reject tokens matching the banned combinators list (DA‑D7).

**RSCR‑LEX‑E02 (Metaphor hygiene).** If a metaphor is used, show the pattern that defines it; otherwise rename.

**RSCR‑LEX‑E03 (Strategy token minting).** Reject new Kernel tokens named **Strategy** or **Policy** as kinds. Recover the subject first: use a **lens**, **flow**, or **composition** inside **G.5** when that is the construction, or use a subject-specific **…Description** or **…Spec** under the exact project profile and effective scheme when that construction's admission gate passes. For a selection strategy recover the actual selector and policy (C.22 §7).

