---
chunk_kind: "child"
pattern_id: "E.17"
pattern_title: "Multi‑View Publication Kit"
section_id: "E.17:intro"
section_title: "Intro"
source_path: "FPF-Spec.md"
output_path: "by_section/E.17/E.17__001_intro.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "E.17 — Multi‑View Publication Kit"
  - "E.17:intro — Intro"
line_start: 135087
line_end: 135131
dependencies:
  - "A.10"
  - "A.15.4"
  - "A.20"
  - "A.21"
  - "A.22"
  - "A.6.2"
  - "A.6.3"
  - "A.6.3.RT"
  - "A.6.3.RT.OE"
  - "A.6.4"
  - "A.6.9"
  - "A.7"
  - "B.3"
  - "C.2.1"
  - "C.2.P"
  - "C.29"
  - "E.10"
  - "E.10.D2"
  - "E.17.0"
  - "E.17.1"
  - "E.17.2"
  - "E.17.AUD"
  - "E.17.EFP"
  - "E.17.ID.CR"
  - "E.24.PUB"
  - "E.8"
  - "F.9"
  - "F.9.1"
  - "U.View"
keywords:
---

## E.17 - Multi‑View Publication Kit
> **Status:** Stable
> **Type:** Part E publication pattern
> **Normativity:** Normative unless marked informative

**At a glance.** Use `E.17` when you need to publish one already accepted engineering account in one or more readable faces for different readers without changing its claims.

**Use this when.** The source account is already accepted for the present work, but a reader needs a plain explanation, technical card, interoperability card, or evidence-facing lane. The publication task is to expose the same account for that reader, not to create a new engineering claim or establish performed Work, gate passage, or assurance by presentation.

**What goes wrong if missed.** A readable face can silently add, widen, or hide claims. Authors can also make a four-face kit, a newly authored viewpoint or bundle, and an assurance dossier prerequisites for every publication even when one small face would answer the reader's question.

**What this buys.** Each reader with a current need gets a usable account, the source remains recoverable, omitted detail and bounded use stay visible, and stronger identity or assurance apparatus is added only for a downstream use that needs it.

**First action.** Point to the current source account and the engineering object or relation it describes, name the reader and what that reader must be able to understand or do, and choose only the face or faces needed for that use. Resolve an existing viewpoint when one already fits; do not author a new viewpoint or bundle merely to start publication.

**First output.** A publication for the named uses, in one or more forms, that identifies the source, intended reader/use, what it preserves or omits, and how to return to the source. No ClaimGraph, formal profile, viewpoint bundle, evidence package, or four-face completion is required for this ordinary result.

**Working publication move.** Try one expression of the current source for the intended uses. Split where a shared expression would hide a condition, demand too much work or fail at the point of use. Copy or conservatively arrange only source-backed claims. Try the work each reader is meant to do using the face and the sources available in time. For a choice, test what the reader can distinguish before acting (§5.6). If the source supplies only part of the commissioned answer, identify the supported contribution and look for the missing grounds in the available records. If a further judgement is needed, make it when entrusted and equipped to do so. Otherwise seek it from whoever can bring the necessary grounds and authority to bear. Distinguish any such judgement from the source account. Publish that contribution on its own when a permitted partial delivery serves the reader. For a commission on the complete set, identify any missing grounds and withhold the claim of completeness until every required contribution is supported. If a face will carry safety, release, evidence, cross-context, or other consequential reliance, strengthen only that face with the relations and records that the reliance needs.

**Ordinary formality rule.** A source pointer, reader/use line, readable face and visible omissions can suffice for ordinary publication. For source-finding, follow the pointer with the access and time the recipient has. For explanation, derive the answer from the claims and connections available there and on the face, allowing the stated preparation (§5.6). Add formal identities only when the use depends on them.

