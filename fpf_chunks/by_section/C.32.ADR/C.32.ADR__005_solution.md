---
chunk_kind: "child"
pattern_id: "C.32.ADR"
pattern_title: "Architecture Decision Record Projection"
section_id: "C.32.ADR:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.32.ADR/C.32.ADR__005_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.32.ADR — Architecture Decision Record Projection"
  - "C.32.ADR:4 — Solution"
line_start: 94663
line_end: 94704
dependencies:
  - "A.10"
  - "A.15"
  - "A.21"
  - "B.3"
  - "C.16"
  - "C.25"
  - "C.29"
  - "C.30.AD"
  - "C.30.ASV"
  - "C.32.ADA"
  - "C.32.P2S"
  - "C.32.PAD"
  - "E.11.PUR"
  - "E.17"
  - "E.24.PUB"
  - "E.8"
keywords:
  - "ADR projection"
  - "ArchitectureDecisionDescription@Project"
  - "ArchitectureDecisionRecordProjection@Project"
  - "architecture decision record"
  - "consequences"
  - "method-use instruction"
  - "publication boundary"
  - "rationale"
  - "section function"
  - "supersession"
---

### C.32.ADR:4 - Solution

Publish the content and status the intended readers need. A consultation draft can give them the proposal to examine. Where the governing rule makes an authorized signature on that document effective, the signed document can also establish the decision, its scope and effective time. Identify the authority, act and applicable rule for that use. Two copies with the same proposed design can therefore warrant different actions. Whether an installation already implements the decision is a further claim about that installation.

Use the following steps for the purposes the record must serve ([§4.1](https://fpf.tools/C.32.ADR:4.1)).

1. Name the publication carrier and intended readers. Use a file or other carrier for the Markdown ADR, decision memo, trade-study record, engineering change note, certification rationale, design-review record, or other decision-description form.
2. For a proposal, identify what readers can discuss and what action could adopt it. For an effective decision, give the decision and its description by reference or by value, with its applicable status. Use C.32.PAD to develop missing decision content.
3. Keep the account as short as the intended use allows. Work back from what readers must be able to establish, do or justify. At each step find the instruction, facts and scope they would need from the record or from sources they can already use. Give them access to any fuller architecture or Method description they need. Try leaving something out. Can they still answer each question with what remains, in time to act? Repeat after each omission ([C.30.ASV §4.3](https://fpf.tools/C.30.ASV:4.3)). A record from which nothing more can be dropped may still have a shorter equivalent. If a minimum matters, specify the allowed forms and what counts towards size. For a finite list, try the smaller alternatives, including different combinations of fields and references. To claim a minimum, rule out every smaller way of meeting the same needs under the same access conditions. If you cannot, give the account you have justified and leave the minimum open.
4. Choose headings or carrier positions that make the needed decision functions recoverable. A separate mapping table is useful only when the relationship would otherwise be unclear.
5. For a comparison, record the alternatives actually considered and any [limits on the search](https://fpf.tools/C.32.PAD:4.1) that affect the conclusion. Distinguish a proposal that never reached review from one the reviewers rejected. Date later proposals separately and check the conditions for reopening the decision. If no comparison was needed for an adopted choice, explain what settled it. In a consultation, identify the alternatives still open and what else readers can propose.
6. Carry the outcome that has been reached. A consultation can invite a choice among open options. For an adopted decision, identify the selected architecture option, bounded exception or supersession from PAD.
7. Explain the rationale, consequences and accepted losses the reader needs to understand the decision. Include the trade-offs between architecture characteristics and the limits the design must respect.
8. When the record guides implementation, state what the decision fixes and which choices remain with the developer. Take a proposed local change, or devise one by varying a choice the decision leaves open. Follow its effect on the required result and on anyone who depends on it. Keep the decision fixed and vary the circumstances to which a condition or exception might apply. For each variation, derive which changes are allowed from the decision and again from the record and the rules and facts the developer can use at that point. Check both ways for a prohibition lost or a permission withheld. If two circumstances still look alike but call for different rulings, identify what would distinguish them in time. Make the distinction and any applicable exceptions available before that choice. For one implementation, trace its choices. If developers can vary the implementation, try a different one and show why the grounds suffice throughout the permitted range. Where teams choose independently, [establish compatibility](https://fpf.tools/C.31:4.1.1) across the choices they may combine, or identify where and when they must agree ([C.32.PAD §4](https://fpf.tools/C.32.PAD:4)).
9. Carry the confirmation, evaluation or violation-detection conditions needed by the decision's use. If the reader must detect a violation, follow a required effect or action to where a failure or omission could be distinguished from compliance (§8, `NoConfirmationPath`). Identify what the reader would need to inspect there. Use `C.32.ACE` for evaluation framing, `C.16` for measurement, `A.10` for a needed account of the sources and their use that a reviewer must be able to reconstruct, and `B.3`, `A.21` or the governance rule for the respective assurance, gate or authority claim. Preserve the support each claim requires.
10. Carry the applicable publication and source-return boundaries. Use `E.24.PUB` for publication occurrences and audience availability, `E.17` when a source-backed face and source return are needed, and `C.30.AD` for architecture-description claims.
11. State the current status. Identify any superseding decision and the conditions for updating the record that readers need. Preserve the history subject to the applicable archival policy.

#### C.32.ADR:4.1 - Required section functions

Select the following functions by the declared reader use, retaining what is needed to understand, apply, check or reconsider the decision. Explain a consequential omission when the reader could otherwise infer a missing option, instruction or confirmation. The table does not require a heading or an omission statement for every inapplicable function.

| Section function | What the record must let the reader recover |
|---|---|
| Identity and status | Record id, title, status, date or version, relation to superseded or superseding records. |
| Problem frame and decision question | The bounded architecture question, described holon, context, and current reader use. |
| Forces and architecture characteristics | The architecture characteristics, constraints, concerns, and trade-offs that made the decision nontrivial. |
| Candidate options | Candidate options, rejected options, bounded exception, or stated reason no candidate-set question is live. |
| Decision outcome | The option still under consideration or the option adopted, its affected structures, and what the reader can act on at this status. |
| Rationale | Why this outcome is acceptable now, including accepted losses and protected guardrails. |
| Consequences | Expected effects on structures, methods, teams, costs, risks, evidence, operation, and later change. |
| Method-use instruction | What each team has to make possible or keep working, what it owes other parties, which interactions are ruled out, which interfaces, limits or other results the decision fixes, where teams choose the means and which procedure, if any, is prescribed. For a prescription, name its source, who issued it, who can change it and the work it covers. |
| Work split | Prospective allocation or instruction content through the plan, policy, commitment, permission, decision, responsibility, authority, or other direct relation that states it. If no applicable predicate is admitted, record the missing governor; keep an unresolved application premise distinct. Also show readiness or gate exits and the source-return condition. Professional titles are audience cues, not ownership predicates. |
| Confirmation or eval exit | How the decision can be checked, evaluated, monitored, or found violated. |
| Publication boundary | Links to architecture descriptions, views, evidence, assurance, and source material without making the ADR the source object. |

#### C.32.ADR:4.2 - ADR package use

When readers need navigation among several records, provide a package map or an adequate existing index that identifies active, proposed, superseded and related records. A package map is a publication navigation aid. It does not merge decisions, replace PAD relations, or decide record priority by file order alone.

When one decision changes another, use explicit supersession or amendment links. Do not rewrite history by deleting the old record unless the project has a governed archival policy.

