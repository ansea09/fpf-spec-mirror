---
chunk_kind: "child"
pattern_id: "A.16"
pattern_title: "Language-State Moves: Choose the Next Publication and Use of a Cue or Claim"
section_id: "A.16:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/A.16/A.16__005_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "A.16 — Language-State Moves: Choose the Next Publication and Use of a Cue or Claim"
  - "A.16:4 — Solution"
line_start: 39546
line_end: 39646
dependencies:
  - "A.13"
  - "A.15.1"
  - "A.15.2"
  - "A.15.5"
  - "A.15.PROD"
  - "A.16"
  - "A.16.0"
  - "A.16.0-A.16.2"
  - "A.16.1"
  - "A.16.2"
  - "A.18"
  - "A.19"
  - "A.2"
  - "A.2.1"
  - "A.6.A"
  - "A.6.P"
  - "B.4.1"
  - "B.5.2.0"
  - "C.16.Q"
  - "C.2.1"
  - "C.2.2a"
  - "C.2.4"
  - "C.2.5"
  - "C.2.6"
  - "C.2.7"
  - "C.2.LS"
  - "C.25"
  - "E.10.MOVE"
  - "E.11.PUR"
  - "E.18"
  - "E.18.2"
  - "E.24.PUB"
  - "F.6"
keywords:
  - "language-state"
  - "move"
  - "reopen"
  - "respecify"
  - "retire"
  - "sketch-backoff"
---

### A.16:4 - Solution

`A.16` specifies which moves are available, the conditions for each, what happens to the identity of the content and when a later task can use it.

Here *move* means a typed transition in the publication of selected episteme content. Observation can supply a precursor cue for early preservation under `A.16.1`; `B.4.1` begins when route publication becomes worth making explicit. A.16 starts when a cue is deliberately noticed, stabilized, route-published, projected, formalized, operationalized, reopened, respecified, or retired.

#### A.16:4.1 - Canonical move table

This is the canonical move table. Later examples apply it; they do not define another move family.

| Move | Use it when | Publication result | Keep explicit |
| --- | --- | --- | --- |
| `notice` | a low- or unstable-articulation cue is worth preserving | preservation-worthiness becomes explicit; a first typed preservation may begin | why the cue is worth preserving and which witnesses remain |
| `stabilize` | the noticed cue needs a steadier local shape before route or endpoint choice | `PreArticulationCuePack` or an equivalent early form may become admissible | cue nucleus, anchors, contrasts, witnesses, and preservation rationale |
| `route` | a stabilized cue has several plausible downstream directions or one route must be selected | `RoutedCueSet` or another route-bearing publication makes plurality and any selection explicit | live routes, selected route if any, selection reason, and reopen condition |
| `projection` | one aspect of an explicit route must be foregrounded without claiming endpoint admission | a typed route-bounded partial publication on an existing MVPK face | what is foregrounded, what is omitted or lost, and how reopen remains possible |
| `formalize` | articulation or closure can increase under a named later rule | a more explicit symbolic, slot, or normal-form publication | the rule used, which properties of the expression changed, what the reader can now interpret or check, what they must still decide and any new work needed to obtain evidence (§4.5). Show any change in what the account asserts separately (§4.3) |
| `operationalize` | selected content is ready to face a method, Work, gate, or other operational question | the recipient uses the pattern governing the intended task to test whether the episteme or project record supplies the required input | the downstream contribution, its guard, and any world-facing Work boundary |
| `reopen` | the inquiry or intended use remains appropriate, but closure was over-committed | the publication expresses the reopened alternatives and reduced closure claim | reopened rivals, retained witnesses, and which prior endpoint-use or current-use claim no longer holds |
| `sketchBackoff` | an endpoint-bound or operational form over-commits the available grounds | an exploratory cue-bearing form becomes admissible again | retained anchors and witnesses, withdrawn closure, and the next safe question |
| `respecify` | the inquiry or intended use remains appropriate, but its framing, facet reading, or route specification is wrong | a revised framing or route specification replaces the earlier one | replaced commitments, what remains supported, and any episteme-identity change |
| `retire` | a cue, route-bearing publication, episteme, or branch is no longer current for the named use because its grounds failed, a successor took over, or a current-use decision ended | retirement or withdrawal is explicit | reason, retired object, preserved history, and supported successor information or an unresolved successor question when the receiving use needs it |

The table names moves, not the resulting objects. `PreArticulationCuePack` and `RoutedCueSet` are publication forms defined elsewhere. `U.AbductivePrompt` is the question account defined by `B.5.2.0`; its publication form is selected separately. A claim-bearing episteme remains `U.Episteme`; `E.24.PUB` separately defines a bounded publication occurrence.

