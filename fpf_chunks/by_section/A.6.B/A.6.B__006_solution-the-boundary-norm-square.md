---
chunk_kind: "child"
pattern_id: "A.6.B"
pattern_title: "Boundary Norm Square (Laws / Admissibility / Deontics / Work‑Effects)"
section_id: "A.6.B:4"
section_title: "Solution — the Boundary Norm Square"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.B/A.6.B__006_solution-the-boundary-norm-square.md"
commit_sha: "23799eb0e8ff25ae71cddc2e0b5101f2f05235d8"
heading_path:
  - "A.6.B — Boundary Norm Square (Laws / Admissibility / Deontics / Work‑Effects)"
  - "A.6.B:4 — Solution — the Boundary Norm Square"
line_start: 16244
line_end: 16314
dependencies:
  - "A.10"
  - "A.2.3"
  - "A.2.8"
  - "A.2.8.PER"
  - "A.2.9"
  - "A.6"
  - "A.6.0"
  - "A.6.1"
  - "A.6.3"
  - "A.6.B"
  - "A.6.C"
  - "A.7"
  - "B.3"
  - "E.10"
  - "E.10.D2"
  - "E.17"
  - "E.17.0"
  - "E.8"
  - "U.Commitment"
  - "U.Mechanism"
  - "U.Signature"
  - "U.SpeechAct"
keywords:
  - "(MUST"
  - "(ii) claim that evidence carriers exist (that is E-)"
  - "(ii) encode runtime entry predicates (those are A-)"
  - "Keeps normative content"
  - "MAY"
  - "MUST NOT"
  - "SHALL"
  - "SHOULD"
  - "SHOULD NOT"
  - "The key words MUST"
  - "accountable norms and grants"
  - "actual exercise"
  - "an individual-duty D- claim MUST name its actual bearer and separately obtaining U.Commitment"
  - "and SHALL have their RFC 2119/8174 meanings only when capitalized as shown"
  - "and evaluated results distinct"
  - "as if it were an agent obligation"
  - "as if it were an agent obligation. (It is a gate predicate"
  - "as operators"
  - "atomic L/A/D/E claims"
  - "conflict claims"
  - "direct obtaining conditions"
  - "entry predicates"
  - "evaluated findings"
  - "evaluation"
  - "individual institution"
  - "laws"
  - "not a duty.)"
  - "observable effects and evidence"
  - "or (iii) assert evidence existence or measurement outcomes (those are E-*)"
  - "or (iii) assign responsibility or enforcement (that is D-*)"
  - "or MAY) as operators inside the law or definition itself"
  - "or observation that settles it and any evidence used for reliance"
  - "responsibility"
  - "then establish the E result under its own predicate"
  - "they report adjudicable results rather than obligations"
  - "”) used as operators inside L- or A- predicates (should be D- that references L-/A-)"
---

### A.6.B:4 - Solution — the Boundary Norm Square

#### A.6.B:4.1 - Four claim jobs and their grounds

The **Boundary Norm Square** distinguishes four jobs in a boundary account. A definition can remain fixed while a gate changes; a duty can obtain while its bearer fails to perform it. An earlier observation may still be valid evidence when a changed admission condition leads to refusal. Establish the observation’s fitness for the new check, then apply that condition to decide admission. Keeping those claims distinct makes their dependencies available for a change or audit decision.

Classify what the sentence asserts, then establish its grounds. For example, a declared entry predicate belongs in A and the result of applying it to one request belongs in E. A claim that a grant currently permits an action belongs in D; the instituting act, an evaluation of that grant and an actual exercise of it have their own E claims. The predicate definition and the individual claims remain description content, with different subjects and adjudication conditions.

#### A.6.B:4.2 — The square

| Quadrant | Job of the claim | What settles it |
| --- | --- | --- |
| **L — Laws & Definitions** | Defines vocabulary, a semantic constraint, invariant or typing rule. | The declared definition or assumptions and the corresponding inspection, proof, type validation or model reasoning. |
| **A — Admissibility & Gates** | Declares the condition for a named action or application to be admitted. | The admission rule and its input meanings. A particular satisfaction or admission-decision result is a separate E claim. |
| **D — Deontics & Commitments** | States generic normative content or a claim about an individual duty or right. | The normative source for generic content; the subject pattern's constitutive conditions and actual basis for an individual relation. |
| **E — Work‑Effects & Evidence** | Reports an occurrence, evaluated finding, observed condition or evidence support. | The actual facts and subject-specific conditions for that claim, with evidence support when the receiving use requires it. |

