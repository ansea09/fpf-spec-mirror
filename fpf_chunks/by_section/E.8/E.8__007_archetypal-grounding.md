---
chunk_kind: "child"
pattern_id: "E.8"
pattern_title: "FPF Authoring Conventions & Style Guide"
section_id: "E.8:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/E.8/E.8__007_archetypal-grounding.md"
commit_sha: "e63a5140c4c2a88a604bbf739677adb742bd0ecc"
heading_path:
  - "E.8 — FPF Authoring Conventions & Style Guide"
  - "E.8:5 — Archetypal Grounding"
line_start: 120932
line_end: 121065
dependencies:
  - "E.10"
  - "E.10.MOVE"
  - "E.11.PFP"
  - "E.11.PUR"
  - "E.13"
  - "E.19"
  - "E.21"
  - "E.23"
  - "E.4.DPF"
  - "E.5.1"
  - "E.5.4"
  - "E.6"
  - "E.7"
  - "E.8"
  - "E.8.ECSPF"
  - "E.9"
  - "E.9.DA"
  - "F.18"
  - "F.19"
keywords:
  - "). The key words MUST"
  - "MAY"
  - "MUST NOT"
  - "MUST NOT appear inside Definition:/Invariant:/Well-formedness constraint: blocks. When enforceable"
  - "Prevents ambiguity between obligation language and model validity"
  - "RECOMMENDED"
  - "REQUIRED"
  - "SHALL"
  - "SHALL NOT"
  - "SHOULD"
  - "SHOULD NOT"
  - "a body-only term cannot support that search"
  - "and OPTIONAL are to be interpreted as described in RFC 2119"
  - "and query cue for additional familiar expressions. If the intended search sees only headings"
  - "improves auditability"
  - "inside the predicate block"
  - "or other admissibility conditions of the modeled world"
  - "structural invariants"
  - "to state definitions"
  - "typing rules"
  - "“is required to”) in normative clauses"
---

### E.8:5 - Archetypal Grounding

#### E.8:5.1 - Turn a framework outline into a usable common account

An author has three short chapters about selecting a source, reusing a rule and refreshing a decision. The commissioned introduction must explain how readers can keep source-based decisions justified as their sources change.

The draft says: "Find a source. Record its title and date. Apply the rule. Review the decision whenever a new edition appears." Its sequence names the activities but leaves their connection unexplained.

The author follows the required decision back through the material. A source is useful here because a particular claim, under stated conditions, contributes to the decision. Its title and date enable recovery of that claim. A later edition matters through a change to that contribution. This dependence gives the common account its organizing ground. The author writes:

> Begin with the question the decision must answer and recover the source claim that can contribute to it. Establish whether the claim's conditions hold for this use, then make its effect on the decision explicit. Keep enough source identity to recover that basis. When the source changes, compare the used claim, its conditions and limitations; reconsider the decisions whose grounds are affected. An already adequate source or unchanged contribution can continue to serve its existing use.

That paragraph changes the organization of the three chapters. Selection now returns a qualified contribution to a question. Reuse explains how that contribution enters the decision. Refresh follows the resulting dependence, returning to selection when a usable source is lost or to application when its conditions change.

Each chapter can still serve an independently arising question. Their common account explains how their results connect.

The author distributes the remaining content by function. The Problem explains why a title and date can coexist with an unsupported decision. The Solution supplies the operations and their returns.

The Rationale compares dependence-based refresh with redoing every source-based decision after any edition change, including the cost and the risk of overlooking an affected use. Grounding shows how the decision depends on a source claim; the Conformance Checklist asks whether the used claim, applicability and affected decision can be recovered. These functions guide what is written, rather than providing places for repeated assurances that the account is complete.

In the constructed case, a handbook's rule sets a maximum reporting interval of seven days, and a team has chosen weekly reporting on that basis.