`projection` means route-bounded partialization. Publish its result in a typed publication form. An expression must satisfy that form's content requirements as well as the presentation rules of any selected MVPK face; a face label or an untyped placeholder supplies no such conformance. `respecify` changes framing, route specification, or a facet-profile reading. A revision can also reopen closure; state both changes when both occur, using A.16.2:4.1. Precision repair remains with `A.6.P` or `C.16.Q`; recovery of an ambiguous action-oriented claim or question remains with `A.6.A`.

Do not use A.16 to decide measurement admissibility, Bridge substitution, endpoint ontology, or another subject claim. Name the applicable pattern and test directly; A.16 coordinates only the publication move that makes that question current.

#### A.16:4.2 - Guard discipline

State the guard through the language-state readings or route condition on which the move depends. Obtain any required `AE` reading from `C.2.4`, `CD` reading from `C.2.5`, and representation-factor reading from `C.2.7`. State required source, evidence, access or action conditions separately under C.2.6. A guard can use both readings and direct relation claims, cited separately or through one published profile; a relation account is not a CharacteristicSpace slot. Add witnesses, scope, and `GammaTime` selectors when needed. “The idea matured” is not a guard.

A summarized chain may omit repeated unchanged fields, but it must leave every move identity, endpoint-rule change, loss, and status change that affects interpretation reconstructible. A later higher-closure publication does not retroactively strengthen an earlier cue; later retreat does not erase the earlier publication.

#### A.16:4.3 - Decide identity before describing movement

Do not use “move between publication forms” as a shortcut across these three cases:

1. **First typed preservation.** A precursor cue, trace, contrast, or witness may have no source episteme or source publication form. Name the precursor and the first typed preservation form. C.2.1 governs the identity of the first claim-bearing episteme when one is admitted.
2. **Same edition.** When EntityOfConcern, ClaimGraph content, and effective reference scheme remain the same, use the same edition, unchanged or in another form or on another carrier. State any change of use separately. Name the episteme and source and target forms only when they matter. `E.24.PUB` governs each claimed availability occurrence; neither form nor occurrence creates a successor episteme.
3. **Content-changing successor.** When a C.2.1 discriminator changes, identify a separate target episteme. Name the source and target epistemes, the changed discriminator, what content is preserved, changed, and lost, and the lineage relation only when its predicate obtains. A repeated label, form, carrier, or move name proves no continuity. Use `A.16.0` only if the multi-step or branching history is load-bearing.

The same discipline applies to project records through their own identity patterns. `E.24.PUB` says that an already identified episteme was made available for a bounded use; it says neither that content changed nor that an endpoint test passed.

#### A.16:4.4 - Minimum content for a move

**What must the next reader be able to test?** Work back from that test to a fact it uses. Try varying the fact, along with any other observations that would have to change with it, while keeping the published account fixed. Where the facts would change the answer, give the reader a way to recover the difference in time or narrow the use. Check which observations must concern the same subject and how the reader can establish that match (§5.1, C.29.1 §4.4). For a choice among several acceptable actions, look for one that works in all the cases still open to the reader. Check what the selection itself reveals. To credit someone with finding a comparison, establish which inputs and hints they received before the choice and what they selected themselves (A.15.9 §4.1).

In the publication or a short note make the following recoverable to the extent needed for that use.

| Field | Minimum content |
| --- | --- |
| Current item | precursor cue or source episteme/project record; source form only when one exists and matters |
| Identity case | first typed preservation, same edition with or without a new form, or content-changing successor |
| Move and guard | one move from §4.1 and the changed facet or route condition that justifies it |
| Target | target episteme/project record when identified, typed target publication form, and the concrete object or claim that the downstream pattern defines, constrains, or tests; name the `ClaimGraph` carrying that rule only when its identity or edition changes the use |
| Preservation | witnesses or anchors retained; for a successor episteme, content preserved, changed, and lost plus any lineage relation |
| Return | endpoint condition not yet met, omitted or lost content, and reopen or retirement condition |

Add an `EpistemePublicationRelation` occurrence only when bounded availability matters. Add the MVPK face only when rendering matters. Neither replaces the form, episteme, or next pattern.

#### A.16:4.5 - Work crossing and actual relation changes

