---
chunk_kind: "child"
pattern_id: "E.9"
pattern_title: "Design-Rationale Record (DRR) for FPF Content Decisions"
section_id: "E.9:4"
section_title: "Solution — state the decision before distributing it"
source_path: "FPF-Spec.md"
output_path: "by_section/E.9/E.9__006_solution-state-the-decision-before-distributing-it.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "E.9 — Design-Rationale Record (DRR) for FPF Content Decisions"
  - "E.9:4 — Solution — state the decision before distributing it"
line_start: 125617
line_end: 125803
dependencies:
  - "A.10"
  - "A.15.1"
  - "A.6.1"
  - "C.2.1"
  - "C.2.P"
  - "C.29"
  - "E.10"
  - "E.19"
  - "E.2"
  - "E.22"
  - "E.23"
  - "E.24.PUB"
  - "E.5.4"
  - "E.8"
  - "E.9"
  - "E.9.DA"
  - "F.10"
  - "F.19"
  - "G.11"
  - "G.6"
keywords:
---

### E.9:4 - Solution — state the decision before distributing it

**What are we designing, and what is it about?** The decision may concern a definition, a rule or how to explain a method. A reader may have to use it to decide how to organise the work. Which decision belongs to whom? Start with the work. In the terms of the practice, explain who needs to distinguish what, how they can do so and what difference it makes. Recover the result they need, the reasons they need it and any choice they have to make themselves. Compare that account with the brief. A description of a proposed solution can already give away the choice the reader needs to learn to make.

Who will use the comparison, what differences matter to them, and who holds any choice still to be made? The governing terms may give that choice to a group acting together. Where the choice concerns several wholes, identify the relevant parts of each and the connections on which the result depends. Where it concerns alternative models, identify what their differences allow the practitioner to decide about the same subject. A decision about how to describe an architecture can contribute to a decision about that architecture. State that contribution and what the architect still needs to settle.

**Make the subject explicit before dividing up the explanation.** Take each result the decision must support. What things does the practitioner reason about? Which can change separately? What connects them? Use the names and verbs of the practice to state the relation that makes the inference or action possible. Identify a change in that relation that would affect the work. Show how the proposed account lets the practitioner recognise and use the difference. If the first clue is a word missing from the account, follow what it denoted into the reasoning, even if the word still appears in a heading or an illustration. Check also for a familiar name now given to a different thing.

When several practices share an explanation, show what each can derive from it under its own assumptions. If the work needs several results together, find their first joint use. Which premises must hold together there? Who can establish them? How can the reader obtain the joint result? If the sources are themselves syntheses, follow the needed contributions back to the original problems and practices. Reuse a sound comparison for the part it covers (C.39.SQ §§4.1–4.3). Two successive summaries can agree because both lost the same question.

**What if the proposal solves a different problem?**

* When it purports to explain the original work, repair the first lost distinction and follow the consequences into the proposed instructions. A change of term can suffice if the reasoning already uses the right distinction.
* When it solves a useful part or a neighbouring problem, keep that result under its own name. Locate the additional explanation that would answer the original question and show how to use the two together where needed. Keep the missing part open if nobody has established it.
* When the premise or the framing itself is at fault, state the original question, what defeats it and what to ask instead. Give the grounds for the new account. Which earlier achievements can it explain, under which assumptions and to what accuracy? Where do the answers differ, and what warrants the change? Say what remains unresolved. Evidence can justify challenging a premise. Changing an undertaking calls for a decision by whoever can change it.

For instance, a team can improve its response to a warning by having a supervisor decide when to alert the operator. If the operator needs to learn to choose what to watch, keep the explanation of how to respond. Also assign the earlier choice. Which change could call for action? How can the operator detect it in time, and what else might go unnoticed while watching? Counting timely responses to alerts supplied by the supervisor leaves that choice unexamined.