**When reliance changes the engineering move.** Identify the source edition. Resolve `publicationViewpointRef` for `U.View` membership or a formal operation depending on P. Establish E.17.0 conformance for membership. Identify the E.24.PUB publication occurrence, form, carrier, and bounded use when their identities matter. Cite the concrete evidence, gate, release, provenance, or assurance record that carries the downstream claim. These additions do not turn the face into that record.

**Stop condition.** Stop as soon as readers can carry out each intended use, including any joint work, from the faces and what they can consult in time (§5.6). Preserve the claims they need and a usable return to source. Do not create unused faces, fields, viewpoints, bundles, or assurance records for kit completeness.

| Publication case | Useful result | Overread to block |
| --- | --- | --- |
| A project lead needs a plain account and an integrator needs the corresponding typed details from one accepted interface account. | Try a plain account with accessible typed details. If the integrator needs a separate card, cite the source and mark omissions in both. | The two faces are treated as different engineering claims or as a mandatory four-face bundle. |
| A release or safety decision will rely on one face. | Strengthen that face with the source edition, any material viewpoint conformance, publication identity, and the separate gate, evidence, or assurance references. | The readable face or `AssuranceLane` is treated as the gate, evidence, assurance result, or release permission. |
| A card is labelled `PlainView`, `TechCard`, or carries `viewpointRef`. | Treat the label or reference as publication metadata until the E.17.0 conformance relation for the selected episteme obtains. | A face label, readable layout, or packaged reference is taken to establish `U.View` membership. |
| A skill pack or callable access service exposes a framework face or pattern card. | Use it for access, source-finding, and bounded orientation with edition and source return visible. | Protocol availability is treated as framework architecture, source evidence, permission, performed work, gate authority, or release authority. |
| A README, preface, front matter, or other publication carrier states scope, edition, intended use, or source pointers. | Use it for orientation, source-finding, and edition awareness. | Publication appearance is treated as truth, currentness proof, authorization, assurance, gate passage, or work readiness. |

**When a face carries another claim.** Use `E.17:5.1d` only when a publication-facing unit begins to carry a distinct work, evidence, gate, approval, status, explanation, comparison, or reduced-use claim. Ordinary publication of a source-backed face does not require that boundary map.

On the first screen, let readers recognise the use and reach what they need to begin it. Identify the current source, reader and use, selected forms, material omissions and return to source.

**Not this pattern when.** Use `A.15.1` for a performed-work claim, `A.10` for an evidence or provenance path, `B.3` for assurance or engineering justification, `A.20`/`A.21` for constraint or gate decisions, `A.7` when carrier, publication, and Work are conflated, and the relevant release or authority rule when that is the problem. E.17 only publishes the already accepted account and keeps those downstream claims separate.

> **Tech-name:** `MultiViewPublicationKit` (**MVPK**)

> **General publication-face form:** In E.17, `MVPK face` refers by default to the reusable publication-form rules F. A constructed face expression X follows those rules and supplies content. Name X when identifying what was rendered, compared or made available. The selected source episteme, any separately constructed receiving episteme, the bounded-use declaration, the publication occurrence and the carrier remain different objects. Name the one you mean. A face is not a U-kind and does not become a `U.View`, evidence, assurance, gate decision, work occurrence, authority, or release permission by its label or readability. Source-edition, viewpoint, scope, occurrence, form, carrier, pin, or downstream-record identities are stated when they change the receiving use.
> **USM binding (overview):** when publication-scope identity must travel, `U.PublicationScope` under A.2.6 carries that bound; an ordinary bounded-use line can precede that record. See §5.0.
> **Episteme-side view position.** MVPK can publish an already recognized `U.View`, or it can publish another selected episteme without claiming view membership. When `U.View` membership is material, E.17.0 tests that same episteme against the `U.Viewpoint` episteme resolved from `publicationViewpointRef`; `PublicationVPId` is the viewpoint episteme's designator, not the reference. A.6.3 construction, E.17.0 conformance, E.24.PUB publication occurrence/expression/form/carrier, and C.29 mathematical representation remain separate relations.

