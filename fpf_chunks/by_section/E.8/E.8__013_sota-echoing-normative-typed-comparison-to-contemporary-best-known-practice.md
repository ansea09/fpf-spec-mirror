---
chunk_kind: "child"
pattern_id: "E.8"
pattern_title: "FPF Authoring Conventions & Style Guide"
section_id: "E.8:11"
section_title: "SoTA-Echoing (normative; typed comparison to contemporary best-known practice)"
source_path: "FPF-Spec.md"
output_path: "by_section/E.8/E.8__013_sota-echoing-normative-typed-comparison-to-contemporary-best-known-practice.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "E.8 — FPF Authoring Conventions & Style Guide"
  - "E.8:11 — SoTA-Echoing (normative; typed comparison to contemporary best-known practice)"
line_start: 122876
line_end: 122936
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

### E.8:11 - SoTA-Echoing *(normative; typed comparison to contemporary best-known practice)*

**Canonical definition and contract.** This is the FPF definition of `SoTA`: the best-known currently defensible answer to one named practice question. `F.1` may prepare the question-relative source cut and `E.21` may evaluate the resulting pattern, but neither redefines SoTA.

A `SoTA-Echoing` section earns its place by explaining why to choose, change or limit a contribution to the pattern (§11, `patternMutation`). A source can settle a choice about how to teach the step. In that case, say what a reader needs to understand and why the proposed explanation helps. Distinguish this from a change to the method being taught.

**An original answer can be the selected line.** A `bestKnownLine` may be an original semantic or methodological synthesis developed in FPF or a DPF. It need not occur whole in an external publication. State the unresolved problem, the limitation of the serious alternatives, the new distinction or constructive move, and the useful consequence it makes possible.

Support that consequence at the scope claimed, with its cost, limits and reopening condition. Originality permits consideration; comparison supports selection.

For example, a new connection can show why two people can use the same result independently. Trace each use to what the recipient needs from the result. Try moving one person’s deadline to a point before the result can arrive, or vary another condition of that use until the result no longer serves that person. Check whether the other person can still obtain and use the result in time and on the same grounds. Try the reverse dependence too. For a claim across a range of changes, establish this for each direction and all changes covered, including any shared demands that can arise together. Work through the change and compare what readers could establish from the best available alternative.

A conceptual construction or conditional derivation can support that bounded result; empirical effectiveness or practitioner learning requires its own evidence. Neither an external publication with the same answer nor a publication date later than all rivals is required. One such gain establishes no ranking of the entire framework.

**Source roles in plain wording.** Classify each retained source by what it can do for the question:

- a **best-known-line candidate** supplies or critically synthesizes the strongest current answer being considered;
- a **serious current rival** supplies another answer that could change the selection;
- **failure or counterexample evidence** shows where an answer breaks or does not transfer;
- an **official or popular comparator** exposes a default worth comparing but gains no rank from authority or adoption;
- **lineage only** explains history without supporting the current selection; and
- **identity/currentness only** identifies a source, edition, date, or maintenance state without supporting its truth, adequacy, or rank.

Only the best-known line, serious rivals, failure evidence, and a necessary explicit comparator belong in `SoTA-Echoing`. These are comparison roles, not publisher or institution classes. An official standard, widely used practice, or university-endorsed line can be the best-known-line candidate when its substantive answer wins the comparison, but authority, freshness, prevalence, or praise contributes nothing to that win.

Lineage-only and identity/currentness-only material stays in source records, notes, or evidence carriers outside the pattern body. An official or popular default stays as comparator only when its precise defect is needed to explain the selected answer and changes a governed pattern locus.

**Positive comparison contract.** Every positive SoTA use states, in readable prose or one compact table:

1. `practiceQuestion` — the exact working question;
2. `bestKnownLine` — the selected answer, not merely its newest source;
3. `seriousAlternativeOrDefault` — the rival or default that could have changed the answer;
4. `defectOvercome` — the defect, limit or trade-off the selection addresses and how it affects the practitioner’s judgement or action;
5. `patternMutation` — the exact Solution, boundary, case, check, relation, evidence, stop, or reopen locus affected and the choice the comparison warrants there;
6. `sourceRolesAndLimits` — the exact source edition or stable locator, why it has this comparison role, and what it does not establish; source identity supports replay, not rank; and
7. `reopenCondition` — the smallest new evidence, rival, failure, or use change that would require comparison again.

For each material source use, name the claim, distinction or method being considered and mark its disposition `adopt`, `adapt`, or `reject`. Distinguish those uses from any newly constructed move. The origin of the selected answer and the disposition of its sources are different questions: an original answer can retain a source's premise, adapt its method and reject its proposed generalization.

