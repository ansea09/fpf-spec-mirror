---
chunk_kind: "child"
pattern_id: "A.15.PROD"
pattern_title: "Production Work, Entity-Identity Inception, and Production Completion Recovery"
section_id: "A.15.PROD:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/A.15.PROD/A.15.PROD__005_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.15.PROD — Production Work, Entity-Identity Inception, and Production Completion Recovery"
  - "A.15.PROD:4 — Solution"
line_start: 39152
line_end: 39366
dependencies:
  - "A.1"
  - "A.10"
  - "A.13"
  - "A.15.1"
  - "A.15.2"
  - "A.15.6"
  - "A.3.1"
  - "A.3.4"
  - "A.6.1"
  - "A.6.P.WMR"
  - "A.6.RCD"
  - "B.3"
  - "C.2.1"
  - "C.2.P"
  - "E.18.1"
  - "E.24.PUB"
  - "F.18"
  - "F.6"
  - "G.11"
keywords:
---

### A.15.PROD:4 - Solution

The practitioner **MUST** separate the production questions the recipient needs answered, identify the subject of the requested claim and gather the facts that decide it. Identify the Work when attributing a change or closing production. The practitioner **MUST** state each answer as a separate local compound relation-bearing claim and **MUST** stop or return a blocker when a required predicate, criterion, applicability rule, boundary fact, work granularity, or transformation-composition rule is missing.

When the receiving use needs the separately referable claim, identify its C.2.1 episteme. When the receiving use also depends on availability to an audience through a form or carrier, establish the separate E.24.PUB publication occurrence.

**Core and branch cut.** Start from the production question. For each answer identify the participants and connect the facts through declared predicates or a local compound claim under A.6.RCD disposition 2.

Recover Work, transformations, identity, evidence and later uses under their own rules. Carry over a fact only where it supports the selected claim.

#### A.15.PROD:4.1 - Split the three questions before recovering evidence

| Question | Claim content | Ordinary stopping result | What it does not establish |
| --- | --- | --- | --- |
| Production-work participation | `currentWork` is `productionWork`, or `currentWork` is a declared proper work part of `productionWork` | one local positive or negative compound claim, or a work-grounding blocker | entity inception, completion, delivery, acceptance, or a universal production-work kind |
| Entity-identity inception | `producedEntity` first satisfied the applicable `productIdentitySpecification` at `inceptionBoundary`. Attribution identifies the governed effects of the Work that first satisfied the rule, including the joint effects of separate Work occurrences where applicable | the first time or a supported bound on it. When attributing inception, the supported Work claim or claims, or the missing ground | production completion, later persistence, acceptance, or a reusable binary relation kind |
| Production completion | `completionSubject` satisfies applicable `productionCompletionCriterion` at `completionBoundary`, and a separate declared closure predicate or local claim connects that satisfaction to `productionWork` | one state-satisfaction claim plus, when asserted, one historically indexed Work-completion claim; otherwise the closure blocker | entity inception, delivery, acceptance, release, publication, or availability |

A single record can support claims about different subjects at different times.

#### A.15.PROD:4.2 - Recover the smallest base

The practitioner **MUST** use only objects needed by the selected branch:

