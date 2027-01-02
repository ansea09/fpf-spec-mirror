---
chunk_kind: "child"
pattern_id: "G.2"
pattern_title: "Harvest and Synthesize SoTA for a CG-Frame"
section_id: "G.2:5"
section_title: "Archetypal Grounding (System / Episteme)"
source_path: "FPF-Spec.md"
output_path: "by_section/G.2/G.2__006_archetypal-grounding-system-episteme.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "G.2 — Harvest and Synthesize SoTA for a CG-Frame"
  - "G.2:5 — Archetypal Grounding (System / Episteme)"
line_start: 159495
line_end: 159537
dependencies:
  - "A.10"
  - "A.19.DECLARED-SUBSTRATE-INTERPRETIVE-VIEW"
  - "A.6.P"
  - "B.3"
  - "C.18"
  - "C.19"
  - "C.21"
  - "E.10"
  - "E.19"
  - "E.8"
  - "F.17"
  - "F.9"
  - "G.0"
  - "G.1"
  - "G.10"
  - "G.11"
  - "G.13"
  - "G.3-G.5"
  - "G.6"
  - "G.7"
  - "G.Core"
keywords:
  - "BridgeMatrix"
  - "DeclaredSubstrateAtlasView"
  - "FlowRecord"
  - "GammaEpistSynthId"
  - "SoTA Synthesis Pack@CG-Frame"
  - "SoTA harvest"
  - "SoTAPaletteDescription"
  - "Tradition"
  - "TraditionAtlasView"
  - "TypedSetViews"
  - "palette-first"
  - "state of the art"
  - "synthesis"
---

### G.2:5 - Archetypal Grounding (System / Episteme)

| Question for each comparison | Behaviour of a `U.System` | Claims in a `U.Episteme` |
| --- | --- | --- |
| What must the synthesis distinguish? | A team compares robust and learned controllers for the same vehicle under a declared operating envelope. A scenario generator supplies a run ending in collision. | A report claims a proof excluding collision on every run admitted by its model. Which conclusion does the run put in question? |
| Which premises matter? | Check whether the vehicle with that controller can follow the generated transitions under the allowed disturbances. To challenge an unconditional guarantee within the envelope, establish that this is a possible run there. | Check whether the actual assumptions and transitions of the cited model admit the run. If they do, the run refutes the stated universal conclusion under those assumptions. If they exclude a possible vehicle run in scope, investigate the claim that the model covers that use. |
| What should the team keep? | The possibility of a collision alone does not give its probability. For a limit on the risk of collision, compare the probability or bounds on it with that limit under the specified conditions. Keep the comparison criteria and any trade-offs the evidence leaves unresolved. | Keep parallel Claim Sheets with exact sources, editions, claim regions, EntitiesOfConcern, comparison bases, evidence and freshness. Cite an F.9 Bridge and loss only for an actual relation. A card or matrix can represent the established result. |

#### G.2:5.1 - Count one pack under a declared basis

The following four hypothetical entries extend the control-stack example in §5. They illustrate how to count coverage under two different policies.

| Entry and distinct claim region | Lineage | Declared family unit |
| --- | --- | --- |
| e1: robust controller's operating-envelope claim | robust control | method M-R |
| e2: that family's distinct disturbance-rejection claim | robust control | method M-R |
| e3: learned controller's adaptation claim | learning-based control | method M-L |
| e4: scenario generator's counterexample-generation claim | formal verification | generator G-S |

For the question “which control-method families can be selected?”, policy P-method counts method families only and equates entries exactly when they name the same declared method-family unit. The classes are {e1,e2} and {e3}: count 2, below k=3. Additional cards for e1 or citations for M-R leave the count at 2.

For the different question “which method and scenario-generator families can support building and evaluating this control stack?”, policy P-combined includes the three declared units M-R, M-L and G-S. Its overlap rule merges repeated references to one unit; these three units are stipulated distinct and G-S is not also M-R or M-L. Count 3 meets k=3 for that receiving purpose. This is not a passing method-only judgement and cannot be substituted after P-method fails. If one generator also qualified as a counted method, the overlap rule would have to resolve it before the count.

