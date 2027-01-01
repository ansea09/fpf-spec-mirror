---
chunk_kind: "child"
pattern_id: "A.6.REL"
pattern_title: "Relation Obtaining and Individuation: Distinguish Occurrences When Needed"
section_id: "A.6.REL:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.REL/A.6.REL__005_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "A.6.REL — Relation Obtaining and Individuation: Distinguish Occurrences When Needed"
  - "A.6.REL:4 — Solution"
line_start: 19659
line_end: 19907
dependencies:
  - "A.6.0"
  - "A.6.5"
  - "C.2.1"
  - "C.29"
  - "E.24"
  - "E.24.UK"
  - "F.18"
keywords:
---

### A.6.REL:4 - Solution

**Local relation-occurrence mantra.** *Which entities does the claim concern? What establishes or rules out the relation for them? What would make this a new occurrence? Do we need to know how many there were, or which one it was?*

Use `A.22.CGUS` when a receiving use needs a reusable constraint-governed unfolding structure for these continuations and stops.

#### A.6.REL:4.1 - Apply the relation-object architecture discipline

**Relation-object architecture discipline** names the rule set in this subsection. Conforming prose keeps the objects around one direct relation distinct, names the direct relation between adjacent objects, and uses a recoverable name for each current object. `A.6.5` specializes only the `SlotSpec` part of this rule set.

**Short use rule.** Start with the direct relation in question and the entities the statement concerns under each participant meaning. To report actual participation, establish that the direct predicate holds in this case. Add another named object from the relation-object architecture only when the current receiving use depends on that object, and state its direct relation to the object already in view. The tables below help select that additional object and relation; they are not a mandatory form for ordinary relation prose.

The world-side relation comes first. An **actual relation participant** is one `U.Entity` participating in one obtaining relation occurrence under one relation-participant meaning. Participation leaves the entity under its independently governed intrinsic kind. A **relation occurrence** is the obtaining `U.Relation` occurrence itself. The direct relation obtains when the entities in question satisfy its predicate within its applicability. The occurrence-identity rule provides the criteria for reidentification, continuity, and distinction from another occurrence. Signatures, assertions, names, references, and representations retain their separate identities.

##### A.6.REL:4.1.1 - World-side objects

| Canonical FPF name | What this object is | Direct relation to preserve | Naming rule | Subject pattern |
|---|---|---|---|---|
| **actual relation participant** | one `U.Entity`; this is a relation-qualified use of the entity, not a new kind | the entity participates in this relation occurrence under one relation-participant meaning | use the entity's direct kind and current name; use a governed designator only when naming or reference is current; in relation prose add the domain participant meaning, as in `Robot-7 as the holder system` | the participant's direct pattern and the direct relation pattern |
| **relation occurrence** | one obtaining occurrence admitted under `U.Relation` | the occurrence has the actual participants and is classified by the direct relation kind; it obtains when those participants satisfy the relation obtaining predicate within its applicability | use the readable direct relation sentence until stable occurrence reference is needed; then use a relation-occurrence designator assigned after the identity rule is applicable | the direct relation pattern and `A.6.REL` |

The phrase **actual relation participant** says how the entity participates in this occurrence. The entity retains its own name. A separate description episteme is optional.

##### A.6.REL:4.1.2 - Relation-kind settlement

The relation kind is a classificatory distinction over relation occurrences. Every admitted direct or derived relation kind has one direct subject settlement that states relation-participant meanings, an obtaining predicate, applicability, and an occurrence-identity rule as semantic and rule content. A derived kind additionally names its base-definition and substrate dependencies. Ordinary use may omit explicit individuation when no receiver needs it; that omission does not mean the identity rule is absent. World-side entities participate according to the settlement while retaining their own kinds.

