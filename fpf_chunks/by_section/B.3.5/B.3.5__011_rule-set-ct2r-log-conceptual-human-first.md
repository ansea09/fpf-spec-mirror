---
chunk_kind: "child"
pattern_id: "B.3.5"
pattern_title: "Assurance Grounding for Working-Model Relation Claims (CT2R-LOG)"
section_id: "B.3.5:9"
section_title: "Rule‑set — CT2R‑LOG (conceptual, human‑first)"
source_path: "FPF-Spec.md"
output_path: "by_section/B.3.5/B.3.5__011_rule-set-ct2r-log-conceptual-human-first.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "B.3.5 — Assurance Grounding for Working-Model Relation Claims (CT2R-LOG)"
  - "B.3.5:9 — Rule‑set — CT2R‑LOG (conceptual, human‑first)"
line_start: 51771
line_end: 51851
dependencies:
  - "B.3"
  - "C.13"
  - "E.14"
keywords:
---

### B.3.5:9 - Rule‑set — CT2R‑LOG (conceptual, human‑first)

**Intent (one line).** Publish readable Working-Model relation claims, resolve a useful alternative designation through an optional alias, and supply the grounds the reader needs. Add B.3.5 grounding and a validation mode for each assertion for which the profile is prescribed or chosen by someone entitled to decide (§4).

#### B.3.5:9.1 - Vocabulary and meanings in this pattern

* **Working-Model relation.** Use a public relation name (§5) or an ordinary sentence such as “this edition belongs to this product series.” Its defining pattern supplies the meaning in either form.

* **Assurance Layer.** Within the branch requirements, an author may combine these grounding contributions:

  * **Constructive** grounding: an inspectable account in one of the three C.13 forms (`Γ_m.sum | Γ_m.set | Γ_m.slice`). It names independently grounded participants, direct relation occurrences, the applicable construction rule, and identity or reidentification conditions. No formal notation is required, and the account does not create the relation it reports.
  * **Logical** grounding: a *reasoned* chain (think KD‑CAL style arguments) that shows why the relation follows from stated premises.
  * **Mapping** grounding: support for interpreting a relation designation or for a claimed correspondence between meanings. E.10/F.18 govern a same-meaning alias; F.9 governs a required correspondence between distinct local meanings.
    Combine these contributions where needed. A mapping helps interpret the claim. Keep the grounds for the assertion itself (§4).

* **Empirical Validation.** Observations and calibration results support claims about the relation under the applicable conditions. Assess their contribution under B.3.

* **Grounding vocabulary (`tv:`).**

  * `tv:AliasOf` — links a local relation designation to the accepted Tech designation of that same relation under :5.
  * `tv:groundedBy` links the assertion to the account required in §4. A construction trace is a C.2.1 episteme with its own edition and currentness.
    The `tv:` namespace is part of the Core conceptual lexicon; it is **notation‑agnostic** and **tool‑agnostic**.

* **`tv:validationMode`** declares which basis the author uses (§4). The meanings of the three modes hold across notations and execution environments.

#### B.3.5:9.2 - Normative rules (MUST/SHALL clauses for thinking‑and‑writing)

**S‑1 (Working-Model first).**
Authors **SHALL** state each covered relation claim in Working-Model form. Assurance accounts remain below that public layer. Electing this profile adds branch-specific trace and mode obligations; it is not a precondition for using the relation.

**S‑2 (Alias declaration).**
When an alternative relation designation helps readers and carries the same meaning, the author **SHOULD** declare its `tv:AliasOf` link to the accepted Tech designation under :5. State the local use and cite the defining passage so readers can recover the intended relation. A claim using a clear Tech designation needs no alias.

**S‑3 (Grounding by mode).**
For every relation instance or aggregation rule covered by an elected B.3.5 profile, the author **MUST** set `validationMode` and follow the corresponding grounding stance:

* **S‑3.a `postulate`.** For a branch that permits it, state the working scope, link `tv:groundedBy` to an admissible evidence object, and give the empirical cues that would challenge the claim. No construction trace is required by this mode.

* **S‑3.b `inferential`.** For a branch that permits it, link `tv:groundedBy` to a reasoned chain from admitted statements that a peer can follow.

* **S‑3.c `axiomatic`.** The author links the assertion to the current C.2.1 trace episteme required by its branch. A competent peer can recover the participants, direct relation occurrence, applicable rule, and identity or reidentification conditions. The account makes those facts inspectable.