Four claim regions remain four material entries. The example independently has three lineages, so its two-lineage and three-material-entry pluralism duties pass under the stated facts in both policies. With no counted-family basis, family coverage is unassessable even though that pluralism result remains available. A justified k=2 override for P-method changes its threshold result while leaving its count at 2 and those independent duties unchanged.

G.1 M2 and the G.3–G.5 consumers cite the chosen pack judgement with its purpose and policy; they do not reconstruct a more convenient count from the cards.

If no other eligible families exist in the bounded population, the team can finish the coverage report with the failed method-only gate. If a relevant source region remains unexplored, apply step 8 of §4.3.

If e1's operating-envelope claim is revised, locate the changed source and claim in the ledger. Use the family card and handoff manifests to identify M-R and its affected consumers, then re-examine the claim and the comparisons that depend on it. The new report does not add a family. Under the same counting policy the method count stays two while both original families still qualify and no other one enters.

**Does a new calibration change the density?** Three obtaining directed relations in a fixed set of 100 compared cells give a density of 3 obtaining directed relations per 100 compared cells. Changing a CL label while relation truth, population and admitted-use qualifier remain fixed leaves the density 3. A fourth calibration row labelled CL=2 with no obtaining relation adds nothing. If a use condition actually changes which relations qualify, restate that changed population before comparing densities.

#### G.2:5.2 - When more studies of a success cannot settle who made the choice

A teacher educator wants to know which parts of a lesson prospective teachers can design for themselves. Suppose a review admits only comparisons in which the researchers choose the journal extracts for the teachers to rate. Every rating could be well justified. Collecting even the last of these comparisons would still leave us without an observation of teachers choosing the material.

Start with the worksheet in [Glogger-Frey and colleagues, preparation phase](https://link.springer.com/article/10.1007/s11251-022-09577-6). The researchers supplied the same four learning-journal extracts to both groups. One group of prospective teachers had to contrast and rate the extracts, devise criteria and check whether these distinguished all four. The other studied the supplied ratings and criteria. Choosing the material and devising the criteria were different contributions. The worksheet shows which choices were left open. To credit a teacher with making one, examine their response.

**Change the review.** Trace each choice to what the teachers received and what they contributed. If the reports distinguish the choices but our category “invention” groups them together, separate them and read the reports again. If the review admitted only comparisons on material selected by researchers, keep the original question about independent design. Where the search may be extended, ask how teachers choose examples and seek occasions on which they could do so. Include failures and cases where the opportunity went unused. Keep the earlier findings on criteria and record the new selection rule and search. A commission confined to the original corpus can end with the limit on attribution.

**Use the result to design a study.** Try the two criteria used to vary the extracts in the study. Assess how thoroughly the pupil developed the idea and whether they worked it out themselves or copied it from the lesson. Before the exercise, apply both criteria to the available extracts. Look for a pair where the one judged better by the first criterion fares worse by the second. Check what evidence the teachers could use for both judgements. A match with the lesson text may leave open how the pupil arrived at the idea. If the evidence is insufficient or no pair shows the reversal, change the material or the task before using it to test this choice. Assemble a collection from which several pairs could be drawn, including the pair you found and one that shows no reversal. Check whether the order, labels or earlier examples already suggest which extracts to choose (C.39.SMS §5.3). Give the teachers access to the collection and the evidence. To see whether they look for a contrast on their own, let them select material for a lesson before supplying the criteria or suggesting a comparison. First look for evidence in work already done under those conditions. If a new observation is needed, retain the teachers’ first choices and any comparisons or rejections that led to them. Ask about their reasons afterwards. A pair can show the reversal even if the teacher selected it for another reason. To credit an independent search for that contrast, look for evidence that the difference in rankings guided the choice before the question was asked. If the criteria are already part of the job, check how the teachers used them before anyone asked for a contrast. To find out whether teachers can expose a disagreement once asked, give them both criteria and ask them to choose and justify a pair the criteria rank in opposite orders. This is a proposed exercise. How teachers perform it remains to be seen. [C.39.SMS §5.1](https://fpf.tools/C.39.SMS:5.1) develops the reasoning behind the two review methods and the new exercise.

