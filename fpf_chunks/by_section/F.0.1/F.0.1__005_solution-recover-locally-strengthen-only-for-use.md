---
chunk_kind: "child"
pattern_id: "F.0.1"
pattern_title: "Source-Local Meaning Recovery"
section_id: "F.0.1:4"
section_title: "Solution — recover locally, strengthen only for use"
source_path: "FPF-Spec.md"
output_path: "by_section/F.0.1/F.0.1__005_solution-recover-locally-strengthen-only-for-use.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "F.0.1 — Source-Local Meaning Recovery"
  - "F.0.1:4 — Solution — recover locally, strengthen only for use"
line_start: 146666
line_end: 146729
dependencies:
  - "E.10"
  - "E.10.D1"
  - "F.0.2"
  - "F.1"
  - "F.17"
  - "F.18"
  - "F.9"
keywords:
  - "actual cross-local relation"
  - "exact source and edition"
  - "local expression"
  - "optional durable address"
  - "source-local meaning"
  - "troubling word use"
---

### F.0.1:4 - Solution — recover locally, strengthen only for use

#### F.0.1:4.1 - Recover one source-local meaning

1. **Name the question.** What does the reader need to understand or do, and what would reading this expression differently change? The question may concern the wording itself or something the passage describes.
2. **Identify the source.** Give the exact source and edition. A discipline or shelf label is not enough.
3. **Locate the passage.** Point to the claim, definition, example, rule, or other passage used.
4. **Find and test the readings.** If the meaning is uncertain, [find the action or relation in the source](https://fpf.tools/F.2:6.1). Read the sentence with a blank in place of the expression. Use the surrounding words, conditions and examples to propose what could fill it. If the missing expression is itself an action or relation, take its participants and ask what the source says happened, was required or became possible between them. Recover [who or what can play that part](https://fpf.tools/F.3:6.2), when and under what conditions. Does the passage describe what happens, what can happen or what someone must do? When the expression recurs, ask which occurrences the source gives one meaning and which can shift. A definition can carry through a procedure even where the practitioner has a choice of different objects answering to it. Substitute the readings together in the passages that rely on them, including any exceptions. Where the same object must be used again, carry the first choice forward. For each supported combination, what would the passage permit, exclude or require? Check its definitions and statements in context. Preserve the source's distinction between a description and an occurrence. A supplied interpretation supported by the passage can settle the use. For a reading without that interpretation, remove it from the premises. Show how the passage and the conventions available to the reader still support the reading or which alternatives remain. To establish what someone actually inferred independently, use evidence of their reasoning and of the help available to them then.
5. **Return the meaning to the question.** If the reader asked what the expression means here, give the supported reading. Where several survive, give any conclusion they all support. State what still depends on the reading and what would distinguish the alternatives. If the passage supplies a premise about the subject, use it in the inference the reader needs. To decide whether work followed a described process, for instance, identify the applicable conditions. Who may or must do what, in what order and with what freedom to choose? Compare the permitted ways of proceeding with evidence of who actually did what and when (F.11).

The source, edition, expression, passage, and plain meaning are the ordinary minimum. A brief scoped heading may keep an already established source in view; repeated source tags are unnecessary when the reading remains unambiguous.

#### F.0.1:4.2 - Add a durable address only when it earns its cost

Create one F.17 `SchemeSenseCell <ReferenceScheme, LocalExpression, LocalSenseClaim>` only when stable reuse, a later claim, a named receiver, or an actual relation to another local sense needs an exact address. The effective ReferenceScheme keeps the source and edition recoverable; the LocalSenseClaim states the meaning rather than hiding it in a label.

State an obtaining `LocalSenseBasisRelation` only when the support relation from an exact basis episteme to that cell is current and supported. Identifying a source, stating that support relation, relying on it in a later use, and assuring that reliance are four different claims. Use A.10 and B.3 only for the latter questions.

When a source fixes a designed-versus-performed distinction or another time stance, put it in the local sense claim or its exact basis. Do not make an edition label or separate container stand in for the distinction.

#### F.0.1:4.3 - Relate different local meanings only when the relation is current

A shared label, close paraphrase, common superclass, table row, embedding score, or family membership does not establish identity or another relation. First recover each source-local meaning separately. A change of wording alone can concern designation. Compare the interpreted claims even within one source. If the question requires an exact correspondence and the cells differ in their ReferenceScheme or LocalSenseClaim, test it with F.9. Two designations under the same scheme and sense claim need no such relation.

F.9 can leave the relation open or rule it out. For an established relation, identify the two cells, the kind of relation, the orientation of its endpoints and the profile under which it holds. For a proposed use, identify the action, its direction, the correspondence rule and the loss the recipient can tolerate. Test suitability under F.9 §4.2. State a supported affirmative or negative judgement as a separate C.2.1 claim about this Bridge and this use. If neither follows, say what remains to be established. Changing this use claim does not change the Bridge. Neither the relation nor the claim by itself permits translation, substitution, or row membership, establishes reliance or authorization, or shows that the action occurred. A chain alone does not establish a direct relation between its endpoints.

#### F.0.1:4.4 - Recover old Context-shaped artifacts only for a current reliance

An old Context Card or two-part SenseCell remains a historical episteme or representation under its original edition. Do not relabel it as a current F.17 cell.

When a current claim or action relies on it, recover only the values that use needs: for example, the exact source and edition, expression, source-local claim, passage, effective scheme, claim scope, or obtaining relation. If a needed value cannot be recovered, return the exact unresolved value and reopen only the dependent claim or action. Keeping an artifact in an archive does not require migration.

#### F.0.1:4.5 - Minimal conceptual objects

| Object | What it is | What it is not |
| --- | --- | --- |
| Source-backed meaning statement | A plain answer tied to one exact source passage. | A new kind, container, relation, or assurance result. |
| `SchemeSenseCell` | F.17's durable address for one expression and local sense claim under one effective ReferenceScheme. | The ordinary first result or a container of source doctrine. |
| `LocalSenseBasisRelation` | A current direct support relation from an exact basis episteme to the cell. | Automatic provenance, reliance, or assurance. |
| F.9 Bridge | An actual semantic relation between distinct recovered cells under its applicable relation profile. | A proposed use, a bounded-use claim, permission, reliance, authorization, or evidence that an action occurred. |
| Short source note | An optional readable representation of already recovered source information. | A form whose presence establishes meaning or admission. |

#### F.0.1:4.6 - Invariants

1. Every load-bearing local meaning has a recoverable source, edition, and passage.
2. A plain source-backed statement may be the complete result.
3. A `SchemeSenseCell` is created only for a named durable use and keeps scheme, expression, and claim distinct.
4. A basis relation is stated only when it obtains; reliance and assurance remain separate.
5. Keep the local meanings separately identifiable. An established relation supports only the correspondence its profile specifies.
6. Designed and performed readings do not become identical through shared wording.
7. A changed edition, passage, or relation reopens only claims and uses that relied on the changed premise.
8. Historical artifacts remain historical; current recovery does not require corpus-wide relabelling.

#### F.0.1:4.7 - Readable reasoning moves

- **Local reading.** “This source passage uses *t* to mean *m*.”
- **Durable address.** “This receiver needs to cite that exact reading independently of the text around it. Give it an F.17 cell under the effective source scheme.”
- **Basis.** “This exact source episteme supports the cell through a current `LocalSenseBasisRelation`.”
- **Cross-source relation.** “The two recovered cells stand in this stated F.9 relation under this relation profile.” For a proposed use, report what the check establishes. If settled, “A separate C.2.1 claim says whether that Bridge is suitable for this action, direction, correspondence rule, and tolerated loss.” If open, identify the missing grounds.
- **No transitive shortcut.** Two established relations through an intermediate meaning do not establish a direct third relation.
- **Affected-only reopening.** A changed source premise reopens the claims that used it, not every claim that cites the edition.

These examples illustrate the reasoning; they prescribe no storage format or workflow record.

