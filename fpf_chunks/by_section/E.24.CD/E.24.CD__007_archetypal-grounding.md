---
chunk_kind: "child"
pattern_id: "E.24.CD"
pattern_title: "Ontic Candidate Detection and First-Use Disposition"
section_id: "E.24.CD:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/E.24.CD/E.24.CD__007_archetypal-grounding.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "E.24.CD — Ontic Candidate Detection and First-Use Disposition"
  - "E.24.CD:5 — Archetypal Grounding"
line_start: 146717
line_end: 146835
dependencies:
  - "A.1"
  - "A.14"
  - "A.15.1"
  - "A.19"
  - "A.19.ECS"
  - "A.3.4"
  - "A.6.0"
  - "A.6.3.RT"
  - "A.6.5"
  - "A.6.F"
  - "A.6.P"
  - "A.6.RCD"
  - "A.6.RSIR"
  - "B.1"
  - "B.2"
  - "C.13"
  - "C.2.1"
  - "C.2.P.DR"
  - "C.22.2"
  - "C.22.PFR"
  - "C.28"
  - "C.29"
  - "C.3"
  - "C.3.1"
  - "C.3.2"
  - "E.10"
  - "E.10.ARCH"
  - "E.10.ROLE"
  - "E.17.0"
  - "E.18.1"
  - "E.23"
  - "E.24"
  - "E.24.PUB"
  - "E.24.UK"
  - "F.18"
  - "F.19"
keywords:
---

### E.24.CD:5 - Archetypal Grounding

#### E.24.CD:5.1 - A candidate that opens E.24

Suppose a library's evaluation rule treats the assessed claims as unchanged after a change of layout alone, while its publication rule assigns those claims a new identity. Both need to say which claims a rating covers. Applying both rules leaves that question unsettled.

The editors propose a common identity rule for claim-bearing objects across descriptions, views and publications. Recover its actual terms and intended dependants. Use that identified proposal as the subject of the E.24 inquiry.

FPF's episteme ontology illustrates the resulting division of responsibility: C.2.1 governs `U.Episteme`; E.17.0, E.24.PUB, F.18, and the applicable subject-description or representation pattern keep viewpoint conformance, publication, naming and representation separate. In current FPF, use those established rules directly when they close the case. Cards and files do not become the episteme.

#### E.24.CD:5.2 - Local cooling-pump classification

A maintenance team repeatedly asks whether Pump #14 counts as a cooling pump in plant slice S-14. Pump #14 and its flow, heat-transfer, and operating-state features already have direct governors. The needed outputs are a reusable local criterion and a candidate judgment, not a durable ontology unit.

Apply C.3.2. A `KindSignature` may declare the criterion for repeated use; the judgment can be `true`, `false`, or `unknown`; a current extension is materialized only for a named set-consuming use. A measurement supports a claim about Pump #14's features but does not create its membership.

#### E.24.CD:5.3 - Problem card

A `ProblemCard@Context` under `C.22.2` is a problem-side episteme. It may carry a signal, hypothesis, forecast, scenario, anticipated-condition claim, affected-entity reference, evidence cue, constraint, proposed direction, assignment cue, source reference, or gate cue without creating an actual Problem.

An actual Problem is one obtaining `ProblematicForRelation` under `C.22.PFR`. A card may assert that predicate, but it may designate a current Problem occurrence only after C.22.PFR independently establishes the actual-condition relation, criterion-applicability relation, adverse truth, and occurrence identity.

Signals, hypotheses, forecasts, scenarios, anticipated conditions, and reviewable formulations remain under `C.22.2` or their exact forecast, scenario, temporal, or causal governor.

For a repair decision, keep the affected entity, evidence-use relation, any current local system-role kind and classification judgment, any exact obtaining system-role assignment, any separately governed responsibility relation, source-use relation, and gate or decision claim under their subject patterns.

Apply `E.18.1`, `E.23`, and the exact Work, search, evaluation, or continuation pattern when repeated problematization or later action is current. Establish the criterion and the state that makes the problem obtain or cease. Publishing a report about a physical defect leaves that defect to be checked separately. If the outstanding duty was to notify the customer by an authorized entry in an accessible register, that publication may satisfy the duty and end this particular deficiency.

Open `E.24` only if a different reusable subject-identity or relation gap remains after these direct claims are recovered; do not rediscover the actual Problem as a new ontic.

#### E.24.CD:5.4 - Record-shaped false candidate

A project schema contains:

```text
ChangeItem:
  status:
  owner:
  method:
  mechanism:
  evidence:
  result:
  target:
  source:
```

Use the schema as source material. Its fields do not establish an ontology. A proposal episteme, method, mechanism declaration, work plan, intended-work claim, performed-work occurrence, holder system, state claim, evidence item, result, affected referent, and source remain different objects. Recover only those that the meeting uses:

