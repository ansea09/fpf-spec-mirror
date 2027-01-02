---
chunk_kind: "child"
pattern_id: "A.3.1"
pattern_title: "U.Method: Reusable Way of Doing with Explicit Applicability"
section_id: "A.3.1:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/A.3.1/A.3.1__005_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.3.1 — U.Method: Reusable Way of Doing with Explicit Applicability"
  - "A.3.1:4 — Solution"
line_start: 11301
line_end: 11591
dependencies:
  - "A.1"
  - "A.1.1"
  - "A.15.1"
  - "A.15.2"
  - "A.22"
  - "A.3"
  - "A.3.2"
  - "A.6.1"
  - "A.6.5"
  - "A.6.RCD"
  - "A.6.REL"
  - "B.1.5"
  - "C.2.1"
  - "C.2.P.DR"
  - "C.29.1"
  - "C.3.1"
  - "C.3.2"
  - "C.39"
  - "E.18"
  - "E.18.1"
  - "E.20"
  - "F.9"
  - "G.5"
keywords:
---

### A.3.1:4 - Solution

A `U.Method` is a repeatable way of doing work under stated conditions. In ordinary instructions, name the action and the conditions under which the method applies. A description can explain how to do the work before anyone performs it.

It is a non-agentive holon kind. Part methods can be selected, bounded, ordered, joined, adapted, and hidden or exposed through method interfaces to form a whole method with its own preconditions, effects, constraints and means of checking them. For an invariant, specify the property and the occasions on which it must hold (§4.1). The whole method may then be used as a part method in a larger method.

A `U.Method` is:

* **semantically local**: its identity depends on the reusable action and the declared participant meanings, applicability, starting conditions, intended results, rules for acting, limits during the work and other bounds. Add an effective reference scheme and local senses only when a meaning difference would change the method identification or a stated comparison;
* **concern-explicit**: it states what the performer is to do or decide and to what end. Keeping a service available throughout a change can itself be the purpose, even if the service looks the same afterwards.
* **description-independent**: one method may be described by several `U.MethodDescription` epistemes;
* **run-independent**: one method may be enacted by many Work occurrences admitted under `U.Work`;
* **assignment-independent**: Method admission conditions may name local system-role kinds or capability-fit conditions, but named holders and obtaining assignments belong elsewhere;
* **participant-semantic**: it may state generic participant meanings and method-side applicability without declaring `RelationSignature` SlotSpecs, `OperationAlgebra` argument or result positions, planned fillers, or actual participants.

Do not begin by replacing *method* or *practice* with a preferred technical word. First finish the ordinary sentence, "Here the text is trying to name or assert `___`." Then use this table:

| If the text is about... | Govern it as... |
| --- | --- |
| semantic way of doing | `A.3.1 U.Method` |
| relation or composition among methods, method families, method-description epistemes, or local method expressions | `C.2.1` or the exact comparison/direct-relation pattern for an actual relation among description epistemes; `A.22` only for a selected structure whose constituent relations already obtain; `C.11` for local choice, `A.19.SelectorMechanism` for selection from comparisons, `G.5` for the declared set result; `A.15.1` for `enactsMethod`; `B.1.5` for order-sensitive method composition; `A.6.3.RT` for representation correspondence, with `C.29` for mathematical-lens use |
| description of that way of doing: SOP, program, proof script, solver model, protocol, diagram, process model, recipe text | `A.3.2 U.MethodDescription` |
| source phrase such as *practice*, *technique*, *school*, *tradition*, or a local method label whose claim is unclear | leave it unresolved until the sentence identifies a reusable way, description, discipline or tradition, or model-use boundary; use `A.1.1` for the bounded-context or model-use claim and `C.36.P` for the cultural-evolution, tradition, style, canon, recognition, selection, or mediation claim |
| selected formal declaration or mathematical lens | `A.6.0` for the declaration; `C.29` when a stated use applies the mathematical lens |
| mechanism declaration or realization relation | `A.6.1` and `E.20` |
| system-role assignment, relation among exact system-role kinds, direct responsibility relation, or holder eligibility hidden under a practice or Method phrase | `A.2`, `A.2.1`, `A.2.7`, `A.6.RCD`, and `A.15` as applicable |
| planned dated work or authorization to prepare work | `A.15.2 U.WorkPlan` plus the relevant gate, authority, or commitment pattern |
| dated work occurrence or run; trace, log, or result record | Use `A.15.1` for the dated Work. Route a separate record or result by what it asserts—measurement, evaluation, production, delivery, acceptance, or evidence—and link it to Work only through a relation whose predicate and participants are defined by its direct pattern or declaration. |
| field, bounded-context or model-use, discipline or tradition, recognition or selection, mediation, variant, or cultural-evolution claim | Use `A.1.1` for a bounded-context or model-use claim; `C.20`, `C.36`, or `C.36.P` for a discipline, tradition, canon, or cultural-evolution claim; and `F.17`, `F.18`, `F.9`, `C.18`, `C.19`, `G.5`, or `G.11` only after the sentence names its sense, recognition, mediation, variant, selection, or currentness claim. |
| evidence or provenance relation for a claim | `A.10` |
| graph path, query, table, dashboard, publication face, or pattern relation made to prescribe action by its layout | apply `C.2.P.DR`, then state the method, Work, gate, or authority claim—or stop when none is present |

