---
chunk_kind: "child"
pattern_id: "C.18"
pattern_title: "Open-Ended Search Archive and Front Stewardship"
section_id: "C.18:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.18/C.18__006_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.18 — Open-Ended Search Archive and Front Stewardship"
  - "C.18:4 — Solution"
line_start: 69418
line_end: 69764
dependencies:
  - "A.15"
  - "A.19"
  - "A.19.CPM"
  - "A.19.SelectorMechanism"
  - "C.16"
  - "C.19"
  - "C.30"
  - "C.36"
  - "C.40"
  - "E.18"
  - "E.18.1"
  - "E.23"
  - "G.11"
  - "G.5"
  - "G.9"
keywords:
  - "currentness"
  - "descriptors"
  - "exploration archive"
  - "generation history"
  - "lineage"
  - "non-dominated front"
  - "open-ended search"
  - "refresh"
  - "retained exploration value"
  - "telemetry"
---

### C.18:4 - Solution

**What can I choose now? What else could I build from a rejected variant? Which comparison might I have to make again or change? What would I have to keep or be able to get back, and when would I know to start?**

Follow a candidate from how you obtained it to what someone could do with it next. A proposed explanation can direct a test. A design can supply a part for a different design. In either use, work back from the next operation to the contribution it needs. What else could supply it in time? A better answer to today’s question can replace the candidate for that decision and still lack this contribution.