**Clarification (classify the claim by its job, not by its subject pattern).**

* Classify the atomic claim by what its sentence states and by the conditions that let a reader decide it.
* The pattern governing the referenced object supplies its predicate and obtaining conditions; it does not choose the claim's quadrant.
* When permission wording is present, use the single permission-word branch in §4.5. It separates the possible jobs of that wording without inventing a common “permission result” kind.

**Normative rule (single quadrant).** Each **atomic** boundary claim **MUST** be assigned exactly one job under L/A/D/E. Recover an unresolved meaning before assigning it. A condition or reference within one coherent claim does not by itself add another asserted claim.

**Normative rule (mixed claims).** A conforming boundary text **SHALL** separate independently asserted claims with different jobs. For example, a duty to enforce an entry rule and a report of one enforcement result have separate D and E claims referring to the A rule. Preserve the logical connection when splitting the wording. When one duty can be fulfilled in any of several ways, keep those alternatives within the duty. Making each way mandatory would change the claim.

#### A.6.B:4.3 — Canonical placements in the Signature Stack

The quadrants have canonical placements in the boundary stack:

* **L → Signature layer:** `U.Signature.Laws` (and mechanism‑local semantic laws if present).
* **A → Admission layer:** keep the condition in its governing rule's canonical source. Mechanism applications use `U.Mechanism.AdmissibilityConditions`; A.21 gates use the applicable profile rule.
* **D → Deontics & Commitments layer:** atomic claims about a generic prescription or about one separately obtaining individual duty, recommendation-as-duty, prohibition, or commitment. When permission wording is live, §4.5 decides whether its claim also belongs here.
* **E → Work-Effects & Evidence layer:** truth-conditional claims whose satisfaction requires actual work, evaluation, observation, or produced carriers.

A publication face **MUST NOT** introduce new semantic claims outside this L/A/D/E-classified claim set. **E.17 (MVPK)** enforces this rule for publication faces and their selected profiles.

#### A.6.B:4.4 - Develop a boundary explanation for its receiving use

Start with the boundary passage, its available sources and the reader's question. The square helps recover what each claim contributes and what would settle it. The explanation connects the claims needed for the reader to interpret, use or change that boundary.

**1. Recover the question and the claims already made.** Establish which understanding or decision the text must support. Interpreting a metric, deciding whether a request may enter and determining whether a duty was fulfilled need different answers. Recover the draft's asserted content, modality and scope. If a word such as *guarantees* leaves the intended assertion open, use A.6.C:4.3 with the author or source to resolve that meaning. Keep a consequential unresolved meaning explicit until its source is available.

**2. Establish the grounds of the answer.** Split independently asserted jobs and classify them through §§4.1–4.3. Use §4.5 for permission wording and §8.4.1 for help with the rewrite. Recover the definition for a meaning claim, the declared predicate for an entry condition, the normative or constitutive basis for a duty or right, and the facts for an occurrence or finding. Preserve the source's conditions and qualifications. A missing ground requires a targeted return to the source or the responsible practice. If the work calls for a new rule or commitment, develop and establish it through its governing practice before treating it as current boundary content.

**3. Select the claims and detail on which the reader's answer depends.** Work backward from that answer. A reported measurement needs its quantity, population, conditions and interpretation; judging fulfilment of a commitment additionally needs that commitment and its comparison rule. Follow such dependencies until the remaining premises are supplied by the text or by references the intended reader can obtain and understand. Use §6 for their relations. Include a detail when changing it could change the answer, when it explains why a step follows, or when the reader needs it to perform the stated use. A complete four-quadrant account is warranted when the question crosses all four jobs. Keep other valid claims in their canonical sources for their own uses.