| Canonical FPF name | What this object is | Direct relation to preserve | Naming rule | Subject pattern |
|---|---|---|---|---|
| **relation kind** | a classificatory distinction whose individuals are relation occurrences; `E.24.UK` admits a durable U-kind only when the direct relation pattern supplies the required witness, while a narrower relation distinction remains governed without automatic `U.*` admission | classifies relation occurrences governed by one obtaining predicate and one occurrence-identity rule | use the accepted domain relation name; a new durable Tech name follows `E.24.UK` admission and `F.18` naming, while morphology alone establishes neither | the direct relation pattern and `A.6.REL`; `E.24.UK` when durable U-kind admission is current |
| **relation-participant meaning** | relation-local semantic content specifying one domain contribution to the obtaining predicate | specifies how an entity figures in the obtaining predicate while retaining its intrinsic kind | use the domain meaning declared by the direct pattern, such as `holder System` or `assigned local system-role kind` in an A.2.1 direct species; keep it local to that relation kind | the direct relation pattern |
| **relation obtaining predicate** | truth-valued rule content evaluated on entities under their respective relation-participant meanings | satisfaction of this predicate is the stated criterion for the direct relation obtaining | use the condition from the subject pattern, such as the predicate of one directly declared species under `U.SystemRoleAssignment`; notation used to express it keeps its source name; use `C.29` for a declared mathematical-lens use | the direct relation pattern |
| **relation occurrence-identity rule** | rule content for reidentifying one occurrence and distinguishing it from another | for an actual occurrence, first establish that the facts or constituting history satisfy the direct predicate. When comparing possible histories (§4.2.1), check the predicate and apply the identity rule separately in each history | name the world-side discriminator supplied by the direct relation pattern, such as participant-determined identity or maximal continuous obtaining interval | the direct relation pattern and `A.6.REL` |

**Public name.** `U.Relation` denotes the admitted root occurrence kind. A direct relation kind keeps its own governed name, participant meanings, obtaining predicate and occurrence-identity rule.

The named card supplies the root name used by E.24.UK and F.18:

```text
NameCard:
  NameCardId: NC-U-RELATION
  GovernedValueRef: U.Relation under A.6.REL
  SubjectPatternLocator: A.6.REL
  ReferenceScheme: FPFCoreReferenceScheme
  LocalSenseRef: individuable obtaining relation occurrence whose direct pattern supplies participants, obtaining conditions, and identity
  TechLabel: U.Relation
  PlainLabel: relation occurrence
  CandidateSet: U.Relation; U.RelationOccurrence; U.ObtainingRelation; U.IndividuatedRelation
  RejectedCandidates: longer candidates expose occurrence or obtaining but lose the established root retrieval head; U.Relation remains safe only with the A.6.REL identity discipline
  SelectionRationale: preserve the root name while distinguishing existence, kind admission, explicit individuation, identifier assignment, and reference use
  LineageEntries: existing local U.Relation declarations narrowed to individuable obtaining occurrences
  RefreshCondition: reopen if direct relation patterns cannot supply stable occurrence identity for an admitted relation kind
```

In the world-side relation, the actual entities participate directly under the relation-participant meanings. When assertions and descriptions need typed reuse, a reusable declaration episteme declares those meanings without becoming the world-side relation.

##### A.6.REL:4.1.3 - Reusable declaration episteme

| Canonical FPF name | What this object is | Direct relation to preserve | Naming rule | Subject pattern |
|---|---|---|---|---|
| **`RelationSignature`** | a `U.Signature` declaration episteme whose EntityOfConcern is the direct relation kind | its content states a reusable declaration of the relation-participant meanings, obtaining predicate, applicability, occurrence-identity rule, and only the SlotSpecs needed by receiving typed uses | name the declaration episteme from its accepted direct relation species, for example the `RelationSignature` for `MaintenanceInspectionAssignment`; the name denotes the declaration episteme, not the relation kind or an occurrence | `A.6.0` |
| **`SlotSpec`** | a declaration-content component identified inside one `RelationSignature` by its declaration-local `SlotKind` | corresponds to one relation-participant meaning and states the required `ValueKind` of the entity under that meaning and the designation mode in a receiving episteme | use the declaration-local name supplied by the subject pattern, such as `HolderSystemSlot` in the `MaintenanceInspectionAssignment` signature; refer to the complete component as that SlotSpec in the named `RelationSignature` | `A.6.5` |

`SlotKind`, `ValueKind`, and `refMode` answer different questions. `SlotKind` identifies the declaration component locally. `ValueKind` specifies the independently governed kind the designated entity must satisfy. `refMode` states how a receiving episteme designates that entity. Together they specify one declaration component; world-side entities and occurrences keep their independently governed identities.

##### A.6.REL:4.1.4 - Claim and description epistemes