Explain which defect of the incumbent, popular, or official answer is repaired and why the selected line is no worse at comparable application effort on the values that matter and better on at least one, or state the trade-off deliberately accepted. More sources, a later date, a wider deployment, institutional praise, or a longer review cannot replace that comparison.

**Source gaps and the lightest sufficient evidence.** If an adequate best-known comparison cannot be established, say which rival, counterexample, or source role is missing and return that source gap. Do not fill the section with a current standard or recent paper. Use `F.1` for a sufficient question-relative cut and its SoTA-specific role branch. Use `F.0.2` only when the conclusion needs cross-source synthesis. Use a broader `G.2` pack only when repeated refresh or a wider claim justifies that cost.

**Evidence and relation discipline.** Reuse an existing `G.2` pack's exact ClaimSheet, corpus-ledger, Bridge rows, and source roles instead of forking a second narrative. Inherit non-conflicting comparison content from an accepted `DRR` and its source materials while keeping the `DRR` as the decision and placement record.

For an obtaining semantic Bridge, identify the two exact `F.17` local senses, the `F.9` relation, and a separate bounded-use claim; otherwise leave that relation unasserted. Keep numeric comparison under its applicable ComparatorSet or CG-Spec without hidden scalarization.

**Writing guidance.** Lead each row with the practice question and practical choice. Name the selected line and serious alternative, state the defect and pattern change, then give source roles, limits, and reopen condition. Complete sentences are preferred to tag lists. External terminology or tooling stays out unless the comparison itself needs it.

#### E.8:11.1 - SoTA alignment for this pattern (E.8 self-echo)

