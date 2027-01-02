---
chunk_kind: "child"
pattern_id: "E.17.AUD.OOTD"
pattern_title: "Clarify the Primary Subject of a Publication Unit (PublicationUnit Primary-Subject Discipline)"
section_id: "E.17.AUD.OOTD:4"
section_title: "Solution - make the subject, move and scope of a publication unit clear"
source_path: "FPF-Spec.md"
output_path: "by_section/E.17.AUD.OOTD/E.17.AUD.OOTD__005_solution-make-the-subject-move-and-scope-of-a-publication-unit-clear.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "E.17.AUD.OOTD — Clarify the Primary Subject of a Publication Unit (PublicationUnit Primary-Subject Discipline)"
  - "E.17.AUD.OOTD:4 — Solution - make the subject, move and scope of a publication unit clear"
line_start: 138967
line_end: 139101
dependencies:
  - "A.10"
  - "A.15"
  - "A.15.4"
  - "A.16.0"
  - "A.2.8.PER"
  - "A.2.9"
  - "A.20"
  - "A.21"
  - "A.6.3"
  - "A.6.3.CR"
  - "A.6.3.RT"
  - "A.6.P"
  - "A.7"
  - "B.3"
  - "C.11"
  - "C.2.2a"
  - "E.10"
  - "E.14"
  - "E.17.AUD.LHR"
  - "E.17.EFP"
  - "E.17.ID.CR"
  - "E.19"
  - "F.18"
keywords:
---

### E.17.AUD.OOTD:4 - Solution - make the subject, move and scope of a publication unit clear

#### E.17.AUD.OOTD:4.1 - Manager-first entry

> `PublicationUnit Primary-Subject Discipline` keeps one publication unit explicit about what it is mainly about, what claim or communicative move it carries, and what wider work remains outside.
>
> It becomes necessary when local repair is no longer enough and the publication unit still shifts among subject, concern, description, carrier, process, or downstream use while sounding unchanged.

Start with what the reader needs to understand, choose or do. Use the request and the work in which the reader will consult the unit. When reusing an earlier text, compare this need with the one it originally served. Ask where the property or relation in that question could arise. The reader may need an account of how a practice repeatedly produces a result, while the draft explains one participant’s choice. Trace what that choice establishes about the practice. Keep the incident as the subject when the request concerns that incident. When the wider question remains, recover the organization or rule that connects the pertinent cases and show the reader how to use it (C.39.QR:4.1, C.39.SA:4).

Check the reach of the proposed answer. A single covered failure can refute the claim that every member meets a requirement. To establish compliance for all, give grounds that cover every member under the stated conditions (§5.1). If a passage only raises a question, identify the part of the reader’s work that calls for that question. Keep the enquiry distinct from its eventual finding (§5.4). Use §4.3 for a short scope declaration.
If the problem is still confined to one vague local lexical head, start with `E.17.AUD.LHR` (`Local Head Restoration`).

#### E.17.AUD.OOTD:4.1.a - Plain working terms

- **Publication unit** = a bounded piece of writing or display that its intended reader needs to interpret as a whole, such as a note, memo, sheet, table or guided screen. A validator asked only to check syntax can finish with that result.
- **Primary subject** = what that bounded unit is mainly about for the current reading. It is an ordinary local publication term, not a new ontological kind.
- **Concern** = the question, aspect, or issue foregrounded about that subject. The concern can change while the subject remains the same.
- **`EntityOfConcern`** = the one `U.Entity` occupying the entity-participant position in the `C.2.1` constitution of one identified claim-bearing episteme. Neither a topic label nor a writing question identifies that participant by itself.
- **Carried move** = what the unit asserts, compares, explains, recommends, or otherwise communicates about its subject; it may also say that it only stabilizes the reading without adding a new claim.
- **Downstream use** = what a reader is invited or permitted to do with the unit, such as understand, compare, approve, rely, assign, or act.
- **Outside-work boundary** = what wider review, execution work, non-admissible downstream decision, or reliance claim stays outside the current unit.
- **Explicit transition** = the unit shows which subject, concern, move or use changes and why the new passage bears on the reader’s question. A move to one part, a model at another level of abstraction or a worked case may contribute a premise. Return from it to the conclusion its grounds support.

#### E.17.AUD.OOTD:4.1.b - What can change

Treat the publication unit as the bounded material the reader is meant to interpret together. One primary subject and move suffice for a simple reading. Where a decision depends on linked sections, identify each section’s subject and move and show how their connection supports the judgment. Identifying the unit this way leaves the source episteme, its `C.2.1` `EntityOfConcern`, the publication form, carrier and E.24.PUB occurrence under their own identity rules.