| Canonical FPF name | What this object is | Direct relation to preserve | Naming rule | Subject pattern |
|---|---|---|---|---|
| **relation-participant designation** | a value or governed reference in a receiving episteme; it retains its own value kind or RefKind | identifies the entity under one relation-participant meaning through the content position corresponding to its declared `SlotSpec` | name the value or reference under its own governor and effective reference scheme; if a concrete representation field carries it, keep that field's source name and state the explicit declaration or representation correspondence to the SlotKind; equal spelling is only a representation choice, never object identity | `C.2.1`, `A.6.5`, and `F.18` when durable naming is current |
| **relational assertion** | a claim-bearing `U.Episteme` | its content states affirmative or negative assertion polarity for the direct obtaining predicate with relation-participant designations; an affirmative assertion may designate an already individuated occurrence only after current case facts or constituting history satisfy that predicate and the direct identity rule has been applied; the assertion states that result; assertion form alone does not establish or constitute the occurrence; a forecast, scenario, counterfactual, permission, or other claim family keeps its own direct semantics, while supported, refuted, or unresolved reliance belongs to `A.10` or the receiving evaluation | name the asserted direct relation and its polarity; name the direct claim family whenever ordinary affirmation or denial is insufficient | `C.2.1`, the direct claim pattern, and `A.10` or the receiving evaluation for reliance |
| **relation-occurrence description episteme** | a `U.Episteme` whose EntityOfConcern is one explicitly individuated relation occurrence | describes that occurrence without replacing it; description form alone does not supply occurrence identity | use `description of <relation-occurrence designator>` in readable prose; give a reusable description-episteme kind its own governed name only when another use depends on that kind | `C.2.1` |

A receiving episteme contains a relation-participant designation in a content position corresponding to one declared SlotSpec. A concrete representation may carry that designation in a field, but the field keeps its source name and corresponds to the declaration-local SlotKind only through an explicit declaration or representation correspondence. Reusing the SlotKind spelling for convenience does not identify the field, SlotKind, designation, or participant.

A designation can identify a `U.Entity` correctly in a negative assertion or while a claim remains unresolved. The entity is an actual participant when the direct relation predicate holds for the entities in question within its applicability. An obtaining occurrence is a `U.Relation`. The receiving episteme retains its own `C.2.1` identity.

##### A.6.REL:4.1.5 - Naming, reference, and representation

| Canonical FPF name | What this object is | Direct relation to preserve | Naming rule | Subject pattern |
|---|---|---|---|---|
| **relation-occurrence designator** | a name associated with one already recoverable relation occurrence under a naming relation and effective reference scheme | designates the occurrence; assignment of the designator does not create or individuate it | apply `F.18`; select a name that exposes enough of the direct relation and identity distinction for its receiving use | `F.18` |
| **relation-occurrence reference** | a reference value of one RefKind under an effective reference scheme | a system applying the governed resolution method obtains the already recoverable relation occurrence as referent | use the governed RefKind whose declared referent range admits this relation kind; a field ending in `Ref` names the reference value, not the occurrence | `F.18` and the direct RefKind pattern |
| **representation element** | an element of a declared representation | represents an object, claim content, or declaration, or corresponds to one independently governed object in this relation-object architecture | keep the source representation's own name and state an explicit correspondence naming both the source element and the FPF object; do not rename the source element into that object | the applicable representation or representation-transition pattern; `C.29` when a mathematical-lens use is claimed |

To find what a field or edge represents, trace how someone creates it and how the next operation uses it. Could two entries record one occurrence? Could the same entry be reused for another? Check the proposed correspondence against the source declaration and the direct identity rule. Leave an uncertain match open. Keep the source term for the source element. That correspondence never identifies a source representation element with the represented FPF object. Representation preservation stays with the selected representation or representation-transition pattern; `C.29` governs a declared mathematical-lens use. Structural equivalence goes to `C.34`, and cross-context sameness goes to `A.6.9`.

##### A.6.REL:4.1.6 - Use the subject pattern for the current object