| Practice question | Best-known line | Serious alternative or default | Defect overcome and pattern mutation | Source roles and limits | Reopen condition |
| --- | --- | --- | --- | --- | --- |
| How should a pattern text remain teachable while retaining a stable reusable shape? | Iba's practitioner pattern-writing line is the best-known candidate here. Start from a recurring problem, forces, a usable solution, illustration, and consequences, then make the sequence readable as a whole. | A form-only template that rewards headings and compressed bullets is the serious default. | The default can be structurally complete yet unusable. **Adapt:** `E.8:4.1`, Archetypal Grounding, recognition text, and `CC-SG.2/13/17` require the reader to be able to recognise and justify a first action from the explanation. Work through an application that helps the reader follow the reasoning (E.7 §4). | Takashi Iba, *How to Write Patterns: A Practical Guide for Creating a Pattern Language on Human Actions* (PLoP 2021), supplies practitioner writing guidance, not FPF ontology or evidence that one skeleton fits every pattern. E.8's extra checks and typed boundaries are FPF-local adaptations. | Reopen if a stronger current pattern-writing comparison shows a lower-effort form that preserves the same recognition, action, grounding, and consequence value. |
| What evidence should distinguish pattern validation from a favorable review or folklore count? | Riehle, Harutyunyan, and Barcomb's 2025 handbook method is the best-known candidate for the bounded pattern-discovery and validation question because it makes claims, research methods, cases, and evidence limits explicit. | Ad hoc expert approval and the rule of three are the serious defaults. | The defaults hide what was tested and overstate a small positive history. **Adapt:** E.8 separates a canonical seed from maturity, requires worked grounding and explicit evidence use, and routes quality claims to independent `E.21` results; **reject** a universal research programme for every small pattern. | Riehle, Harutyunyan, and Barcomb, [*Pattern Discovery and Validation Using Scientific Research Methods*](https://doi.org/10.1007/978-3-662-70810-1_6) (2025), supplies a rigorous validation branch but does not validate E.8. It is neither an admission decision nor a universal minimum case count. | Reopen if stronger current validation practice changes the evidence needed for a maturity claim or demonstrates a cheaper method with equivalent limits and replayability. |
| When does a narrower or domain-specific contribution deserve a separate pattern or framework boundary? | The best-known line for this decision combines action-changing pattern evidence with the 2022 systematic comparison of product-line scoping approaches: compare same-situation use, reusable contribution, family promise, organizational conditions, evidence, and maintenance rather than relying on a label. | Label-only specificity and a full software-product-line process are the serious alternatives. | A label can mint empty specialization, while the full process adds software-specific machinery before value is known. **Adapt:** `E.8:4.1.3` tests the same situation at comparable effort and routes a material family change to `E.4.DPF.DA`; **reject** feature ontology and action change as sufficient proof of worth. | Marchezan de Paula et al., [*Software product line scoping: A systematic literature review*](https://doi.org/10.1016/j.jss.2021.111189) (2022), is the scoping synthesis; Riehle et al. (2025) supplies actual-use pressure; Chuprina et al., [*Towards an Approach to Pattern-based Domain-Specific Requirements Engineering*](https://arxiv.org/abs/2404.17338) (2024), is bounded proof-of-concept evidence, not a universal grammar. | Reopen if current scoping or pattern-validation evidence changes the action test, the family-boundary variables, or the evidence needed for warranted retention. |
| How much explanation should a prepared or less-prepared reader receive for one use? | Preparation-sensitive assistance for human learning, combined with use-bounded access to a complete account. For AI work, selective loading is a current engineering option whose adequacy must be checked for the actual task. | A short problem–solution pair for every reader, or requiring every reader to consume the complete body. | **Adapt:** §4.2.1.1 develops missing instructions by following required results back to their supplying operations, makes the reusable connection available in the form the audience can use and examines a consequential variation when the commission includes adaptation, and preserves that contribution in a sufficient connected reading. Action-changing conditions stay available before reliance, and successful reconstruction is qualified by its actual inputs. The synthesis is an authoring rule, not a demonstrated universal optimal length. | [Tetzlaff et al., 2025](https://doi.org/10.1016/j.learninstruc.2025.102142) supports preparation-dependent assistance in human instruction, with population and domain limits. [Anthropic, 2025](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) supplies selective-context engineering guidance, not a validation of this rule or a guarantee of lossless compression. Human results are not transferred to AI by analogy alone. | Reopen when a shorter path loses a required relation, a return fails before consequential use, preparation changes, or a tested alternative preserves the same use at lower total burden. |
| When should an example, including a continuing case, shape the explanation? | Choose the required relation and reader operation first; select explicit correspondence and consequential comparison with preparation and task in view. | A familiar running case used for every new question, or replacing that default with compulsory variation. | **Adapt:** §4.2.1.3 makes continuation conditional on its contribution, restores general scope after case-led discovery and tests the promised account rather than case presence. **Reject:** a universal preference for one continuing example or a universal example count. | [The 2025 problem-selection experiments](https://doi.org/10.1016/j.cedpsych.2024.102328) found that ambiguous single examples can reinforce misconceptions even alongside explanations in short factorial-design and h-index lessons. [Cao and Carvalho, 2026](https://doi.org/10.1007/s10648-026-10169-w) found that initial instruction changes the comparison between retrieval and worked examples; varied worked examples did not outperform repeated ones in their artificial-rule tasks. Neither tests a universal running-case policy or AI authorship. This is a bounded authoring synthesis, not a measured learning guarantee. | Reopen when the reader recovers only the story, a necessary relation cannot fit the case, or comparable use shows another arrangement preserves the content with less burden. |
| What work should a question leave to the reader? | Help learners explain a step they can investigate. Compare with a worked explanation on its own. | Turn each gap noticed by an expert into a question for the learner. | **Adapt** the guidance in §4.2.1.2. Work out how to get and use the answer before deciding what to ask. Let the learner attempt an assigned discovery before showing it. | [A review of mathematics learning](https://doi.org/10.1016/j.jmathb.2024.101192) distinguishes immediate gains from more limited evidence for later transfer. [Barbieri et al.](https://doi.org/10.1007/s10648-023-09745-1) found a smaller advantage for worked examples in studies with prompts for self-explanation. That comparison between studies cannot predict the effect of one prompt in a particular passage. | Revisit the choice when readers can answer the question but cannot find the occasion to use the method on their own, or when the prompt displaces needed instruction. |
| How should a title support first selection while retaining a working vocabulary? | Descriptive topic/purpose cues combined with a familiar technical name when the intended audience uses it. | A solution-evoking name alone, or a universal problem-shaped rename. | **Adapt:** §4.1.5 derives the title from the whole working question and Solution, compares neighbors, and preserves an open first choice and expert finding. A sufficient title is retained. | [W3C headings and labels guidance](https://www.w3.org/WAI/WCAG22/Understanding/headings-and-labels.html) supplies the descriptive cue function. [Meszaros and Doble, Evocative Pattern Name](https://people.cs.pitt.edu/~chang/231/8pattern/LANGUAGE/C3.html), is a historical anchor for conversational vocabulary and unfamiliar-reader interpretation. Neither measures an FPF title effect. | Reopen when actual selection or re-finding loses a useful distinction, or a cheaper cue preserves it. |