Keep five change types distinct:
1. a **subject change** changes what the unit is mainly about;
2. a **concern change** foregrounds another question or aspect while the subject may remain fixed;
3. a **claim or carried-move change** changes what the unit asserts, compares, explains, or recommends;
4. a **downstream-use change** changes what the reader is invited or allowed to do; and
5. an **`EntityOfConcern` change** occurs only when the claim-bearing episteme being carried has changed in the entity participant that its claims concern under `C.2.1`.

Use the optional prompts in 4.3 only when these distinctions are hard to recover from the unit itself.

Once the carried episteme `E` is identified, the author may add the conditional projection `publicationUnitPrimarySubject = EntityOfConcern(E)`, and only when both sides name the same entity. If the lens cannot stay stable after local repair, do not patch over the shift with a heavier declaration; reopen the unit or use the neighboring pattern that addresses the remaining question.

#### E.17.AUD.OOTD:4.2 - Scope and exclusions

**In scope**
- one publication unit with an unstable primary subject;
- one unit mixing concern, carried move, downstream use, and outside work;
- one unit quietly shifting between subject, description, carrier, publication unit, process, or downstream decision use;
- episteme-publication-heavy texts where repair disposition, the applicable boundary rule, primary subject, carried move, and outside work must stay explicit across one publication unit;
- a conditional `C.2.1` projection when one carried episteme and its entity participant are already identified.

**Out of scope**
- local lexical-head repair only;
- pure view, face, or carrier architecture work;
- entityOfConcernRef-preserving transform, explanation, bridge, ontology, or comparative-review questions for which a neighboring pattern already supplies the needed method or test;
- downstream gate, approval, execution, or decision pressure;
- invention of a publication-wide `EntityOfConcern` when no identified claim-bearing episteme supplies one.

**Ordinary stop rule.** If the commission is to clarify what a unit covers, a clear declaration can finish it. When the reader needs a judgment about the subject, state the judgment and the grounds it needs. A transition is required only when one occurred, and a neighboring-pattern reference only when a concrete unresolved question remains. A unit that has established one primary subject, one carried move, and one outside-work boundary needs no further assurance solely to establish them again. Ordinary use requires no diagnostic card, `ClaimGraph`, evidence dossier, assurance result, work record, or `C.2.1` projection unless a separate receiving use independently needs one.

#### E.17.AUD.OOTD:4.2.a - Choose a suitable unit architecture

“One primary subject” is a local default for a short unit meant to carry one readily recognizable move. It is not an ontological law and does not forbid a deliberately structured document that readers need as one unit.

Consider how the reader could consult this material:

| Repair | Retain it when | Reject it when |
| --- | --- | --- |
| **Retain one unit with one declared primary subject** | one question explains why the reader needs the connected subjects and moves together | the umbrella is a vague label hiding unrelated subjects or uses |
| **Declare an explicit transition inside one short unit** | the same reader and bounded use need a small ordered shift, and naming the from/to subject, concern, or move costs less than a split | the transition leaves a change of use unclear, especially in an extract |
| **Retain one multi-subject unit with marked sections** | the sections have clear local headings and moves, their dependency or shared decision question makes joint reading useful, and one scope/non-scope declaration prevents overread | section boundaries still leave audience, claim, or permitted-use changes hidden |
| **Split into separate units** | a split permits needed reuse, access or approval that a combined unit would prevent or make too costly | the combined unit already serves the readers’ purposes, including any necessary reuse, access and approval, and the split adds cost without sufficient benefit |

Compare the work and risk of feasible arrangements serving the intended uses. For independent reuse, follow a reader’s intended inference or action with just the proposed extract and what that reader can obtain in time. Restore a missing premise or its accessible source before relying on the extract for that use (§5.3). Independent reuse or approval may require a separate section within the same publication. When the decision turns on a relation between two subjects, keep the comparison and its grounds available together in one passage or in connected, marked sections. Where there is no truthful umbrella subject or joint use, treat the material as separate units or split it. Give connected subjects their own headings when that helps the reader follow the relation. Expected savings in reading effort can guide a design choice. To report what particular readers actually understood, use evidence from their reading.

#### E.17.AUD.OOTD:4.3 - Ordinary declaration and optional diagnostic

A declaration of scope is complete when it gives the reader the following information.
- the bounded publication unit;
- its primary subject or the subjects whose connection matters to this use;
- the claim or communicative move it carries; and
- the wider work or use that remains outside.

One or two sentences can state that scope.