| Field cue | Object and relation to recover |
| --- | --- |
| `owner` | Apply E.10's bounded `owner` recovery, then name the recovered relation and participants, ordinary or quoted non-use, or blocker. An established architectural owner—for example, the module designated for one functional-architecture object—keeps that direct architecture relation. Organizational, policy, source-maintenance or stewardship, legal ownership, responsibility, authority, and commitment uses keep their own recovered relations. Only a claim recovered as work-facing local classification or assignment proceeds through E.10.ROLE to A.2 or A.2.1. The field alone creates no System, kind, assignment, ownership occurrence, responsibility, or authority. |
| `status` | Find what can receive that status under the rule. For an actual entry, trace its initial assignment or update to the object and revision it affected. For example, a review can accept a plan before anyone performs the work. Name the exact bearer and the governed state or status value, claim, gate disposition, decision result, or other current relation. Field presence implies no readiness, validity, gate passage, work authorization, or release. |
| `method` and `mechanism` | Keep an admitted `U.Method` and any qualifying `U.MethodDescription` distinct from the A.6.1 `U.Mechanism` declaration episteme and its declared operation family. For performance of the Method recover the Work and how it enacted that Method. Only if application of a declared operation is at issue identify the exact operation application and only its declaration-local argument or result bindings that obtain. If it concerns realization, identify the realizing entity and the obtaining mechanism-realization relation. Apply `A.6.1` when the row does not yet distinguish these readings. Shared wording identifies none of them. |
| plan, intended work, and actual work | Keep a `U.WorkPlan` or intended-work claim under `A.15.2`. Add a `U.Work` under `A.15.1` only for an independently grounded performed occurrence, whether ongoing with an open end or completed. A proposal, row, trace, or completion label does not make work occur. |
| `evidence` | First identify what the field points to; do not rename it to fit a pattern. Keep its direct kind: an episteme or evidence record, a carrier, the work that produced or interpreted evidence, a currentness relation, or a provenance relation. If it is an episteme and the meeting asks only about its bounded evidence-use or status-use for the claim, use `A.2.4` first. Use `A.10` when the source-to-use account remains implicit or must be retraceable; include only the record, carrier, work, currentness relation, and provenance relation needed for this claim. Use `B.3` only when a separate assurance claim is current. The field proves neither the claim nor the row's status. |
| `result` | Identify the result entity, value, or result episteme independently, then state the production, measurement, evaluation, decision, delivery, acceptance, or other result relation claimed. A result label creates no generic result object or relation. |
| `target` | Use the rule for setting or checking the target to tell a desired value or outcome from an entity the work is meant to affect. Identify what the field denotes and state an exact work-to-referent, change, effect, or other subject relation only when current. The field does not make the referent a work participant or changed entity. |
| `source` | Trace what the meeting would obtain from the source. For a cited claim, identify the source episteme or expression and the exact source-use relation. For a supply, identify what would come from where. Source presence is not evidence, authority, or currentness by itself. |

Not every row has every listed object, not every filled field is claim-bearing, and co-presence in one row does not constitute a larger subject. The filled row is one C.2.1 episteme only when one exact ClaimGraph forms a claim-bearing whole about one exact EntityOfConcern under one effective ReferenceScheme.

Otherwise keep the epistemes separate and state only the exact collection, publication, representation, or meeting-use relation that obtains.

A completed table can carry the meeting material. A reusable rule for arranging the columns can belong to its publication form. Neither the form nor its columns identify a `U.ChangeItem` or supply ontic slots. If the project later needs a local kind of records for a query, `C.3.2` may classify those records as records.

If a later blocked use has an independently recoverable inquiry subject, named consumers and concrete cross-pattern duplication or disagreement that available direct accounts leave open, open `E.24` to test the proposed shared subject. The schema's shape supplies none of those facts.

#### E.24.CD:5.5 - Current configuration around a holon

A maintenance review asks about “the current configuration around Pump #14.” Identify Pump #14 under its system governor, then recover only the characteristic or state claims, actual part relations, temporal phase, and other direct relations that the maintenance decision uses. If the work compares a possible configuration, identify the possible-state episteme and its direct state or configuration claims rather than asserting current actuality.

A separate C.2.1 description episteme may provide claim-bearing orientation. Its EntityOfConcern and any grounding holon in a separately current `EpistemeEmpiricalGroundingRelation` neither identify Pump #14 nor turn the surrounding claims into one world-side object. The holon and those current relations answer the question; their conjunction is not `U.Situation`.

#### E.24.CD:5.6 - Operating pump with connected parts

Pump #14 is operating while a sensor, valve, and controller are connected. `Operating` first cues a governed state claim; it does not establish `U.Work` or `U.Transformation`. Connectedness does not establish parthood. Identify the pump and connected entities, state the exact connection relations, and use `A.14` only for part relations whose predicates obtain.

Add dated maintenance or control `U.Work` when it matters to the claim. Establish under A.13 the performer or performers credited at the claimed scale and under A.15.1 the Work’s history, Method, time and containing System. Add F.6 only when the recovered situation account also needs precise assignment-bound attribution. A local system-role kind and its classification remain separate. A short situation-recovery sentence may omit identifiers its receiving use does not need.