#### A.3.1:4.0a - Strategy wording by claim position

Treat `strategy` as ordinary source wording until the sentence's claim position is clear. Do not mint `U.Strategy`.

When the wording names a reusable way of deciding or acting under stated applicability, it identifies a `U.Method`. A clinical treatment strategy, manufacturing setup strategy, search strategy, or negotiation strategy qualifies only when it states the reusable action, participant meanings, preconditions, intended result, and bounds.

When a protocol, playbook, program, diagram, or prose passage describes that way, that episteme may be a `U.MethodDescription`. Reusable strategizing can itself be a `U.Method`; a dated strategy workshop, search episode, or planning session is a Work individual only when its A.15.1 occurrence basis is grounded.

Use C.11 for a local choice. Where the repertoire calls for a governed selector, use `A.19.SelectorMechanism` and G.5 for its criteria, policy and outcome. A label such as *strategy* leaves the method open.

Leave quoted or explanatory *strategy* wording alone when it carries no FPF claim. Use the distinctions above to derive the claim from the sentence in context and locate its definition. If different claims still fit, say which fact would settle the reading (§4).

#### A.3.1:4.1 - Devise a method or identify one for first use

**What is the work for?** Start with the request, an observed difficulty or a proposed change. Follow what a person or system does with the result, including any use while the work is in progress. For a request to establish a fact, start from the fact at issue and what would count as evidence. The answer itself may complete the job.

If all you have is a difficulty, work through the task, or follow an earlier attempt, to the first thing someone cannot do or establish. Work out what supplying the missing help or information would let them do. If the purpose is still unclear, take a proposed or familiar step. In thought compare doing that step with omitting it, delaying it or changing how it is done. Follow who could then do what, on which occasion, and what else would change. A difference suggests a possible aim or limit. Check the agreement, the work that depends on it or the grounds for the claim. Where a preference has yet to be formed, let whoever is entitled to choose compare the consequences (C.39.PAR §4.2). The original performer may never have intended a benefit you now see. With only a new means to start from, trace a possible effect on an input it accepts. Look for work that could use the effect and check whether you can produce it there (C.39.INV §4.2).

**When does it matter?** Identify what the performer is to change, keep running, establish or do. Where someone relies on it, find out what they expect to do. Vary one property in thought, such as the availability of a service, the range of a claim or the timing of an action. Trace the consequences. Use those consequences to propose limits on the variation and the periods they should cover. Check any agreed limits separately. Imagine delivering the intended result on time despite an interruption. Trace what would happen if the interruption fell just when someone needed the service. Restoring service by closing time may allow a break. To check whether every caller got through, include calls made during the break. To promise uninterrupted service, show how callers could get through at any time, even in a period when nobody actually called. Check which commitment was made. For a service, identify who can call on it, what counts as a response, the allowed delay and the times covered. For a claim, trace the conclusion back to its premises. If someone relies on it, check when a change could invalidate their inference. Check any direct prohibition too. A ban on writing to a record can apply even to writing back the same value.

**Devise the way.** Identify what the performer will have at the start and which decisions are theirs. Start with a requested result or one you expect would help. Take one thing the performer already has or can obtain and imagine supplying it as all or part of the result. Check it against any terms already set. For a further use, follow the recipient’s operations from what they would receive. At each choice, derive what they could do with their stated preparation and the means available by then. Where it falls short, compare what the recipient has with what would let them proceed. Trace that difference back to something the performer could change and work out what else the change would affect. Try the resulting proposal on the other jobs the method must cover. If the result still leaves the recipient stuck, reconsider what to supply. If the operation fails to deliver it or breaks a rule, use that failure to devise a different operation (C.39.PAR §4.2).

For a possible interruption, trace the next request to the means of answering it. Arrange an alternative before withdrawing the old means, or move the interruption to a period the agreement allows. Check the handover itself, including requests already in progress and common resources.

If no operation comes to mind, take one effect you need. Look for another job where someone already produces it. Trace that work to the operation responsible and try it with the inputs your performer will have. In an unsuccessful attempt, look just before the first loss for something the performer could still use (C.39.INV §4.2). For an inference, look for a rule with the needed conclusion and check how to establish its premises. If you have access to a practitioner, ask how to obtain the missing result with the means available.

Where the proposed way requires an intermediate result, work back to what can supply it. Decide whether obtaining that result belongs to the Method or whether its user can rely on it as an available input. For several operations, trace how each supplies what another uses. Check shared resources at the times they are needed. Which choices may the performers make independently? Try combining them. For a guarantee, choose one action for all cases the performer cannot yet distinguish. It must allow completion after every possible outcome. At each later choice group the cases afresh by what that performer will know then, even if the earlier performer could tell more. Test the resulting choices together (A.3.2.DE §4.1.1). Try the proposed way forward on its permitted circumstances. Retain distinctions that can change the warranted action, result or explanation. This gives a candidate to identify, or a specific missing contribution. A single sufficient operation can be the whole way. C.39.RQ derives criteria for its use and B.1.5.CM explains construction when several Methods must contribute together.

