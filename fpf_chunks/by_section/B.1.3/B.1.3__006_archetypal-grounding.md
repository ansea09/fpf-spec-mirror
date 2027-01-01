---
chunk_kind: "child"
pattern_id: "B.1.3"
pattern_title: "Knowledge Aggregation (Γ_epist): Synthesis and Target-Scheme Compilation"
section_id: "B.1.3:5"
section_title: "Archetypal grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/B.1.3/B.1.3__006_archetypal-grounding.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "B.1.3 — Knowledge Aggregation (Γ_epist): Synthesis and Target-Scheme Compilation"
  - "B.1.3:5 — Archetypal grounding"
line_start: 47944
line_end: 48005
dependencies:
  - "A.1"
  - "A.10"
  - "A.12"
  - "A.14"
  - "A.15"
  - "A.15.1"
  - "A.15.PROD"
  - "A.6.1"
  - "A.7"
  - "B.1"
  - "B.1.1"
  - "B.1.2"
  - "B.1.4"
  - "B.1.6"
  - "B.2"
  - "B.3"
  - "C.11"
  - "C.11.DUA"
  - "C.19.2"
  - "C.2"
  - "C.2.1"
  - "E.17"
  - "E.24.PUB"
  - "F.9"
keywords:
---

### B.1.3:5 - Archetypal grounding

#### B.1.3:5.1 - Episteme — **Heterogeneous evidence into a guidance statement**

This is an evidence-composition case, not a clinical recommendation. The receiving question concerns a treatment's pain outcome for an identified acute low-back-pain population within six weeks. The population and outcome, not a label or taxonomy operation, identify the subject.

* **Inputs:** `E₁` is a randomized trial, `E₂` an observational study, and `E₃` a mechanistic model. Retain their designs, findings, uncertainty, assumptions, and scope. A bare “R=0.84/0.55/0.60” list has no declared common quantity here and cannot support a numerical aggregate. Likewise, “medium/wide/narrow” is not a substitute for ClaimScope.
* **Synthesis:** record the source findings and the protocol, dataset or analysis details on which the synthesis relies. Include carrier information when the receiving use needs it. Establish any dosage or outcome mapping from its measurement basis; units named mg and IU do not themselves establish a conversion. Keep chronic cohorts and different outcomes separate unless a warranted transport relation supports the receiving claim.
* **Necessary-premise case:** if the proposed inference requires an outcome mapping that is unsupported, withhold that mapped inference. Retain the trial's narrower source-scale conclusion rather than discard every source.
* **Complementary case:** a limited `E₂` may help assess a confounding explanation left open by `E₁`; `E₃` may constrain a mechanism without establishing the clinical effect size. Explain those contributions and their limits. The minimum of three unexplained scores neither captures them nor defeats the existing trial conclusion.
* **Dependence case:** if two reports reuse a cohort or share an outcome-measurement bias, do not count them as two independent confirmations. Different designs alone are insufficient to establish different biases.
* **Contrary-result case:** a credible `E₂` result conflicts with `E₁` in an overlapping subgroup. Keep the disagreement. Different baseline severity is a possible explanation only to the extent supported by the sources. Narrow or qualify the guidance claim; do not average the conflict away or call it an uninformative study.
* **Completion:** return the bounded guidance statement with its distinct supporting contributions, contrary result, scope, and unresolved interpretation. No common quantitative model has been supplied, so no aggregate R is returned. Whether another study is feasible and worth its total burden is a separate question (C.11.DUA §4.2). Use C.19.2 for the effort of applying a method and C.11 for a choice among options. This synthesis can finish without choosing a study.

**Completion of the case.** Use the following invented findings only to illustrate the synthesis. `P` is the trial's enrolled acute low-back-pain cohort; `S` is its identified high-baseline-severity subgroup. `E₁` reports lower pain at six weeks with intervention X than with its comparator, both in P and in S. Suppose the authors of `E₂` use a separate observational cohort to estimate that six-week contrast for S. The comparison assumes their transfer to S is warranted. In this constructed case, its reported uncertainty interval excludes the range of benefit supported for S by `E₁`. The estimates disagree on the size of the effect in S. Both could still indicate benefit. The designs and enrolled people differ, and the sources have not resolved confounding or another explanation of the difference. `E₃` supplies a mechanism compatible with benefit but no clinical effect estimate. No common quantitative support model is available.

