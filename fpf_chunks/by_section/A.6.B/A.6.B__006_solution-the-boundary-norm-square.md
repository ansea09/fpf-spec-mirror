---
chunk_kind: "child"
pattern_id: "A.6.B"
pattern_title: "Boundary Norm Square (Laws / Admissibility / Deontics / Work‑Effects)"
section_id: "A.6.B:4"
section_title: "Solution — the Boundary Norm Square"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.B/A.6.B__006_solution-the-boundary-norm-square.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "A.6.B — Boundary Norm Square (Laws / Admissibility / Deontics / Work‑Effects)"
  - "A.6.B:4 — Solution — the Boundary Norm Square"
line_start: 17269
line_end: 17347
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
  - "establish the separate relation under §5.3"
  - "evaluated findings"
  - "finding"
  - "individual institution"
  - "laws"
  - "not a duty.)"
  - "observable effects and evidence"
  - "observed condition or support relation it reports"
  - "or (iii) assert evidence existence or measurement outcomes (those are E-*)"
  - "or (iii) impose a duty to enforce the gate (that is D-*). For responsibility"
  - "or MAY) as operators inside the law or definition itself"
  - "responsibility"
  - "then establish the E result under its own predicate"
  - "they report adjudicable results rather than obligations"
  - "what establishes it and any evidence used for reliance"
  - "”) used as operators inside L- or A- predicates (should be D- that references L-/A-)"
---

### A.6.B:4 - Solution — the Boundary Norm Square

#### A.6.B:4.1 - Four claim jobs and their grounds

The **Boundary Norm Square** distinguishes four jobs in a boundary account. A definition can remain fixed while a gate changes. A duty can obtain while its bearer fails to perform it. An earlier observation may still be valid evidence when a changed admission condition leads to refusal. Establish the observation’s fitness for the new check, then apply that condition to decide admission. Keeping those claims distinct makes their dependencies available for a change or audit decision.