| Working name | Object and governor | Required contribution |
| --- | --- | --- |
| `productIdentitySpecification` | one C.2.1 predicate-definition episteme whose subject pattern states the identity rule; any continuing-edition relation to another specification episteme is stated separately | identifies the rule applicable at inception without presupposing a future entity |
| identity-specification applicability basis | one named applicability predicate with its participants and boundary facts, or one filled local compound claim selected under A.6.RCD disposition 2 | applies the specification episteme to the candidate basis, subject context, and candidate `inceptionBoundary`; it introduces no universal applicability relation |
| `producedEntity` | one `U.Entity`, designated only after inception | is the entity whose identity rule first became true |
| `productionMethod` | one `U.Method` under A.3.1 | states the governed way of doing, intended production effect, applicability, and relevant identity or completion criterion meaning |
| `currentWork` | one Work individual admitted under `U.Work` by A.15.1 | designates the world-side dated occurrence; the grounding instructions below recover its basis |
| `productionWork` | one Work individual admitted under `U.Work` by A.15.1 | designates either the same occurrence as `currentWork` or the larger Work occurrence of which `currentWork` is a declared proper part |
| `actualTransformation` | one or more independently identified `U.Transformation` occurrences under A.3.4 | names what changed without becoming the work or the produced entity |
| work-to-change basis | one named domain predicate with Work and transformation participants and obtaining case facts, or one filled local compound claim selected under A.6.RCD disposition 2 | establishes that selected changes are effects of work; coincidence is insufficient |
| `completionSubject` | the state-bearing entity or continuing referent judged by the completion criterion | keeps the criterion's subject explicit instead of applying a product-state test to Work |
| `productionCompletionCriterion` | one C.2.1 predicate-definition episteme whose subject pattern states the state-satisfaction rule; any continuing-edition relation to another criterion episteme is stated separately | specifies which state of `completionSubject` counts as complete under that rule at the candidate boundary |
| production-work closure governor | one declared subject predicate or one filled local A.6.RCD claim that connects criterion satisfaction for `completionSubject` to closure of `productionWork` at the boundary | states why the Work is complete; criterion satisfaction alone does not supply this link |
| local assertion | one C.2.1 episteme | states one answer, including a separate claim for state satisfaction and another for Work completion when both matter |