A decision can settle just one part of the work. Say what the next participant can rely on and where that support ends. Which choices must the design leave open? Take an assignment permitted by the original task. Trace how each participant can obtain and use the result in time. Can a different allocation of the same roles change that answer ([E.8 §4.2.3](https://fpf.tools/E.8:4.2.3))? If you propose to exclude an assignment, say what requires the exclusion or who may agree to the change and what it would cost.

**Which choice must the author settle?** Take the first decision in the work that needs an explanation. What must practitioners be able to take as given? What must they learn to find for themselves? Settle which of these jobs the book will help them do. If they must make a choice, establish how much of it they already know how to make. Decide where to teach what is missing, from recognising the occasion to finding alternatives and judging them. Leave the choice in their own work to them. An instruction to use your answer can be enough for someone who needs that answer and is entitled to rely on it.

Lead with the `Decision` in terms its users understand. Include their notation when it makes the choice clear. Before introducing the DRR schema, a Method or Work account, or a catalogue of alternatives, let the reader recover the following:

1. the working FPF problem and why it matters now;
2. the selected answer stated positively;
3. what changes in practitioner or authoring use;
4. the selected loci and the positive obligation each one carries;
5. the first substantive drafting action; and
6. the nearest boundary, blocker, or reopen condition.

If the answer is unsettled, develop it through a working expression under §4.2. The order above is for readers of the resulting decision; inquiry can start with an open question.

Use the supported decision to guide drafting. Keep access to the originating question and the grounds for its interpretation when deciding what that draft must accomplish. Add exact Method, Work, application, episteme identity, source use, assessment, or authority only when the decision or a named later reliance depends on that distinction.

A nontrivial DRR must make the four components below recoverable. They form the minimum decision kernel. `CC-DRR.5` gives the lightweight editorial variant.

| Minimum-kernel component | Guiding question | Typical content |
|-----------|------------------|-----------------|
| **Problem frame** | *Why are we talking about this?* | What prompted the inquiry, its subject, the choice or explanation needed in the practice and the contribution this decision makes to it. |
| **Decision** | *What will we do?* | Selected answer, positive content distribution, practical change, first drafting action, and nearest boundary. |
| **Rationale** | *Why this answer?* | The material comparison, load-bearing Pillar or taxonomy-lens effects, architecture/usability/SoTA grounds, and uncertainty that could change the answer. |
| **Consequences** | *What follows?* | Benefits, trade-offs, affected loci and direct consumers, practical gains/costs, validation obligation, and reopen condition. |

In this pattern, a **bounded coordinated change set** brings together mutually dependent content-decision questions within one decision boundary. Several patterns or selected non-pattern FPF kind-reference pairs carry the enduring FPF expression of that decision.

The **selected answer** is what FPF should say, which selected loci carry it, what practical action changes, what stays outside, and which source-use, evidence, validation, or loss/recoverability conditions remain live.

A **selected non-pattern FPF kind-reference pair** is a content-distribution instruction, not a new kind. It names an admitted FPF kind and one exact reference by value—for example a `U.View`, source map, source-use note, evidence-path record, review-finding record, or architecture-decision record. The selected patterns and such non-pattern items are the **selected loci** of the decision.

A **temporary convergence record** holds the selected answer while authors update several selected loci. Enduring normative rules belong in Core, and process state belongs outside the DRR.

Keep a rejected alternative only when it explains the selected answer, a live boundary or a reason to reopen the decision. Which assumption ruled it out? If that assumption can change, could the alternative matter again? Keep enough to recognise the change and recover what to reconsider. Where the next question is still unknown, what will let a successor find which other uses depended on the same assumption ([C.32.MWA.PP §4.10](https://fpf.tools/C.32.MWA.PP:4.10))? For a normative change, include the [Pillar Impact Analysis](https://fpf.tools/E.2:5) in the rationale. For each rule, explain how it supports at least one [core invariant](https://fpf.tools/E.1:4). Follow the proposed rule into the work it would govern. Which choices would it require, allow or prevent? Who would benefit? Give a way to check the intended gain against an available alternative, or explain why a benefit statement does not apply ([E.1 §4](https://fpf.tools/E.1:4)). Check those consequences against the [charter](https://fpf.tools/E.1:7) and the [applicable Pillars](https://fpf.tools/E.2:4). Where a proposal relies on a premise of one practice, what makes that premise hold elsewhere? If it can fail, locate where it belongs and state what the shared rule can still require. Even when the choice stands, give the grounds for compatibility or identify the conflict and its consequences (E.3 §4.2). Include effects of the taxonomy lenses where they bear on the decision.

Before adopting a language, ontology, or authoring rule for wider use, apply it to at least one real host and its proposed replacement, including their dependencies. At comparable effort, compare the recognizable entry, required inputs, first action, practitioner vocabulary, formality and assurance burden, first useful result, stop or return, preserved useful ideas, and direct consumers.

Use that comparison for the uses and conditions it reaches. For a rule proposed across a wider range, show which feature of the rule preserves the required work as the objects, their organization or the reader's conditions vary. If you derived the rule from that comparison, give its grounds in the selected answer. Which conditions can change without defeating the reasoning? A successful use with the original conditions supplies a result for those conditions.

The proposed wording must pass the E.8 first screen and the `F.19` kind-preserving plain-rewrite test. A schema, invented fact pack, unrelated lane test, checklist, or promised review cannot replace this comparison. If the pilot makes the host harder to use without a compensating semantic gain, repair or reject the rule before applying it elsewhere.

A DRR records the selected answer. When exact identity or reliance makes the distinction material, separately identify the decision work and method, selected-answer result, C.2.1 DRR episteme, source-use relations, assessment and result, any acceptance or authority, and later realization work. An exact DRR episteme then follows C.2.1 identity by `<ClaimGraph, EntityOfConcern, effective ReferenceScheme>`; ordinary use does not require materializing that whole account.

#### E.9:4.1 - Minimum decision-inspection content blocks

A nontrivial DRR must also make the following parts of the decision available for inspection. Authors may present them within the four kernel components or in a dedicated `Decision grounds used` or decision-inspection block. They are part of an adequate decision before it reaches a later review.

| Decision-inspection content block | What must be recoverable by value | Usual location in the DRR |
|---|---|---|
| **Exact decision grounds and governing inheritance** | Which original requests, corrections, practice sources, architecture decisions and findings govern this choice? What do they establish, singly and together, and what do they leave open? Distinguish a suggested means from the result commissioned. | Problem frame and Rationale. A header or `Decision grounds used` section can collect shared grounds. |
| **Purpose, utility, and grounds for use** | Intended FPF use-value, first-minute working situation, the use the decision must support and the condition under which its answer would fail or need reconsideration, and compact utility/fitness reading. | Problem frame. |
| **Decision-relevant alternatives and current disposition** | The alternatives needed to explain the selected answer, a live boundary, or a reopen condition, with their current disposition. Discussion history and harmless options stay outside the current DRR; retain them in a separate historical source only when a named later use needs that history. | Decision and Rationale. |
| **Content-distribution and outside-boundary map** | For each consequential part of the answer, state what each selected locus must say, which related loci stay unchanged and what must agree across them. For a selected pattern, name the first subject kind and the action to explain. Where readers need to learn how to choose, say which passage will teach them. Where a choice is already settled, identify what still needs explaining (§4.2). Use a consistent, compact account of exclusions and non-obligations to guide distribution. Do not paste it into the pattern Solution as negative doctrine or leave its distinctions for a later wording repair. Ordinary `use/apply this pattern` remains valid shorthand. In the distribution map, state the concrete claim, relation, boundary, or practitioner action that would change. Repeated content-family and reference catalogues, README/ToC/E.11 navigation, current development's package-boundary, split/defer, and architecture-placement correspondence, and phrase-level boilerplate around simple claims stay in DRR, architecture documents, handoff, relation rows, README, ToC, `E.11`, or one compact local locus instead of the Solution. Publish use-changing architectural reasons under `E.8:4.2.3`. When proposed wording still needs precision restoration, name the pattern that supplies it: `E.10`, `E.10.ARCH`, `F.18`, `F.19`, or another governing pattern. Classify each named related locus now. Phrases such as `most likely` / `may need` / `if later touched` leave its disposition undecided. | Decision. |
| **Existing-pattern sufficiency and new-pattern necessity** | For each load-bearing selected answer, whether an existing pattern suffices, an existing non-pattern FPF kind-reference pair suffices, or a new locus is needed. Explain why the rejected options would put the content in the wrong place, overload its governing locus, or split it unnecessarily. | Decision and Rationale. |
| **What the names denote and where the explanation belongs** | The objects and relations of the practice and how they enter the proposed reasoning. Distinguish the field, branch, object, action and work outside it. Where else could an author plausibly put this material, in a pattern or a non-pattern FPF kind-reference pair, and why would that mislead? What naming decision under `F.18` matters here? | Problem frame, Decision, and Rationale. |
| **Reusable content-disposition when triggered** | Whether a potentially reusable selected non-pattern FPF kind-reference pair remains local, is generalized now, is rejected, or is placed outside the current decision with named pattern, selected non-pattern FPF kind-reference pair, or decision record. | Decision and Rationale. |
| **Preservation, loss and recovery** | Which distinctions and uses does the decision retain, alter or lose, including losses inferred from the proposal? Where a loss matters, give the permitted and unsupported uses, what is recoverable, how to recover it and when to stop or reopen. | Decision and Consequences. |
| **Selected locus and related-pattern boundary account** | Why the selected loci carry the content, why other candidates stay outside and where to find the definitions, constraints or tests for the claims, relations and boundaries left outside. | Decision and Rationale. |
| **Convergence and overlap when several choices within or across decisions affect the same carriers or appear to set the same rule for one use** | Whether overlap is valid convergence or an architecture problem requiring reconsideration, what must agree across the affected loci, what can change separately, and whether the decision selects or refuses a new pattern or selected non-pattern FPF kind-reference pair. For two apparent definitions of one rule, compare the effects of revising each in turn. | Decision and Consequences. |
| **Selected-answer stability boundary** | Which elements of the selected answer are fixed now for later FPF drafting, and which later elaborations may strengthen wording, examples, source-use rows, or validation evidence without reopening the selected answer. | Decision and Consequences. |
| **Impact, practical gains, and remaining validation evidence obligation** | Affected patterns and selected non-pattern FPF kind-reference pairs, practical gains/costs, authority or release consequences when they follow from the content decision, and the remaining validation evidence obligation that constrains later authoring or landing. | Consequences. |
| **SoTA and competitive-positioning account when load-bearing** | Which solutions address the practitioner’s problem? What do the sources establish about their use and limits? For a claim of SoTA, what puts a solution on the current front (E.8 §11)? Which trade-offs, including with an official or established practice where relevant, matter to this decision? What uncertainty could change the choice? | Problem frame, Rationale, and Consequences. |
| **Actual-host predecessor/proposed replay when a broad authoring rule is selected** | One dependency-aware real host comparison at comparable effort: recognizable entry, inputs, first action, vocabulary, formality and assurance burden, first useful result, stop or return, preserved useful ideas, and direct consumers. Use E.8 and F.19 on the proposed wording. For a wider conclusion, explain which conditions of this comparison carry to the other promised uses and what grounds that inference. | Decision and Rationale, with the selected rule and pilot effect carried into the locus obligations. |
| **Campaign problem-solution unfolding carry-through when triggered** | For campaigns changing README entries, path-shaped patterns, pattern families, DPF entries, or first-practical routes: the map from admitted problem-side record refs or cues, accepted starting records, current starting structures, and entry cues to selected solution architecture, affected unfolding families, loci added or changed, governing-pattern map, content assigned from DRR or README into patterns or unfolding structures, and any independently grounded overread that a plausible intended reader could make. | Decision, selected-locus map, and Consequences. |

These blocks supply the content of the decision. Four headings cannot tell a later author the grounds, first-minute working situation, naming choice, distribution, sufficiency or necessity of a pattern or non-pattern FPF kind-reference pair, treatment of overlap, impact, or remaining uncertainty. Make those answers recoverable in the DRR without creating separate process paperwork.

For a coordinated change, settle the common answer in the DRR before drafting. Try letting each author supply exactly the explanation assigned to them. From what a reader has at the first dependent choice, derive what the reader could infer or do. Could all the authors fulfil their assignments yet leave an essential relation for the reader to invent? Assign that relation and its grounds where the reader needs them. Keep any choice the decision actually leaves to the reader.

When a decision connects several selected loci or mutually dependent edits to patterns and non-pattern FPF kind-reference pairs, its DRR **MAY** include more than the minimum kernel. The extra sections are optional. The decision must still locate each required contribution (§4). It can bring together the choice between a new and an existing pattern, how impacts or non-goals map across the selected loci, coverage or agreement across them, and whether overlapping changes converge. A provisional account of the decision rule can hold the full bounded answer until its enduring content is distributed in Core.

These additions leave the DRR's kind unchanged. It conforms only while it records what FPF should say and why, what is excluded, how the selected loci are affected, and what improves in practice or authoring. A record with richer coordination content **MUST NOT** become a campaign plan, process script, baton carrier, packet checklist, staging log, or other development-process brief.

If an existing pattern or selected non-pattern kind-reference pair might suffice, or a new locus might be needed, the DRR must settle that choice. A tentative list leaves the choice to the next author.

Classify each pattern or non-pattern kind-reference pair that the accepted grounds or the DRR bring into the distribution question. State its obligation if selected. Otherwise identify it as an unchanged boundary neighbour, inherited unchanged, or outside the current decision with a named pattern, kind-reference pair, or decision record. Saying it `may need local hardening` leaves that choice open.

**Which earlier limit would we keep?** Before inheriting a condition, find what it made possible or what error it prevented. Could the work now required arise without it? Follow that work through the proposed instructions and what you intend to leave unchanged. Check what the reader must supply even to begin. Can they establish it yet? If the condition is needed only for one method or a further conclusion, put it there. Show how far the reader can go without it and when to return. Where an old exclusion still holds, give the grounds for keeping it.

If the grounds reveal a potentially reusable non-pattern carrier or a related source-use, evidence, assurance, validation, or architecture-decision mechanism, the decision must classify it as generalized now, kept local with a reason, rejected, or outside with a named locus or decision record. The DRR records the choice; mentioning an artifact does not decide its use.

Check for a loss even when no one has reported one. Compare the proposed account with each use recovered in §4, including those missing from the brief. Use only what the intended recipient will have. What can that reader still establish or do? If the account leaves a detail out, could you change it and any related facts while keeping the account accurate? If so, compare the two possible originals. Would you have to look up different facts, give different reasons or take different actions? Where a return to the source could settle the question, check access and timing. The DRR must state which consequential distinctions survive and which are lost. For simplification, redaction, summarization or other loss, identify each admissible branch reading and its selected non-pattern FPF kind-reference pair, the uses without an admissible carrier or evidence path, the recoverability class, and the stop or reopen rule when the use exceeds the declared loss or narrower scope.

Before another author can use a nontrivial DRR to draft the selected changes, it must settle the material choices about its EntityOfConcern, selected loci, outside boundary, reusable content, and loss or recoverability regime. Each is selected, rejected, inherited unchanged, or placed outside with a named locus or decision record. While any of these choices is missing, the work is still establishing the decision grounds; it has not produced an accepted DRR.

The DRR episteme lives **outside** normative Core. A separately governed acceptance, authority, or realization decision may rely on it, but the word *accepted*, a record status, review mark, or publication does not make its claims true or authorize change.

Once realization is separately authorized, authors apply the selected answer to its loci in dated authoring work. The changed Core content, authoring work, result claims, checks, witnesses, publications, and any landing or release record remain distinct; apply the relevant pattern to each claim. The DRR remains external provenance and temporary convergence support; after realization, the enduring semantics must be available in Core.

Authors using a separately accepted selected answer may elaborate examples, SoTA-Echoing, recognition sections, local wording, and neighboring fit inside its declared stability boundary. A change to the selected answer, selected loci, outside boundary, reusable-content disposition, or loss/recoverability regime requires a successor decision result and DRR episteme rather than a silent edit to downstream prose.

**Which change would count?** When two passages appear to set the same rule for the same use, suppose their drafts disagree. Under each account, which text should the author use to correct the other? Where can the author change the rule? Try an amendment in the first passage alone, then in the second alone. What else has to happen before the change takes effect? Where the rule affects a decision, try a case in which the proposed change would alter that decision. Which answer would apply before and after adoption? Correcting a quotation leaves the quoted rule intact. A reference to a fixed edition can still require the earlier answer.

If the two instructions for changing the rule cannot both hold, there is an architecture conflict even when the current answers agree. For example, each team might claim that only its definition settles the question. A single passage can define the rule while both teams share responsibility for approving a revision. When the claims conflict, state them and settle where to define the rule, what the other passage contributes and which uses to reconsider together. If the terms are missing, identify the decision still needed. Establish separately who may make it.

**What if the answer stayed the same?** Identify what the changed premise justified. Follow it to each instruction or example that relied on it, including those whose wording still fits ([C.39.QR:4.6](https://fpf.tools/C.39.QR:4.6)). At each use, what can the reader still conclude, on what grounds and for which cases? Try the next case that the old explanation covered. Independent evidence may recover one result while leaving the general instruction unsupported. Use that difference to decide whether to change the example, the instruction or the content decision itself.

Improvement work may apply E.23 to a DRR episteme. That work, its method applications, quality-result claims, and witnesses are separate from the DRR and do not turn the record into a pattern draft. When a successor decision relies on SoTA, its result must show what changed in the selected answer, locus obligation, boundary, example, validation obligation, or reopen condition; otherwise the source use remains rationale-only or lineage-only.

When a campaign changes route-shaped, unfolding-shaped, first-entry, DPF or multi-pattern path material, make the connection from its actual starting situation to the selected solution and next use recoverable. The following optional form can carry those contents; include only fields that describe the current decision:

```text
CampaignProblemSolutionUnfoldingCheck:
  campaignProblem:
  acceptedProblemSideRecordRefsOrCues:
  selectedSolutionArchitecture:
  affectedReadmeEntries:
  affectedUnfoldingFamilies:
  acceptedStartingRecordRefs[]:
  acceptedStartingStructureRefs[]:
  entryCueRefs[]:
  nextUseOrResultMap:
  unfoldingLociAddedOrChanged:
  governingPatternMapAddedOrChanged:
  patternPlacements:
  whatStayedOnlyInDRRAndMustMoveToPatternOrUnfoldingStructure:
  whatStayedOnlyInReadmeAndMustMoveToPatternOrUnfoldingStructure:
  blockedOverreads?: [only exact readings admitted by `F.19`'s grounded-contribution test]
  rejectedUnfoldingAlternatives?: <only those needed to explain the selected answer, boundary, or reopen condition>
  unfoldingCarryThroughResidueAfterContentUpdate:
  refreshOrReopenTrigger:
```

**Read the result both ways.** Starting with the original problem, find where a reader can recognise it, obtain the grounds and carry out the promised work in the publication. Include uses that depend on several passages. Then follow what the publication now permits back to its grounds. If the decision assigned the missing reasoning, restore it at the place of use. If the assignments themselves allowed the gap, reconsider the decision (§4.2). A sound comparison with the previous edition alone cannot reveal a loss both editions share. If an explanation survives only in the DRR, put it in the pattern, unfolding block, README, E.11 entry or account of the relation where readers will need it. Keep the usable contribution of a narrower result.

To preserve **P-2 Didactic Primacy** without duplicating meta-text, realization work using a separately accepted selected answer should distill stable Rationale, Consequences, SoTA-Echoing, Grounding, and other valid convergence content into the selected informative pattern loci under E.8. The DRR episteme remains external provenance; it is not itself landed or transformed into Core.

A substantive DRR is one claim-bearing episteme about one bounded current content-decision question/change set. It may carry selected obligations only in its Decision or Consequences, but no route, gate, handoff, packet, monolith, mutable status, or future-campaign state. Any undecided remainder is explicitly outside the decision with a named pattern, kind-reference pair, or successor decision record.

#### E.9:4.1a - Process-source method admission into FPF

When an author considers a stable method described in a process source, the author decides the FPF-admission disposition by value. To find the reusable contribution, follow a practitioner through the job. Which local arrangements, other participants or tools help them, and how? Trace the work with that help changed or withdrawn. Which judgement, operation or result would still be needed? Check whether the proposed method supplies it and where it would fail without the original support. The DRR records that decision and any source-use relation that matters. The governing rule remains in FPF.

Record the following when deciding whether to admit the method:

- the content of the passage or accepted decision ground being considered from the process source;
- the reusable FPF method recovered from that passage;
- the current FPF pattern, section, or accepted `DRR` that already carries the method, if any;
- the contribution still missing from FPF;
- the FPF pattern selected to carry that contribution;
- process-control material excluded from FPF pattern prose, such as task dispatch, seam state, helper behavior, Git recovery, packet transport, review transport, chat cadence, and mutable release state;
- how the passage or decision-ground item was used: quoted by value, narrowed in scope, instantiated as a case, used as decision grounds or drafting guidance, retained only as an example, or retired;
- any meaning loss or addition created by that source-use result: changed scope, relation, evidence path, admissible use, non-admissible use, reader use, or recoverability condition;
- the first improved FPF use that the admitted method gives to an author, reviewer, or downstream FPF user;
- the disposition: selected now, inherited and sufficient, rejected now, or outside this decision. For an outside item, name the evaluation pattern or accepted `DRR` that carries it, or state the content of the accepted decision ground that does so.

Reusable process-source methods may contribute beyond semio wording or pattern-authoring language. Admit the contribution when it is separable from local process mechanics, improves the selected FPF use, and has adequate grounds for the claims being made. Apply E.19 to pattern admission and E.21 when a pattern-quality conclusion is required. After the method lands in FPF, process documents should cite the selected FPF pattern instead of keeping a parallel long-form rule.

#### E.9:4.2 - Develop an unsettled decision through a working expression

If the answer is unknown, start with the difficulty and the material available. Use §4's order to present the answer once selected. Filling the Decision block in advance would require the author to guess what the inquiry is meant to establish.

Use a provisional expression to bring a consequential relation into view: juxtapose two cases, arrange competing explanations, trace a dependency, or compare an intended use with the result currently available. E.8:4.2.1.2 and A.6.3.RT.OE supply the expression construction. If you have no proposal yet, trace one required result or choice back to what the practitioner receives. What do they still have to find, work out or enter again? Try making a required connection visible, removing a repeated step or supplying a missing fact. For a proposed addition, try leaving it out. What can the practitioner still establish or do with everything else available in time? Keep their information fixed and vary the omitted fact where the circumstances permit. Would the required answer, its grounds or the way to obtain it have to change? Where several possibilities remain, compare the results and grounds they require. Can the practitioner follow one course that works across them and preserves any choices promised to others? Where does each attempt first help or fail?

**Where might the reader's job start?** Try the proposed advice with the decision already made on adequate grounds, if the work allows that. What may the reader skip? What must they still do, check or decide? Where readers must find the answer, start with the help they are entitled to use and can count on in time. Leave them the decision they have to make. Could the work still call for a decision without the request, warning or earlier attempt you relied on? If so, what could prompt the question then? Try to proceed from there to a justified stop ([E.8 §4.2.1.1](https://fpf.tools/E.8:4.2.1.1)).

A reader can be given the problem and still have to discover the missing operation. Follow each such choice to the next use. If the reader needs to decide which instructions apply, what lets them tell in time? Locate the first step where they need an answer from another passage. Assign the connection too. A usable route to an existing method can settle that part of the design.

For a decision spread across passages, try writing each part as its author could under the proposed decision. Can readers carry the same interpretation through the whole argument ([F.0.2.OA §4.7](https://fpf.tools/F.0.2.OA:4.7))? Could an author discard a reading just because it would defeat the proposed argument? Trace any exclusion to a premise or decision that warrants it. Which conclusions hold without that decision? Can readers make every choice they were promised? If authors may vary their parts independently, what combinations must still work? Try assembling them. Look for a failure even when each pair of choices occurs in some satisfactory version ([C.39.SMS §4.3.4](https://fpf.tools/C.39.SMS:4.3.4)). If some combination fails, find the first step that fails. What rule must the authors share or what can they decide together? Try dividing the work again with that agreement in place. For every use promised, show why the argument will still work across all the combinations the decision allows ([C.31.IA §4.4](https://fpf.tools/C.31.IA:4.4)). Identify what the arrangement lets you infer and what remains unsupported. If a question mark signals an unresolved interpretation, which grounds could resolve it?

When the evidence reveals several questions inside the original commission, distinguish them and show how their answers bear on the recipient's decision. If the commission calls for a decision, establish who can make it and under what conditions. Where the charter reserves the choice to a board, bring the alternatives and their grounds to the board when that referral is yours. A researcher commissioned only to compare their consequences can give the comparison to its recipient and finish there. For example, agreement on where to record a decision settles its location. Who may publish it, or decide the question itself, can still be open. If the commission also assigns a choice between architectures, compare their consequences for the work they must support. Retain a working table while its distinctions help make or explain that choice.

Before another author relies on the selected answer, resolve each premise that can change its selected obligation, or bound the result so that the remaining uncertainty does not defeat that obligation. If neither is possible, state where the decision must stop. Use the four kernel components and the applicable inspection content in §4.1 to inspect that closure. Material already recoverable in the account need not be copied into another answer column. A source pointer without the needed substantive contribution is not recoverable decision content.

A missing premise can leave a particular result open while settling when to withhold that result ([§5.1](https://fpf.tools/E.9:5.1)). Ask whether different answers to the open question could change the decision or its grounds. Where they could, state what would settle the difference and which use must wait.

The record carries the resulting problem, selection, reasons and consequences, not every discarded worksheet or the chronology of deciding. Retain a working expression when a later use needs its reasoning or recoverability; otherwise carry its useful result and source return into the decision.

