---
chunk_kind: "child"
pattern_id: "E.24.PUB"
pattern_title: "Episteme Publication: Availability, Form and Carrier"
section_id: "E.24.PUB:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/E.24.PUB/E.24.PUB__007_archetypal-grounding.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "E.24.PUB — Episteme Publication: Availability, Form and Carrier"
  - "E.24.PUB:5 — Archetypal Grounding"
line_start: 145931
line_end: 145978
dependencies:
  - "A.6.3"
  - "A.6.3.RT"
  - "A.6.3.RT.OE"
  - "A.6.REL"
  - "C.2.1"
  - "C.29"
  - "C.3.2"
  - "C.30.AD"
  - "E.10"
  - "E.17"
  - "E.17.0"
  - "E.21"
  - "E.24"
  - "E.24.CD"
  - "E.24.UK"
  - "E.8"
  - "E.9.DA"
  - "F.19"
  - "U.EpistemePublication"
  - "U.View"
keywords:
---

### E.24.PUB:5 - Archetypal Grounding

#### E.24.PUB:5.1 - Maintenance inspection card

A completed pump-inspection card states measured clearances and identified defects about Pump #37 under the maintenance reference scheme. Those organized claims constitute the card episteme E. The filled card supplies expression X; its reusable layout rules supply F. The PDF file is C under its selected file-object or snapshot identity.

One publication occurrence makes edition 4 of the card episteme available through X and C to the maintenance-planning team for planning the next repair.

A verified reading of the card can settle what clearance it specifies. To use that value for the installed pump, identify what was measured, under what conditions and with what uncertainty. Match the inspection record to the unit and configuration, then check for intervening changes such as wear or impeller replacement. Establish what bound, if any, the reading still supports at the time in question. A comparison of the pump with its impeller changes composition scale. Publication of the card remains a separate relation.

Changing the PDF filename changes neither E nor necessarily C. Correcting a measured clearance changes the claim content and therefore E; a later-edition claim also needs C.2.1:4.5 continuity.

Rearranging the page within the same rules leaves F intact. Changing a layout rule changes F. If this changes X and the availability conditions hold for the new X, the resulting publication is a different occurrence. Broader availability of E can continue. Making the same E available to a supplier for quotation creates another exact publication because A or U changes.

#### E.24.PUB:5.2 - Architecture diagram

An architecture diagram can express claims about selected structures of one holon. Those claims can constitute an architecture-description episteme.

When that episteme conforms to an architectural viewpoint under E.17.0, the same individual is a `U.View`; direct authoring and A.6.3 construction are independent construction routes.

Reusable graphical conventions can supply F; the constructed diagram supplies X. Match the diagram elements to the subject and read each relevant link by the convention used to draw it. If the link denotes an exchange, check what the corresponding components can actually exchange when that matters (E.24.CD §4.2). C.29 additionally governs any mathematical inference or transfer. A screen or sheet can supply C.

The diagram does not become the architecture by being published. `C.30` governs the `ArchitectureOf@Context` claim and `A.22` governs selected `U.Structure` values. E.24.PUB lets the architect locate a publication defect without replacing the architectural question with a discussion of diagrams.

#### E.24.PUB:5.3 - Clinical procedure edition

A hospital procedure description is an episteme about how a procedure is performed. Treat it as a `U.MethodDescription` only when its EntityOfConcern is one independently admitted `U.Method` and its claims describe how that Method is carried out.

A wall poster expresses a selected edition for quick pre-procedure orientation; the laminated sheet is the carrier. A separate controlled publication makes the same edition available to clinicians for authoritative use during the procedure. The two publication occurrences differ in bounded use even if the words are identical.

Neither publication proves access, reliance, Method enactment, or clinical Work. If later clinical Work is independently claimed, use its direct Work pattern. Add the attribution pattern when the claim or receiving use needs precise assignment-bound attribution, as in §4.1. Keep the publication occurrence and every separately current access, reliance, assignment, Method, Work, or result claim distinct.

#### E.24.PUB:5.4 - FPF pattern host

An E.24 pattern host contains an expression X of an ontic-description episteme about `U.Ontic`; its layout follows a reusable form F. The repository file is C. The selected episteme participates in an exact publication occurrence while X and C make it available to the declared FPF audience for the stated use. Changing C alone leaves the episteme's claim content, subject and interpretation unchanged.

#### E.24.PUB:5.5 - Training availability and later choice work

One instruction edition is available to a training group for studying a method. That `EpistemePublicationRelation` occurrence establishes availability to the declared audience for that bounded use; it establishes neither that anyone read the instruction nor that adjustment, inspection, acceptance, or release work occurred. The same availability alone does not support an acceptance commission's choice about releasing one named lot.

If a commission decides on a release, establish the body’s authority and action under its applicable rule. A record of the joint decision can suffice even if individual votes are unknown. To claim personal assent, unanimity, independent judgements or a particular member’s choice, establish the corresponding contributions. For dated choice Work use A.13 and A.15.1 at the scale claimed.

For that choice Work, add F.6 only when the choice account or receiving use expressly consumes precise assignment-bound attribution through the obtaining A.13 assignment for the particular performer and Work; F.6 identifies neither assignment nor performer, and missing or failed F.6 alone leaves independently admitted choice Work intact.

Identify the resulting `ChoiceResult` separately under C.11. Keep both Work and result separate from the publication occurrence; the publication statement need not carry their identity, staffing, or omission rules.

When the later claim says that the published instruction was actually used, trace a step in the work to that edition, using the instructions actually consulted, a record of the choice or the performer’s account as the question requires. The same action might have followed an older edition. State the exact use under its direct relation, or under A.6.1 only when a declared operation application is current. If that reliance remains open, keep established findings such as availability or receipt and let the receiving pattern identify its own blocker. The `ChoiceResult` is neither the choice Work, the bounded-use declaration, nor a participant of the publication occurrence.