When a new edition changes the chapter title while preserving the rule and its conditions, the team retains weekly reporting and updates the reference. When the applicable maximum drops to five days, seven days would violate it. The team must revise its decision. By varying what changed in the handbook, the author helps readers distinguish revising a reference from revising a decision.

Suppose the commission expands to recommendations whose suitability also depends on the recipient's preferences. The current source account leaves that additional ground implicit.

The author adds the recipient's objective and preference to the common decision basis and connects their change to the relevant reconsideration. Merely adding a fourth chapter called "preferences" would leave the return unexplained. The existing source-recovery operations remain usable, while the expanded account makes another condition of reliance explicit.

#### E.8:5.2 - Keep expression, organization and evidence in their roles

The date-conversion repair in §5.3 shows how to preserve an operation, its conditions and a return to fuller explanation when changing the reading arrangement. Use that case for the form-and-access question and section 5.1 for construction of a common account and its constituent explanations. Their different contributions follow the authoring work the reader needs.

Small subject sentences can illustrate density without jargon: "The pump casing seals at this face" names the relevant action and location; "The claim states its predicates explicitly" names an epistemic subject and its property. Their role is to illustrate expression. The organizing explanation and performed authoring choices in section 5.1 carry the larger construction.

An individual pattern uses the canonical sections and required `:End` sentinel. A whole-framework account uses the publication arrangement in E.11.PFP:4.7 while answering the relevant content questions. For a claim about **F (Formality)**, use C.2.3 and state the expression-rigor criterion it satisfies.

#### E.8:5.3 - Which interpretation must travel with the data?

**Choosing the form of a date-conversion instruction.** Apply §4.2.1.1. To interpret the input the reader needs the date order that applies to that row. Which source supplies it? Supplier North guarantees month/day/year; South guarantees day/month/year for the files at issue. The intended reader can run a converter given a date order. The author's task here is to choose an expression that makes the selection, its reason and its limit usable.

Begin with the tempting two-column arrangement:

| Raw text | ISO date |
| --- | --- |
| `03/04/2026` | `2026-03-04` or `2026-04-03`? |

The cell exposes an unresolved interpretation; selecting one output by appearance would invent information. The author asks what differs between the two legitimate conversions. The supplier guarantees distinguish the two interpretations. Rework the comparison:

| Source of this row | Raw text | Interpretation supplied by the applicable guarantee | Converter result |
| --- | --- | --- | --- |
| North | `03/04/2026` | month/day/year | `2026-03-04` |
| South | `03/04/2026` | day/month/year | `2026-04-03` |

The unchanged raw characters and different results remain adjacent. The table expresses the source-to-interpretation relation which the two-column prototype lost. The surrounding explanation shows how the applicable guarantee determines the date order and why guessing from the characters is invalid.

`Source` designates the supplier for this row; the interpretation is an input to conversion derived from that supplier's guarantee, not a newly observed property of the date. Neither the interpretation nor the output must be manually recopied by every user.

A separate card for each row would make this small comparison harder to inspect together without supplying a needed rearrangement. A dependency diagram can explain the same selection when its connections become the difficult part, but adds no needed distinction to these two rows. The table and its short explanation therefore serve this example.

For experienced users, “use the applicable source order; do not infer it from an ambiguous date” is a recall cue with a return to the explanation. It does not replace that explanation for someone learning the selection.

Now change the receiving use. A work session contains only North files under one applicable guarantee, and the converter receives that fixed order from the session's qualified configuration. A repeated source and order entry in every manually completed row supplies nothing further to this session's conversion. Remove those repeated inputs from the local working view; retain the scope statement and its return to the guarantee. The two-column raw/result view is sufficient there.

If a row is later exported alone or South material enters the session, that contextual supply no longer suffices: recover the row's source and applicable order before conversion. This is a conditional removal, not a claim that source identity never matters.

In a different change, South starts using mixed orders and supplies no row-level interpretation. Preserve North's results and the earlier qualified South results. Mark the ambiguous new South row as unresolved; neither a fuller form nor running the converter twice chooses its meaning.

