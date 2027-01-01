---
chunk_kind: "child"
pattern_id: "E.8"
pattern_title: "FPF Authoring Conventions & Style Guide"
section_id: "E.8:11"
section_title: "SoTA-Echoing (normative; typed comparison to contemporary best-known practice)"
source_path: "FPF-Spec.md"
output_path: "by_section/E.8/E.8__013_sota-echoing-normative-typed-comparison-to-contemporary-best-known-practice.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "E.8 — FPF Authoring Conventions & Style Guide"
  - "E.8:11 — SoTA-Echoing (normative; typed comparison to contemporary best-known practice)"
line_start: 123721
line_end: 123804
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

**Canonical definition and contract.** For a named practice question, the **state of the art (SoTA)** is the current [Pareto front](https://fpf.tools/C.18:4.4) of the defensible solutions known for that use. Several ways of doing the work may qualify together. F.1 helps find the sources. E.21 assesses the pattern. This section governs the SoTA comparison.

**What exactly would a practitioner choose?** Recover the problem, conditions of use, date and available means. Would the practitioner choose a method, a design, a principle for excluding designs or a rule for switching methods? Compare answers to that question. A paper may supply several answers. An answer may depend on contributions from several sources. Find what the practitioner could actually achieve with each answer, including what has to be committed before later information arrives. Use a combination of results and costs that one such choice can deliver together. For a proposal to combine the strengths of different methods, explain how to obtain the combination and include its costs.

What must a solution achieve to qualify? Trace each limit to the task, the means available or an applicable rule or agreement. If a solution misses someone’s preferred target, does that exclude it or affect how they would rank it? Which characteristics matter among eligible answers, on what scales and in which direction? Include the effort of applying the answer. If a standard is binding, its requirements can change eligibility. Its official status gives an eligible solution no advantage in rank.

**How can an answer qualify?** Look for an eligible rival at least as good on every characteristic and better on at least one. Such a rival dominates it. An eligible answer belongs on the front when no eligible rival dominates it. Beating the usual practice establishes one comparison. Where else has someone overcome the limitation that remains? What did they give up? Establish which alternatives could change the conclusion (F.1 §4.2). For each rival, what could rule out its dominance? First check eligibility. For an eligible rival, look for a characteristic on which the rival fails to do at least as well. It may do worse, or the two results may be incomparable under the agreed rule even with complete evidence (A.19.CPM §4). A tie on every scale also rules out dominance. For missing evidence, use the joint comparison below. A bound that holds for a whole family can do this at once. Check what the collection could omit. Start from the result required of a solution. Who else can produce it, perhaps by changing the division of work or combining existing methods? Return to the grounds for each exclusion. Did it rule out the whole family or just one way of doing the work? If the inquiry covers only a particular collection, limit the conclusion to that collection. To claim the entire front, establish that each member qualifies and that every other solution in scope is ineligible or dominated. Keep solutions distinct when they attain the same values and the difference matters in later work.

A gain on one characteristic and a loss on another can leave both answers on the front. To recommend one, explain whose needs or priorities settle the trade-off. If the evidence is incomplete, compare the [joint possibilities](https://fpf.tools/C.18:4.4) consistent with it. Check that at least one joint account fits. For a firm place on the front, the answer has to qualify in every such account. Where the verdict varies, identify which comparison remains open and what would settle it. A recent report can reveal a promising method while still leaving its cost uncertain.

**Has the front advanced?** Hold the problem, resources and comparison fixed. What previously unattainable combination can practitioners now obtain? Show how one solution can deliver it, establish its place on the new front and rule out any earlier eligible solution at least as good on every scale. This establishes a gain there. To claim that all former opportunities survive, also find a way to retain or improve each one. A method that matches an existing point on the front may offer another way to achieve it. To claim a new advantage, name the additional benefit, when it matters and what the revised comparison establishes. The front of attainable values on the old scales may be unchanged. A newly discovered limitation, better evidence or a change in conditions can also change the front we report. Say which occurred and reconsider the affected choices. Use C.18 §4.4.1 to reuse comparisons where their grounds still hold.

A `SoTA-Echoing` section earns its place by explaining why to choose, change or limit a contribution to the pattern (§11, `patternMutation`). A source can settle a choice about how to teach the step. In that case, say what a reader needs to understand and why the proposed explanation helps. Distinguish this from a change to the method being taught.

**An original answer can be the selected line.** A `bestKnownLine` may be an original semantic or methodological synthesis developed in FPF or a DPF. It need not occur whole in an external publication. State the unresolved problem, the limitation of the serious alternatives, the new distinction or constructive move, and the useful consequence it makes possible.

Support that consequence at the scope claimed, with its cost, limits and reopening condition. Originality permits consideration; comparison supports selection.

For example, a new connection can show why two people can use the same result independently. Trace each use to what the recipient needs from the result. Try moving one person’s deadline to a point before the result can arrive, or vary another condition of that use until the result no longer serves that person. Check whether the other person can still obtain and use the result in time and on the same grounds. Try the reverse dependence too. For a claim across a range of changes, establish this for each direction and all changes covered, including any shared demands that can arise together. Work through the change and compare what readers could establish from the best available alternative.

A conceptual construction or conditional derivation can support that bounded result; empirical effectiveness or practitioner learning requires its own evidence. Neither an external publication with the same answer nor a publication date later than all rivals is required. One such gain establishes no ranking of the entire framework.

**Source roles in plain wording.** Classify each retained source by what it can do for the question:

- a **best-known-line candidate** supplies or critically synthesizes an answer with a defensible claim to a place on the front;
- a **serious current rival** supplies another answer that could change the selection;
- **failure or counterexample evidence** shows where an answer breaks or does not transfer;
- an **official or popular comparator** exposes a default worth comparing but gains no rank from authority or adoption;
- **lineage only** explains history without supporting the current selection; and
- **identity/currentness only** identifies a source, edition, date, or maintenance state without supporting its truth, adequacy, or rank.

Only the best-known line, serious rivals, failure evidence, and a necessary explicit comparator belong in `SoTA-Echoing`. A single source can serve different roles on different questions. An official standard, widely used practice, or university-endorsed line can be the best-known-line candidate on the merits of its proposed solution. A recent report may be worth examining first. Judge the practice on what it achieves under the relevant conditions. A binding requirement can affect eligibility. Check what the requirement covers.

Lineage-only and identity/currentness-only material stays in source records, notes, or evidence carriers outside the pattern body. An official or popular default stays as comparator only when its precise defect is needed to explain the selected answer and changes a governed pattern locus.

**Positive comparison contract.** Every positive SoTA use states, in readable prose or one compact table:

1. `practiceQuestion` — the exact working question;
2. `bestKnownLine` — the solution or solutions that qualify on the current front for this use, with grounds for any further selection,
3. `seriousAlternativeOrDefault` — which rivals or defaults could change the answer, what the comparison covers and how it rules out dominance,
4. `defectOvercome` — the defect, limit or trade-off the selection addresses and how it affects the practitioner’s judgement or action;
5. `patternMutation` — the exact Solution, boundary, case, check, relation, evidence, stop, or reopen locus affected and the choice the comparison warrants there;
6. `sourceRolesAndLimits` — the exact source edition or stable locator, why it has this comparison role, and what it does not establish; source identity supports replay, not rank; and
7. `reopenCondition` — the smallest new evidence, rival, failure, or use change that would require comparison again.

For each material source use, name the claim, distinction or method being considered and mark its disposition `adopt`, `adapt`, or `reject`. Distinguish those uses from any newly constructed move. The origin of the selected answer and the disposition of its sources are different questions: an original answer can retain a source's premise, adapt its method and reject its proposed generalization.

For a proposed improvement, explain which limitation it overcomes at comparable application effort and what it costs elsewhere. For a retained or selected line, show why it belongs on the front for this use and explain any trade-off accepted. If you claim the whole front, account for exclusions as well as for the answers you retain (C.18 §4.4). More sources, a later date, a wider deployment, institutional praise, or a longer review cannot replace that comparison.

**Source gaps and the lightest sufficient evidence.** If the sources leave a gap, identify the rival, counterexample or support still needed. If the comparison is decisive only for a narrower purpose, state what qualifies there and what remains open elsewhere. Do not fill the section with a current standard or recent paper. Use `F.1` for a sufficient question-relative cut and its SoTA-specific role branch. Use `F.0.2` only when the conclusion needs cross-source synthesis. Use a broader `G.2` pack only when repeated refresh or a wider claim justifies that cost.

**Evidence and relation discipline.** Reuse an existing `G.2` pack's exact ClaimSheet, corpus-ledger, Bridge rows, and source roles instead of forking a second narrative. Inherit non-conflicting comparison content from an accepted `DRR` and its source materials while keeping the `DRR` as the decision and placement record.

For an obtaining semantic Bridge, identify the two exact `F.17` local senses, the `F.9` relation, and a separate bounded-use claim; otherwise leave that relation unasserted. Keep numeric comparison under its applicable ComparatorSet or CG-Spec without hidden scalarization.

**Writing guidance.** Lead each row with the practice question and practical choice. Name the selected line and serious alternative, state the defect and pattern change, then give source roles, limits, and reopen condition. Complete sentences are preferred to tag lists. External terminology or tooling stays out unless the comparison itself needs it.

#### E.8:11.1 - SoTA alignment for this pattern (E.8 self-echo)

**What do these comparisons establish?** Take the choice of a way to test a claim about the current front. Billy Vaughn Koen, *Discussion of the Method* (2003, pp. 42–43, 46–48, 57–58), distinguishes the heuristics an engineer has from the state of the art and discusses how engineers choose heuristics. We adopt the need to examine the practice available at the time of the choice. The comparison on several scales in §11 is an FPF construction (A.19.CPM §4, C.18 §4.4).

For a finite set of eligible answers with settled comparisons, we want to retain every undominated answer and exclude every dominated one. How far will a comparison with one eligible benchmark take us?

* Reject only answers the benchmark dominates. Every rejection is justified, so every undominated answer survives. Two survivors may still differ enough for one to dominate the other.
* Start again and keep only answers that dominate the benchmark. This can discard an undominated answer that offers a different advantage at a cost. It can also keep an answer dominated by another survivor.

Both shortcuts can retain a dominated answer for the same reason. Suppose a first improvement dominates the benchmark and a second dominates the first. Under the same transitive comparisons the second dominates the benchmark too. Both improvements pass either test against the benchmark. With the rule in §11 each rejected answer has a dominating rival and every retained answer has been shown to have none. Comparing every pair would give the same result. To check a single proposed member, we can often stop sooner. One dominating rival settles a rejection. To establish membership, rule out dominance by each rival. There is no need to rank the rivals against one another.

The result covers the set compared. An eligible answer missing from a collection may itself belong on the front or may displace an apparent winner. Reopen the comparison when the question, available solutions, effort or evidence changes.

The rows below explain choices among the approaches named in each row. They give the limits of the sources and the places where the argument changes the pattern. They leave open whether a further teaching or writing method could achieve the same result with less effort.

| Practice question | Proposed practice | Serious alternative or default | Defect overcome and pattern mutation | Source roles and limits | Reopen condition |
| --- | --- | --- | --- | --- | --- |
| How should a pattern text remain teachable while retaining a stable reusable shape? | Iba's practitioner pattern-writing line is the best-known candidate here. Start from a recurring problem, forces, a usable solution, illustration, and consequences, then make the sequence readable as a whole. | A form-only template that rewards headings and compressed bullets is the serious default. | The default can be structurally complete yet unusable. **Adapt:** `E.8:4.1`, Archetypal Grounding, recognition text, and `CC-SG.2/13/17` require the reader to be able to recognise and justify a first action from the explanation. Work through an application that helps the reader follow the reasoning (E.7 §4). | Takashi Iba, *How to Write Patterns: A Practical Guide for Creating a Pattern Language on Human Actions* (PLoP 2021), supplies practitioner writing guidance, not FPF ontology or evidence that one skeleton fits every pattern. E.8's extra checks and typed boundaries are FPF-local adaptations. | Reopen if a stronger current pattern-writing comparison shows a lower-effort form that preserves the same recognition, action, grounding, and consequence value. |
| What evidence should distinguish pattern validation from a favorable review or folklore count? | Riehle, Harutyunyan, and Barcomb's 2025 handbook method is the best-known candidate for the bounded pattern-discovery and validation question because it makes claims, research methods, cases, and evidence limits explicit. | Ad hoc expert approval and the rule of three are the serious defaults. | The defaults hide what was tested and overstate a small positive history. **Adapt:** E.8 separates a canonical seed from maturity, requires worked grounding and explicit evidence use, and routes quality claims to independent `E.21` results; **reject** a universal research programme for every small pattern. | Riehle, Harutyunyan, and Barcomb, [*Pattern Discovery and Validation Using Scientific Research Methods*](https://doi.org/10.1007/978-3-662-70810-1_6) (2025), supplies a rigorous validation branch but does not validate E.8. It is neither an admission decision nor a universal minimum case count. | Reopen if stronger current validation practice changes the evidence needed for a maturity claim or demonstrates a cheaper method with equivalent limits and replayability. |
| When does a narrower or domain-specific contribution deserve a separate pattern or framework boundary? | Combine evidence of a difference in use with the 2022 systematic comparison of product-line scoping approaches. Compare use in the same situation, reusable contribution, what the family promises, organisational conditions, evidence and maintenance. | Label-only specificity and a full software-product-line process are the serious alternatives. | A label can mint empty specialization, while the full process adds software-specific machinery before value is known. **Adapt:** `E.8:4.1.3` tests the same situation at comparable effort and routes a material family change to `E.4.DPF.DA`; **reject** feature ontology and action change as sufficient proof of worth. | Marchezan de Paula et al., [*Software product line scoping: A systematic literature review*](https://doi.org/10.1016/j.jss.2021.111189) (2022), is the scoping synthesis; Riehle et al. (2025) supplies actual-use pressure; Chuprina et al., [*Towards an Approach to Pattern-based Domain-Specific Requirements Engineering*](https://arxiv.org/abs/2404.17338) (2024), is bounded proof-of-concept evidence, not a universal grammar. | Reopen if current scoping or pattern-validation evidence changes the action test, the family-boundary variables, or the evidence needed for warranted retention. |
| How much explanation should a prepared or less-prepared reader receive for one use? | Preparation-sensitive assistance for human learning, combined with use-bounded access to a complete account. For AI work, selective loading is a current engineering option whose adequacy must be checked for the actual task. | A short problem–solution pair for every reader, or requiring every reader to consume the complete body. | **Adapt:** §4.2.1.1 develops missing instructions by following required results back to their supplying operations, makes the reusable connection available in the form the audience can use and examines a consequential variation when the commission includes adaptation, and preserves that contribution in a sufficient connected reading. Action-changing conditions stay available before reliance, and successful reconstruction is qualified by its actual inputs. The synthesis is an authoring rule, not a demonstrated universal optimal length. | [Tetzlaff et al., 2025](https://doi.org/10.1016/j.learninstruc.2025.102142) supports preparation-dependent assistance in human instruction, with population and domain limits. [Anthropic, 2025](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) supplies selective-context engineering guidance, not a validation of this rule or a guarantee of lossless compression. Human results are not transferred to AI by analogy alone. | Reopen when a shorter path loses a required relation, a return fails before consequential use, preparation changes, or a tested alternative preserves the same use at lower total burden. |
| When should an example, including a continuing case, shape the explanation? | Choose the required relation and reader operation first; select explicit correspondence and consequential comparison with preparation and task in view. | A familiar running case used for every new question, or replacing that default with compulsory variation. | **Adapt:** §4.2.1.3 makes continuation conditional on its contribution, restores general scope after case-led discovery and tests the promised account rather than case presence. **Reject:** a universal preference for one continuing example or a universal example count. | [The 2025 problem-selection experiments](https://doi.org/10.1016/j.cedpsych.2024.102328) found that ambiguous single examples can reinforce misconceptions even alongside explanations in short factorial-design and h-index lessons. [Cao and Carvalho, 2026](https://doi.org/10.1007/s10648-026-10169-w) found that initial instruction changes the comparison between retrieval and worked examples; varied worked examples did not outperform repeated ones in their artificial-rule tasks. Neither tests a universal running-case policy or AI authorship. This is a bounded authoring synthesis, not a measured learning guarantee. | Reopen when the reader recovers only the story, a necessary relation cannot fit the case, or comparable use shows another arrangement preserves the content with less burden. |
| What work should a question leave to the reader? | Help learners explain a step they can investigate. Compare with a worked explanation on its own. | Turn each gap noticed by an expert into a question for the learner. | **Adapt** the guidance in §4.2.1.2. Work out how to get and use the answer before deciding what to ask. Let the learner attempt an assigned discovery before showing it. | [A review of mathematics learning](https://doi.org/10.1016/j.jmathb.2024.101192) distinguishes immediate gains from more limited evidence for later transfer. [Barbieri et al.](https://doi.org/10.1007/s10648-023-09745-1) found a smaller advantage for worked examples in studies with prompts for self-explanation. That comparison between studies cannot predict the effect of one prompt in a particular passage. | Revisit the choice when readers can answer the question but cannot find the occasion to use the method on their own, or when the prompt displaces needed instruction. |
| How should a title support first selection while retaining a working vocabulary? | Descriptive topic/purpose cues combined with a familiar technical name when the intended audience uses it. | A solution-evoking name alone, or a universal problem-shaped rename. | **Adapt:** §4.1.5 derives the title from the whole working question and Solution, compares neighbors, and preserves an open first choice and expert finding. A sufficient title is retained. | [W3C headings and labels guidance](https://www.w3.org/WAI/WCAG22/Understanding/headings-and-labels.html) supplies the descriptive cue function. [Meszaros and Doble, Evocative Pattern Name](https://people.cs.pitt.edu/~chang/231/8pattern/LANGUAGE/C3.html), is a historical anchor for conversational vocabulary and unfamiliar-reader interpretation. Neither measures an FPF title effect. | Reopen when actual selection or re-finding loses a useful distinction, or a cheaper cue preserves it. |

