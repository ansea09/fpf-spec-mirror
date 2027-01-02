---
chunk_kind: "child"
pattern_id: "B.5.2.1"
pattern_title: "Instrument Abductive Hypothesis Generation with Novelty–Quality–Diversity (NQD)"
section_id: "B.5.2.1:4"
section_title: "Solution — NQD-Generate and its C.18 records"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.2.1/B.5.2.1__005_solution-nqd-generate-and-its-c-18-records.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "B.5.2.1 — Instrument Abductive Hypothesis Generation with Novelty–Quality–Diversity (NQD)"
  - "B.5.2.1:4 — Solution — NQD-Generate and its C.18 records"
line_start: 57861
line_end: 57908
dependencies:
  - "A.17"
  - "A.18"
  - "B.4"
  - "B.5"
  - "B.5.2"
  - "C.11"
  - "C.17"
  - "C.18"
  - "C.19"
  - "G.5"
keywords:
---

### B.5.2.1:4 - Solution — **NQD-Generate and its C.18 records**

**Creative abduction.** *What surprises me or now seems possible? Where could the difference arise? What do even my rivals assume? What other mechanism, interaction or choice of evidence could account for it? What would each predict for the same change within reach? Which differences must survive selection? What would I pursue with the next unit of effort?*

**Method name (Plain/Unified Tech).** *NQD‑Generate* — a **U.Method** that, given (i) a **HypothesisSpace** and (ii) a **CharacteristicSpace** with a **CoverageGrid**, returns a *finite* candidate package: a **front over the eligible candidates assessed in the run** under the declared `DominanceSet`, with any archive or tie-break telemetry required by the active policy or receiving use.

**Minimal signature.**

* **Inputs (declared in MethodDescription):**
 `HypothesisSpace`, `CharacteristicSpace`, `Seeds?`, `Budget (time/compute)`, `EmitterPolicy` (**E/E-LOG policy id**), `QualityMeasures (Q components)`, `NoveltyMetric?` (required when generation, comparison or retention uses novelty), `CoverageGrid/Granularity`, `CellCapacity K? (default=1)`, `EpsilonDominance ε? (default=0)`, `TieBreakPolicy? (S/I)`, `DedupThreshold?`, `Policy(TimeWindow)`, `DeterminismSeed?`

