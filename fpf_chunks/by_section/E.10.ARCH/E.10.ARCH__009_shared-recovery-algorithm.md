---
chunk_kind: "child"
pattern_id: "E.10.ARCH"
pattern_title: "Architecture for Recovering Ontological Meaning in Wording"
section_id: "E.10.ARCH:3"
section_title: "Shared recovery algorithm"
source_path: "FPF-Spec.md"
output_path: "by_section/E.10.ARCH/E.10.ARCH__009_shared-recovery-algorithm.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "E.10.ARCH — Architecture for Recovering Ontological Meaning in Wording"
  - "E.10.ARCH:3 — Shared recovery algorithm"
line_start: 128167
line_end: 128212
dependencies:
  - "A.10"
  - "A.15.1"
  - "A.15.2"
  - "A.15.PROD"
  - "A.17"
  - "A.18"
  - "A.19"
  - "A.19.SPR"
  - "A.22"
  - "A.3.1"
  - "A.3.2"
  - "A.3.3"
  - "A.3.4"
  - "A.6.0"
  - "A.6.1"
  - "A.6.3.CSC"
  - "A.6.5"
  - "A.6.F"
  - "A.6.P"
  - "A.6.P.WMR"
  - "A.6.RCD"
  - "C.16"
  - "C.2.1"
  - "C.2.P"
  - "C.2.P.DR"
  - "C.25"
  - "C.27"
  - "C.27.TA"
  - "C.29"
  - "C.30"
  - "C.30.ASV"
  - "C.30.P"
  - "C.30.STRAT"
  - "E.10"
  - "E.10.DEV"
  - "E.10.MOVE"
  - "E.11"
  - "E.19"
  - "E.2"
  - "E.20"
  - "E.21"
  - "E.24"
  - "E.24.CD"
  - "E.24.PUB"
  - "E.8"
  - "F.18"
  - "F.19"
keywords:
---

### E.10.ARCH:3 - Shared recovery algorithm

Use this five-step object-preserving order only for the ontology question that remains after the `F.19` and compact `E.10` pass:

1. **Bound the wording and use.** Name the exact text span or publication unit, the recurring wording, its sentence function and register, and the working claim or use that makes it consequential. Keep `semanticAreaBaseConcept`, `semanticArea`, and `semanticAreaSenseFamily` as author-facing routing coordinates rather than as candidate project ontology.
2. **Recover the exact subject and claim.** Identify what could bear the property the reader has to explain or act on. The wording may concern one entity, a kind under its membership rule, or how a practice repeatedly produces a result. A passage about one occurrence can help establish any of these when its grounds reach that far. For an obtaining direct relation, identify the relation and its actual participants. For a row, report, or card that states the claim, identify the claim-bearing episteme. For a representation, identify what it represents, how to interpret it and the intended use. Trace an entry to the rule used to construct, select or measure it. For a proposal, try that rule on an allowed input. What could change in the subject while the expression stayed the same? When the reader needs to act on the result, show how to identify the participants in that work and check the relation there. Keep the source's assertion distinct from what those checks establish. When metonymy or compression is plausible, keep both the literal and intended candidates explicit until their defining or testing rules and exact relations or claims distinguish the uses or rule one out.
3. **Bypass restoration when the subject and predicate are clear.** Once the object, relation, assertion, description, publication, representation, work, result, structure, or architecture claim has a clear predicate and governing rule, state or use that claim and finish that part of the repair. Where the next step uses two such claims together, try reading them with different participants or occasions wherever their own rules permit it. If that changes the conclusion, how can the reader tell what has to match? Find what establishes the link or [work out which relation is missing](https://fpf.tools/F.0.2.OA:4.3). Use the PatternID to locate the rule. Identify an exact `ClaimGraph` only when the receiving use depends on it.

   For an authoring or repair Work claim, establish the performer or performers at the scale asserted, using A.13 and A.15.1 for the dated occurrence. A joint edit can be established while the member who introduced a distinction remains unidentified. Attribute a specific choice, derivation or revision only on evidence of that contribution. Use A.2.1 for an assignment asserted in the account. Add F.6 only when this architecture account also consumes precise assignment-bound attribution. State Method, MethodDescription, and responsibility claims separately only when they matter.
4. **Add only receiver-needed apparatus.** Add a reusable `RelationSignature` and A.6.5 `SlotSpec` values, relation-occurrence identity, participant designations, designators, references, publication forms, or C.29 representation elements only when a named later use needs that additional object. Keep each item under the rule that defines its identity or use, and cite the pattern containing that rule. Use an E.24 `onticSlotRelation` only after durable ontic settlement makes that exact relation current.

   If the same entity participates in several direct relations, is designated in several assertion or occurrence-description epistemes, or corresponds to several representation elements, keep those uses distinct under their separate predicates. Shared entity identity does not merge the relations, epistemes, designations, or representation correspondences.
5. **Write the shortest usable sentence.** State the governed object, direct relation or claim, and admissible action-facing use so the working reader need not consult the applicability row. Add a guard only when the `F.19` plausible-intended-reader test warrants it. Try the repaired sentence in the receiving work. Where several premises must apply together, establish what has to match across them and how the reader can tell. Try the shortened account with the information the reader may use in time. For a guarantee, consider each decision. Which situations can the decision maker not yet tell apart? Can one response with the required grounds still allow completion as promised in all of them? Follow each possible outcome to the next choice (§9). If responsibility passes between readers, find instructions they can follow together (C.45 §4.2). A reader who cannot tell which earlier choice was made must be able to act without that knowledge, even across branches the author considered separately. Keep any unresolved dependency visible.

Perform a terminology-source audit only when source ontology can change the governed object, direct relation kind, participant meaning, actual participant kind, declaration-local `SlotSpec`, assertion-side participant designation, exact use, admissible use, or the defining or testing rule selected for the claim. Stable ordinary prose remains ordinary. A source tuple or argument place remains representation-side until an explicit correspondence to a declared `SlotSpec` is current.

For unclear collective-work or methodology wording, use E.10:0.2c.7 for result, output, outcome or work product; :0.2c.7a for goal, purpose or Method concern; and :0.2c.13a for contribution. A.6.P recovers the predicate and participants; C.2.P handles an unresolved source/content/use distinction. Continue under the rule for that claim, including the conditional Method/Work branch below. Preserve clear ordinary or locally defined uses. Missing facts and an absent defining rule are different stops. For a recurring restoration Method, use §6 to locate or develop its full pattern.

#### E.10.ARCH:3.1 - Method, work, and P2W claim-rule constellation in wording restoration

Use this branch when one source label, project handle, or project concern points to changing, producing, selecting, deriving, controlling, or maintaining an `EntityOfConcern` rather than to one typed FPF value.

For the naming choice between *method*, *practice*, *culture* and other contextual synonyms, apply E.10:0.2c.21a. A.3.1 recovers the reusable way from the actual claim. When that meaning is clear, use the chosen explanatory name and return to F.19. The choice of synonym calls for no further restoration.

Do not name a new recovery object. Recover each current value and claim separately: one locally used `U.Method`; a `U.MethodDescription` episteme that describes that method; exact method-side relations and, only when a named use depends on their organization, the A.22-selected structure locally designated `MethodRelationStructure`; a mechanism or formal-substrate declaration; a mathematical-lens or other representation use; a `U.WorkPlan`; dated `U.Work`; an actual transformation; a production, inception, or completion claim; a changed-referent relation; a measurement, evaluation, choice, or decision result; an evidence, source, gate, publication, temporal, delivery, or acceptance relation; a selected structure; an obtaining C.30 `ArchitectureRelation` with its actual holon and structure participants; a separate `ArchitectureClaim` episteme; an architecture-description episteme only when that use is current; or another object named under its defining or testing rule. A.15 keeps system-role classification, assignment, Method, MethodDescription, WorkPlan, dated Work, and F.6 attribution separate. Unresolved *role* wording still uses `E.10.ROLE`.

When wording concerns a relation among methods or method families, recover the relation itself—for example, serial or parallel composition, guarded choice, iteration, refinement, substitution, decomposition, parameterization, family membership, selection, or fallback. Use `A.3.1`, `G.5`, or the rule that defines or constrains that relation. If a named use depends on how several such relations are organized, use A.22's criterion to select the structure and call it `MethodRelationStructure` locally; that name creates neither a U-kind nor another relation.

A graph, algebra, tuple, or other notation may represent those relations or their selected structure. Match each sign you rely on to the methods and relation it represents (§3). What does the method’s construction rule allow or require? When putting a formula into words, identify the results it admits for a given input. What does the job supply? Where practitioners must obtain an input or devise a result, recover how they can do so and what would warrant it. If the formula tells you only which proposals pass, use [C.47 §4.3](https://fpf.tools/C.47:4.3) to look for a construction when one is owed. Where the practice teaches a way of finding proposals, try it again with only the distinctions the formula retains. Which choices must hold across inputs and which may vary with them? Read the sentence back for what it promises. Existence, a way to obtain a result and freedom to choose among results each need their own grounds (E.10 §7.4). If two operations are ordered, does the second need what the first produces, or does it merely come later? For a claim about one performance, follow the actual result to its use. Use C.29 for a separate mathematical representation or transfer question.

A claim-bearing episteme that describes the relation remains separate from it. `U.MethodDescription` still means an episteme that describes one Method. Do not classify one value as both `U.Method` and `U.Mechanism` unless the defining rules for those two kinds independently admit both claims.

The authoring note may record the affected entity; the exact source or practice boundary, effective scheme, model-use structure, situation, scope, or frame when it changes the claim; a change or maintained-condition claim; any current state or delta predicate; and the exact objects and relations exposed by the wording together with the rules that define or constrain them. This is a wording-repair note. Keep each project-side value under its own defining or testing rule and preserve its identity separately; the pattern ID remains a locator.

Treat `input`, `raw material`, epistemic `source data` or `source material`, `output`, `result`, `outcome`, `deliverable`, `handoff`, and work-name wording as triggers only while their exact relation is hidden. Once clear, bypass E.10.ARCH: use `A.3.2` only for a description episteme about one exact method; `A.15.2` for an intended participant or use in planned work; `A.15.1` and the exact resource or participation pattern for a dated Work occurrence; `A.3.4.P` and the direct transformation pattern for an actual transformation participant; `A.15.PROD`, the measurement or evaluation pattern, or the delivery or acceptance pattern for the exact result claim; and the applicable representation rule when the word names an argument, tuple component, graph element, or other representation place.

Use `C.29` only for a separate question about choosing, transferring or relying on the mathematical representation. Use `C.2.P` only while an unresolved epistemic source or source-to-use distinction prevents selecting or using the direct pattern. Keep physical material under its direct physical governor.

If the exact method/work-boundary relation is still hidden after generic relation recovery, apply `A.6.P.WMR`. Its result remains exactly one family: a positive or governed-negative direct subject-relation claim; an exact `A.6.1` operation-application binding; an exact local `A.15.PROD` or `A.6.RCD` claim; or reason-specific non-assertability under `A.6.P.WMR:4.3`.

If the attempted claim cannot be made, look first for the rule that would settle it. A missing predicate, applicability condition or occurrence rule can leave you with `missing-governor`. If a needed fact about applicability or the test is unavailable, report `missing-information`. Use `factually unsupported` when the rule applies and the facts suffice to show that the attempted claim fails its test.

Of these three reasons, only a missing rule can point to a need for a new relation definition or declaration. Known inapplicability and missing constructor semantics retain the other continuations defined in A.6.P.WMR:4.3. Classification, a generic result label, a type-correct designation, planned use, or inferred opposite polarity does not close the branch.

Durable naming follows the governed value. `F.18` may name a performed Work occurrence only after its A.15.1 occurrence basis is established, and it names neighboring production, measurement, evaluation, delivery, and acceptance results separately. If a proposed `U.*` name merely repeats a declaration-local `SlotSpec` label or a participant meaning stated in a direct-relation rule, keep it local unless E.24 supplies durable identity, action-facing gain, and the exact relation involved. If repeated Method, Work, or process material is proposed as durable ontology, its E.24 ontic decision and, for any public `U.*` kind, `E.24.UK` admission plus the pattern containing the kind's defining rule must precede current citation.