**What has to be shown?** If a property is to hold at completion, check it at every relevant exit. To justify a claim at repeated checks, establish it at the first check. Suppose it holds at a check. Show why it will hold again at the next check on every permitted way of returning. This gives an *invariant* at those checks. To find one, work back from what you need on stopping or before taking the next step ([C.39.PAR §4.2](https://fpf.tools/C.39.PAR:4.2)). Even a property that holds at every check can fail between checks. To rely on a limit throughout an interval, account for the intervening behaviour too. Try to fit a violation between checks. Use evidence covering the interval or justify how far the quantity can move between observations (A.4 §4.2). A claim about every return can also hold in work that never finishes. When completion is promised, show why the work must finish (A.3.3.TR §4.5). For an inquiry about an actual run, establish what happened in that run. An argument about the design needs grounds for applying it there.

For a supplied candidate or the one just constructed, keep the account brief where it still distinguishes the method from the other ways possible for this use (§4.7).

1. **Ordinary use.** State the reusable way of doing, the kinds of participants it is for, when it applies, its intended result, what the performer must do or avoid and what must hold during or after the work, and any applicable use limits or stop conditions. If that sentence is enough for the decision at hand, stop.
2. **Later comparison or reliance.** Use the needed entries in the Plain aid below when the ordinary statement is insufficient to distinguish same-named methods, compare descriptions or variants, cite one edition in a plan, or audit why this method was selected.
3. **Organization of several methods or uses.** Open `A.22`, `B.1.5`, or another direct composition pattern only when the question is about the organization itself—for example, which methods were composed, selected, used as fallbacks, or enacted in the reviewed work.

The following Plain identification aid is optional and is not a data schema. Omit every entry that the stated decision does not use.

```text
Method identification aid:
  MethodRef:
  ReusableAction:
  SemanticBasisIfMeaningVaries:
  Applicability:
  GenericParticipantMeanings:
  MethodConcern:
  Preconditions:
  IntendedResultOrPreservedCondition:
  MethodDescriptionIfReliedOn:
  WorkRelationIfReliedOn:
  SelectedStructureOrModelUseIfReliedOn:
  RelationsThatMustObtain:
  RelianceWindow:
  ReviewIf:
```

In `IntendedResultOrPreservedCondition` say what to achieve and what to keep possible or within limits as the work proceeds. Name the subject, the property or operation at issue, the allowed variation and the times or steps covered. “The night team can still take calls while the exchange is being replaced” tells us what to check. If callers must get through within a minute, include that limit too. Section 4.4 distinguishes what must hold at the end from what must hold throughout the work.

Add `SemanticBasisIfMeaningVaries` only when the same words have different meanings under another effective reference scheme or set of local senses. Add a claim scope, context slice, selected structure, or model-use relation only when its identity and conditions are established under the applicable pattern and changing it would change the method identification or the later decision. Assert a relation only when its predicate obtains.

For every relied-on relation, name its participants, the relation that must obtain, and the pattern that defines or constrains it. A generic `source`, `support`, `evidence`, or `current use` entry does not identify that relation. For the named receiving use, state the relevant temporal conditions in `RelianceWindow` and the concrete change that requires reconsidering that use in `ReviewIf`. For a comparison, identify the Method variants being compared and the description editions relied on separately.

#### A.3.1:4.1a - Closure and bounded non-use

For identification, show how the account and the stated conventions determine the reusable action, generic participant meanings, applicability, preconditions, intended results, any rules for acting and limits that apply as the work proceeds, and any use limit or stop condition that changes the identification or decision. Resolve an effective reference scheme and local senses only when a meaning difference changes that answer. Cite a method description, selected structure, model-use relation, or Work relation only when the next decision depends on it. For a design commission, also show how a performer starting from the stated inputs could obtain the intended result, where their choices enter and how they would meet any commitments that apply. For an identity comparison, decide whether the two descriptions designate the same way or identify the missing fact that prevents a decision.

If the project also claims an actual change, use A.3.4 separately for the actual changed referent, temporal boundary, subject facts, and transformation identity.

Close by non-use when the question concerns only what a document says, which Work occurred, what a publication presents or another claim governed by its own pattern. If the question asks which reusable way of acting is meant, read the content of the available description, plan or record. A description that specifies the distinguishing actions, participants, conditions and intended result may identify the Method by itself. If more than one way still fits and the difference matters, name what would distinguish them. A dated enactment or authority to use the Method requires its own grounds.

#### A.3.1:4.2 - Method and mechanism settlement

Do not decide from words such as *method*, *algorithm*, *process*, or *mechanism*. First ask what the sentence lets the project assert:

| Plain question | Answer and pattern to use |
| --- | --- |
| What reusable way of observing, deciding, deriving, changing or maintaining something is meant? | State the `U.Method` under A.3.1 by its action, participants, applicability, preconditions, intended results, what the performer must do or avoid and which conditions must hold when (§4.1). |
| What reusable family of operations and laws is declared? | State the separate `U.Mechanism` declaration under A.6.1: its concern, subject and range meanings, operation algebra, laws, admissibility conditions, and Applicability. |
| What happened on this dated occasion? | Recover every exact actual performer and its obtaining system-role assignment through A.13, then identify the dated Work occurrence independently under A.15.1. Its enacted Method, extent, containing System, bindings, and resources are occurrence-side facts. Add F.6 attribution through that same assignment only when the receiving claim expressly consumes precise assignment-bound attribution; missing or failed F.6 attribution does not erase the independently admitted Work. |
| What correspondence, realization, or support claim is being made around those objects? | Name the relation, its participants, predicate, current facts, and subject-pattern locator. If no such predicate is defined, keep the objects separate and stop rather than implying the relation. |

A method statement may cite a mechanism episteme whose content declares operations used by that method. A shared concern or operation name does not make the two values identical. A selector may choose a method, and an A.6.1 application may bind a method as an actual value. State that use only when the selector outcome, application binding, or another admitted direct relation is present; otherwise keep the method and neighboring object separate.

Keep these relation families distinct. An F.9 Bridge between two exact F.17 `SchemeSenseCell` values states a cross-context sense correspondence; it does not change an effective reference scheme or establish identity. A claim that this Bridge suits one named use remains a separate C.2.1 bounded-use claim. A.10 governs bounded reliance on that claim; use B.3 only for a named assurance claim.

An A.6.1 realization relation connects a mechanism declaration to a realizer; it is not the mechanism content. C.29 governs a mathematical preservation or representation claim. E.20 governs where mechanism meaning is maintained. Evaluation, measurement, and evidence-use patterns support their own claims; they do not add content to the method or mechanism.

When neither the reusable way nor the reusable operation declaration can be stated, keep the source wording unresolved. Replacing it with a more technical noun is not a repair.

#### A.3.1:4.3 - Method, MethodDescription, WorkPlan, Work

Keep the four positions separate.

| Position | What it means | Common mistaken substitutes |
| --- | --- | --- |
| `U.Method` | how in principle, for stated participants, applicability, conditions, effects, and bounds | code, SOP, graph, solver model, proof script, workflow diagram |
| `U.MethodDescription` | an episteme that describes a method in a representation | method semantics, actual run, authority to work |
| `U.WorkPlan` | planned dated work or work preparation | timeless method, generic recipe, proof that work happened |
| `U.Work` | admitted kind for dated Work occurrences; one Work individual is one world-side occurrence | method, plan, result interpretation, evidence relation, or record about the occurrence |

The same solver model, repository, protocol, diagram, or run packet may figure in several claims, so say what each sentence is about. The solver-model episteme may describe a method; its mathematical representation may expose a formal substrate; a dated solver run may be Work; and a measurement or evaluation result may support another claim through its evidence relation.

#### A.3.1:4.4 - Method statement fields

A useful `U.Method` statement can usually answer these questions in ordinary project language:

| Field | What to name |
| --- | --- |
| Method name | how to refer to this way of doing |
| Reusable action | how the performer obtains the result, which intermediate results are supplied and what rules govern the choices left to the performer |
| Semantic basis when needed | the effective reference scheme and local senses whose variation would change the method meaning |
| Applicability | the candidate family, conditions, limits, and qualification window under which the way of doing applies |
| Method concern | what the performer will work on and what they will do or decide about it. Name the kinds involved even before any particular job has taken place. |
| Preconditions | states already in effect for the method to be applicable |
| Effects and postconditions | what the work should bring about and what must be true at each relevant exit |
| Actions and limits during the work | name the service to maintain, the action required or forbidden, or the property and its limits. Identify what it applies to and at which steps or over which intervals (§4.1) |
| Generic participant and boundary meanings | the kinds of entities, resources, conditions, interfaces, and Method-side local system-role-kind or capability-fit conditions that a future enactment may involve, without declaring `RelationSignature` SlotSpecs, `OperationAlgebra` positions, planned fillers, or actual participants |
| Capability acceptance conditions | Method-side thresholds or envelopes required for use; state the actual holder capability and its assessment separately under A.2.2. If the threshold or envelope changes, check Method identity under §4.7 where the difference matters. |
| Failure and stop conditions | when the method cannot be used or an enactment must stop; assess the accuracy of a description or entry of planned Work separately under its applicable rule |
| Method-description membership | which epistemes, if any, meet A.3.2 membership for this exact Method; any comparison or plan must separately name the edition and claims it uses |
| Work relation | When the receiving use relies on actual enactment, name the admitted Work and obtaining `enactsMethod` relation in its separate assertion or record; cite a MethodDescription only when that use relies on its claims. |

This table is a recognition checklist, not a data schema. Start with the ordinary method sentence. Use A.6.1 for a reusable operation declaration, A.6.5 for a reusable direct-relation declaration, A.15.2 for planned use, and the direct relation or A.6.1 application binding for actual participation.

#### A.3.1:4.5 - Representation and programming-paradigm discipline

A `U.Method` need not be written as an imperative sequence. A way of doing may be described or represented through code, rules, constraints, process diagrams, SQL queries, proof scripts, optimization models, or functional or effect-handler programs. Trace one choice through the inputs, expression and use of the result. If the new expression tests a proposed result, trace how the performer could obtain a candidate in the first place. Preserve any way of constructing it that the original method supplied (§4.1). A constraint can tell a planner which schedules to reject. For a task of fixed duration, for example, subtract the duration from the deadline. Try starting earlier than that time, or at that time if finishing exactly at the deadline is allowed. Check whether the resources would be available together whenever the task needs them. When translating a restriction, trace what it governs and when. Could the same result follow from an action or an intermediate state the original rule excludes? A write followed by a restoration can meet an agreement about the final value while breaking a ban on writing to the field (§11). Check which rule the source uses. To interpret a formula, trace a term to the observations, rules or decisions that set it. Check that interpretation where the formula was used (§5.4). Treat a new application as a proposal.

Choose by the claim being made:

* If the sentence states the reusable action, participants, applicability, intended result, and boundary, use A.3.1.
* If it points to code, prose, a protocol, diagram, solver model, or other episteme that describes the method, use A.3.2. Use A.6.0 or C.29 when the claim is instead about a formal declaration or mathematical representation.
* If it declares a law-governed operation family or asks where that declaration is maintained, use A.6.1 or E.20.
* If it schedules future work or reports a dated occurrence, use A.15.2 or A.15.1.
* If it claims evidence, provenance or support, use the direct pattern for that claim or relation. Add an A.10 source-to-use account when source recovery, provenance, currentness or bounded reliance must remain replayable. If a representation's form or layout is being treated as sufficient to prescribe or authorize action, apply C.2.P.DR before choosing the pattern for that claim.
* If the question is how you devise and justify methods across tasks, use C.39:4.3.4. Compare what you take as given, which alternatives you can build and how you decide among them. You can change the language of a description while making the same choices, or devise the same method by different lines of reasoning. Compare the methods themselves under §4.7.

Use §4.2 for cross-context correspondence, bounded-use, assurance, and mechanism-realization claims. C.2.1 governs changes of episteme edition or effective interpretation rules. Use A.6.3 for viewing an episteme, A.6.3.RT for a representation transition, A.6.4 for retargeting, and A.1.1 for a model-use relation. A.6.1 governs an application binding. State one of these relations only when its participants and predicate are present; otherwise retain the source objects without asserting the relation.

Thus *algorithm* and *practice* remain source cues. “The SQL query is the method” fails unless the project can state the reusable way of querying, its admissible inputs, intended result, and stop independently of that query text. “Our review practice is the method” fails when the sentence is about a team assignment, dated review, discipline, tradition, evidence record, or publication.

##### A.3.1:4.5.1 - Can you revise the method from the instructions for using it?

A description may tell you how to make every decision in the present job. When the job changes, can you derive the revised way of doing it from those instructions alone?

First identify the present method under §4.7. Separate the instructions for doing the work from any account of how the developer derived them. If a revision rule is given, identify what it requires. If you must devise one, use §4.1 to trace what has changed in the job to the operations it affects. If you do not yet know what to revise, try the old instructions on the changed job. Where do they first leave a performer unable to proceed or unable to justify the result? If they still work, which choices do the instructions leave open? Check whether the request changes who may decide, when, or what they may choose. **Hold the change under study fixed and vary the source from which the instructions could have been drawn.** Work back from a choice in the revised method. What fact about the source would settle that choice? Try to recover it from the present method. If you can derive the entire revised method this way, you have a procedure for making the change.

For a test in the other direction, look for something the present instructions leave out, such as why two choices were allowed together. Vary it within the possible sources. For revision from the method alone, look for two sources that yield the same present method. For revision from the instructions, hold fixed all the information the developer can recover from them, including any account of how they were derived. Apply the same revision rule to each. Could the results differ in any required respect, even if the same action still works? If so, to reproduce the prescribed revision the developer needs a way to tell those sources apart. If the commission allows a choice of revisions, first see whether one revised method would be acceptable under the terms of the commission for every source still possible. Pairwise agreement can mislead. With choices A or B, B or C, and A or C under three possible sources, no choice works for all three. For a fixed rule giving one revised method per source, group the sources by the revised method they yield. Keep enough to distinguish sources in different groups. If several revisions matter, split a group whenever one of those revisions gives different methods within it (§5.4.1).

**Will the next developer still have enough?** If changes can follow one another, include what each leaves for the next revision. Suppose there are finitely many possible sources and changes. Each allowed change gives a definite new source, and each source specifies a method. To keep the method and the choice of further changes recoverable, group the sources by their present method and allowed changes. If the same change leads from members of one group to different groups, divide the original group according to the group reached by that change. Repeat until no more splits are possible. Each split adds a group, so this ends. At that point the group tells the developer the method, which changes they may make and which group to use next after each change. This works for any number of revisions by repeating the same step. Every split matters because that change, followed if necessary by changes that already distinguished the resulting groups, reveals a difference. Check that the developer can obtain and update the group with the means available.

For a fixed rule that gives a single revised method for every permitted source, the present method determines the new one exactly when **all** sources specifying the same present method yield the same revised method. You can then use any source for that present method to derive the same revision (C.29.1:4.4). Finding a way to carry out the revision with the available means can still take work.

If the developer must also decide *which change to try*, recover the alternatives they could generate and their grounds for choosing (C.39:4.3.4). A supplied revision rule already makes part of that choice.

**Who noticed the need to reason differently?** When working alone, you may be following your own earlier instructions. Go back to an actual choice. Identify the result sought and any limits known at the time (§4.1). Try reconstructing the choice by working back from them. Compare that with starting from a familiar example if one was available, or from the means at hand. Vary a condition on which one approach relied. Compare what you took as given, which alternatives you generated and how you justified the choice. Hold the rules for generating and excluding alternatives fixed and change only the notation. Derive which alternatives are still available. Then change the reasoning and identify any alternatives the new rules generate or rule out before a trial. Look for a change of task for which the accounts predict different attempts. Keep the task and available information the same for both predictions. Compare them with work done before a hint or earlier note supplied the decisive question. If both accounts still fit, leave the choice between them open. C.39:4.3.4 takes up the recurring pattern across tasks.

#### A.3.1:4.6 - Constructor and process-theory settlement

When a method concerns change, its statement says what change a future enactment is meant to achieve; it does not assert that any referent changed. The same identification rule applies to other concerns, such as observation or proof.

The constructor-theory and process-theory source line supports this separation but does not supply a universal method ontology. FPF uses it as follows:

* An exact actual performer first has the A.13 core; A.15.1 then independently identifies the dated Work, at least one obtaining `enactsMethod` relation, time, and at least one obtaining locally declared containing-system relation. Another enactment relation is named only when the receiving claim relies on it.

  F.6 enters only when that claim also consumes precise assignment-bound attribution through the same obtaining A.13 assignment; missing or failed attribution alone leaves independently admitted Work intact. Recheck any admission premise invalidated by the same finding and its dependent conclusions under A.15.1. The System's classification and the obtaining assignment remain separate claims.
* The `U.Method` is the reusable way under stated participant meanings, applicability, conditions, intended results, rules for acting, limits during the work and other bounds. A `U.MethodDescription` is an episteme that describes it.
* A formal substrate or mathematical lens can make the method analyzable, and a `U.Mechanism` can declare the relevant operation family and laws.
* A cross-context Bridge, changed reference or model-use relation, mechanism realization, evaluation, or evidence-use claim remains a separately stated relation with its own participants.
* A `U.WorkPlan` prepares or schedules dated Work; a Work individual is the occurrence that happened.

For example, “the etch method changed `Wafer-22`” contains at least two claims. A.3.1 identifies the reusable etch method. Only if an actual bounded change of `Wafer-22` is independently grounded does A.3.4 identify that transformation; any claim connecting the Work and transformation additionally needs its own predicate or a missing-governor result.

Apply the same distinction across physical, informational, organizational, and mathematical work.

#### A.3.1:4.7 - Semantic identity and variants

Two `U.MethodDescription` epistemes describe the same `U.Method` when their `EntityOfConcern` references identify the same reusable way of doing. One description may still be incomplete or mistaken. For comparison or reuse, check the claims of each description against that method. Compare the following separately:

* the reusable operations, what they require as inputs and the rules for choosing or combining them;
* effective reference scheme and local senses, when a meaning difference matters;
* generic participant meanings and declared applicability;
* compatible preconditions;
* compatible intended results, rules for acting and limits on what happens during the work, including when they apply (§4.1);
* compatible safety and other non-functional bounds;
* accepted nondeterminism or search behavior; and
* the same work-facing acceptance relation, when that relation is part of the comparison.

**Try to separate two ways of getting the same result.** Start with the same task. Does one way depend on someone else supplying a result that the other way includes obtaining? Where would one way require an operation that the other would rule out? If the difference concerns how to implement an operation, check what variation the method allows there. The same whole method can admit different methods for a part. If both descriptions refer to one method but disagree about a required action, resolve the discrepancy before relying on that action. An omission alone leaves the question open.

Different control flow, proof notation, programming paradigm, diagram notation, or prose does not by itself make a different method. The converse also holds: the same name, repository, supplier label, or diagram family does not prove identity.

Keep one method across parameter ranges, equipment envelopes, or representation variants only when its declared applicability and the bases used by the comparison admit that variation. A change to an intended result, participant meaning, safety bound, semantic basis, or acceptance criterion that matters to identity requires reconsidering the Method identification under §§4.7–4.8 before asserting refinement, substitution, or a distinct Method.

A discipline may teach a family of methods or one method with variable inputs. To choose for a particular job, work back from what the recipient will do with the result, or what must be established (§4.1). Compare each candidate’s operations with the means available and any rules or commitments that apply. Where several ways would serve, compare their consequences for those affected and establish whose preferences govern the choice. State which member you selected and why, or keep the admissible candidates when that is all the receiving decision needs. Binding a value already admitted by the selected way selects a setting of that method. If a required operation changes, compare its meaning and applicability with the original and examine the proposed variant under A.3.1.MV where appropriate. Assigning a date, resources and a performer makes a plan for the job. Its performance is Work. G.5 supplies a grouping or selector when the repertoire needs one. C.11 supports the local choice.

When a trial plan forces a change, ask what the earlier way allowed the performer to decide. Setting an admitted value now can leave the Method intact. Requiring the performer to obtain evidence and choose that value according to a new rule can change the Method. Did the rule already govern the work and merely go unmentioned? Recover that distinction before [revising the instruction and the allocation together](https://fpf.tools/C.39.MWP:4.3).

**Example of two methods with one name.** An emergency-department `Triage` method applies to patient presentations awaiting clinical assessment. A clinician uses clinical signs to assign urgency, escalates unsafe cases, and stops when the evidence cannot support that assignment. A software-defect `Triage` method applies to defect reports awaiting product handling. A product team uses reproduction evidence, severity, and ownership to choose routing and release impact, and stops when the report cannot support that choice. The shared label identifies neither method. Their participants, applicability, local senses, intended results, and stops distinguish them without a generic context object.

**Example of one result obtained by different methods.** Given two positive integers, use `EuclideanGCD`. Replace the pair by the second integer and the remainder on division of the first by the second. Repeat while the second integer is positive. To see why the answer will still be available, take any common divisor. It divides the remainder because the remainder is the first number minus a multiple of the second. Conversely a divisor of both the second and the remainder divides the first. So the set of common divisors is the same after each replacement even as the two numbers change. The second integer decreases until it reaches zero, when the first is the greatest common divisor. A program may compute each remainder by repeated subtraction. The method admits that implementation. Listing all divisors of each original integer and taking the greatest one common to both gives the same answer without using the required reduction. It is a different method.

When the operations and the stated conditions settle the comparison, stop there. Add a claim scope, context slice or model-use structure only if the comparison depends on it.

#### A.3.1:4.8 - Method relations, composition, and Work enactment

Start with the practical question, not a graph or the umbrella word *specialization*. Ask what must be decided now.

| Current question | First useful result |
| --- | --- |
| Does this reusable way meet one or more Method-kind criteria? | Use `C.3.2` for the admissibility check and a `true`, `false`, or `unknown` judgment. An out-of-scope request is `not-applicable` and forms no judgment. |
| Does one Method kind have several broader kinds? | With one interpretation and scope, what other criteria must a Method meet whenever it meets this one (`C.3.1`)? Keep every justified link from narrower to broader. A kind can have several parents. To find a nearest common kind, first group criteria that imply one another, keeping the names and identities for other uses. Among the groups covering both, is there one as narrow as or narrower than **every** other? That is the least upper bound. Two incomparable minimal groups rule it out. Reverse the comparison to find the greatest lower bound. A lattice requires both for every pair in the domain (`E.11.PFP` §4.7). |
| Does one Method contribute to several larger Methods? | Use `B.1.5` for every part–whole pair and every whole construction. Each whole keeps its own action, boundary, interfaces, and reidentification rule. To use a chain of such links, check what the outer construction requires or permits of the inner part. A chain of links alone cannot establish an order with a least common whole. Keep the supported links when a graph suffices. |
| Is one model of a Method a refinement or an abstraction of another? | Use `B.5.MR` to compare their assertions and admitted answers for a stated inquiry and interpretation. The models may concern the same Method; §4.7 separately governs Method identification. |
| Are two Methods being compared for refinement or replacement? | First identify both Methods and the use that needs the comparison. State the direction, what remains, what changes, and the material guards or losses. A sentence or local claim is often enough for one use. |
| Is this another question—for example, parameter variation, family grouping, fallback, dispatch, a description, a selected structure, performed Work, capability, provider contribution, or cultural change? | Use the pattern that defines or tests that claim. The label alone establishes no Method kind, Method part, or relation occurrence. |

Before claiming refinement or replacement between Methods, decide whether the changed account identifies the same Method. If it does, identify what the accounts retain, what changed and which differences the method allows. A rewrite can also omit a restriction or add one in error. Flag the error and use the corrected account for comparison. Keep the original wording when assessing what someone could do with it. If two Methods are identified, a refinement comparison states its direction and use, the semantics retained from the first Method, what the second narrows or strengthens, and the action or result that changes.

Which Method could replace which for this use? Start under the old conditions with the inputs, information and help available then. Follow the substitute through the same interfaces. At each step compare what it delivers, requires or forbids and what others can still do. Include limits, losses and extra precautions. Finishing on time can still break a promise of uninterrupted service. Where the user chooses later, show how to keep all promised options open from the same preparation (§4.1). Trace how the user can obtain each outcome with the help allowed then. For a possibility, show a feasible way. For a guarantee on each run, cover every permitted execution. Assess statistical promises on the applicable distribution. To judge learning, compare what the learner could do earlier and later under comparable conditions, including the help available. For a claim of independent choice, look for the learner’s own decisions before any hint supplied that choice. Observe a fresh attempt before giving the answer only if it could settle a material question. Mutual substitution requires the comparison in both directions. Shared kind or similar descriptions alone establish neither direction.

When the replacement question concerns a constituent used by one or several encompassing Methods, **B.1.5.RS** supplies the comparison: follow the candidate through each relevant use and retain any adaptation or narrower applicability. For the distinct question of which Methods are being enacted together through a current action, use **B.1.5.EW**.

A parameter change inside the Method's declared applicability and identity rule is variation of the same Method. A change to a participant meaning, result, bound, interface, or acceptance condition that matters to identity identifies another Method or leaves the identity question unresolved.

A `G.5` family row cites already identified Methods and states why they are grouped for the current use. A fallback can belong to a `B.1.5` whole construction, a `G.5` selector rule or result, or a local relation-bearing claim. A dispatch rule says which selector branch applies; state the current branch and its basis.

When FPF has no admitted predicate for refinement, replacement, fallback, or another relation-bearing claim, use `A.6.RCD` to choose the lightest sufficient result. For one use, a local claim may be enough; repeated use of the same rule may justify a reusable predicate definition. Continue through `E.24` and `E.24.UK` only when a named later use must treat the relation occurrences themselves as stable objects. A local claim or predicate definition cannot become an `A.22` edge.

**Short positive.** `ChangeImpactReview` can meet two Method-kind criteria and also be required by the independent constructions of `ApproveControlSoftwareRelease` and `InvestigateFieldIncident`. Those judgments and two `methodPartOf` facts remain separate.

**Selector anti-case.** A `RapidRecoveryMethods` row groups `RollbackRelease`, `DisableFeatureFlag`, and `ShiftTraffic` for one selector. Its stated grouping basis and fallback policy may support a `G.5` result, but they do not establish a Method kind, one composite Method, or a refinement or replacement relation. If the fallback condition is incomplete, return the missing fact instead of drawing an edge.

`MethodRelationStructure` is a local name for an `A.22` structure selected from independently identified constituents and relations that already obtain. It is not a durable kind, Method holon, or relation type. Composition, refinement, replacement, parameter variation, family grouping, fallback, dispatch, and enactment are recognition cues; the cue does not decide the claim.

**Filled A.22 basis — enacted-method review.** For this one-off review, a practitioner selects only two A.15.1 `enactsMethod` occurrences.

* **Independently identified constituents.** `InspectPumpSeal@PumpMaintenance-2026` and `ClassifyPumpSealCondition@PumpMaintenance-2026` are two `U.Method` values. `Pump37SealInspectionWork-2026-07-25T0900-0908` and `Pump37SealClassificationWork-2026-07-25T0910-0916` are two admitted A.15.1 Work occurrences.

  `PumpDiagnosticAssignment` is a declared `U.SystemRoleAssignment` species. Under A.2.1 it defines the holder and assigned-kind participant meanings and uses `PumpDiagnosticSystemRoleKindDomain` as the local assigned-kind domain. Occurrence `Pump37DiagnosticAssignment-2026-07-25` has `PumpDiagnosticService-A : U.System` as holder, `PumpDiagnosticSystemRole` as the assigned-kind value admitted by that domain, and an extent covering both Work occurrences. That System performs each Work under the assignment and within `Pump37MaintenanceCell-A`.

* **Selected obtaining relations.** `enactsMethod(Pump37SealInspectionWork-2026-07-25T0900-0908, InspectPumpSeal@PumpMaintenance-2026)` and `enactsMethod(Pump37SealClassificationWork-2026-07-25T0910-0916, ClassifyPumpSealCondition@PumpMaintenance-2026)` obtain under A.15.1.
* **Applied constraint claims.** `DiagnosticReviewWindowConstraint` states that an eligible `enactsMethod` occurrence must have one of the two independently admitted Work individuals as its Work participant, and that Work's temporal extent must lie within 09:00-09:20 on 2026-07-25. `NoCompositionFromEnactmentOrderConstraint` states that their timestamps and order establish no serial, fallback, or whole-method relation.
* **Selection-use frame.** `DiagnosticMethodEnactmentFrame` states the question: did these two Work occurrences enact their respective inspection and classification Methods? List the two established links. Claim a complete list only if there are no other relevant enactments (A.3 §7).

Those four discriminators identify `DiagnosticMethodEnactmentStructure-2026-07-25-0900-0920`, locally designated `MethodRelationStructure` for this use. Reidentify it only from its four constituents, two obtaining relations, two applied constraint claims, and use frame. A persisted description of the selection is a separate episteme under C.2.1.

If the claim also depends on the dated selection Work, recover its performer basis under A.13 and independently admit the Work under A.15.1, with F.6 only for precise assignment-bound attribution; name the selection Method and any participation relation or A.6.1 binding used by that claim. Add a C.11 choice claim only if one is asserted. If responsibility for that choice is also claimed, cite its direct domain predicate, actual participants, applicability, and occurrence identity or return the missing governor.

**Missing-governor stop.** Suppose a note additionally calls `ClassifyPumpSealCondition@PumpMaintenance-2026` a fallback for `InspectPumpSeal@PumpMaintenance-2026`, but supplies no direct fallback predicate, compatible participant meanings, or occurrence-identity rule. Keep the two methods and the note, omit the fallback relation, and return `missing-governor: fallback relation for <ClassifyPumpSealCondition@PumpMaintenance-2026, InspectPumpSeal@PumpMaintenance-2026>`. If the question is specifically about fallback organization, do not select a positive structure until that relation and all four A.22 discriminators are available.

Method-holon composition is not A.14 component mereology. Source labels such as `SerialStepOf` or `ParallelFactorOf` remain cues until B.1.5 or another subject pattern supplies an admitted relation with participants and an obtaining rule. A method-description node is not a submethod unless the described object is independently identified as a `U.Method`.

Work composition is occurrence-side. Work may interleave, split, retry, or fail differently from the method description. A temporal Work part can enact the same whole method, and an episode can change Work continuity without changing method identity. Call a candidate a submethod only when it has its own reusable action, preconditions, intended contribution (including any continuing service), boundary, and whole-method relation.

**Quick distinction.** A step label, graph node, detector component, event-log segment, telemetry interval, work-plan item, or document section is not a submethod by position. If it states a reusable way that applies in specified circumstances and identifies how it contributes to the whole method, test it under A.3.1 and B.1.5. If it states what happened, when it happened, what a component did, or what a record shows, use the direct Work, mechanism, evidence, or description pattern instead.

Mathematical or graphical notation may represent claims about the selected structure or an identified Method. A.6.3.RT governs the representation correspondence; C.29 additionally governs any mathematical lens. Apply A.3.2 when classifying the claim-bearing episteme as a method description. A registry row lists or describes candidates; state any relation among them separately under its defining pattern.