| Current question | Subject pattern |
|---|---|
| What relation obtains, under which participant meanings, predicate, and identity rule? | the direct relation pattern, with `A.6.REL` for occurrence individuation |
| What reusable declaration and SlotSpecs are needed? | `A.6.0` and `A.6.5` |
| What assertion or description episteme is current? | `C.2.1` and the direct claim or description pattern |
| What durable designator or reference is current? | `F.18` and the direct reference pattern |
| What selected representation element is current, and what object or claim content does it represent? | the selected representation or representation-transition pattern; `C.29` when a mathematical-lens use is claimed |
| Which object is hidden by unresolved source wording? | `A.6.P`, `A.6.RSIR`, and `E.10`, followed by the subject pattern recovered there |

For an actual Work claim, recover the acting System through the applicable Work conditions. Relation occurrences obtain; epistemes carry declarations, assertions and descriptions; names and references stand in designation relations. Ordinary metonymy may remain when the capable participant and its relation are recoverable.

##### A.6.REL:4.1.7 - Name only the minimum current object

The relation-object architecture organizes the distinct objects that may become current. For each relation sentence, select only the object needed by the current use. Stable relation-kind semantics belong once in the direct relation pattern or ontic. A reusable declaration belongs once in its `RelationSignature`. A durable name belongs once in its F.18 naming settlement. Later prose names the object current for its use and cites the subject pattern for already established neighboring objects.

| Current use | Minimum sufficient text | Add another object only when |
|---|---|---|
| ordinary direct relation assertion | one readable sentence affirming or denying the direct relation for the entities in question under their respective participant meanings | predicate interpretation or occurrence identity changes the next engineering move |
| repeated typed assertion or description episteme | cite the direct `RelationSignature`; carry relation-participant designations in content positions corresponding to its SlotSpecs; if a concrete representation field carries one, keep its source name and state the explicit declaration or representation correspondence | the declaration, ValueKind, RefKind, designation, or correspondence itself is under examination |
| count or bound | say which occurrences qualify and what count the evidence supports under the direct identity rule (§4.2.1) | a disputed match, omission or change of scope could affect the count |
| assertion or description referring to a particular occurrence | use the relation-occurrence designator or reference and cite the direct occurrence-identity rule | participant meaning, obtaining, continuity, or repeated-occurrence identity is disputed |
| representation-dependent use | name the source representation element, the represented FPF object or claim content, and their explicit correspondence | representation preservation or loss is current under its applicable pattern, structural equivalence is current under `C.34`, or cross-context sameness is current under `A.6.9` |
| ontology or wording repair | recover the current object and only the adjacent relations needed to resolve the wording | the repair has not yet recovered a unique current object and subject pattern |

In recognition text, prefer the readable direct relation sentence. Put the reusable declaration, occurrence-identity rule, naming settlement, or representation correspondence in nearby Tech or assurance text governed by its direct pattern, and refer to it when another declared use depends on it. Precision comes from recoverable subject patterns and explicit relations between adjacent objects, not from repeating the complete architecture.

This rule keeps elaboration additive. Each new receiving use introduces only the object on which that use depends and the object's direct relation to an already recoverable object. When the use stops at the world-side relation, the prose adds no signature, occurrence-description, naming, or representation apparatus.

#### A.6.REL:4.2 - Apply the receiving-use test

If you have two reports that might refer to the same occurrence, try the required count, explanation or choice twice. Treat them first as accounts of one occurrence, then as accounts of different occurrences, where both readings fit. With several reports, also try the matches together (§4.2.1). Compare the answers and their grounds. Would you also have to say which one it was? If a particular occurrence matters, find out where it will be used. A claim or description can refer to it (C.2.1). It may itself participate in another relation, or supply an argument in an identified application of an operation (A.6.1). For a claim about work, establish separately who acted and what method they used (A.15.1).