The resulting guidance statement is: “The trial supports lower recorded pain at six weeks for X versus its comparator in P. The trial and the observational estimate disagree about the size of the six-week contrast for the target subgroup S. Report the two subgroup estimates with their respective designs. As a possible explanation of benefit, the mechanistic model E₃ shows how the effect could occur while leaving its size and the conflicting subgroup findings unresolved.” The source-contribution account retains all three contributions.

A supported explanation of the disagreement or a corrected source result reopens the affected claim. A request for another population opens a separate question and synthesis. Identify the new claim, its subject and scope (C.2.1; A.2.6), and establish the evidence or warranted transport needed for that use. The request alone leaves the result for P unchanged. This is a completed bounded synthesis of the fictional findings, not advice to use X.

For **Γ_epist^compile**, map the retained claims into the journal's scheme, carry the same limitations and any justified recalculation, and preserve the source-contribution account with any SCR or carrier-integrity details required by the receiving use. C.2.1 identifies the target-scheme episteme “Guidance Statement v1.0”; later journal publication remains a separate occurrence.

**Can we credit the compilation?** The name of the journal alone leaves its interpretation rules open. Suppose a researcher shows how the team mapped the outcomes of anonymous records under those rules. The editorial office’s work history establishes that it compiled the statement even though the editor of one entry is unknown. “The engineer compiled the guidance” would require evidence about that engineer’s work. The office’s contribution and the researcher’s explanation do not establish it (§4.2).

#### B.1.3:5.2 - Episteme — **Controller proof and a real protective function**

* **Inputs.** The team designs the controller's behavior as [acceptance tests](https://fpf.tools/SYSE.2:4.0). The team also has a hazard analysis, test logs and a proof of controller property P under assumptions A. If an earlier specification records an obligation, keep its scope and authority. Preserve each source's formal basis and support. No common R scale follows from the labels or formality levels.
* **Formal receiving question:** “Does A entail P in the stated model?” Retain the valid proof and its assumptions as the useful result. An empirical study is not needed to turn that result into an invented empirical R; F describes the expression properties; the probability that the actual controller is safe needs its assurance basis.
* **What reaches the installed system?** Suppose a recorder must preserve the last complete measurement when the next write is interrupted. The controller must select the address of that record. The proof establishes that selection under A. A trial that compares only the selected address with the model's prediction can pass even if the write also damages the previous record. In the recorder test, interrupt the write and read the selected record back. Compare it with the last complete measurement. If it differs, the controller's selection may still be right. Check which writes can affect the retained data (§4.4, rule 7).
* **How far does the proof reach?** Establish that the installed controller implements the model under the conditions of use. If the logs reveal a case outside A, the theorem A ⇒ P still holds. Use other evidence to check protection in that case. A successful read in one trial establishes that result for the trial. To rely on it across interruptions, establish what covers the other writes and interruption times.
* **Threshold case:** a receiving acceptance clause requires a justified probability of at least 0.95 for the real protective function. Substituting a high F or its rescaled value cannot meet it. A declared ordinal checkability comparison remains usable as an ordinal comparison. Acceptance can follow from a justified lower bound at or above the threshold. An upper bound strictly below it establishes failure to meet the clause. Where neither conclusion follows, return the narrower formal result and identify the unresolved system assurance.
* **What is already ruled out?** Suppose the recorder can recover the last complete measurement only by selecting its address and reading the intact record there. For the population of interrupted writes covered by the clause, suppose the probability of selecting that address is 0.9 and the probability that the record there stays intact is also 0.9. Under independence the probability of both is 0.81. The function can succeed only when both hold, so its probability is at most 0.81. This rules out even a proposed threshold of 0.85. The probability of success equals that of the conjunction exactly when the probability of failure with both conditions present is zero. Without independence the probability of both lies between 0.8 and 0.9. Even one necessary condition with probability 0.9 rules out the 0.95 threshold. The formal proof remains available under its own assumptions.
* **What would suffice?** Consider the proposed threshold of 0.85 separately, with the same marginal probabilities but without assuming independence. Suppose joint observations and an applicable argument establish an overlap of at least 0.88. Then a conditional failure bound of `1 − 0.85/0.88 = 3/88` within that overlap would suffice. A bound of 0.03 there gives at least `0.88 × 0.97 = 0.8536`. This lower bound alone would leave 0.95 open. The upper bound of 0.9 from either necessary condition rules it out. A failure rate measured on a different mix of writes would need grounds for transfer (§4.3).