For `currentWork`, recover every performer through A.13. Apply [A.15.1 §4.1](https://fpf.tools/A.15.1:4.1) to the independently identified action. Establish its construction and performance history, which Method it actually followed, its extent and the facts placing it within a System boundary throughout that extent under a declared local rule. After admission as Work, state the obtaining `enactsMethod` and containing-System relations for that occurrence.

When this production claim also consumes assignment-bound attribution, reuse the already grounded A.13 assignment occurrence and its directly declared species, then test the separate F.6 relation through that same assignment.

Missing or failed F.6 alone preserves independently admitted Work. If the same finding questions an admission premise, recheck that premise and its dependent claims.

Name an additional enactment, binding, resource-use, or affected-referent relation only when the production claim uses that independently obtaining fact; none is a field stored in the occurrence.

A neighboring object enters only when a named predicate or filled local claim connects it to the selected Work, entity, or claim and omitting that connection could change the required finding, its grounds or the action. Otherwise keep method descriptions, work plans, objectives, commitments, product specifications, evaluation results, and E.24.PUB publication occurrences, forms, and carriers separate. None is constitutive of every production occurrence.

#### A.15.PROD:4.3 - Select one production-work branch

**Whole-work branch.** `currentWork = productionWork` is admissible only when that dated Work enacts `productionMethod`; the method states its intended production effect; a named applicability claim applies the method to this case's inputs and conditions; the named work-to-change predicates obtain for the Work and transformations; and the identity or completion criterion that decides the selected question is named and applicable.

A familiar broader production label establishes no parent work.

**Proper-part branch.** `currentWork` is admissible as a proper part of `productionWork` only when `OperationalPartOf_work` or another A.15.1 work-part relation with fitting occurrence semantics obtains. Interval overlap or concurrency is asserted separately and establishes neither parthood nor coordination.

The containing Work must likewise enact the production method; the method must state its intended production effect; a named applicability claim must apply it to the containing case; the named work-to-change predicates must obtain; and the identity or completion criterion that decides the selected question must be named and applicable. A shared label, project membership, common referent, temporal containment, overlap, or adjacency in a plan establishes no work parthood.

The two branches can support different bounded uses. A nut-fastening occurrence can be the whole production work for a narrowly bounded finishing operation and also a proper part of a larger car-production occurrence, provided each local claim names its extent, criterion, and work relation. `productionWork` is a relation-defined reading of one Work occurrence admitted under `U.Work`, not an intrinsic kind.

#### A.15.PROD:4.4 - Ground actual effects without inventing transformation composition

The practitioner **MUST** first recover every transformation independently through A.3.4: changed referent, exact extent or formal boundary, boundary conditions, before/during/after facts, and continuity or reidentification rule. For each direct link claimed, the practitioner **MUST** then name the declared domain predicate for the Work and transformation, state its participant order and show which facts establish that link.

If no one direct predicate suffices, use a local compound claim selected under A.6.RCD disposition 2 only when its constructor, governed base predicates, participants, and case facts are recoverable.

If neither a direct governor nor a sufficient compound-claim rule exists, keep the Work and transformation separate and return `missing-governor[work-to-change]`. If a governor exists but a deciding case fact is unavailable, return `missing-information`; if the available basis is sufficient and the positive test fails, return `factually unsupported`.

A negative conclusion additionally needs the governor's applicable non-obtaining criterion or complete closure basis.

Temporal overlap, a common changed referent, a delta expression, a log record, or a post-state picture may supply evidence for those facts; the declared predicate or compound claim and its obtaining facts establish the link.

One transformation identified at the resolution needed by the production claim establishes neither presence nor absence of finer transformation parts. Work parts, method parts, samples, temporal subdivisions, concurrent changes, and flow representations do not establish transformation parts or a composite transformation.

If the selected production claim uses only independently identified transformations, continue without a composition claim. If it asserts positive composite-transformation identity, transformation parthood, or transformation holonhood and no accepted governor supplies that basis, return the missing-governor blocker. Composite `identityClosingWork` under A.15.1 does not cure that blocker and does not imply an isomorphic composite transformation.

#### A.15.PROD:4.5 - Recover entity-identity inception

**Definition: A15PROD-D1 (Entity-identity inception).** Entity-identity inception is the boundary at which `producedEntity` first satisfies the identity rule stated by `productIdentitySpecification` and a named applicability predicate or filled local claim applies that specification to the candidate basis, subject context, and boundary.

Plain: **when this entity first exists**. `inceptionBoundary` is a case-local boundary designator, not a second technical term, claim kind, or relation kind.

**When did it first exist?** Read the identity rule for this candidate. Trace each required condition to what could establish or end it, including a change in the rule’s applicability. Look for the relevant events in the production history. Where the list may be incomplete, test whether an earlier qualifying state could have come and gone between observations. A first boundary must itself qualify and precede every other qualifying boundary under the declared order. In a partial order several minimal boundaries may be incomparable. If the order gives no first member, report what it does establish. If the earliest evidence only shows existence at a particular time, say “by then”. A complete state history can settle the time even if the worker is unknown.

**When must several conditions hold together?** Match the candidate, the applicable rule and the versions to which the conditions refer. Within each admissible history intersect the times when all required conditions hold, including renewals and the rule’s own applicability. A time possible for each condition in different histories need never be possible for all of them together. For instance, if each condition holds on a single interval `[sᵢ, eᵢ)` on the same timeline, take `s = max sᵢ` and `e = min eᵢ` over the finite, nonempty list. The joint times are exactly those at least `s` and below `e`. The first is `s` if `s < e`. Otherwise there is no common time. If the rule allows alternatives, take the union of the qualifying times for compatible alternatives **within that history** before finding its first time. Under the declared order check every possible earlier or incomparable boundary (§4.7). Could any of them also qualify? Establish that at least one history fits the evidence. If none does, resolve the discrepancy before deciding when this entity first existed. Otherwise compare the findings across all histories that fit. Give a definite first boundary only if every such history has that same first boundary. Otherwise report what holds across them, such as a supported bound, and what remains open.

**Which Work brought it about?**

1. Identify the C.2.1 predicate-definition episteme `productIdentitySpecification` stating the subject rule.

   Before inception refer to the candidate basis and to Work and its effects.
2. Give the applicability predicate or filled local claim for that specification, basis, context and boundary.
3. Establish `inceptionBoundary` as above. Designate `producedEntity` only on the after-side of that boundary.
4. Identify the contributions to first satisfaction. Several separately admitted Work occurrences may supply jointly necessary conditions. Name one `identityClosingWork` only with grounds for a single occurrence. For a composite establish its A.15.1 admission and work-part relations.
5. Connect each contribution through its governed Work-to-change and change-to-identity grounds to first satisfaction for that candidate, specification and boundary.

   Identify the claim's C.2.1 episteme for separate reference. Add an E.24.PUB occurrence if a named form or carrier must make it available.

A local inception claim **MUST** be indexed by the specification episteme and applicability basis used at `inceptionBoundary`. A later specification episteme does not silently rewrite that earlier claim.

A C.2.1 `EpistemeEditionRelation` can trigger refresh of a dependent use. Check the new specification's own applicability at the boundary in question.

Without that relation assess applicability independently. Reject continuity only on grounds supplied by the continuity rule.

If applicability changes, qualify a new claim or identify its blocker. Preserve the earlier indexed claim.

If separately established contributions together first meet the rule, credit each on the evidence for its effect, even when the works have not been shown to form one composite Work (§5.3). Keep incomparable minimal work composites separate unless a selection rule applies.

**Regulated-identification boundary.** Identifier allocation and entity inception are separate claims. If the applicable subject-identity rule makes allocation constitutive, apply that rule. When a practice keeps allocation at build or registration separate from entity status, the identifier helps identify the candidate again. Establish continuity separately. First existence then requires a separate applicable identity rule; its absence yields the identity-governor blocker.

#### A.15.PROD:4.6 - Recover state satisfaction and historically indexed production completion

Completion wording often hides two claims. Find the rule for counting this product as complete at the time in question. Establish what state the product was in then and any history the rule calls for. Use observations from that time or other evidence that establishes those facts. Apply the rule to that state and history. Then check the order or closure procedure for what the producer still owed. A build can make a file available at 09:11 and still have to keep it accessible for a full minute (§5.9). Check whether the rule for closing that Work makes the product’s state and history sufficient. If it calls for anything else, establish that separately. Where no such rule is available, retain the finding about the product and leave closure open.

The **state-satisfaction claim** names:

- `completionSubject` whose state is judged;
- `completionBoundary`;
- `productionCompletionCriterion` episteme applicable to that subject and boundary;
- the named applicability predicate or filled local claim; and
- the boundary-state facts and the criterion predicate they satisfy.

When persisted, this C.2.1 episteme has `completionSubject` as its EntityOfConcern. It says nothing yet about whether Work is complete.

The separate **production-work-completion claim** names `productionWork`, the state-satisfaction claim, the same boundary, and the declared closure predicate or filled local A.6.RCD claim. Show how that rule closes the Work on this state finding together with any other facts the rule requires. Its EntityOfConcern is `productionWork`.

If no closure governor is available, keep the positive state-satisfaction claim and return `missing-governor[production-work-completion]`; do not apply a subject-state predicate to Work by metonymy.

Index every historical state-satisfaction and Work-completion claim by its criterion episteme, applicability basis, boundary, and boundary-state facts.

Later damage, loss, destruction, delivery, rejection, acceptance, release, publication, or unavailability receives a separate claim. Rework or later production Work that closes under an applicable criterion at a later boundary receives another local Work-completion claim.

Entity-identity inception, criterion satisfaction, and production-Work completion remain separate even when they share a boundary. A later evaluation-result episteme may support one of these claims under a direct evidence-use relation; the branch's declared predicates and facts establish its boundary, subject state, and Work closure.

Past Work and the two completion claims remain addressable after later destruction or evidence decay. A later assertion carries its own evidence currentness and reliance status. The produced entity, measurement or evaluation result, delivered entity, acceptance verdict, release, publication, availability, and downstream effect remain objects and claims defined and tested separately.

**Practice-specific criteria stay local.** NASA systems-engineering guidance, Scrum's Definition of Done, and similar authoritative practice sources can supply a criterion for the subject and practice use they address.

A.15.1 Work identity and a subject-practice closure predicate or local claim separately establish whether criterion satisfaction closes that Work. Transition, delivery, review, and release retain their own claims.

#### A.15.PROD:4.7 - State one local claim and stop

The default A.6.RCD disposition is **local compound relation-bearing claim**. For an ordinary positive answer, the practitioner **MUST**:

1. select one production question the recipient needs answered. If the recipient needs the answer for a further action or decision, name that action or decision and state what the answer must settle;
2. recover the participants, direct predicates, applicability facts, and boundary facts needed by that question;
3. state the smallest readable conjunction of those governed facts and the one answer it supports, or return the missing-information, missing-governor, criterion, applicability, work-granularity, or boundary-state blocker; and
4. keep any durable answer in one truthful C.2.1 episteme with claim content, one `EntityOfConcern`, and an effective reference scheme, then stop without introducing a relation kind, relation signature, or relation occurrence.

This ordinary positive branch does not require the practitioner to name a substrate document, constructor, hidden-witness policy, polarity algebra, or ordered-boundary operator. It requires the governed facts and a readable answer.

Open author-side semantic replay only when A.6.RCD:4.2 requires a substrate pin—nontrivial, interoperability-facing, proof-bearing, high-consequence, or reusable use—or when the current negative claim or first-satisfying-boundary claim depends on negation, witness, ordering, or earliest-boundary semantics.

**Branch constructor semantics for the triggered replay.** These are branch-local claim constructors, not a universal production algebra:

| Branch | Least constructor over governed base claims | Hidden-participant, polarity, and time policy |
| --- | --- | --- |
| production-work participation | establish §4.3 for `productionWork` with its Method, affected referent, changes and applicable criterion. Identify `currentWork` with it or establish the admitted part and the particular A.15.1 work-part relation | retain each participant and conjunct, including transformation and criterion witnesses. A negative needs the substrate's negation law |
| entity-identity inception | select the first boundary satisfying the applicable identity rule over the declared ordered domain. For attribution, include the Work, its governed effects and the Work-to-change and change-to-identity links that establish which Work brought this first satisfaction about | the candidate basis remains distinct from the after-side entity; work parts and actual transformations remain named or follow the substrate's explicit witness policy; incomparable minimal work composites remain plural, and A.15.PROD supplies no arbitrary minimization rule |
| production completion | one boundary-indexed conjunction first states criterion satisfaction for `completionSubject`; a second conjunction states `productionWork`, that satisfaction claim, and the declared closure predicate or local closure rule | the claims keep their different entities of concern; no earliest-boundary operator is implied unless separately required, and missing closure semantics preserves satisfaction while blocking only Work completion |

For DPF or FPF authoring and every other pin-triggering use, the responsible author or modeler **MUST** name the selected substrate and edition and replay its constructor inputs, output claim, applicability, hidden witnesses, polarity law, and temporal policy.

A negative or earliest-boundary claim **MUST** recover the negation, witness, ordering, or selection semantics it consumes even when no broader replay is needed.

If no current substrate supplies semantics that the claim requires, return the **missing-substrate blocker**. A.15.PROD supplies no fallback operator.

For an ordinary positive result, the `EntityOfConcern` is `currentWork` for production-work participation and `producedEntity` for entity-identity inception. Completion uses `completionSubject` for the state-satisfaction episteme and `productionWork` for a separate Work-completion episteme.

A modeler **MUST** split claim content that cannot truthfully concern one entity and **MUST NOT** manufacture a union concern from work, method, transformations, criteria, evidence, and receivers.

A named use of reusable predicate semantics may justify one predicate-definition episteme, with the subject pattern locating its defining ClaimGraph.

Consider a subject-specific derived relation kind when a named use consumes occurrence identity. The subject definition must then state obtaining, applicability, base dependencies and occurrence identity, adding recurrence, cessation and continuation conditions when those distinctions matter. A.6.RCD defines that candidate-construction branch; A.15.PROD defines no such kind admission by itself.

#### A.15.PROD:4.8 - Separate recognition from assurance

**Recognition branch for ordinary work.** Use the three questions in section 1, the branch outcomes in section 4.1, and the ordinary claim rule in section 4.7. Stop with one readable answer or blocker; open only the semantic replay needed for a negative claim, an earliest-boundary judgement, or an A.6.RCD:4.2 substrate pin.

**Assurance branch for authors and high-consequence use.** Replay the basis in six visible groups:

- **Work and Method.** Check work identity and every relied-on work-part relation, the actual `enactsMethod` relation, method applicability, and the intended production effect.
- **Actual change and entity inception.** Check every work-to-change and change-to-identity predicate and retain the explicit non-inference from work or method composition to transformation composition.
- **State satisfaction and Work closure.** Check every criterion-applicability fact and boundary-state satisfaction fact. Keep the state-satisfaction claim separate from the closure predicate or local claim that closes the Work.
- **Claim epistemes and their current basis.** Check the identity-specification and completion-criterion epistemes, the named applicability predicate or filled local claim for each episteme at its claimed boundary, any separately current C.2.1 `EpistemeEditionRelation`, C.2.1 identity, and the evidence-use relations relied on.
- **Deciding premises.** Check that each conclusion is supported by the premises it consumes. Use positive or discriminating cases when needed to establish or explain that dependence; reuse sufficient existing proof or verification.
- **Pinned author substrate.** When A.6.RCD:4.2 requires a pin, DPF and FPF authors **MUST** record the selected substrate and edition and expose direct base predicates, applicability, hidden participants, polarity law, boundary domain and ordering, witness policy, and every earliest-boundary rule used by the claim.

Assurance may warrant reliance on the claim. Work, change, entity inception, and completion remain established by their branch predicates and obtaining facts.

**Assurance scope by use.** Replay only what the reliance consumes. For assurance of a model or declaration, check claim content, one truthful `EntityOfConcern`, reference scheme, participants, predicates, polarity, and boundary indexing.

A conformance use checks that the selected branch reaches one grounded answer or blocker and stops. Each assurance use assesses the stated claim; it neither widens that claim nor replaces the branch predicates and facts.

#### A.15.PROD:4.9 - Run the recovery sequence and stop

Use §4.7 for each question. Go to §4.3 for the whole or part, §4.5 for inception and attribution, §4.6 for completion. Stop with an answer or its blocker.

If later reuse needs a durable claim, identify its C.2.1 episteme; if the receiving use also needs availability through a form or carrier, establish the separate E.24.PUB occurrence.

Open delivery, acceptance, release, publication, availability, result, evidence, assurance, or relation-kind questions only where the requested finding, action or decision requires them. Establish each on its own grounds.



##### A.15.PROD:4.9.1 - Triggered author replay


Continue only for an A.6.RCD:4.2 pin-triggering use or when a negative or earliest-boundary answer consumes additional semantics:

1. name the branch-local constructor and, when a pin is required, the substrate and edition; expose only the inputs, applicability, hidden-participant or witness policy, polarity law, boundary domain and ordering, and temporal rule that can change this answer;
2. for entity inception, verify the ordered candidate-boundary domain and earliest-satisfying rule; for a negative claim, verify the applicable negation law; for completion, keep the claim indexed by its criterion, applicability basis, and boundary;
3. if one required operator or substrate is unavailable, return the missing-substrate blocker rather than lowering the absence to a negative production answer; and
4. stop after the author replay returns the same ordinary answer or blocker.