1. Name the direct relation kind and participants in a readable sentence. For a report that it holds, check the relevant facts or constituting history against its predicate and applicability, or use an existing judgement with grounds for this case. When the facts leave it open, report that uncertainty. A relation sentence can also state a rule or a proposal without asserting an actual occurrence.
2. **What does the receiving use require?** Does the direct sentence suffice? Is there a count to establish? Must you identify one occurrence or tell it apart from another, even with the same participants?
3. If all you need to report is that the relation holds, the direct sentence may suffice. For a count or a bound, use §4.2.1. Continue to steps 5–7 if you need to track occurrences, compare references to them or use one as a participant in another relation or an argument of an operation.
4. Stop when the direct sentence or the count settles the question. Add a separate description of an occurrence only when someone needs it.
5. Carry forward the judgement from step 1. If the predicate is false for these entities under these conditions, there is no such occurrence. If the grounds leave its truth open, individuation lacks a premise. To distinguish an occurrence that the grounds establish, recover the direct identity rule. Use `A.6.P` when the claim itself is unclear and `A.10` when the grounds for reliance are in question.
6. Apply the identity rule across histories consistent with the evidence. Which occurrence can the reference identify? If none fits, check the reference and its grounds. When comparing two reports, first find a consistent history in which both have referents. Qualify the comparison if either reference is uncertain. Could the occurrences coincide? Could they differ? The reports may agree in every consistent history without identifying which occurrence it was. Exhibit a history for possibility and cover all for necessity. Resolve a remaining ambiguity if it matters. Assign an identifier for stable reference only once you can establish which occurrence it denotes.
7. Once you can identify the occurrence, use the subject pattern for the receiving object to check the claim you need.

   - Designate the occurrence in a receiving assertion or description episteme;
   - for a receiving direct relation, verify its obtaining with that occurrence as a participant;
   - or, for an already identified operation application, verify the named A.6.1 `ArgumentDeclaration`, designation rule, ValueKind, cardinality, and binding predicate before an assertion episteme states that the occurrence is its actual bound argument value.

Occurrence existence depends on the direct relation obtaining. Reidentification and distinction from another occurrence depend on the direct identity rule. Explicit individuation depends on a named receiving use. Identifier assignment and reference use depend on an already recoverable occurrence. None of the later moves makes the earlier relation obtain.

##### A.6.REL:4.2.1 - Do the reports establish enough distinct occurrences?

Can you prove a relation held on separate occasions even if no particular pair of reports proves it?

**What counts once?** Fix period, participants and conditions. Apply §4.3 to identify repeat reports. What could each source observe, duplicate or miss (C.2.6 §4.1.1)? Are we counting reported occurrences or all qualifying occurrences?

**Could fewer occurrences explain the evidence?** Find one consistent history or revisit the assumptions. For a positive integer minimum `h`, look for a history with at most `h − 1` qualifying occurrences.

* Start with the most restrictive report. For the next one try each possible match to an existing occurrence and a separate occurrence. Allow errors where plausible. Stop on a branch once the evidence forces the minimum however you complete it.
* Fit matches, omissions and intervening events into one history. For a total, include unreported qualifying occurrences. Pairs can fit separately yet conflict together. On contradiction return to the last choice with an alternative. To rule out a single occurrence for several reports, show that no possible match is common to them all. See §5.1.1 for an example.
* One complete history below the minimum defeats the guarantee. Ruling them all out proves it. To establish a shortfall, reverse the question. Could any consistent history reach the minimum, including occurrences the reports may have missed?

**Can you list the matches?** Suppose each report concerns one qualifying occurrence. For each report, take what the source could have recorded about the participants and occasion. Vary what it leaves open within the applicable period and terms. Use the identity rule to see which of the resulting possibilities could refer to one occurrence. List the possible matches where feasible. For a count of the occurrences reported, how few distinct matches could explain all the reports?

With a finite list of possible matches per report, take a report with the fewest remaining alternatives. Try each match in turn and set aside the reports the chosen occurrence can also explain, where matching is independent. To challenge a lower limit of `h`, stop a branch once `h − 1` occurrences leave any report uncovered. This search needs no list of arbitrary unreported events. A claim that the actual total fell short needs separate grounds limiting what could have gone unreported.

A covering choice suffices if the occurrences can coexist and reports can be matched independently. Otherwise test them jointly. For a total include other occurrences required by the evidence.