* To return the **front**, apply the current comparisons among eligible candidates. To keep an **archive**, choose material for the continuations you want to make possible. Test the proposed omissions together (§4.4).
* For a policy over live lines of work, compare what the next effort on each line could change and what it would displace ([C.19](https://fpf.tools/C.19:4)). To devise a new comparison, [change the task or the method](https://fpf.tools/C.40:4.6). Would keeping only the winners have left you that opportunity?

Distinguish what ran, what the run produced and measured, what you retained and what anyone used. For a persistent account use an adequate existing description or the forms below.

#### C.18:4.1 - Archive Record

```text
ExplorationArchiveRecord@Context:
  archiveRef:
  variantSetRef:
  descriptorMapRef:
  characteristicSpaceRef:
  distanceDefinitionRef?:
  retentionPolicyRef:
  retainedExplorationValue:
  steppingStoneUse?:
  lineageOrEditionPins:
  telemetryRefs?:
  currentnessAsOf:
  currentStatus:
  stopOrRefreshReason:
  nextGoverningRelation: applicable pattern locator | none when the current question is complete
```

Keep an archive account when later work depends on its policy, lineage, coverage, novelty, diversity or what the material could enable. Which contribution could advance a construction, extend a curriculum or open a different search? Establish selection and permission for work separately.

To explain a past selection, recover the policy and inputs in use then. Evidence of following the rule and enough information to derive its result can suffice. Before crediting a tie-breaker, establish that the choice reached that tie. Where several explanations still fit, give what you can establish. A reason found today can justify keeping the candidate now.

**What must survive a change in the test?** Which verdicts might the next developer need on earlier trials? Try to find two histories with the same proposed summary and other available evidence. If any proposed criterion gives different verdicts, keep a way to recover the difference while the evidence is available. To show sufficiency, derive every required verdict (C.29.1 §4.4).

For an inclusive upper limit on every observed value, compare the largest with that limit if a largest value exists. For a finite nonempty set under a partial order, check all maximal values (C.16.P §4.1). Every value lies below or equals at least one of them. This works for any new common limit on the same values. For a separate adjustable limit on each item, any one value could decide the verdict. Consider numerical readings with freely chosen inclusive upper limits. Set the other limits high enough to admit both records. At the position in question use the smaller of two different readings as the limit. To decide for arbitrary limits you must then be able to recover each value with its identity.

Which changes to the test are actually allowed? Seek two possible readings with the same summary and a permitted change separating their verdicts ([§6.2](https://fpf.tools/C.18:6.2)). If the limits have to move together, the separate changes used in the argument above may be unavailable.

**Which modification could the developer make?** Group cases still indistinguishable at the time of choice, using all evidence then available. If the first attempt must work, take each group in turn. Can the developer find and make one change in time that works in every case in that group? Where cases allow repairs but share none, keep or obtain a distinguishing observation and check the new groups (C.43 §4.2).

A summary can settle the verdict while hiding which action would change it ([§6.2](https://fpf.tools/C.18:6.2)). If the verdict itself is uncertain, include the cases in which the design already passes. Could the change spoil it? Try each available response, including leaving the design alone when allowed, across the cases the developer still cannot distinguish. If even one such case permits none, consider that case on its own. Locate what prevents each response from working there. Try supplying a missing means or test whether a different result would serve the intended use. Agree on any change to a binding limit before relying on it. More detailed records alone cannot make the change possible.

**Return to the search.** Can the developer still obtain, change and test a design that now qualifies (C.40 §4.2)? A fresh run gives evidence about that run. To draw conclusions about earlier trials, explain the link.

#### C.18:4.2 - Front Record

```text
FrontRecord@Context:
  frontRef:
  candidateSetRef:
  comparatorOrDominanceSetRef:
  admissibilityRef:
  descriptorMapRef?:
  characteristicSpaceRef?:
  relationTokenSetRef:
  excludedTelemetryRefs?:
  selectedSetResultRef?:
  currentnessAsOf:
  currentStatus:
  stopOrRefreshReason:
  nextGoverningRelation: applicable pattern locator | none when the current question is complete
```

Keep a front account when later work depends on admissibility, nondomination, Q-front membership, the current comparator or preservation of a partial order. The front can supply candidates for selection. To declare a selected set use `G.5` with its own grounds.

#### C.18:4.2a - Filled Archive And Front Micro-Records

**What would I be able to recover from a filled record?** For an archive entry identify what a successor could try with that variant, where to recover the material and why its distinctive contribution matters. For a front entry recover which comparisons and eligibility decisions establish membership. Could the same references support the account after a change of policy, evidence or edition? Follow the decision that would need revisiting. [§6.1](https://fpf.tools/C.18:6.1) shows both records and when to change the next reference.

#### C.18:4.3 - Generation And Downstream-Use Record

Which generator ran, under whose instructions and with which settings? What did it produce? Keep descriptors, retention grounds and lineage for archive or front claims. When a change in sampling is requested, compare the decision and its grounds (C.19 §4.4) with the settings used. A pending request differs from a completed run with no output. Different settings can yield identical variants. If the output leaves the setting open, trace the run to the configuration the generator actually applied, including overrides at the time of the draw. If the evidence stops at the request, leave the setting open ([§6.1](https://fpf.tools/C.18:6.1)).

**What could I still make with a discarded variant?** It may have lost or never competed. Which edit does it suggest? Recover the parent and operator needed. [Could I make that edit with what would remain](https://fpf.tools/C.40:4.7) if I let the variant go? To explain a past decision, recover what competed. For insertion into an archive cell, which offspring reached it, who held it then and which comparison applied? For selection as a parent, which entries could actually be drawn? A displaced incumbent may already have offspring. [What follows from winners alone?](https://fpf.tools/C.40:4.8.4)

Use C.40 to find material and vary it, C.40.CD to develop problems and solutions together. If gains disappear between runs, [trace what carries over](https://fpf.tools/C.40.EV:4.3). To obtain variants run the generator or perform the method another way. Establish improvement by evaluation. Use E.23 for repeated change and reassessment of one retained object under its declared evaluation, G.9 for parity and G.5 for declaring a selected set.

```text
OpenEndedVariantGenerationRecord@Project:
  problemCardRef?:
  generationMethodOrFamilyRef:
  sourceRefs?:
  evaluatorOrComparatorRef?:
  emitterPolicyRef?:
  insertionPolicyRef?:
  dedupThreshold?:
  deduplicationBasisRef?:
  deduplicationUnit?:
  variantSetRef:
  descriptorMapRef:
  characteristicOrDescriptorSetRef:
  archiveOrFrontRef?:
  architectureCandidateRefs?:
  culturalVariantRefs?:
  telemetryRefs?:
  projectLocality?:
    generationWorkOccurrenceRef:
    compositeProjectWorkOccurrenceRef:
    governingRelationPatternRef:
    exactGenerationToProjectRelationRef:
  workPlanOrMeasurementRef?:
  refreshRef?:
  currentnessAsOf:
  currentStatus:
  stopOrRefreshReason:
  nextGoverningRelation: applicable pattern locator | none when the current question is complete
```

Across the archive, front, and generation records, `currentnessAsOf` names the replay date or window together with the relevant pinned editions; `currentStatus` states whether the recorded archive/front/generation relation is active, held, closed, or stale for its declared use; and `stopOrRefreshReason` names the condition that ended it or the trigger that would reopen its currentness. These fields record the boundary but do not perform refresh. When source, descriptor, comparator, policy, evidence, or edition currentness becomes the question, `nextGoverningRelation` points to `G.11` and `refreshRef?` may cite the separately governed refresh record.

Here `@Project` is a compatibility and retrieval cue, not a project kind or relation assertion. Fill `projectLocality?` only after both Work occurrences have been admitted independently and the cited relation obtains under its direct governor. `generationWorkOccurrenceRef` names the exact dated generation `U.Work`; `compositeProjectWorkOccurrenceRef` names the selected composite project `U.Work`; and `exactGenerationToProjectRelationRef` cites, rather than creates, the exact work-part, containing-work, decision-use, source-use, or other governed relation. Use work parthood only when the complete `A.15.1` basis holds. Otherwise omit `projectLocality?`: the `@Project` suffix remains retrieval-only and establishes no project Work, parthood, authority, context, or viewpoint.

When all you can establish is use of an earlier result, cite that use. What would establish that the generation work itself formed part of the project? See the [generation run in §6.1](https://fpf.tools/C.18:6.1).

Every optional field whose name ends in `Ref?` points to a separately identified object, claim, policy profile, or measurement basis. `dedupThreshold?` is not a reference: it carries one declared scalar threshold value. `deduplicationUnit?` carries its unit literal.

Fill `emitterPolicyRef?` and `insertionPolicyRef?` only when the cited C.19 profile or insertion policy applies to the current pool treatment. If no threshold applies, omit the threshold, basis and unit. When an applied threshold is inherited, the cited profile supplies `dedupThreshold`, `deduplicationBasisRef`, and `deduplicationUnit`; when it is not inherited, carry the scalar in `dedupThreshold?` and its basis and unit in `deduplicationBasisRef?` and `deduplicationUnit?`. These references and scalars do not give C.19 a generation operation or change the archive and front relations stated through C.18.

In particular, `problemCardRef?` may cite a C.22.2 problem-side episteme but creates neither an actual Problem nor a `ProblematicForRelation` under `C.22.PFR`. Naming a generated variant, archive entry, front membership, telemetry value, or retained-exploration claim alone establishes neither an improvement-result nor a work-result identity and creates no relation from generation Work to a result.

`nextGoverningRelation` locates the next applicable pattern when another question remains; use `none` when the current result is sufficient. The locator does not itself make a choice, declare a selected-set result, authorize work, perform refresh or make any relation obtain.

Use this record when a generation account needs the retained references and history. For architecture moves involving candidates named in `architectureCandidateRefs`, use `C.30`, `C.30.ASV`, or `C.30.AD` as applicable. Use `C.36` for cultural-evolution cases involving variants named in `culturalVariantRefs`. Local choice uses `C.11`; work planning and performed work use the A.15 family; effect measurement uses its direct measurement and evaluation patterns; refresh uses `G.11`. P2W carry-through uses `E.18.1` when an accepted problem-side distinction must be preserved into the next relation.

#### C.18:4.3a - Distinguish exploration inside a space from change to the space

Use this distinction between exploring and changing the space to explain what became possible or when it could change retention, comparison, generation, architecture or the next decision. Describe or cite what determines the effective space here. Include the relevant candidate types or grammar, generator, operators, building blocks, evaluator or comparator, retention or reproduction rule, goals or actions and environment.

What has changed, and for which part of the search? One development may expand the reachable designs and transform how successors qualify. Establish each claim separately. Where the evidence leaves the mode open, report what it does establish.

| Mode wording | Required claim | Blocked overread |
| --- | --- | --- |
| **exploratory** | The candidate, trajectory, or recombination is new or distant under the declared descriptors but remains admissible under the same effective generator, types/operators, evaluator, retention rule, and environment. | Archive distance, novelty, local learning progress, or rarity does not prove that the space expanded. |
| **expansive** | A new dimension, candidate type, operator, building block, goal/action, or reachable region becomes admissible while the higher-order generation/evaluation regime remains sufficiently comparable for the stated use. | A newly visited region is not expansion unless it was unavailable under the earlier effective space. |
| **transformational** | The rule or representation that generates, admits, evaluates, retains, reproduces, or environmentally enables candidates changes so that what counts as a candidate, successor, or acceptable result changes. | Rewording, a new score, or one surprising candidate does not establish a changed regime. |

In one `C.2.1` claim give or cite both space descriptions, the change and any supported modes, the trajectory or counterfactual evidence, uncertainty, any stronger claim still open and the next relation. Use `C.28` for causation, `C.11.CRC` to compare a finite intervention with the current configuration and `C.11` to choose.

**What can you reach now?** Exhibit a construction. To look for one, start with a newly available input or take a changed operation and work back to what it needs. Show how to supply those inputs from an admitted start. Follow the permitted steps to a result. To test whether the old rules could produce it, trace a feature of that result through the old operations. What do they leave unchanged or keep within bounds? If an old attempt failed, what prevented it from supplying the feature (C.40 §4.2.10)? Look for a property shared by every old starting point and violated by the result. Show why each old operation on inputs with that property preserves it. Trace the new construction to the first step that breaks it, including a change of inputs. Failure to find the result earlier leaves reachability open. For a claim of strict enlargement also show how to recover every old possibility. A change can open some options and close others.

An established exploratory result can suffice. Revisit the claim when its conditions, evidence or use change. If the proposed operation is still to be built, the claim about its effects remains conditional. Obtain, compose or develop it. C.39.RO helps make a working construction reusable.

**Would the change affect what survives?** Apply both rules to the same available variants and evidence. Which successor could now qualify that formerly could not, or the reverse? If qualification changes who can produce the next variant, follow each search from the first changed decision. Establish separately what can now be generated and what can pass the test. A change to both may be needed ([C.40 §4.2.10](https://fpf.tools/C.40:4.2.10), [§6.1](https://fpf.tools/C.18:6.1)).


#### C.18:4.4 - Front And Archive Are Different Returns


- Identify the population, compared candidates (`candidateSetRef`) and comparator reference for the characteristics and dominance rule. What could occur outside the evaluated or retained set that would change your answer?
- Compare eligible candidates. With incomplete evidence, trace the tests and supply conditions behind each entry. If two designs need the same approval, work out what granting or withholding it would mean for both. Consider all **joint accounts** of eligibility and performance consistent with observations and shared constraints. Require at least one. A candidate makes the front if eligible and undominated. To guarantee membership establish both in each account. Exclude it from every such front if, whenever eligible, it faces a superior eligible rival, possibly a different one each time. Two accounts with different verdicts leave membership open. A bound can settle it (§4.4.2 for fixed comparisons).
- **Must you commit before clarification?** Different rivals winning later can leave you with no replacement now. Compare what can be chosen on the information available at commitment, including any later switches still feasible ([C.32.LCA §4.4.2](https://fpf.tools/C.32.LCA:4.4.2)). Before discarding a candidate, check what you could build with it (§4.4.3) and whose future preferences matter (§4.4.4).
- Check which candidates and comparisons the records cover. Do they show a trade-off or leave the comparison open?
- Justify every inclusion and exclusion in each account. Tied candidates can all qualify. For distinct objective values give each nondominated vector once. For one realization per vector add one eligible candidate attaining each. For all efficient candidates give or make recoverable every qualifying identity ([§6](https://fpf.tools/C.18:6)). A bound may settle only the vectors.
- Which candidates did you keep for coverage, diversity, later use or further search? Occupied cells count retained niches under the specified descriptors. Two runs can fill the same cells after testing different regions. Use evidence of visits or tests, including discarded candidates when they count.
- **What is novel, and relative to what?** Fix the behaviour and quality of one candidate. If you measure novelty by distance to the nearest behaviour in a collection, adding a closer neighbour reduces that score. To judge diversity, compare the collections. What distinctions or regions does each cover (C.17)? Before discarding a candidate, work out what the rest could still supply together. Which distinctions would disappear?
- A collection of research traditions can preserve different questions or ways to tell explanations apart. A tradition may supply a useful distinction even when none of its methods leads on today's job. Keep the original collection recoverable (G.2 §4.6). Decide separately which line warrants the next search effort (C.19).
- State tie-breakers explicitly. A popular variant or a diverse collection may rank poorly on the declared objectives.
- Before using telemetry such as popularity in comparison, dominance or selection, ask which uses or values could suffer or become less reliable as the signal improves. Name affected archive or front uses and values, or where you checked if none suffer. Cite the policy or authority admitting the change and any trade-off. Without those grounds and authority keep the signal as telemetry. A bounded tie-break needs its own permission.
- For a variant retained for future use, state who could use it and what it could help them build or teach. If the aim is to reach a new frontier, qualify its archive membership with `RetentionIntent=steppingStone` (A.0).
- When reporting both, identify the present front and what the archive preserves for exploration.

##### C.18:4.4.1 - Which exclusions survive a change of candidates?

**Who counts as a rival?** If even ineligible candidates count, take the front over the full fixed population once, assuming unchanged comparisons (C.29.1 §4.3.1). Keep its eligible members. For uncertain eligibility, intersect that same front with the always eligible candidates for guaranteed membership and with the ever eligible candidates for possible membership.

In the rest of §§4.4.1–4.4.2 only eligible rivals count. One such rival dominating a candidate keeps it off the front, even if another dominates that rival. An eligible candidate returns exactly when **no** dominating rival remains eligible.

**Which comparisons can I reuse?** Include newly eligible candidates and reconsider former front members. A missing record can leave dominance open. A changed operating condition can reverse it. Recheck affected comparisons (§4.4). Check the comparisons required for a declared selection (A.19.SelectorMechanism §4.1) and, for a portfolio, check what the candidates can deliver together within the limits they share and against any rules for the combination.

For a finite set under a strict partial order, set aside candidates proved dominated in the revised population. Each has a nondominated rival above it (C.29.PO §4.2.1). Comparing the rest under that same order gives the whole front. When you only add candidates and preserve earlier comparisons, start with the old front and newcomers. Keep identities even at equal readings. [What if several candidates leave together?](https://fpf.tools/C.18:6) For other selection rules see [§4.4.6](https://fpf.tools/C.18:4.4.6).

**Who can reach the front after withdrawals?** With fixed comparisons a surviving front member stays there. For any candidate ask whether an allowed loss can remove every dominating rival **and leave the candidate eligible**. If a source takes away tests that determine the comparison, see §4.4.5.

If up to *k* candidates can leave, stop at *k* + 1 distinct dominating rivals. One must survive. If any set of up to *k* can leave, every eligible candidate with at most *k* such rivals can reach the front. Remove all its dominating rivals.

Below the cutoff, deduct each reported rival loss once. If notices name only departing candidates, retain or recover rival identities (C.29.1 §4.4.2). Recompute comparisons from reliable readings when cheaper. Other designs may still merit exploration (§4.1).

**What if suppliers fail?** Suppose losses come only from failure of up to *k* arbitrary suppliers, one supplier per design. A dominating rival using the candidate’s supplier excludes it whenever the candidate survives. Otherwise count distinct suppliers of its dominating rivals. You need *k* + 1 to ensure exclusion. When each design needs several services, try to disable all rivals while sparing every service the candidate needs (C.40.OP §4.4.1).

For uncertain eligibility with fixed comparisons among eligible rivals use §4.4.2. If the comparisons can also change, use §4.4.

##### C.18:4.4.2 - Which eligibility questions can we leave open?

**Can I name a candidate sure to be on the front? Do I know the whole front?** Fix a strict partial order on a finite population. Only eligibility varies across the joint accounts (§4.4). In each, take the front among eligible candidates.

1. Pool the candidates eligible in **any** account, even mutually exclusive ones. Call this union *U*. Those eligible in **every** account form *I*.
2. Take the front of *U* **before** restricting to *I*. The guaranteed members are exactly `I ∩ front(U)`. Each always qualifies and has no possible dominator. A candidate in *I* beaten by any member of *U* loses at least where that rival qualifies.
3. The entire front is known exactly when every pooled front member is in *I*. Each then always qualifies. Together they dominate the rest (C.29.PO §4.2.1). Otherwise some pooled front member qualifies in one account and drops out in another. Where eligible it is undominated. [Which identities could still be in doubt?](https://fpf.tools/C.18:6)

**What should I check?** Resolve an uncertain pooled front member. Update all affected candidates. Removing one can expose another. Even an overestimate of *U* suffices if its entire front always qualifies. To show variation, establish both accounts.

**Can a cheaper test give the same front?** Treat the two eligible sets for one batch as the two accounts. By step 3 the fronts agree exactly when both tests admit the pooled front. Equivalently, each disputed candidate needs a dominating rival passing both. Such rivals exclude all disputed candidates. Under agreement the common front supplies them.

**Can I replace the test before I know the winners?** Check agreement between the tests within each possible situation. The test can be replaceable even when different situations give different fronts. To name the members in advance apply steps 1–3 across situations ([§6.2](https://fpf.tools/C.18:6.2)).

**Can the generator offer a disputed candidate without such a rival?** One such batch defeats the shortcut. For individual verdicts see A.6.2 §4.3.3.

Hold verdicts and comparisons fixed. For each disputed candidate take **only batches the generator can offer with it**. Check each with no smaller batch from that family inside it. In a finite family each larger batch with this candidate contains one of these and inherits its rival. Different batches can supply different rivals. Reuse that proof for a new batch containing a checked one. Otherwise test it afresh. Adding a rival can restore agreement (FPF.Reference §16.7.2).

**Can designs leave after the offer?** Could a disputed candidate survive the loss of all dominating rivals passing **both** tests? That loss separates the fronts (§4.4.1). With up to *k* arbitrary individual withdrawals, each minimal batch containing it needs at least *k* + 1 such rivals. For joint losses check which rivals can vanish together. Minimal batches still suffice if each allowed loss in a larger batch removes an allowed subset in the smaller one and changes nothing else.

##### C.18:4.4.3 - Can I build the next front just from this one?

**What can the next operation reuse?** From each effect the next operation needs, work back to what would supply it. Compare whole constructions with and without the input you might discard. Replacing it can save work here and force its partners to redo work later.

**Can I avoid trying every partner?** For sequential work with additive times, find a replacement that leaves every affected plan feasible. Bound the extra time its use could cost in the rest of any such plan. If the direct saving covers that bound, the best total time survives. Each plan using the discarded input has a replacement at least as fast. To preserve every fastest plan by identity, a strict saving throughout suffices, since no discarded plan could then be fastest. Equality leaves ties to check. A loose bound can leave the decision open.

To look for a loss, try a partner whose work depends on what the slower input leaves ready. How much work would the direct saving force the partner to repeat? Keep the changed timing together with the change that caused it ([§6.3](https://fpf.tools/C.18:6.3)).

**How small a case can expose a loss?** Choose X from inputs eligible for construction. A part can be useful even if it fails as a finished product. Let G(X) contain exactly the admissible outputs obtainable from X. Each can be built from at most *k* members of X. Adding inputs keeps all earlier outputs obtainable. Use finite sets and fixed strict partial orders. At each stage F takes all maximal members, including ties, without further filtering. When does `F(G(F(X))) = F(G(X))` hold for every X?

Take any set of up to *k* inputs and any output it can produce. Replace any one input by any that dominates it. If already present, just drop the dominated input. Can you still build the same output or one that dominates it?

* If always possible, drop dominated inputs one at a time. Use a dominator on the input front for each replacement. For each affected output, the replacement works on its small set of inputs and thus among all remaining inputs. Every maximal output survives. No new one can appear since deleting inputs creates no outputs and every lesser one still has a superior.
* Otherwise take those inputs and the dominator. The full output front contains the output or a superior one. Pruning removes the dominated input. If that front member were still obtainable, the replacement would have worked. A failure thus needs at most *k* + 1 inputs to exhibit it.

**May a supplier send any one representative per class?** Fix a partition of the inputs. Apply the same test with a strict total priority order within each class and no comparisons across classes. The input front now takes just the first available member of each class. Keep the original output order.

To allow every choice of representatives on every batch, test replacement by any other member of the same class. Each could have priority, and any choice on a given batch can be put first within its class. A tolerance rule that ties nearby values need not give a partition. Remember to try cases where both occur together. If the operation needs distinct inputs from the same class, a single representative may not replace them both.

For restricted batches, show that the small case can occur. A larger batch may offer another construction. If the customer can specify a partner, repeat the comparison within each permitted restriction ([B.1.5.RS §4.3](https://fpf.tools/B.1.5.RS:4.3), [§6.3](https://fpf.tools/C.18:6.3)).

**Which inputs must I secure now?** Choose one package for any one request from a finite list. You learn which request before deciding how to use the package. For each request, which inputs suffice together and in time? To preserve a fixed output front, treat each member as a possible request (§4.4.1).

Can extra inputs interfere with execution? Can removing unused inputs make a package infeasible? If so, test whole packages (C.43 §4.2). Otherwise combine one sufficient set per request and check the union against capacity and cost. One failure leaves other combinations open.

For all inclusion-minimal packages use complete lists of sufficient sets. Their lengths multiply to give the number of combinations before pruning. For a manageable search, start with the empty set. For each request extend each union so far by one sufficient set, trying alternatives. Keep distinct unions, dropping strict supersets. Any package containing the larger union with later additions also contains the smaller one with those additions. Retain only feasible packages in the result. For a quick exclusion, take requests with disjoint pools of possible inputs. Add lower bounds on how many inputs each needs. If that exceeds the number of available places, no package fits. Otherwise, to claim impossibility account for all the alternatives.

**When must execution start?** If you must act before the request is known, group requests by what you can then distinguish. For each group try one feasible first action in common. Work out what that action could leave ready and what the performer would learn in time, including a possible delay in notice. Who makes the next choice? Group all the resulting situations by what the chooser can tell then, even if this brings together situations distinguished earlier. Repeat until each request is met. If no continuation works on all branches, rule out that combination of starts. Changing the start for one group can let you serve another group too. Try the other combinations before ruling out the package (C.43 §4.2). A stock that allows every plan separately can fail this test.

**If notice comes after ordering but before execution**, minimize the worst extra time due to that delay. For each request q find the best time t(q) with advance notice and the same limits. Assume these times are finite. If no package can serve every request, seek earlier notice or more access. Among packages X that can, minimize `max_q [T(X,q) − t(q)]` where T(X,q) is the best time with X when q is known before execution choices.

**Test a proposed worst delay `d`** by keeping for each request only ways that finish within `t(q) + d`. Apply the package construction above to these tighter requirements, including when dropping supersets. A package minimal for feasibility alone can be too slow. For finite complete lists with known times, the least attainable delay is one of the listed time differences from `t(q)`. Feasibility persists at larger delays, so test a middle candidate. If feasible, keep it as a bound and try smaller delays. Otherwise discard it and all smaller ones. Stop when the bounds settle the choice.

If instead the request can arrive after execution starts, apply the same delay limits to **one rule** for the choices before and after notice. Derive feasible continuations for each remaining request. Can you begin without knowing which is due and preserve all those continuations, or at least one within the limit for each request? Include the time that would pass while waiting ([§6.3](https://fpf.tools/C.18:6.3)).

If several jobs must run together, take their combined demands as one request. Check shared resources through execution (A.22.CGUS §4.1.1). Reachability leaves open how often a sampler finds a result (§4.3).

##### C.18:4.4.4 - What if the next developer changes the preference?

Before giving up access, work out which **complete methods** the developer could build from the inputs you propose to keep. Compare them with what could be built before the cut. Who sets the preference, when will the developer learn it and what will still be possible to build then?

Suppose each method has two comparable times `a, b` for two workloads. The customer will choose the weight `p` anywhere in `[0,1]` before the developer chooses a method. Minimize `(1 − p)a + p b`. Keep feasibility and both times fixed. One old score per method can hide which workload took longer. Given exact scores `u, v` for the same method at distinct weights `r, s`, recover the score at `p` as `u + (p − r)(v − u)/(s − r)`.

Use the times of the *complete* methods. What a procedure leaves ready can depend on the workload. Even when a procedure loses before the remaining work on every workload, check what that work will cost with it and without it ([§6.4](https://fpf.tools/C.18:6.4)).

**How much could the cut cost?** Use this test for two nonempty finite sets of complete methods, with the reduced set contained in the original. Each cost must follow a straight line (an affine function) on the same closed bounded interval.

**Can we decide with just two lower bounds?** At each end get a lower bound on the original minimum. Join them by a line *L*. Every original line lies above or on it, since the difference is affine. For an allowed loss *d* ≥ 0, a remaining method costing at most `L(p) + d` at weight *p* is close enough there.

**One pass through the available methods suffices for the coverage calculation.** For each cost line solve that single linear inequality. It covers the entire interval, nothing, a part starting at the left end or a part ending at the right. Keep the left part reaching furthest right and the right part reaching furthest left, with the methods that attain them. If the parts meet or overlap, these two methods suffice. Switch at any weight they share. If one method covers everything, it suffices alone.

**Can we keep those methods?** If their inputs cannot be retained together, another pair might still work. Compare the parts within an available package (§4.4.3). If you must commit to a method **before** learning *p*, test whether one method covers both ends. For an exact test of that early commitment use the original minima as the endpoint bounds. The chosen line’s excess over any original line is largest at an end. Meeting the tolerance against every rival at both ends therefore suffices throughout, and a violation at either end already defeats the commitment.

When these covered parts leave a gap, the available methods can still meet the tolerance. The line joining the endpoint bounds can lie strictly below the original minimum inside. At an uncovered weight, what would you have to know about the omitted methods to decide?

The same argument can exclude a whole branch of a search (C.2.P.DR §5.6). Use a line bounding that branch below. If the available alternatives match or beat the line throughout, nothing in the branch can strictly improve the result. For exact loss or ties with the original methods available, continue as follows.

1. Draw the lines for the **remaining** methods. Follow the lowest cost. Mark the two ends and each point where the lowest line changes. With a large implicit set, ask for a minimizing method and its line at each end. If one line wins at both ends it wins throughout. Otherwise ask at their crossing. If their common cost is optimal there, each wins from its end to the crossing. If a cheaper line appears, split there and repeat on both sides. Each strict improvement introduces a different winning line between the two under comparison. There are only finitely many.
2. At each mark subtract the original minimum from the remaining minimum. **The largest gap is the worst loss.** Between adjacent marks one remaining line wins throughout. Its difference from each original line is affine, so cannot exceed its larger endpoint value. The gap is the largest of these differences. Thus a zero worst loss secures at least one optimum for every weight.
3. To preserve **all** optimal methods, also check that every original winner at each mark can still be built. If the loss is zero, an original line tying the winning line inside a segment must tie it throughout. Otherwise it would beat it on one side. Even a dominated method can tie at an end. A service returning just one winner can conceal such ties.

Check the changes in the **remaining** minimum even if you know where the original winner changes. Between two changes of the original winner, the remaining minimum can switch from a rising line to a falling one. The gap can be largest at that switch ([§6.4](https://fpf.tools/C.18:6.4)).

**Which inputs should I keep?** Find the segments of the **original** minimum. For one optimum at each weight take one request strictly inside each segment. Any method winning there wins on the whole closed segment by the same tie argument. For all optima request each winning method at the ends and changes. For a single permitted weight use that weight directly.

Apply §4.4.3 to these requests. Even for one optimum, consider alternative ways to meet the request when choosing inputs. Two methods on the same line may need different parts. The method your supplier omitted might reuse a part needed elsewhere. To rule out a cheaper package account for those alternatives, including the operations and rights needed to build the methods.

If the preference also directs which variants get generated or tested, use C.40 §4.8.3 to find the first choice that would change. Changing the scores of old attempts cannot supply missing trials.

##### C.18:4.4.5 - Which choices could change after a source withdraws?

Which decisions rely on the evidence a source supplies? Keep the candidates fixed. Losing evidence can change the **comparisons** even when you can still build every candidate. Counting lost rivals (§4.4.1) would miss this effect.

**Put the candidates in rows and the sources in columns.** Suppose each choice minimizes the worst cost over the same remaining sources. For a maximum over individual trials, first take the maximum within each source. The maximum of those maxima is the largest individual cost since every trial belongs to a source and no source introduces a greater value. For Novelty defined as one minus maximum similarity (C.17 §4.1), use the greatest similarity within each source as its cost. For the remaining sources R take each row maximum `M(A,R) = max { cost(A,r) for r in R }`. Choose the smallest maximum with a fixed priority at ties.

Use a finite table of known comparable costs. A withdrawal removes a whole column everywhere. It leaves the other entries, offers and eligibility unchanged at each choice under study. Allow any loss of up to `k` columns leaving at least one. If the actual loss is known, cross out just those columns and compare again.

**What suffices for a new score?** Before giving up access, keep the largest `k + 1` entries per row with their source identities, or the whole row if shorter. At least one must survive. The largest survivor gives the exact new maximum. Break ties between sources arbitrarily for this purpose. Keeping several tests from the same source can lose them all at once. Check permission to retain and use the values. If the recipient must reproduce a test or build a discarded candidate, secure that access separately (§4.1).

If one loss can remove several columns, work with the permitted combinations of losses. The short row still suffices if `k` bounds the number of columns lost. Otherwise, for each distinct cost in descending order ask whether an allowed loss can remove every higher entry and leave one at that cost. Exactly those costs can be the surviving maximum. To compute it after a known loss, retain a way to tell whether each such cost still has a surviving entry.

**Could one set of withdrawals explain several choices together?** For each desired winner A and each rival B in that offer require `M(A,R) ≤ M(B,R)`. Require strict inequality if B wins ties. Start with every column present.

1. Find a failed comparison. Cross out a column where the desired winner attains its current maximum. Repeat across **all** the requirements.
2. Stop if you would exceed the allowance or lose the last column. The choices are impossible together. If all comparisons pass, the columns left give the largest set that works.

Why is that deletion forced? Keeping the column would preserve the losing cost. The rival’s maximum could only stay put or fall. Even a tie lost by priority would remain a loss. Thus every solution omits that column ([§6.5](https://fpf.tools/C.18:6.5)). With the short rows above, make at most `k + 1` passes. On each pass take the first surviving entry per row in descending order and check the comparisons. With restrictions on which columns can disappear together, forced deletions still rule out columns. Check that a permitted loss realizes the proposed result before claiming possibility. This establishes sensitivity to withdrawals. For the actual decision use the agreed sources.

If the permitted losses are restricted, look for a permitted loss containing **all** forced deletions. Run the comparisons again on what it leaves. A further loss can make a different rival win. One permitted success suffices, but failure of a single extension leaves other permitted combinations open.

**Return to the search.** To find the earliest vulnerable choice in a recorded run, take the offers in order. Ask of each rival separately whether it could beat the recorded winner. If one can beat it, the old winner is displaced even if a third candidate wins. Stop at the first such offer. All earlier winners survive every allowed loss, so this offer will still arise if the conditions in C.40 §4.8.3 hold. See C.40 §4.12.1 for what happens when the winner generates the next candidate.

Changing the encoder, averaging over neighbors or changing eligibility calls for a fresh derivation. Here one surviving entry fixes one maximum while its rival’s cannot rise.

##### C.18:4.4.6 - What can I set aside before more candidates arrive?

*What did I leave out? → What could make me choose it? → What else would it change? → Where could I see that coming? → What must still be within reach then?*

Try bringing back a rejected candidate. What would have to arrive for it to win? Could bringing it back change the choice **between other candidates**? Which evidence about one candidate also bears on another? Check whether separate claims rest on the same trial. Follow the effect into the comparison you intend to repeat. To recover the same **grounds**, the same **choice** and the same [opportunity for development](https://fpf.tools/C.40:4.12) you may need different material.

**When do today's choices suffice?** Suppose you want exactly the same selection by identity. Apply the same rule to any finite set of candidates, choosing from that set alone. Allow any additions. You get to keep candidates, with their evidence, and apply the rule again on what you kept plus later arrivals. Repeated offers of the same item count once. No other record enters the choice. Two questions settle whether you can always keep just the selection.

* Could removing one rejected candidate change the selection? If so, after keeping just the selection, offer all the others again. Your reduced archive sees just those others. The full archive still has them all.
* Could adding one candidate bring a rejected one into the selection? Then the reduced archive would have to return something it no longer has.

If neither can happen, add the arrivals one at a time in thought. All old rejections stand. Remove the old rejects that did not arrive again, one at a time. The result stands. This explains why [the old front and newcomers suffice](https://fpf.tools/C.18:4.4.1) under fixed dominance. A rule that chooses its own test cases from the candidates needs its own argument.

**An old loser could win later.** If removing rejects is harmless on every set, keep precisely those old candidates that the rule could select after some addition, including none. To prove the need for one, exhibit such an addition. To justify an omission, show why it stays out. You can discard all such permanent losers together by the removal argument above. This is the least archive by inclusion under these conditions.

What if you can fetch candidates only once, before the final offer is known? When can you still order and have the candidates ready for selection? Try one such time. Group the possible additions by what you could know when ordering. Under the same removal condition, for each group have ready every old candidate that some addition in that group would select without supplying it again. If you can obtain those candidates together for each group and will see the final offer in time to choose, that suffices. If a group needs more than you can get, could you distinguish the offers better while there is still time to order? If you still cannot tell the offers apart when choosing, [what choice would work for all of them?](https://fpf.tools/C.32.LCA:4.4)

**Even a permanent loser can affect the choice.** Which old items could I lose together? Take a possible addition of new candidates. Find the groups of old items whose removal would change the answer with that addition. Keep track of each **minimal loss**, a group with no smaller such group inside it. Do this over all possible additions, including none. Each such loss tells you to retain **at least one** of its members.

Why? If you kept none, offer the new candidates and reoffer every old one outside that loss. You would get the changed answer. Conversely, if the answer changes later, take the old items still missing after the arrivals. Their absence changed it. Among them there is a minimal loss. [Choose a package meeting these needs](https://fpf.tools/B.5.RR:4.3.1). Passing tests on isolated removals can miss a joint loss. A complete search can be costly. One damaging addition suffices to reject a proposed reduction. Where the rule tells you which comparisons could change, work back from those to the additions and omissions that could change them.

The same argument works for any result determined by the set. With arbitrary additions you can reduce separate batches, combine them and reduce again. Each reduction preserves the result with the others as additions. If only certain offers are possible, test the histories the supplier can actually produce. A proposed loss might require a reoffer that cannot occur. When selection steers what gets made, [start again where generation could first change](https://fpf.tools/C.40:4.12.1).

**Could I fetch the rest later?** Choose what to keep at hand and which arrivals should start recovery together. Take one of the losses above and the additions that would make it matter. Could such an addition be in front of you before you could get the missing items back?

Suppose new candidates arrive one by one. Until recovery is complete, **any subset** of the old items you put aside might still be missing. Once ready, you have them all. You need the same answer at every decision. For each possible collection of arrivals, find its own minimal losses. The need for an old item can disappear as well as arise.

* From a proposed reserve, find the combinations of new arrivals for which a whole minimal loss could still be missing. [Choose warnings early enough](https://fpf.tools/C.44:4.2.1) to finish recovery by the first such need. If today's answer is already at risk, restore what it needs now.
* From a proposed warning, find each combination of arrivals that could precede full recovery. For each such combination keep at hand at least one item from every minimal loss that would matter then. Otherwise just that loss could remain when you have to decide. Meeting all those needs suffices by the same argument as above.

**Which combinations of reserve and warning work?** Take a finite list of new items arriving singly, without repeats, in any order respecting required precedences. The first watched arrival starts recovery. It completes after `d` further arrivals, in time for the decision on that arrival. With zero delay it completes at the alert. Earlier recovery is harmless. Check the selection at the start and after each arrival.

Take every collection that could have arrived, including all its required predecessors. In it, mark each watched item and every item that has to follow a watched one. Count each once. For **each minimal loss** at that collection you must either

* have at least one member of the loss already at hand, or
* have at least `d + 1` marks in the collection.

With enough marks, recovery has finished by then. Otherwise the collection can arrive first, unmarked items before marked ones, respecting precedences. No unmarked item needs a marked predecessor. Recovery would still be incomplete. If the reserve misses the whole loss, just those old items could be missing and change the answer. Conversely, before recovery finishes, an absence that changes the answer contains a minimal loss. Keeping a member of each prevents every such absence.

**What must we have ready however well we watch?** For collections of at most `d` arrivals, meet every minimal loss from the reserve. Even watching everything cannot bring the rest back in time. If you can watch everything, that reserve suffices. Every larger collection then has enough marks. With limited attention try replacing several warnings by one required predecessor ([C.44 §4.2.1](https://fpf.tools/C.44:4.2.1), [§6.6](https://fpf.tools/C.18:6.6)).

Compare the work of holding material ready, looking out for arrivals and fetching the rest, including false alarms. If you can choose what comes back first, test those actual intermediate selections. You may be able to keep less at hand.

#### C.18:4.5 - Cultural And Architecture Variant Boundaries

For architecture-candidate generation, C.18 records generation, archive, front, descriptor, telemetry, and retained exploration value. C.30 governs the architecture claim: `ArchitectureOf@Context`, selected structure or structure kind, affected characteristic, and next architecture move.

For cultural variants, C.18 records the generated or retained variant set and its descriptors, lineage, telemetry, and archive or front relation. To explain change in a practice, use C.36. Which variants could practitioners encounter? What did they recognise, use, alter or pass on? Trace how assignments, a canon, shared memory, a mediator, selection or an intervention could affect the work. An archive can grow without any borrowing. Practitioners can also learn from one another through it without forming an organisation. Use F.17 to identify local senses when needed, F.18 when a durable new name is required, and F.9 when a use depends on semantic correspondence between different local senses. Source-local labels such as style, tradition or genre can retain their cited meanings.

