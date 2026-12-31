---
chunk_kind: "child"
pattern_id: "C.2.P"
pattern_title: "Clarify Episteme, Publication, and Source Wording (Epistemic Precision Restoration)"
section_id: "C.2.P:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.2.P/C.2.P__007_archetypal-grounding.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.2.P — Clarify Episteme, Publication, and Source Wording (Epistemic Precision Restoration)"
  - "C.2.P:5 — Archetypal Grounding"
line_start: 59769
line_end: 59812
dependencies:
  - "A.10"
  - "A.15"
  - "A.15.4"
  - "A.20"
  - "A.21"
  - "A.6.3.CR"
  - "A.6.3.CSC"
  - "A.6.3.RT"
  - "A.6.A"
  - "A.6.F"
  - "A.6.P"
  - "A.6.P.WMR"
  - "A.7"
  - "B.3"
  - "C.11"
  - "C.16.P"
  - "C.16.Q"
  - "C.2.1"
  - "C.30.P"
  - "E.10"
  - "E.10.ARCH"
  - "E.12"
  - "E.17"
  - "E.17.0"
  - "E.17.AUD"
  - "E.17.EFP"
  - "E.17.ID.CR"
  - "E.19"
  - "E.2"
  - "E.24.PUB"
  - "E.6"
  - "E.7"
  - "E.8"
  - "E.9"
  - "F.18"
  - "F.19"
keywords:
---

### C.2.P:5 - Archetypal Grounding

#### C.2.P:5.0.1 - Cheap case: ordinary reader help

**Starting sentence:** “The note supports the reader.”

**Questions:** What does the note let the reader do? Does the sentence claim evidence, authority, gate passage, work permission, or assurance?

The wording alone leaves the kind of help open. Here the note appears beside a contents list and points a reader seeking the definition directly to section 4.2. Write “The note helps the reader find section 4.2.” That gives the reader the navigation help this passage promises.

#### C.2.P:5.0.2 - Mixed case: display and decision

**Starting sentence:** “The dashboard approves launch.”

**Questions.** What did the service display, who or what made the decision, and what does the applicable rule authorize on that outcome?

**When a decision is available.** The service may display an authorized board’s `GateDecisionResult GD-17` for candidate R, or the service may itself have applied the gate rule under its mandate and displayed its own result. Cite the decision for its actual disposition, including refusal or conditional passage. A reliable display can supply the needed evidence. Under A.21, establish what passage of this gate authorizes for this candidate, actor and time. A standing rule can make it the final condition for launch. Use E.24.PUB for the occurrence and carrier of publication and E.17 for a reader-facing account when those questions arise.

**When the outcome is open.** A status indicator with no established meaning for launch leaves approval unresolved. Ask what sets the indicator. Trace the update to the decision or the service’s application of the rule. Check that it covers this candidate and still applies at launch time. If an earlier approval could still be on screen, obtain the current decision before relying on the display. If the question concerns only what appeared on the screen, an adequate observation of the screen can settle it.

#### C.2.P:5.1 - Boundary and Anti-Cases
| Boundary case | C.2.P result | Why this protects use |
| --- | --- | --- |
| Ordinary reader help | The sentence says a note helps a reader find another section, with no evidence, authority, use-boundary, work, gate, decision, or project reliance claim. Leave ordinary wording ordinary or make one local wording repair. | Keeps ordinary prose affordable; `support` as ordinary help is not forced into a record. |
| Relation-only support wording | The source-use and publication-construction distinctions are already clear. If the relation to the receiving claim or any of its participants remains unclear, apply `A.6.P`; otherwise use the direct subject pattern. No C.2.P recovery is needed. | Prevents this pattern from absorbing relation precision restoration. |
| Known FPF kind named by value | The sentence already names the project-side FPF kind and reference, such as an evidence path, gate decision, decision record, Work occurrence, `B.3` `AssuranceResult`, or architecture pattern application. Apply the named pattern without an intermediate C.2.P step. | Avoids a needless logical hop and keeps the relevant neighboring-pattern application intact. |
| Source phrase without recovered FPF-governed use | Source wording is interesting but its FPF kind, relation, or use disposition cannot be recovered. Keep it as reduced-use cue or block its FPF use. | Preserves source meaning without guessing FPF meaning. |
| Replacement head is another umbrella | A proposed repair changes `support` to `basis`, `display` to `face`, or `route` to `path` while the kind and relation are still hidden. Mark repair incomplete. | Blocks lexical churn and forces the kind named by value, relation, and declared use boundary to be recovered. |
| Apparatus too heavy | A one-sentence local repair is replaced by a full record, checklist, and source note with no additional declared use boundary. Use the local sentence or compact row instead. | Keeps first-use cost and maintenance cost inside the quality claim. |

#### C.2.P:5.2 - Transfer Coverage

`C.2.P` is intentionally narrow but must transfer across three recurrent publication situations:

- FPF-side drafting: pattern text, DRR text, source-relation notes, review-use notes, and pattern draft prose;
- project-side publication: dashboards, explanations, cards, documents, front-ends, rendered files, and generated summaries used around evidence, work, gates, decisions, assurance, or methods;
- external source-expression clarification: seminar fragments, papers, reviews, standards, and tool outputs being clarified before possible FPF use.

For a project decision, trace the reported result to what produced it. Check what the applicable rule lets this participant do on that result (§5.0.2). For pattern guidance, try the step the reader must take and check which grounds the cited pattern supplies and which the project must supply (§4.6). For an author drawing on a paper, identify the claim taken from it and the use the paper’s evidence supports. The reader’s question determines which distinction to recover.

#### C.2.P:5.3 - Which fact would settle the inspection decision?

For example, suppose a planner schedules a pump inspection when the pressure rise is below 3 bar. A service verified that “4 bar” in an export matches the entry in the pump report. What does the column heading say? Take the pressures as exact for now. If 4 bar was the rise, this rule gives no reason to schedule. If it was the outlet pressure, recover the inlet reading for the same operating point, scale and pressure reference. A 2 bar inlet gives a rise of 2 bar, so the rule calls for inspection. Even if you lose the inlet figure, knowing whether it exceeded 1 bar suffices since `4 − p < 3` exactly when `p > 1` for pressures in bar. To explain a scheduled inspection, establish which result the planner used. For uncertain readings, check which errors affect the rise (C.16.IR §4.3). A new reading under different conditions may answer a new scheduling question.

