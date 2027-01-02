---
chunk_kind: "child"
pattern_id: "E.17.EFP"
pattern_title: "ExplanationFaithfulnessProfile — explanation-use discipline over existing MVPK faces"
section_id: "E.17.EFP:intro"
section_title: "Intro"
source_path: "FPF-Spec.md"
output_path: "by_section/E.17.EFP/E.17.EFP__001_intro.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "E.17.EFP — ExplanationFaithfulnessProfile — explanation-use discipline over existing MVPK faces"
  - "E.17.EFP:intro — Intro"
line_start: 136965
line_end: 137039
dependencies:
  - "A.10"
  - "A.15"
  - "A.15.4"
  - "A.2.8"
  - "A.2.8.PER"
  - "A.2.9"
  - "A.20"
  - "A.21"
  - "A.6.3.CR"
  - "A.6.3.CSC"
  - "A.6.3.RT"
  - "A.6.4"
  - "A.6.B"
  - "A.7"
  - "B.3"
  - "B.5.2"
  - "C.2.8"
  - "C.28"
  - "E.10.D2"
  - "E.17"
  - "E.17.0"
  - "E.17.ID.CR"
  - "F.18"
  - "F.9"
keywords:
---

## E.17.EFP - ExplanationFaithfulnessProfile — explanation-use discipline over existing MVPK faces

> **Type:** Architectural (A)
> **Status:** Stable
> **Normativity:** Normative unless marked informative

**One-line summary.** `ExplanationFaithfulnessProfile` classifies the bounded explanation use of a publication expression or representation of one exact claim-bearing episteme. The profile neither identifies the episteme expressed by the text nor turns changed claims into another expression of the source.

**Explanation-facing text in plain terms.** Consider a text expression constructed under the rules of an existing MVPK face. It may express only the part of an exact source edition needed for a declared explanation use. Identify that edition by its ClaimGraph, exact EntityOfConcern and effective ReferenceScheme. Then test whether this expression recovers enough of that edition for the use under E.24.PUB.

Omitting other source content neither claims whole-source coverage nor by itself constitutes another episteme. A changed assertion, concern or effective scheme needs its own identity decision.

**First identify the episteme and test the expression (ontic first screen).** Recover the reader’s question from the request for an explanation. An editor may declare a narrower use that the expression can already serve. If so, establish what that use contributes to the requested explanation (C.39.QR:4.1). Identify the source and the claims and grounds the reader needs before assigning a class.

1. Recover the exact source edition's ClaimGraph, EntityOfConcern and effective ReferenceScheme under C.2.1. Equal displayed words alone do not establish this identity.
2. Test whether the text expresses enough of that edition for the declared use under E.24.PUB §4.2. Try the reader’s question with only the text and what the reader can reach. To find a missing premise, vary a condition on the source inference (§4.2.b). For a method, try the step before showing its solution (§4.4). For a mathematical explanation, follow the operation back to the original question (§12a). Preserve every qualification that changes the answer or its required grounds, keep the source return, and disclose use-relevant omissions. A partial expression may qualify. A missing required condition leaves source sufficiency unresolved or fails the test, even when each displayed sentence is individually true. Omission alone does not create a target episteme. Apply A.6.3.RT as well when a representation-change claim is current.
3. If the text asserts changed content or concerns another entity or effective scheme, identify the exact target under C.2.1 and the source-to-target relation claimed under A.6.3.CR, A.6.3.CSC, A.6.4 or another applicable pattern. Establish that relation independently before EFP classifies the target expression. The class creates neither participant nor relation.
4. A causal or counterfactual addition belongs to a separately identified target with the source relation and causal grounds required by its claim. Reuse an independently supported C.28 conclusion within its limits; use B.5.2 when a new explanatory hypothesis must be generated or compared. EFP may classify the resulting expression when that classification is still needed.

**Explanation-use relation in plain terms.** State which exact episteme the published text expresses, how that episteme relates to the named source when it is a different target, which explanation-use class applies, and what downstream claim or effect stays outside the profile. Name the exact E.24.PUB publication occurrence, pins, traces, or provenance only when they are material to the present use.

**Use this when.** Use EFP when a source-pinned, reconstructive, didactic, or speculative ambiguity changes how a published explanation expression may be reviewed or used—especially for generated, retrieval-facing, model-facing, derivative, or interactive explanation. Authorship alone does not trigger the profile.