**4. Compose the explanation around that reasoning.** State the answer in the reader's working terms, connect its supporting claims, and make the conditions that limit its use recoverable. Place a definition beside the claim that needs it and an observation beside the inference it supports. IDs or canonical locations preserve material dependencies under §6.1; the accompanying explanation supplies their meaning for this reader. Use a Claim Register or separate Tech and Plain forms when the reuse or publication conditions call for them. Selection and recomposition preserve the source claims; a new semantic constraint first needs its own canonical claim.

**For a duty, compare what counts as fulfilment.** Hold the bearer, conditions and time fixed. Could the bearer fulfil the duty as stated in the source yet fall short of what the explanation requires? Could the explanation count something the source rules out? In either case restore the missing possibility or restriction. Where the parties can choose, check who chooses and by when (A.2.3 §4.1.1). Then ask whether every way of fulfilling the duty would give the recipient what they need (A.6.C §4.3.1).

**5. Return the text to the reader's work.** Follow the intended interpretation or decision using the explanation. Identify any consequential premise the reader would have to invent, obtain that premise or state the precise unresolved question, and revise the affected connection. Consider a relevant change of condition: show which claim must be reconsidered and which grounds remain usable. Stop when the text supports the assigned understanding or decision with its limits. A later question can require a different selection from the same canonical claims.

The cases in §8.4 show these authoring choices. Their claims about latency, coaxiality and project entry are the material being explained; the reusable operation is selecting and connecting that material for a reader's question.

#### A.6.B:4.5 - What does “approved” allow?

**Permission-word branch.** Recover the question behind “may”, “approved” or “authorized”. Split independent claims. Select one row for each by what it asserts. The `A6-AW-*` labels identify these choices in A.6. Record what would settle that claim before relying on it.

| Branch | Ask this plain question | Square result | Subject pattern and what closes the row |
|---|---|---|---|
| **Grant or norm** `A6-AW-NORM-GRANT` | What does the rule require or permit? Who is bound or entitled? | **D** | For a prescription cite the rule. For an individual duty establish the bearer and commitment (A.2.8). For a right use A.2.8.PER. Cite the standing rule and qualifying facts, or the grant and every contribution required to institute it (A.2.9). Check beneficiary, action, scope, time and continued effect. Apply joint terms to the parties acting together. |
| **Gate predicate or result** `A6-AW-GATE` | What permits entry? What did the gate decide? | **A** for the predicate, **E** for an actual result | For the A.21 `GateDecisionResult` name the action, profile application, scope, time, `decisionValue`, consequence and recheck condition. Account for every required check and its `GateCheckApplicationResult` or absence. Apply the profile. A decisive block may settle the decision despite another missing result. An input permission or conflict remains a separate claim. |
| **Actual exercise** `A6-AW-EXERCISE` | Did the beneficiary act under the right? | **E** | Identify the dated Work (A.15.1). Match contributions to the terms of the right, including any required assignment or representation. For a grant, `PermissionExerciseRelation@Context` in A.2.8.PER §4.5 connects the Work to that exact grant. A failed match rules out that exercise. |
| **Weak evaluation or non-violation** `A6-AW-WEAK` | Did the check establish absence of a prohibition or violation? | **E** | Apply A.2.8.PER §4.3 to the proposed action or actual Work. Name the frame, scope and window. Identify separate evaluation Work if claimed or required for use. A search too narrow for the claim leaves it `unresolved`. |
| **Conflict** `A6-AW-CONFLICT` | Which norm governs where their effects conflict? | **E** for the finding | State where the rules overlap, what conflicts and which rule or authorized decisions settle the use. For a grant use `PermissionNormConflictFinding@Context` (A.2.8.PER §4.6). Establish all required decisions and authority. An unresolved conflict blocks reliance. A settled one can bar the action. |
| **Source or display only** `A6-AW-SOURCE` | Does the sentence only say that a permit, badge, registry entry, message, or carrier exists, displays, or evidences something? | **E** for an observed carrier/evidence claim; **L** for its definition | Use §5.4's evidence-use route and the applicable publication or carrier pattern for the relation being claimed. Visibility or publication alone establishes no grant, exercise, finding or resolution. |

For a decision to act, check all necessary rights and every relevant restriction under A.2.8.PER. Use A.21 for any separate admission decision. A displayed approval can help locate the grounds. Establish what it changes under the governing rule.