A `formalize` or `operationalize` move can just re-express content. Take the same question back to the work before either form was chosen. Find what each form lets the recipient supply from the facts available then. Does either require filling in a value still unknown, or leave out a case in which the other gives an answer? Establish the correspondence on the inputs to be compared. Look for an input on which one rule would admit an answer the other excludes. Try the reverse direction too. For a threshold, check equality at the boundary. Even if the answers agree throughout, trace each input back to what the user can identify or obtain. Could the user apply the right test to the wrong subject? Show how to follow the source back to the subject and check the required matches before applying the rule (§5.1). Compare the rules of expression (C.2.3 §4.3), which answers each model allows (B.5.MR §4.2), and what the operator has to work out (A.6.3.RT.OE.LR §4.4.1). If the move needs measurement, experiment, instrument installation or use, or other execution, identify the pending action or establish it and its result under the applicable pattern. For a distinct dated `U.Work`, establish the A.13 basis and independent A.15.1 admission before using F.6 for any required assignment-bound attribution.

A recipient may already have authority to act. Establish any change of authority, responsibility, permission or commitment separately under A.2, A.2.1 and the governing pattern. Identify the participants in that relation's roles, including any required giving and receiving admitted systems and the `U.SystemRoleAssignment` occurrences through which they participate. Specify the object or action, scope, effective interval and any required act of assignment, institution, revocation or supersession.

Use local evidence when it settles responsibility. If the answer depends on earlier moves or editions, use A.16.0.

#### A.16:4.6 - Keep coordination claims separate

Do not compress several claims into `AuthorityState`. A reusable language-state coordination readout is only a compact view of independently established facts, not a new U-kind or world-side state. Include only the fields needed by the reader:

| Claim | What to show |
| --- | --- |
| Route plurality or selection | live routes; selected route if any; selection reason; route-bearing publication |
| Endpoint admission or use disposition | named endpoint test, its result, and the stronger use admitted, narrowed, or blocked |
| Publication availability | episteme, form, bounded use, and `EpistemePublicationRelation` occurrence when current |
| Current use or retirement | cue, episteme, publication, or branch and the currentness, withdrawal, supersession, or retirement claim that applies |
| Actual relation change | only an independently established authority, responsibility, permission, or commitment relation with participants, object or action, scope, interval, and any act required by its governing pattern; otherwise omit the optional claim or report the unresolved change; state that a relation is unchanged only when an applicable negative criterion or complete closure basis supports that claim |

Open route plurality is not a lineage fork. A multi-route state keeps several directions live inside one route-bearing publication. A lineage fork has separately identified successor members, their preserved and lost content, and any lineage relations that obtain.

`EndpointAdmissionProfile` can specify when given content qualifies as input for a later task. Include only inputs required by the proposed use: the relevant `C.2.2a` position, selected `C.2.LS` facet readings, any route condition from `B.4.1`, any prompt-entry conditions from `B.5.2.0`, and the witness or grounding conditions it consumes. Apply it to decide whether the content meets the entry conditions for the intended use: relation-like content toward `A.6.P`, an open question and rival set toward `B.5.2.0`, ambiguous evaluative wording toward `C.16.Q`, ambiguous affordance-like wording toward `A.6.A` and then the recovered subject, viability or other quality-family content toward `C.25` when quality-family decomposition is the question, and content proposed for action under `A.15`. Apply the selected pattern's own tests. A.6.A may return a sufficient claim, question or missing basis; that recovery establishes no common invitation relation. Tone, style or apparent explicitness supplies no subject result by itself. The admission result creates no authority, responsibility, permission, commitment, publication, gate, or Work state.

#### A.16:4.7 - One history threshold

**What must the history still let us establish?** For each permitted later question, identify which source occurrences could settle it. May a different occurrence answer each part, or must one occurrence support the whole conclusion? In the second case intersect the sets of suitable occurrences before choosing what to keep. Each set can be nonempty while their intersection is empty.

If the question will be chosen later, preserve an answer for each allowed combination that the original evidence could settle. For a finite family where any subset of the tests may remain, compare occurrences by the tests each fails. Another occurrence failing only a subset can stand in whenever the first qualifies. [A.15.9 §4.3](https://fpf.tools/A.15.9:4.3) derives which representatives to retain and how independent losses affect how many to keep. When the question names the occurrence itself, a substitute may supply the same verdict but cannot establish that history.

Local publication content is sufficient when the move or short chain is reconstructible without extra lineage machinery. Use `A.16.0` only when at least one of these is load-bearing:

- derivation, supersession, fork, merge, or retirement structure;
- a multi-move history whose compression would hide a change in the applicable pattern or rule;
- loss notes or reopen conditions spanning more than one move; or
- a question about who held responsibility, or about the legitimacy or interpretation of a Bridge entry or viewpoint entry, whose answer depends on upstream history.

A.16 defines move admissibility and A.16.0 packages the trajectory account. A graph representation alone does not establish a TransformationFlowStructure. Use E.18 only for an independently selected structure that meets its rules, and E.18.2 for a mathematical description of that structure. Publication faces and bounded audience availability remain under E.17 and E.24.PUB; use C.29 when mathematical-lens adequacy is the current question.