**How many had happened by the decision?** Identify the event that makes each occurrence count. In each proposed history give every report of the same event the same event time. [One clock correction must work throughout the period it covers](https://fpf.tools/C.27.TA:4.4). Try placing fewer than the required number by the deadline and all the rest after it. For a total, include events the evidence requires even where nobody reported them.

If there are exactly `n` qualifying occurrences over the period, find the largest number `d` that could fall after the deadline **together**. At least `n − d` had happened by then. A history realising `d` establishes that this is the most we can guarantee. If the total is uncertain but always finite, make the subtraction for each possible total separately and take the smallest result. A later observation can settle that count. [What could the chooser already tell](https://fpf.tools/A.6.REL:5.1.1)? For that question use only what reached the chooser and was available at the choice.

**What could change the finding?** If both answers remain possible, compare a history on each side. Which record could distinguish them? What would each entry settle across all remaining histories? When a rule changes, revisit what excluded the smaller count. Before relying on totals after withdrawals, establish who can match a notice to the occurrence counted (C.29.1 §4.4.2). A new trial can add an occasion. Only evidence about an earlier one can establish what happened then (A.15.1 §5.4, E.23 §4.1a).

#### A.6.REL:4.3 - Select an identity rule that survives repetition

Two assertions about the same entities can refer to different occurrences of the same kind. The entities alone identify the occurrence only if the subject rule excludes that possibility. The `RelationSignature` SlotSpecs govern how an assertion or description designates the entities.

SlotKinds identify declaration components; database-row and representation keys identify representation elements. Neither function supplies the world-side occurrence-identity rule; apply any constitutive-participant contribution declared by that rule.

When the same participants can enter more than one occurrence, the direct pattern declares the discriminator that exists in that domain:

| Occurrence-identity condition | Direct identity contribution |
|---|---|
| One occurrence is determined by its participants | the direct relation kind and identities of the actual participants jointly determine occurrence identity |
| The same participants stand in the relation during separate episodes | participant identities together with the maximal continuous obtaining interval or another declared episode boundary determine occurrence identity |
| Performed constituting work creates a new occurrence | participant identities together with the constituting work occurrence determine occurrence identity |
| A transformation occurrence rather than its producing work contributes to identity | participant identities together with that transformation occurrence determine occurrence identity, but only when the direct transformation and relation patterns include it in the relation occurrence-identity rule |
| The relation kind uses another domain identity rule | the discriminator supplied by its subject pattern |

For a count alone (§4.2.1), apply the construction rule within each history. Vary who could have performed the construction and with which inputs subject to that rule and the evidence. A construction has to qualify in the history where you count its result. A bound common to all the histories can hold while the constructor’s identity remains open. For an account identifying a particular performed construction, recover each constructing `U.System` through A.13 and let A.15.1 independently admit the performed construction Work.

Add F.6 only when the occurrence-identity explanation or a later receiving claim expressly consumes precise assignment-bound attribution through the same obtaining A.13 assignment; F.6 establishes that Work-assignment link and identifies neither the assignment nor the performer. A short explanation may omit an unused assignment identifier.

Missing or failed attribution alone leaves independently admitted construction Work intact; if the same finding defeats a consumed admission premise, recheck that premise and its dependent conclusions under A.15.1.

Also recover the enacted constructor Method, input entities, and the identity contribution of that Work occurrence.

To distinguish repeated installations of the same part, establish whether the rule governing the installation history treats the work as starting or ending an episode. Check the participants, applicability and facts that make the relation hold. A record of work alone cannot supply that identity rule. The part’s present connection to the whole may already settle a question about composition (A.14, §5.2).

Use the relation’s own identity and continuity rule. An edition or publication may be a participant, supply a required ground or change a condition for continuation. For instance, a grant can lapse on a policy change unless carried forward (A.2.8.PER §4.4). Merely learning about a relation or describing it anew leaves the occurrence unchanged.

#### A.6.REL:4.4 - Separate occurrence, assertion, reifier, relator, description, and publication

A relational assertion is an episteme whose content affirms or denies the direct obtaining predicate for the designated entities under their respective participant meanings. Keep forecasts, scenarios, counterfactuals, permissions, and other claim families under their direct governors. Record supported, refuted, or unresolved reliance separately under `A.10` or the receiving evaluation. The assertion and its reliance posture can be revised or superseded while the world-side relation remains unchanged.

A reifier is a representation-side term or node. A system may use it to represent statements about a proposition, assertion episteme, or relation-occurrence description episteme. Its presence does not make the direct relation obtain and is not a world-side occurrence-identity rule.

A direct material-relation ontology may identify a relator: a dependent material truth-maker through which its participants stand in the relation. Introduce one only when that ontology identifies the relator, its dependence relations to the participants, and its occurrence-identity rule. Do not generalize that relator to relation kinds whose direct ontology does not provide those three settlements.

An episteme can describe a relation occurrence. A second episteme can describe the first episteme.

Under a publication-relation occurrence, a selected episteme edition is available to the declared audience and use. If an information carrier is current, `E.17` governs its publication-kit use and `E.24.PUB` governs publication; carrier identity replaces neither episteme identity nor relation-occurrence identity. None of these objects replaces the direct occurrence-identity rule.

#### A.6.REL:4.5 - Use one relation occurrence as a participant of another

Before asserting or relying on one relation occurrence as another relation's participant, identify the first occurrence under its direct identity rule. The receiving direct pattern states a participant meaning whose admitted kind includes `U.Relation` or the specific relation kind. For typed reuse, its `RelationSignature` declares the corresponding SlotSpec.

In the world-side receiving relation, the occurrence itself is the participant; the designation in an assertion or description denotes it under the applicable reference rule. Individuation establishes what the assertion refers to; it does not make the world-side participation begin.

Ordinary typed participation applies here. The first occurrence keeps its kind, participants, obtaining condition, and identity. The receiving relation keeps its participant meanings, obtaining condition, and identity rule; the receiving `RelationSignature` keeps its SlotSpecs. The reference used by an assertion belongs to neither world-side occurrence.

#### A.6.REL:4.6 - Keep ordinary relation use lightweight

The direct relation pattern states the shared participant meanings, obtaining predicate, applicability, and identity rule once; later uses cite only what their branch consumes.

These branches share the same direct relation. Use the shortest branch that answers the question. The identity rule can support a bound or identify a particular occurrence. The independent `RelationSignature` branch serves typed reuse.

```text
readable direct relation with named participants and grounds for its stated status
  +-- current report supported for these participants and conditions -> use it
  +-- count or bound needed -> apply the identity rule across possible histories (§4.2.1)
  +-- receiving use needs a particular occurrence
      +-- for an obtaining relation, apply the direct same-versus-new-occurrence rule
      +-- then add only the receiving branch that consumes the distinguished occurrence
          +-- description or assertion designation
          +-- identifier or stable reference
          +-- occurrence as another direct relation's participant
          +-- occurrence as a declared operation argument
  +-- RelationSignature and SlotSpecs independently, only when typed reuse matters
```

To refer to a particular occurrence in a description, give it a stable identifier or assert that it participated in another relation, first establish which occurrence you mean. The relation can hold before anyone identifies or records it.

#### A.6.REL:4.7 - Keep world-side change separate from episteme editions

Whenever current wording or work says that a relation occurrence, claim, reusable declaration, name, reference, description, or publication "changed," ask what differed before and after. Compare the claim or record, if any, with the grounds for the relation to hold or cease. Could the record be different with the same relation, or the relation different with the same record? Identify each change the evidence supports and apply that object's own continuity, identity, revision or edition rule. This selection does not require an A.10 evidence relation:

| Changed object | Move |
|---|---|
| direct relation occurrence | apply the direct identity rule to the current case facts or constituting history and determine continuation, cessation, split, or another occurrence; for a temporally extended occurrence, use only the temporal boundary declared by that rule |
| relational assertion | identify changed claim content under `C.2.1`; a content change identifies another episteme, while retraction or supersession concerns how the assertion is used |
| `RelationSignature` | identify the changed declaration under `A.6.0` and `C.2.1`; establish an edition relation when continuation as another edition is claimed |
| identifier assignment | assign, retire, or replace the designator under `F.18` |
| reference use in an episteme | reinterpret or retarget the designation under `F.18` and the receiving SlotSpec |
| description episteme | identify changed content as another episteme under `C.2.1`; establish an edition relation when that continuation is claimed |
| publication occurrence | end the current publication occurrence or establish another under `E.24.PUB`; use `E.17` when a changed reader-facing form is needed |

A relation occurrence has identity under its direct rule; a temporally extended occurrence also has temporal history under that rule. Revising an episteme about an occurrence does not by itself establish a change in that occurrence.

Check whether the changed episteme or performed Work changes a participant, a ground or continuity under the direct rule. Current case facts or constituting history must separately satisfy the direct continuation, cessation, or same-versus-new-occurrence rule. Another edition of an assertion, signature, or description episteme, or another publication occurrence, therefore does not by itself entail a new relation occurrence.

Use `A.10` only for a separate evidence-based reliance question. Determine world-side continuation, cessation, or a new occurrence from current-case facts or constituting history under the direct identity rule.