Classify each assertion by what would settle it. Vary the facts of performance while holding the definition, the admission rule and the terms in force fixed. Which assertion could change? Next keep the facts fixed and change one of those grounds. A finding can depend on a rule while still reporting the result of applying it. Identify the subject and basis of each assertion in the description. [Follow the same grant from its institution to a later entry decision](https://fpf.tools/A.6.B:8.4.5.4).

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

**Normative rule (mixed claims).** A conforming boundary text **SHALL** separate independently asserted claims with different jobs. Preserve the logical connection when splitting the wording. When one duty can be fulfilled in any of several ways, keep those alternatives within the duty. Making each way mandatory would change the claim. Keep the conditions on combining the alternatives and the right to choose among them. [Separate what the rule requires from what the handler did](https://fpf.tools/A.6.B:8.2).

#### A.6.B:4.3 — Canonical placements in the Signature Stack

The quadrants have canonical placements in the boundary stack:

* **L → Signature layer:** `U.Signature.Laws` (and mechanism‑local semantic laws if present).
* **A → Admission layer:** keep the condition in its governing rule's canonical source. Mechanism applications use `U.Mechanism.AdmissibilityConditions`; A.21 gates use the applicable profile rule.
* **D → Deontics & Commitments layer:** atomic claims about a generic prescription or about one separately obtaining individual duty, recommendation-as-duty, prohibition, or commitment. When permission wording is live, §4.5 decides whether its claim also belongs here.
* **E → Work-Effects & Evidence layer:** reports of occurrences, findings, observed conditions or evidence support (§5.4).

A publication face **MUST NOT** introduce new semantic claims outside this L/A/D/E-classified claim set. **E.17 (MVPK)** enforces this rule for publication faces and their selected profiles.

#### A.6.B:4.4 - Develop a boundary explanation for its receiving use

Start with the boundary passage, its available sources and the reader's question. The square helps recover what each claim contributes and what would settle it. The explanation connects the claims needed for the reader to interpret, use or change that boundary.

**1. Recover the question and the claims already made.** What would the reader need to interpret, decide or establish? Recover the draft’s asserted content, modality and scope. Where two readings would call for different grounds, [recover the intended claim](https://fpf.tools/A.6.C:4.3) from the author or source. State what remains open if the difference matters and the source cannot yet settle it. [Which claims does the reader need for a dated result?](https://fpf.tools/A.6.B:8.4.3.2)

**2. Establish the grounds of the answer.** Split independently asserted jobs and classify them through §§4.1–4.3. Use §4.5 for permission wording and §8.4.1 for help with the rewrite. Recover the definition for a meaning claim, the declared predicate for an entry condition, the normative or constitutive basis for a duty or right, and the facts for an occurrence or finding. Preserve the source's conditions and qualifications. A missing ground requires a targeted return to the source or the responsible practice. If the work calls for a new rule or commitment, develop and establish it through its governing practice before treating it as current boundary content.

When [designing behavior at a boundary](https://fpf.tools/SYSE.2:4.0), express the intended use as a test. Keep the hypothesis that the test captures that use open to challenge. Classify what is actually asserted. What counts as satisfying the test is a definition (L). If the outcome governs entry, identify the rule for that decision (A). Who, if anyone, owes the performance or the test (D)? What happened under the test conditions, and on what evidence (E)? Changing the proposed test leaves an earlier undertaking in force unless its own terms or an effective change provide otherwise. [Which population does a latency figure describe?](https://fpf.tools/A.6.B:8.4.3.2)

**3. Select the claims and detail on which the reader's answer depends.** For an open question, work through what the reader would do, calculate or have to establish. Use any applicable rule. For a proposed boundary, trace how the recipient would use the result and what could still go wrong even if the proposal worked as described. For an inquiry into past events, start with the available observations (§5.4). For each term in the rule or calculation, trace where its value or meaning would come from. Work back from a proposed answer in the same way. For a reported measurement recover the quantity, population, conditions and interpretation. Compare the observations with the population at issue [before any selection](https://fpf.tools/A.6:4.1.1). Could an omission change the answer? Which rules governed the decision at the time? To judge fulfilment, recover the commitment and the rule for comparing what was done with what was owed. Follow such dependencies until the remaining premises are supplied by the text or by references the intended reader can obtain and understand. Use §6 for their relations. Include a detail when changing it could change the answer, when it explains why a step follows, or when the reader needs it to perform the stated use. A complete four-quadrant account is warranted when the question crosses all four jobs. Keep other valid claims in their canonical sources for their own uses.

**4. Compose the explanation around that reasoning.** State the answer in the reader's working terms, connect its supporting claims, and make the conditions that limit its use recoverable. Place a definition beside the claim that needs it and an observation beside the inference it supports. IDs or canonical locations preserve material dependencies under §6.1; the accompanying explanation supplies their meaning for this reader. Use a Claim Register or separate Tech and Plain forms when the reuse or publication conditions call for them. Selection and recomposition preserve the source claims; a new semantic constraint first needs its own canonical claim.

**For a duty, compare what counts as fulfilment.** Hold the bearer, conditions and time fixed. Could the bearer fulfil the duty as stated in the source yet fall short of what the explanation requires? Could the explanation count something the source rules out? Check in both directions for whole combinations of actions. At each choice compare who can still choose what, by when and on what information ([A.2.3 §4.1.1](https://fpf.tools/A.2.3:4.1.1)). The same final outcomes can be possible with the choice in different hands. Restore any lost option or restriction. [Try changing who chooses the record](https://fpf.tools/A.6.B:8.2).

**Would fulfilment suffice?** Suppose all parties do what they owe. For a guarantee, first show how the parties can meet the terms together across all covered cases. At each commitment, the choice has to work for every case the party making it could still face on the information then available (§4.5). For each combination of reports the recipient might receive, include their other timely evidence. Could two situations still fit that would require different answers? For a choice of action apply §4.5. A failure here can reveal a missing term even when everyone complied ([A.6.C §4.3.1](https://fpf.tools/A.6.C:4.3.1)). If we need to [restrict the reporting options](https://fpf.tools/A.6.RO:4.5), who can [make the new terms effective](https://fpf.tools/A.6.RO:4.6)? Distinguish a proposed restriction from a duty already in force.

**5. Return the text to the reader's work.** Follow the intended interpretation or decision using the explanation. Identify any consequential premise the reader would have to invent, obtain that premise or state the precise unresolved question, and revise the affected connection. Consider a relevant change of condition: show which claim must be reconsidered and which grounds remain usable. Stop when the text supports the assigned understanding or decision with its limits. A later question can require a different selection from the same canonical claims.

[§8.4](https://fpf.tools/A.6.B:8.4) shows how changing the reader’s question changes which claims to connect.

#### A.6.B:4.5 - What does “approved” allow?

**Permission-word branch.** Recover the question behind “may”, “approved” or “authorized”. Split independent claims. Select one row for each by what it asserts. The `A6-AW-*` labels identify these choices in A.6. Record what would settle that claim before relying on it.

| Branch | Ask this plain question | Square result | Subject pattern and what closes the row |
|---|---|---|---|
| **Grant or norm** `A6-AW-NORM-GRANT` | What does the rule require or permit? Who is bound or entitled? | **D** | For a prescription cite the rule. For an individual duty establish the bearer and commitment (A.2.8). For a right use A.2.8.PER. Cite the standing rule and qualifying facts, or the grant and every contribution required to institute it (A.2.9). Check beneficiary, action, scope, time and continued effect. Apply joint terms to the parties acting together. |
| **Gate predicate or result** `A6-AW-GATE` | What permits entry? What did the gate decide? | **A** for the predicate, **E** for an actual result | For the A.21 `GateDecisionResult` name the action, profile application, scope, time, `decisionValue`, consequence and recheck condition. Account for every required check and its `GateCheckApplicationResult` or absence. Apply the profile. A decisive block may settle the decision despite another missing result. An input permission or conflict remains a separate claim. |
| **Actual exercise** `A6-AW-EXERCISE` | Did the beneficiary act under the right? | **E** | Identify the dated Work (A.15.1). Match contributions to the terms of the right, including any required assignment or representation. For a grant, `PermissionExerciseRelation@Context` in A.2.8.PER §4.5 connects the Work to that exact grant. A known mismatch rules out that exercise. If the record is missing, look for evidence of the act and its circumstances in other records or the accounts of participants. If an assignment matters, check which one covered the act and which one the performer acted under. Leave exercise open where both answers still fit. |
| **Weak evaluation or non-violation** `A6-AW-WEAK` | Did the check establish absence of a prohibition or violation? | **E** | Apply A.2.8.PER §4.3 to the proposed action or actual Work. Name the frame, scope and window. Identify separate evaluation Work if claimed or required for use. A search too narrow for the claim leaves it `unresolved`. |
| **Conflict** `A6-AW-CONFLICT` | Which norm governs where their effects conflict? | **E** for the finding | State where the rules overlap, what conflicts and which rule or authorized decisions settle the use. For a grant use `PermissionNormConflictFinding@Context` (A.2.8.PER §4.6). Establish all required decisions and authority. An unresolved conflict blocks reliance. A settled one can bar the action. |
| **Source or display only** `A6-AW-SOURCE` | Does the sentence only say that a permit, badge, registry entry, message, or carrier exists, displays, or evidences something? | **E** for an observed carrier/evidence claim; **L** for its definition | Use §5.4's evidence-use route and the applicable publication or carrier pattern for the relation being claimed. Visibility or publication alone establishes no grant, exercise, finding or resolution. |

For a decision to act, check all necessary rights and every relevant restriction under A.2.8.PER. Use A.21 for any separate admission decision. Determine whether the communication reports a decision or helps institute a right, or does both. In the latter two cases establish what takes effect, for whom and when, under the grant row above. Count only rights effective for the intended action.

**Does the successor need more than the decision?** Hold fixed the decision as reported and everything else the successor can tell in time. Check that at least one situation fits. If none does, resolve the conflict in the grounds. Vary what the evidence leaves open, including who holds which right and when. If no action has been proposed, start from what the successor must deliver, maintain or prevent. For each occasion when it matters, look for an operation that could meet that need. Work back to its prerequisites and deadlines (A.3.1 §4.1). In each situation keep the actions that meet the need, are available to that successor and satisfy the applicable terms. Where even full information would leave no permitted action, return to the assignment or the grant.

For one immediate choice, take the actions common to all the remaining situations. Any such action works throughout. Every other action fails in at least one situation the successor cannot rule out. If each situation allows action but none works throughout, [work out what the sender can tell the successor](https://fpf.tools/A.6.3:4.1). Check again after any change to the rights themselves. When later decisions depend on the first one, retain a first action only with a way to continue on what each participant can then tell. [What does a refusal still leave open?](https://fpf.tools/A.6.B:8.4.5.4)