For that row obtain trustworthy information about the order or a verified date. Where at least one interpretation fits and all that fit give the same date, the date can be settled even if a separate request for the source order remains open.

The raw/result prototype, the source-qualified comparison and the reduced single-source view expose why different forms support the same conversion in different conditions. They are worked constructions, not observations of improved learning or production performance.

**How much to carry into a short reading?** The author of a portfolio-comparison pattern works one choice in its grounding section. A common application can carry the longer calculation and the changes of conditions. The author points to the alternatives and checks that the application actually gives the calculation for those choices.

A reminder to reuse a previous evaluation instead needs the same-question and still-applicable-evidence conditions beside the instruction. Leaving them only in a distant rationale permits an unsupported reuse. A reader altering a construction may need its invariant and why the composition preserves it, even when an experienced operator can execute the unchanged construction from a brief reminder. Both readers can use the same method.

#### E.8:5.4 - What should a reader be able to choose?

**When is a further explanation useful?** Take an editor deciding whether to add a pattern about explaining correspondences. For two terms already agreed to be interchangeable within one catalogue, the catalogue entry lets the editor use either name. A worked case that just calls this a rename can be replaced by a reference to the entry when the comparison needs no illustration. Now consider a teacher writing that returning to an unresolved question is like a path returning to its initial state. F.9 can establish the correspondence for the return. Does the analogy also let the learner conclude that the next steps must repeat? The teacher can use F.9.1:5.4 to explain the return already observed. To predict the path’s next step, inspect the successors allowed by the model. To predict what the speaker will do next, establish which continuations are open to the speaker and whether the correspondence covers them. For a comparison of the two observed returns, the editor can use the existing source descriptions. Investigating possible continuations is worth the effort when the intended inference concerns what happens next. Judge any other coverage promised by the publication in turn.

**Would a title give the choice away?** “Test a method” cannot distinguish obtaining trial observations, checking description coherence, judging fit in another situation and comparing practical worth. A method that first decides whether further evidence is worth obtaining can finish with an existing answer. “Design experiments” would hide that first result. Name whether and how to experiment when both questions belong to the method. A quotient method can pair a phrase about treating objects as the same with *quotient*.

**Which field facts connect a part to the whole?** “I’m choosing the duty pump as a subsystem of our cooling station. The user needs 10 m³/h at the outlet. At this duty 2 m³/h returns through the bypass. Those are the only branches, with steady flow, no losses and volumes on the same basis. I need a pump that supplies 12 m³/h at the required head and fits the station’s connections.” E.7:5 gives a worked change of register.

A guide can return to that judgement later. Could a pump test establish delivery at the outlet? Work back from the promised point to the measurement. Where else could the flow go between them? The same question about an attendance total leads the reader from the advertised session back to an entrance serving several sessions. Local arrangements determine what evidence is needed. Credit learners for the links they find themselves.

**How can we select a revealing comparison?** Consider how to choose a case that lets an analyst see why equal weight per person and equal weight per group can give different overall means. Take two nonempty groups partitioning the people, with sizes $n,m$ and group means $a,b$. Equal weight per person gives $(na+mb)/(n+m)$. Equal weight per group gives $(a+b)/2$. Subtracting the second from the first gives $(n-m)(a-b)/(2(n+m))$. The means differ exactly when both the sizes and the group means differ. The explanation designer can now choose a case that makes the difference visible, or use the derivation itself for an audience that can read it. If the analyst must choose the weighting in a new commission, they still need to decide whether the receiving question gives one vote to each person or one to each group. When teaching how to choose between rules, give the reader the grounds for the choice as well as a case in which the results differ.

**When would the next step change?** One strength test can destroy the only specimen. To explain what two analyses can share, distinguish that specimen from a record of its dimensions. Both analyses can use the record if it applies to the material and conditions each concerns. To ask whether the second analysis can still proceed, the author keeps the first test in the story and asks what the second analysis actually requires.