For **Γ_epist^compile**, map the retained claims to the certification scheme. Where local meanings differ, identify source and receiving `SchemeSenseCell` values, test the F.9 Bridge, state the bounded certification use and permitted loss, and establish relied-on use separately. C.2.1 identifies the resulting episteme. Certification, authorization, a publication occurrence, and system protection remain separate claims.

To make the target choice explicit, fix `S_cert` with two interpretation rules: “proved under A” states `A ⇒ P` in the named model; “protection established in service” states that the installed system delivers the protective function in the named operating conditions. The proof input can be compiled into the first statement with A retained. It cannot supply the second statement without the model-to-world and assurance basis already identified above.

Reformatting the document that describes these two rules leaves `S_cert` unchanged. If another target reads “proved” as an unconditional claim about the installed system, that is a different scheme: the earlier mapping of the proof is inadmissible there, while the original theorem remains available.

Selecting that target within one replaceable-scheme argument also requires the declared range membership; matching its document format establishes neither membership nor an admissible mapping.

#### B.1.3:5.3 - Knowledge composition and system aggregation

| Aspect | Knowledge composition (B.1.3:4) | System aggregation decisions (B.1.2:4) |
| --------------- | ---------------------------------------------------------------- | -------------------------------------------- |
| What is combined? | Claims, models, datasets and arguments, with their provenance and semantic relations | Proposed or established relations among parts and material portions, their assembly and contributions across the boundary. Use the aggregation or inference rule for the particular characteristic of the whole (B.1.2 §§4.1–4.4) |
| Conservatism | Support roles, dependence, and mapping limits under the named B.3 model; no invented aggregate | Use WLNK where the physical model warrants a weakest-part bound. For alternatives, check what can disable them together and who can engage a working one in time |
| Fit | Semantic mappings and their calibration evidence, with a separately warranted receiving use | Interfaces, crossings and compatibility choices under B.1.2:4.3 and their relation rules |
| Order/time | Argument order; C.2.1 episteme identities and edition relations; A.14 proper temporal restrictions; B.1.4 aggregation of recovered order or temporal relations | A.15.1 for assembly Work and its temporal parts; A.14 for proper phases of enduring carriers; B.1.4 for aggregation of recovered order or temporal relations |
| Work/cost | Resources spent in synthesis, compilation or validation Work, aggregated under B.1.6 | Resources spent in assembly or operation Work, aggregated under B.1.6 |

**Example of a lost distinction.** In [B.1.2 §5.0](https://fpf.tools/B.1.2:5.0) a team needs a test at a particular input. Suppose now that two laboratories each report separate tests at 9 and 10. Each record identifies the version, input and result. For this version the developer needs a report on **each input**, from either laboratory. An editor groups the records by laboratory. The recipient now checks for a report from **each laboratory**.

With all four records, or after any one withdrawal, both checks succeed. Suppose both records for 10 are withdrawn. Both laboratories are represented but the developer must recover a result for 10. Withdrawing both records from one laboratory would leave both inputs covered yet fail the recipient's check. Two withdrawals are necessary and sufficient to expose a difference. If withdrawals are by laboratory, either laboratory covers both inputs. The recipient's rule requires both laboratories. Losing one laboratory now separates the accounts in one event.

**Back to the transfer.** Keep the link from record to input when reports must establish input coverage. The recipient can regroup the records even if the publication sorts them by laboratory. If a fresh test is needed, use B.1.2 §4.3 to decide whether the recipient can secure that test. If the test ran, establish separately whose result informed the decision.

**Could the notice give counts alone (§4.5)?** The two minimal losses for the developer are both records for 9 and both for 10. Exchanging laboratories at the same input preserves this family. Report the number withdrawn at each input. Either count reaching two defeats coverage. Counts by laboratory alone can conceal that failure. If each laboratory withdraws one report, both could have withdrawn 9, or one could have withdrawn 9 and the other 10. Exchanging the inputs at just one laboratory changes the family.

Now require all four reports. Each single withdrawal defeats coverage. Any exchange permutes the four minimal losses, so the total number withdrawn suffices. Return to the original question if a recipient needs to recover a particular test result or attribute it to a laboratory.