> This review note compares the interface-boundary options under the current incident evidence. Rollout responsibility and approval remain outside this note.

Do not require a separate card, record, identifier, table, or field set when that declaration is already clear. Add an explicit transition only when the unit changes subject, concern, carried move, or downstream use. Name a neighboring pattern for a specific remaining question it can answer. Leave out an empty transition row or a search for a merely possible neighboring pattern.

When the sentence is hard to write or a reviewer suspects a hidden shift, use these six prompts privately as an optional diagnostic:

| Prompt | Diagnostic question |
| --- | --- |
| 1 | What material is the intended reader to interpret as one bounded unit? |
| 2 | What is it mainly about? If the decision connects subjects, which subjects and relation must readers see together? |
| 3 | Which concern is foregrounded, and what claim or communicative move does the unit carry? |
| 4 | What downstream use is permitted or blocked, and what wider work is outside this unit? |
| 5 | Has subject, concern, carried move, downstream use, or the `C.2.1` entity participant changed, and does the unit say precisely what changed? |
| 6 | If this remains unstable after local repair, which question remains, and which neighboring pattern supplies the needed repair or boundary? |

Use the six prompts to guide diagnosis. Once they yield a clear ordinary declaration, discard the diagnostic. The prompts need no six-row publication.

- If local repair is still enough, use `E.17.AUD.LHR` (`Local Head Restoration`) without adding more structure to the unit.
- If the unit remains one publication unit but a claim or downstream use depends on the neighboring-boundary claim kind, misuse risk, or cross-interpretation ambiguity, use the heavier extension as the assurance section.
- If the same unit is already stable as a connected account with clear subjects, moves and limits of use, and the remaining question is one bounded comparative review move over already available source epistemes or publications, apply `E.17.ID.CR` without expanding the declaration.
- If the unit cannot stay stable even after local repair, reopen the unit or apply the neighboring pattern that answers the remaining question. Adding fields to the declaration will not stabilize the unit.

#### E.17.AUD.OOTD:4.4 - Claim-bearing extension and quick boundary summary

Use the heavier extension only after the ordinary declaration is stable and a concrete neighboring claim or downstream use needs more detail.
The extension cannot stabilize a unit that still shifts between primary subjects, carried moves, or outside-work boundaries.

Then add only the fields needed by the current claim or downstream use:
- `publicationUnitFormCue`;
- `primaryInterpretation`;
- `transitionPolicy`;
- `modelingLensPolicy`;
- `downstreamDecisionPolicy`;
- `entityOfConcernProjection`, only for the `C.2.1` case stated in 4.1.b.

These fields supplement the ordinary declaration without establishing a separate set of rules. `publicationUnitFormCue` records words such as note, sheet, screen, and table as form clues only; it does not make those clues subjects, entity kinds, or claim kinds. `entityOfConcernProjection` records an already justified equality with the entity participant of one identified episteme; it neither creates that participant nor turns a topic into an entity. The remaining fields clarify the relevant boundary only when the ordinary declaration is not enough for a named later use.

**Quick boundary to neighboring patterns and project records**
- use `E.17.AUD.LHR` (`Local Head Restoration`) when the instability is still local to one lexical head, qualifier, or interpretation word;
- use `E.17.ID.CR` when the same publication unit already holds the relevant subjects, connected moves and limits of use stable, and the question under repair is one bounded comparative review move over already available source epistemes or publications;
- use this pattern when the unit's unstable subject, concern, carried move, downstream use, or outside-work interpretation extends beyond local lexical repair;
- use the neighboring pattern that addresses the view, face, carrier, entityOfConcernRef-preserving transform, explanation, bridge, ontology, gate, approval, or execution question; keep any required project record with that question.

#### E.17.AUD.OOTD:4.5 - Boundary-rule summary

Use this summary to decide whether to stay with this pattern or move to a neighboring one.
1. choose a suitable unit architecture under 4.2.a: retain one primary subject, declare a transition, keep an explicitly sectioned unit, or split;
2. do not collapse primary subject, concern, `EntityOfConcern`, description, carrier, publication unit, carried move, process, and downstream use into one unchanged interpretation;
3. keep the carried move and permitted downstream use distinct from the wider work around them;
4. use `E.17.AUD.LHR` when one local head or qualifier is the defect; use this pattern when that repair cannot settle the unit's subject, move, use, or outside boundary;
5. apply `E.17.ID.CR` when publication-unit stability already holds and the remaining question is one bounded comparative review move over already available source epistemes or publications;
6. move out when the unit starts carrying downstream decision pressure or another neighboring-pattern question.