**Example of separating the authority to decide from the ability to judge.** An engineering role may be open to a person, a technical system or a division. A robot measures the diameter of a part. Under the contract, the customer’s inspection unit decides whether to accept the part. The unit accepts it. It could have relied on the supplier’s report that the diameter was within tolerance. An inspector in the unit could also have compared the reading with the limits on the drawing. The decision alone leaves open who made that comparison and whose judgement the unit used.

Now suppose we want to know what a trainee in the unit can do. Look at the job as it reached the trainee. The form supplies the applicable limits. Who compared the reading with them, and with what help? To find out whether the trainee can select the limits, look for work in which the trainee had to choose among limits on the drawing. Which limits did the trainee use, how did they find them and what help did they have?

Here the form leaves comparison open and supplies the choice of limits. Assess each ability on work that still calls for it.

#### E.8:5.5 - Keeping addresses and explaining references

**Adding a section.** Under a pattern such as `A.2`, headings progress by one level from `## A.2 - …` to `### A.2:2 - …` to `#### A.2:2.1 - …`. When a new explanation is inserted between existing sections `4.1` and `4.2`, an available `4.3` can name the insertion while `4.2` still names its former explanation.

**Kind and force.** The header can declare a pattern Architectural or Definitional. A heading may carry a reminder such as `(informative)` or `(non‑normative)`. For a named predicate, compare `RA‑1 (Locality)` and `RE‑3 (Method gate)`. A predicate such as “every selected interval lies within the declared qualification window” can hold or fail. A requirement to check the predicate addresses the author or reviewer.

**What does this address name?** `STR.Reference:1` returns to the Strategy Architectural Reference. It does not declare a pattern named `STR.Reference`. Similarly, `Engineering.Reference:2.1` returns to a section of the Engineering Suite Reference without declaring a pattern or a framework named `Engineering.Reference`. Once FPF Core is identified, C.39:4.1 is sufficient. Use FPF C.39:4.1 when the document qualifier is needed.

**Which text supplies the remedy?** Quality-term repair lives in the `C.16` characterization nest, even though its neighbouring relations can include relation construction, action invitation, evidence, assurance, source-use assignment, engineering quality bundles, pattern-quality evaluation, or mathematical-lens use.

**Is the reference a basis or an instruction?** “This distinction follows X” cites a basis. “Use X to compare these arrangements” directs an application. Compare the two references below.

- This account distinguishes Work, capability, means and authority following C.32.MWA.PP:4.3. Authority to allocate a task does not by itself supply the capability to perform it.
- When those contributions must be allocated differently, use C.32.MWA.PP:4.3–4.8 to construct and compare complete arrangements. Bring the feasible alternatives and their combined demands back to the present choice.

**How can the opening help someone choose the right pattern?** A revision under §4.2.4 brings the test for a mixed claim into the problem frame.

Old pre-template top:

```text
Start here when the dominant question is API, protocol, SLA, published boundary, or compliance wording.
First output: Claim Register.
Neighboring pattern relations and entry-recognition reclassifications: A.6.B, A.6.C.
```

Repaired Problem-frame recognition signature:

```text
Use this pattern when boundary-facing language - API, protocol, SLO/SLA, compliance clause, or other published boundary description - mixes guidance or check clauses, admissibility gates, duties, and evidence into one sentence or published boundary description.

If missed, runtime behavior, governance, and evidence are treated as one undifferentiated promise.

Do not use this pattern merely because the text mentions an API or boundary description. For an unstable cue, keep the passage or observation that prompted the concern. Use B.5.EA when the participant cannot yet express the distinction needed to continue; use A.16.1 when preserving the cue itself is the first useful publication.

Could the report be delivered while the service fails? Where they can come apart, separate the service commitment from the evidence claim.

First admissible action-guiding result: one `A.6.B`-governed atomic claim set or one Claim Register whose claim/use questions are explicit enough for a reader to inspect using the pattern content that defines or constrains the claim, or a named project-side FPF kind and reference.
```