**What goes wrong if missed.** A publication expression, a rewritten episteme, and a new hypothesis are all called a rendering of one source. Helpful wording then hides a changed claim-bearing object or an unsupported source relation.

**What this buys.** First identify the episteme, then classify the bounded explanation use. The reader can tell which episteme is being published, how a changed target was obtained, and which stronger use remains blocked.

**Use a simpler note when it suffices.** A locator with a warning may let a reader find the source. To explain, make the needed connection and its grounds accessible. Establish separate claims about rewriting, representation, coarsening, comparison, retargeting, hypotheses, evidence, work, assurance or gate passage under the applicable patterns.

**First output.** One compact explanation-use note naming the exact source or related target episteme, explanation class, source reference, bounded explanation-reader use, blocked downstream use, and reopen or boundary condition.

The note names a source-to-target relation when the text expresses a separately identified target, including a changed concern or effective scheme. MVPK face, pins, provenance, and other source fields are inherited by reference unless ambiguity or a load-bearing use makes them relevant.

**Lower-burden ordinary branch.** Derive the answer from the note and what it makes accessible in time, using the reader’s stated preparation (§4.2.b). If this works and the wording rules out the unsupported inference at issue, stop expanding the note. Check [§4.2.a](https://fpf.tools/E.17.EFP:4.2.a) separately for any required record of the source and reasoning. If a class distinction still affects what the reader can conclude or do, use the compact EFP result.

**Load-bearing use.** Open the fuller explanation review only when the rendering will guide work or reliance, be relied on externally, be disputed, cross contexts, affect the status of a participant covered by the decision, or be cited as evidence, approval, engineering justification, gate, or release reliance.

**Stop condition.** Finish when the expression and its accessible sources serve the promised use and readers can tell when to return to them. For a partial answer identify the remaining question.

**Bounded explanation-use examples.**

| Bounded explanation use | Source-finding check with no downstream claim or effect | Blocked explanation use |
| --- | --- | --- |
| A `SourcePinnedExplanation` or `SourceLinkedExplanationReconstruction` helps navigation, bounded restatement, or source inspection with pins and trace visible. | A didactic explanation helps onboarding or source-finding, while any operative claim returns to the exact source or target episteme and its obtaining source-to-target relation. An `A.10` evidence path opens only when the receiving use needs evidence. | Fluency alone is taken to establish assurance, approval, gate passage, release permission, or evidence of a claim or of work performed. Check any grounds the explanation actually supplies under the applicable rule (§4.5.c). |

**Neighboring patterns and project records.** `E.17.ID.CR` supplies the bounded-comparison discipline for a comparative review unit. `A.6.3.CR` and `A.6.3.RT` define same-entity rewrite and representation change. `A.6.3.CSC` defines the narrower-use result, blocked downstream use, and source-bearing reopen needed after deliberate coarsening. If the new explanation also changes the categories, identify what each account describes (`E.17` §5.1a). For the same EntityOfConcern, check which earlier claims survive the change of interpretation. Use `A.6.3.RT` to assess a change of representation. Use `A.6.4` when a claim about one subject is to support a conclusion about another.

`A.15` governs System-Role–Method–Work alignment. `A.15.1` independently admits dated Work. `A.15.4` repairs an appearance-based work or reliance use only while its prerequisite remains unclear. `B.3` supplies assurance and engineering-justification tests. `A.20` tests a named internal constraint for a stated case under that pattern's subject and applicability conditions. `A.21` governs a named gate decision under its applicable profile.

For permission-looking or policy-bearing prose, use `A.2.8.PER` for strong grants, exercises, weak non-prohibition/non-violation findings, and permission conflicts. Use `A.2.8` for obligation, recommendation-as-duty, and prohibition commitments. Use `A.2.9` for the communicative Work that institutes or revokes an effect.

**Common wrong escalations and boundary transfers.** Do not use this profile to hide new claims, bridge-comparison load, action-selection pressure, or gate-bearing guidance inside helpful prose. If the rendering is a bounded comparison, apply `E.17.ID.CR`. If it is only same-entity rewriting or representation shift, apply `A.6.3.CR` or `A.6.3.RT`. If a deliberately coarsened rendering's narrower bounded claim or effect, blocked downstream use, and source-bearing reopen are the problem, apply `A.6.3.CSC`. If it is already making world, work or reliance, assurance, or gate-bearing claims, leave `E.17.EFP` for the more exact downstream FPF pattern or project-side record.

**Generated-explanation repaired case.** Identify the exact source by its claims, concern and effective scheme, then test the generated text for the declared use. A sufficient partial expression may remain an expression of that source. Missing use-relevant content requires source return or repair, not automatic target creation. Changed assertions require an exact target and an independently obtaining source-to-target relation. An identity, sufficiency or relation gap leaves classification for that use open.

After identity and bounded sufficiency are settled, recover the source basis for each operative claim used beyond reader help. Use `A.10` when its evidence/provenance account is needed for the named reliance. An assurance, gate, work, permission, approval, or release claim also needs its applicable pattern and exact project record when required. Missing grounds keep the dependent use at reader help or source-finding.

**Common wrong first interpretation.** A fluent, confident, source-linked, or reliable-looking explanation is treated as evidence. First identify the exact episteme expressed by the text and any required source-to-target relation, then classify its publication expression for reader help or source-finding. Only an operative claim with an A.10 evidence path or another source relation that carries, supports, or exposes the source basis for the operative claim can carry downstream reliance.

If a generated explanation says "reliable" but no operative claim maps to a source relation, the E.17.EFP result is limited to source-finding or reader help. If someone nevertheless proposes relying on it downstream, the receiving `A.10`, `B.3`, `A.21`, or other relation named by value can return evidence-needed or no-bounded-current-use for that attempted reliance. It is not weak evidence by style, confidence, fluency, or citation-like wording.

**Generated-retelling survival.** Compression or omission may preserve a source edition's inspectable reader-help use, source-finding cue and quoted pins when the partial expression remains sufficient under the ontic first screen. State the limited use and material omissions. If the text strengthens or otherwise changes an assertion, or changes the concern or effective scheme, identify the target and establish its claimed source-to-target relation before classifying the target expression. Fluency and links establish neither identity nor sufficiency, evidence, assurance, permission, gate passage or work authority.

**Derivative text and adaptation source-link rule.** A fork, adaptation, abridged guide, translation, generated explanation, tutorial or access-format conversion first undergoes the same identity-and-bounded-sufficiency test. A sufficient partial expression may remain a source expression. Insufficient expression returns the exact missing source content or condition. A changed claim-bearing target requires its own identity and an obtaining direct relation. EFP then qualifies explanation use only if needed.

If the result will guide work or reliance, map each operative claim to its source basis. Use `A.10` when the evidence/provenance account must remain replayable for that reliance. Withhold reliance on unmapped claims. Keep independently supported uses.

**Published-expression and episteme identity over revision and regeneration.** Reidentify the source or target through ClaimGraph, exact EntityOfConcern and effective ReferenceScheme, then retest expression sufficiency for the declared use. A different selection of source content may remain another sufficient expression of the same edition. Equal words about another concern or under another effective scheme do not establish the same episteme. A changed target requires its direct source-to-target relation. Face, prompt, template, carrier or title alone settles none of these questions.

When use beyond ordinary reader help depends on how the text was produced, trace the particular output back through generation and editing. Check which version of the source reached each step and where its contribution can be traced in the result. If both a fresh extraction and a reused draft could explain the wording, look for the inputs and changes recorded for that run. Identify the generation or production relation and the source references it used only as far as the evidence allows. Neither relation changes episteme identity by itself. EFP records only the bounded explanation use of the resulting published expression.

**Pattern basis.** E.17 supplies face discipline; E.17.0 supplies viewpoint/view conformance only when `U.View` membership is material.
**Builds on.** `E.17.0 MultiViewDescribing`; `E.17` MVPK; `A.7`; `E.10.D2`; `A.6.B`; `F.9`; `F.18`.
**Coordinates with.** `ConservativeRetextualization`; `RepresentationTransition`; `E.17.ID.CR ComparativeReviewUnit`; `A.6.4`; `A.10`; `A.15`; `A.15.4`; `B.3`; `A.20`; `A.21`; `A.2.8`; `A.2.8.PER`; `A.2.9`.