* **S‑3.d Structural parthood.** A covered `ComponentOf`, `PortionOf`, or `AspectOf` assertion requires `validationMode=axiomatic` and the applicable current C.13 construction account; `postulate` is not available.

* **S‑3.e Collection belonging.** A covered belongs-to assertion uses the rule defined for that collection and requires `validationMode=axiomatic` and one current C.13 `set` trace. The trace reports already established belonging and collection identity. A logical argument or evidence object may support the inclusion decision separately, but neither substitutes for the elected set trace, turns belonging into parthood, or prohibits a separately grounded part claim.

**S-4 (Relation-kind sense-making).**
Apply S‑3.d and S‑3.e according to the relation asserted. For other permitted epistemic or constitutive links a construction account is optional. Use the applicable basis in S‑3.a–c.

**S‑5 (Order and time do not establish parthood).**
Execution order, parallelism or interval inclusion alone **SHALL NOT** establish a part-whole relation. State Method composition under B.1.5 and temporal facts under C.27.TA. Use C.27 to judge what those facts support; use B.1.4 when those recovered relations must be aggregated. Independently established A.15.1 Work-part relations and A.14 proper-phase relations for unchanged non-Work carriers remain admissible under their own rules.

**S‑6 (Unidirectional dependence).**
CT2R‑LOG may *consume* Compose‑CAL and KD‑CAL conceptually; it **SHALL NOT** redefine them. Present the readable Working-Model claim before its needed assurance account. Assurance notation and record structure **SHALL NOT** dictate the public relation vocabulary. If support defeats or narrows the claim, revise it under its defining pattern and make the change visible, as E.14-P.2 requires.

**S‑7 (Register discipline).**
When naming relations in an alias declaration, authors **SHOULD** use the accepted Tech designation and, where available and permitted by E.10, its Plain twin. Obey the minimal-generality and rewrite rules (LEX-BUNDLE). Keep the declared local meaning and use recoverable when comparing labels across contexts.

**S‑8 (No tool talk).**
Core prose **MUST NOT** introduce CI/CD terms, file formats, APIs, or machine‑oriented notations in place of concepts. Give the grounds for the relation directly. If readers would have difficulty recognising or checking a step, illustrate that step ([E.7 §4.1](https://fpf.tools/E.7:4.1)).

#### B.3.5:9.3 - Scope & Non‑Goals

* **In scope.**
  Canonical publication of relations for humans; clarity of relation designations and their semantic sources; an accessible account of the grounds for each covered assertion; author‑declared *validationMode*; separation of structure vs order/time.

* **Out of scope.**
  Any machinery that *executes* checks; any binding to specific notations; any process/workflow mechanics; any discussion of file formats. (Those belong to tooling publications, pedagogy publications, and companion records; they SHALL NOT be imported by the Conceptual Core.)

* **Edge placements.**
  For an alias use E.10/F.18. For distinct local meanings use F.9. Choose the contributions in §9.1 while retaining the grounds required by S‑3, including the relevant trace for structural parthood or collection belonging.

#### B.3.5:9.4 - Author’s working moves

**M‑1.** Identify the question and state the relation needed to answer it in Working-Model form. If the choice is yours, vary how the participant belongs to a collection, fits an assembly or contributes to an action as relevant. Select the relations needed to distinguish the answers or establish their grounds (§4). When several relations matter, show how they support that answer together.
**M‑2.** Identify which assertions a rule, agreement, commission or authorised choice brings under CT2R-LOG (§4). For each of those assertions, select its grounds and mode together (§4, S‑3). Can a reviewer inspect the right occurrence, rule and participants? Use an adequate readable claim directly where no profile applies.

**M‑3.** When an alternative designation helps readers, link that designation through `tv:AliasOf` to the accepted Tech designation of the same relation. State its local use and cite the definition; apply :5 when the meaning or participant order differs.
**M‑4.** When the arrangement of work affects the claim, distinguish the operations prescribed by the Method from the performances that made up the actual job. If assembly used two parallel lines, establish how their work contributed to the assembly and which relations obtain between the assembled parts when the decision needs them.
**M‑5.** Return what the readable claim and any elected grounding establish for the recipient. A joint conclusion has grounds for the connections it needs. Keep an unsupported part open and state the narrower result the available grounds support.