If maintenance or control is merely intended, keep it as an A.15.2 WorkPlan or other modal claim; it creates neither Work nor assignment. Add an actual bounded change under `A.3.4` only when its changed referent, boundary, conditions, and change facts obtain. No bundle of system, state, connection, work, and change becomes a situation entity.

#### E.24.CD:5.7 - Multi-party emergency

An emergency report mentions a leaking vessel, an overheated subsystem, a suppression system, and response teams. Start from the question the report must answer. Recover the participating Systems and actual changes it depends on. If the question concerns their interaction, identify what the change in one permits or prevents in another.

For every dated response claimed as `U.Work`, establish the A.13 basis of the System or Systems credited at the scale of the response and admit the occurrence under A.15.1 on grounds that establish it took place (`E.24.CD:5.6`). For a claim about one contributor, identify what that contributor did. Use F.6 when the account needs exact assignment-bound attribution. Keep any local system-role classification separate.

Keep an intended response as a plan or other modal content until it occurs. State temporal relations through their temporal patterns and a causal relation through `C.28` only when that claim is current and supported.

Use a C.2.1 emergency-description episteme only when the receiving work needs claim-bearing orientation across those objects. The emergency word, the record, and the co-presence of several systems and works identify neither `U.IncidentSituation` nor another bundled whole. Stop decomposition once the response decision has the exact subjects and relations it needs.

#### E.24.CD:5.8 - Mathematical inconsistency under a declared formal substrate

Two specification epistemes state constraints that cannot both hold under one declared `FormalSubstrate` and applicability. Identify the exact claims or epistemes, name that formal substrate, and state the exact inconsistency or consequence relation under its direct formal governor. Use `C.29` when using the formalism as a mathematical lens leaves a representation, transfer or reliance question unresolved.

The formal relation may guide a later decision or repair-work occurrence, but it establishes no project-world event, work, transformation, causal relation, adverse episode, actual Problem, or situation entity. For a question about practicability, trace each constraint to the work it governs. Check whether both constraints apply together and limit the same quantity or choice, directly or through a dependency. Two teams may want delivery at incompatible times. Trace each proposed bound to what the team would do with the delivery. Check which bounds the work makes necessary and which have been agreed or imposed by a rule. If every acceptable performance would have to satisfy both constraints in that interpretation, their inconsistency rules it out. Check the meaning, units and scope before seeking a repair. For a direct question use E.11.PUA. From an accepted problem formulation, use E.18.1 to recover the result needed, who could change the work or revise its terms and how to check that the revised arrangement can serve the recipients and meet the terms still in force. Formal consequence is not causation.

Inconsistent descriptions do not make their world-side subjects inconsistent without a separately governed bridge claim. If the exact relation or substrate cannot be named, leave the formal claim unresolved rather than letting the word `inconsistency` stand for it.

#### E.24.CD:5.9 - Architecture diagram

An architecture diagram may carry claims about selected structures of one holon. If the diagram is selected as one claim-bearing whole, C.2.1 identifies that episteme.

The same episteme has `U.View` membership only when E.17.0 conformance obtains; its publication form and carrier use E.24.PUB; C.30.AD governs its architecture-description adequacy and correspondence to the independently recovered subject. Use A.6.3.RT if a representation transition is claimed, and C.29 for an unresolved mathematical representation, transfer or reliance question.

The diagram does not become the architecture, structure, or ontic by being visible. If the current work is to correct one architectural claim, apply the architecture and structure patterns directly.

#### E.24.CD:5.10 - Broad source word

A source says that a method “supports” production. Read what the source says the method would contribute or did contribute. Trace that claim to whatever grounds the source gives. A design proposal can describe what the method is expected to contribute. Check that expectation against the operation that would use its result. Identify separately anything the parties have undertaken to deliver. To establish use of the method on a production run, use observations or records of the run to compare the operations performed with the method as described. Check how they were combined, including any steps or connections that distinguish this method from its alternatives. If the evidence fits several methods, leave the choice between them open. For a direct claim about an intended or observed effect, the method used, its enactment, a capability, the use of evidence or another subject, apply the pattern that governs that claim. If the source word still compresses several claims, use E.10 and E.10.ARCH to retain it only with its bounded meaning or in quote-only or reduced use.

Do not open E.24 merely because `support` recurs, and do not invent `SupportRelation` as the candidate.

#### E.24.CD:5.11 - Score table and characteristic space

A completed score table may express an evaluation result over a declared characteristic space or serve a local reporting need. Recover the reusable form from the rules the table must satisfy (E.24.PUB). Use A.19 when the characteristic space itself must be identified and A.19.ECS when the work is constructing the evaluation characteristics for a contested comparison. For a calculation, trace the scores to the rules that assigned them. For instance, if the numbers indicate only order, changing their spacing can change a comparison of means while leaving the order intact. Use the table's adequate mathematical structure and operations directly. Use C.29 when a representation choice, transfer, or reliance question remains unresolved.

The table alone establishes neither the space nor admission of `U.CharacteristicSpace`. Where the criterion in A.19:5.1.1.1 applies, use `DeclaredCharacteristicSpace`.