* **Outputs:**
  CandidateSet = {h_i: (desc_i, Q_i, N_i?, D_i?:=ΔDiversity_P(h_i | R_i), S_i?, UseValue_i?), genealogy_i?, provenance_i (including **policyId** from E/E-LOG and, when a DHC coordinate is consumed, **DHCMethodRef.edition** and the other active fields of C.21's `DHCReplayBasis`)} where `Q_i` is a vector and `provenance_i` captures generator settings and evaluation sources.

The coordinate entries cite the constituted results used. For an addition score, identify the retained baseline `R_i` for that candidate and decision. Competing additions to one starting archive can share a baseline. A later admission in a sequence may be assessed against a changed archive. When illumination is reported, carry IlluminationSummary separately as a report about its declared retained set. Unused optional readings need not be produced. If Use-Value is present, identify its objective or acceptance criterion and scope. For a gain claim, also identify the baseline and comparison or counterfactual Method; for a predicted reading, identify the model edition and assumptions under C.17.

`N`, `D`, `S`, and `I` are archive, tie-break, telemetry, or policy-promoted signals by default; only the declared `DominanceSet` enters the front. `Use-Value` is decision-side/supporting unless the Context declares it inside the active `Q` tuple / `DominanceSet`; when it is only recorded as a side measure, keep it outside dominance.

**Choosing the spaces for the commission.** A comparison of supplied hypotheses on agreed coordinates can use those inputs directly. If you are asked to design the search, begin with the finding, difficulty or expected effect to explain. For one finding, trace the work that might produce it and how the result could reach the report. Try varying an input to either process. If no contrast emerges, compare which steps the proposed explanations rely on ([B.5.2 §4.2](https://fpf.tools/B.5.2:4.2)). Follow the work from the components and their interaction through to what gets observed. Where could the contrast arise? Choose operators that can express the resulting alternatives. Could two permissible candidates receive the same proposed scores while explaining different observations or implying different answers to a question the recipient must settle? Preserve the relevant prediction or mechanism in the candidate account. Add a descriptor or comparison coordinate when the archive or the ordering must use the distinction.

**Generate a rival by moving the point of difference.** Where does your explanation first make two outcomes diverge? Keep that operation the same on both sides. Work back to a difference in what reached it, then forward to a difference in how its output was used, corrected or selected for observation. Derive both outcomes under each account. Try an interaction where either change alone leaves the contrast unexplained.

**How could two mechanisms work together?** Follow the effect of the first to an input, opportunity or constraint of the second. Construct a rival in which the first has the same effect after the second has finished using that contribution. What can you hold fixed while changing whether the effect arrives in time? Derive what would differ at the point of use, even if the final totals agree. If you cannot vary the timing, seek an observation there (§10).

**Choose a difference worth keeping.** Start with contributions that have always arrived together. Could you supply one without the other? Try changing each in turn while keeping the other fixed ([§10.1](https://fpf.tools/B.5.2.1:10.1)). What would each account predict for the same substitution? If dropping a rival would make a risky action look safe, keep its prediction. If every account allows success and failure, the bare outcome can still affect relative plausibility. Look for an intermediate effect on which they disagree. When the proposed change also alters which work gets observed, compare from before that selection. An action that works under every live account may already settle the choice.

**What must the grid preserve?** An archive can retain a disagreement about a trial even after it loses a particular explanation. Decide which of the following the next investigator needs. Use the predictions for the *same* trial under the *same* conditions. For the calculation, take a finite nonempty set of rivals with one definite prediction each for every trial in view.

* **Substitute any member of a cell for another.** Group rivals by their complete lists of predictions. Two rivals in one cell must agree on every trial if the cell alone must supply the prediction for either. A disagreement identifies the trial that defeats the grouping. Agreement throughout suffices for this use.
* **Keep each prediction available on each trial.** Suppose a positive number of distinct rivals will be kept from each occupied cell. The numbers are fixed, with free choice within and across cells. For a given trial and prediction, try filling each cell entirely with rivals that predict something else. If every cell can be filled, that prediction can vanish. If even one cell has too few alternatives, the prediction must survive. Repeat for every prediction required on each trial. If one account must fit a whole series, use each rival’s list of predictions for that series as one outcome and repeat the filling test with those outcomes. Where some combinations of trials cannot be run together, use the series that can occur. A different survivor for each reading may leave no survivor for the series.
* **Keep the possibility of finding a disagreement.** For a trial on which the rivals differ, list for each cell the predictions that **alone** could fill its places. If a prediction appears on every list, the archive could look unanimous. Otherwise unanimity is impossible. A common prediction would have to fill every cell. This determines whether every permitted selection still leaves a disagreement on that trial ([§10.1](https://fpf.tools/B.5.2.1:10.1)).

These tests concern predictions the retained candidates can still supply. To set the quotas, [work back from each loss to the groups that could prevent it](https://fpf.tools/C.19:4.0). If the policy restricts combinations, ask whether a permitted choice can actually realize the loss. If a rival allows several outcomes, establish what would distinguish the accounts before treating a shared observation as agreement. A question about *which rival* made a prediction, why it did so or how to vary its mechanism can require more than the predictions.

When a proposed change is still out of reach, [use the missing condition to design a way to bring it about](https://fpf.tools/C.39:4.3). If you cannot yet name an action, [look for another use of a familiar means](https://fpf.tools/C.39.INV:4.2). An explanation can remain a useful source of designs after another explanation wins the comparison.

**Strategy (notation‑neutral).**

1. **Seeding and constructors.** Declare the explanatory question, hypothesis space and permitted variation operators in the MethodDescription. Initialize with admissible seeds: known explanations, random draws under that grammar or prior hypothesis-bearing epistemes with their grounds and limits. State how each operator changes the explanatory claim. For replacement, identify the contribution that changes. For combination, give the assumption about how the mechanisms act together. When there are no seeds, use the declared finite enumeration or sampling rule. To devise one, take a step that could account for the finding. List alternative inputs, mechanisms or observation rules the subject permits there. For a first explanation follow one alternative forward to the finding and state what else would have to hold. Vary that account by substituting one alternative or combining compatible ones. Decide which combinations to enumerate or how to sample them under the policy and budget.
2. **Construct and assess.** Apply the selected variation operators to the seeds or retained candidates within the budget; record each resulting hypothesis and its parent/operator provenance. Then test candidate must-constraints for comparison and evaluate each required Q component. Keep an excluded candidate and its reason distinguishable from a candidate not yet generated. Maintain up to K retained entries per declared cell; obtain only the N, ΔDiversity_P and Surprise readings used under C.17, and any required retained-set illumination report. If a full cell would displace an incumbent, evaluate the archive with the proposed replacement when the question concerns its resulting coverage or dispersion. The admission rule itself may use another criterion, such as the performance of the two candidates in that cell. Apply the declared deduplication rule to the return for which it is valid. Keep distinct candidate identities or a way to recover them when the commission asks for every qualifying candidate. A common cell alone establishes only agreement on the cell descriptors.

   **Before dropping a candidate**, start from a variation the successor might need. If none is named, take an observation the candidate fails to predict or imagine a change in a condition it relies on. Follow the changed condition to a step that used it. Try adapting that step or varying its inputs and derive the resulting prediction, even if the original prediction still holds. For a failed prediction, work back to the step that produced it and try a replacement. Which earlier candidates can supply it? Work back through each available constructor to the inputs it needs together. Charge the work to recover them as well as the variation itself. Losing one candidate costs that opportunity if a feasible route used it and no remaining route fits the means and deadline ([C.40 §4.2](https://fpf.tools/C.40:4.2)). Test planned removals together. [Which inputs must you secure before you know which comparison will be needed?](https://fpf.tools/C.18:4.4.3) If recovery takes time, [which arrivals must you notice](https://fpf.tools/C.18:4.4.6)? An unchanged front can hide this loss.

   **When reopening a rejection**, recover what happened. A prediction may have failed, the comparison or archive may have excluded the candidate, or the test may have cost too much. Trace the changed observation or assumption to every explanation that relied on it. A cheaper test changes what can now be learned. Derive its discriminatory power separately (§10).
3. **Budget‑bounded loop.** Iterate until the budget or declared coverage-convergence condition is reached, or the applicable C.19 policy ends active exploration; report the front over the eligible comparison population under the declared `DominanceSet` and any applicable ε policy. To extend the front beyond that population, account for the remaining eligible possibilities under C.18:4.4. By default use the declared `Q` components. For policy exceptions and the treatment of `Use-Value`, see §5.
4. **Traceability.** Keep the generator settings, grids/metrics versions, seeds, policy, `TimeWindow`, filled cells and each exclusion’s reason recoverable in the generation and comparison account. Use C.18 for the archive and front returns. State how the final set was produced, including `ε`, `K` and deduplication. Keep any decision rationale required by the use in that account; reuse an adequate account.
5. **Algorithmic freedom (informative).** Implementations MAY use MAP‑Elites/illumination, novelty search with local competition, Bayesian/surrogate‑assisted search, or deterministic enumerations; a tolerance that defines dominance belongs to the stated comparator. When ε or a knee-point rule is used only to thin an already computed front, preserve that front and identify the thinned return separately. For a promised approximation, establish the stated error guarantee over its domain. A coverage guarantee needs an attainable representative within the promised tolerance for every outcome it covers.

