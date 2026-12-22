---
chunk_kind: "child"
pattern_id: "A.6.C"
pattern_title: "Contract Unpacking for Boundaries"
section_id: "A.6.C:7"
section_title: "Conformance Checklist"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.C/A.6.C__008_conformance-checklist.md"
commit_sha: "4f2ece17f0a03994781037126715cf2840540941"
heading_path:
  - "A.6.C — Contract Unpacking for Boundaries"
  - "A.6.C:7 — Conformance Checklist"
line_start: 17422
line_end: 17462
dependencies:
  - "A.10"
  - "A.15.1"
  - "A.2.3"
  - "A.2.8"
  - "A.2.8.PER"
  - "A.2.9"
  - "A.6"
  - "A.6.B"
  - "A.6.C"
  - "A.6.P"
  - "A.7"
  - "B.3"
  - "E.10"
  - "E.17"
  - "F.12"
  - "F.18"
  - "U.Commitment"
  - "U.PromiseContent"
  - "U.SpeechAct"
  - "U.Work"
keywords:
  - "A.6.B separately classifies the claim"
  - "MVPK no-new-semantics"
  - "OPTIONAL or authority-looking wording is ambiguous"
  - "atomic L/A/D/E rows"
  - "commitment or grant"
  - "dated Work"
  - "description and publication"
  - "four-question contract lens"
  - "gate"
  - "marking it informative does not settle the claim"
  - "obtaining versus representation"
  - "promise content"
  - "recommendation-as-duty or prohibition enters D. When MAY"
  - "retain it as bounded source wording with that uncertainty"
  - "separate result and evidence"
  - "speech-act Work"
  - "the visible keyword alone does not establish its object or whether an individual relation obtains"
  - "use the A6-AW-* choices in A.6.B §4.5. If its object or meaning remains unresolved"
---

### A.6.C:7 — Conformance Checklist

A boundary description conforms to A.6.C iff it satisfies all items below:

1. **CC‑A.6.C‑1 (Four questions, atomic answers).**
   When contract-like wording leaves a consequential ambiguity, the text **SHALL** answer only the applicable four-question branches with atomic claims. Each asserted object and its subject predicate **SHALL** remain separately recoverable. Classify each claim through A.6.B and identify the defining pattern when its rules govern that claim. Where a conclusion about an order depends on several undertakings or acts, the account states which connection the governing terms require and the grounds for applying it, or identifies the connection that remains open.

2. **CC‑A.6.C‑2 (No agency to epistemes).**
   When attributing a dated act, the text **MUST** establish the performer at the scale claimed. A question about whether an eligible act occurred can be settled while the individual actor remains unknown. Establish the designated actor when the governing rule or commission requires one. For an individual commitment it **MUST** identify the actual bearer and the basis that puts the commitment in force. An API label, description, publication carrier, kind or assignment alone establishes neither participation nor the undertaking. Ordinary metonymy may remain when its participant and relation are locally recoverable.

   A generic prescription **SHALL** name its normative source and applicable content without inventing an individual bearer.

   An individual duty or commitment **SHALL** name its actual bearer and separately obtaining `U.Commitment`; an assignment may appear only as an instituting rule's applicability ground.

3. **CC‑A.6.C‑3 (Classify contract-language statements via A.6.B).**
   When contract-language leaves a consequential ambiguity, its unpacked statements **SHALL** be atomic L/A/D/E claims. In that unpacking, permission-looking wording **SHALL** select one `A6-AW-*` row in A.6.B §4.5; A.2.8.PER membership alone **MUST NOT** set the quadrant.

4. **CC‑A.6.C‑4 (Promise content ≠ Work discipline).**
   A statement about one dated Work **SHALL** name the A.15.1 occurrence. A result, production, change, delivery/transfer, evidence or acceptance statement **SHALL** use its own direct object and shall not be inferred merely from Work. Promise-content language remains about `U.PromiseContent`.
   When *service* or access-like wording occurs in a relied-on boundary claim, recommendation, decision, gate, assurance, publication, or reuse and hides the concrete subject, participant, predicate, kind, permission, Work occurrence, or next subject question, the text **SHALL** recover that hidden choice through E.10 **L-SERV** and **A.6.P:4.11a**, then state the assertion under the recovered predicate with its pattern locator. Quoted, historical, illustrative, and harmless ordinary wording remains outside this recovery rule; an actual `U.PromiseContent` referent still uses the head phrase **promise content**, not bare *service*.

5. **CC‑A.6.C‑5 (Evidence hook for operational guarantees).**
   When a “guarantee” expresses an operational claim, the text **SHALL** state the **E** claim’s predicate, object, relevant scope or window, and what establishes it or remains missing. Name Work, evaluation or observation when the claim depends on it. If required grounds are missing, retain the claim as unresolved; report a negative result only when the grounds establish it.

   For evidence use, the text **SHALL** keep the grounds required by receiving reliance recoverable under §4.1, question 4; use A.10 when a replayable account is needed and identify carriers or observation conditions when they affect the claim or use.

6. **CC‑A.6.C‑6 (No second contracts via faces).**
   MVPK faces **MUST NOT** add new boundary claims; they publish only the existing canonical L/A/D/E claims under E.17. Informative commentary may explain those claims without adding boundary semantics. An asserted `U.View` separately requires E.17.0 conformance.

7. **CC‑A.6.C‑7 (RFC‑keyword discipline inside faces).**
   Each MVPK face sentence containing a BCP-14 keyword **MUST** cite its classified claim ID or canonical location, direct object, and selected `A6-AW-*` row when permission-looking. A norm or grant claim cites D. A projection of an entry condition cites its A claim. A projection of an actual gate decision, exercise or evaluated finding cites its E claim.

8. **CC‑A.6.C‑8 (Obtaining is not representation).**
   A `Publish` or `Approve` utterance, a document, carrier, or record does not by itself institute or prove a `U.Commitment` or `GrantedPermissionRelation@Context`. The obtaining predicate and cited context policy decide whether the relation obtains.

   A Claim Register row may assert or support reliance on it only when the row names the occurrence, predicate, `SubjectPatternLocator`, participants, scope/window, and current evidence required by that use.

   For a commitment or grant, cite every instituting contribution required by the applicable policy. For a direct entitlement, cite the governing rule and qualifying facts (§4.1). The row alone creates no right or duty.

   When the grant occurrence is the row's direct object, `directObjectDesignation` **SHALL** be a `U.RelationRef` constrained to `GrantedPermissionRelation@Context`; an entity reference, `ClaimAddress`, display label, or arbitrary identifier cannot fill that branch.

