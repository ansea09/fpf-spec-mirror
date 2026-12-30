---
chunk_kind: "child"
pattern_id: "C.17"
pattern_title: "Characterising Generative Novelty and Value"
section_id: "C.17:5"
section_title: "Retained-set and optional applied readings"
source_path: "FPF-Spec.md"
output_path: "by_section/C.17/C.17__007_retained-set-and-optional-applied-readings.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "C.17 — Characterising Generative Novelty and Value"
  - "C.17:5 — Retained-set and optional applied readings"
line_start: 68408
line_end: 68464
dependencies:
  - "A.1.1"
  - "A.10"
  - "A.15.1"
  - "A.17"
  - "A.18"
  - "A.19"
  - "A.19.ECS"
  - "A.3.1"
  - "A.3.2"
  - "B.3"
  - "B.4"
  - "C.11"
  - "C.11.CRC"
  - "C.16"
  - "C.18"
  - "C.19"
  - "C.2.1"
  - "C.40"
  - "E.10.LRN"
  - "F.18"
  - "F.6"
  - "F.9"
  - "G.11"
  - "G.5"
keywords:
  - "ConstraintFit"
  - "Novelty"
  - "Use-Value"
  - "bounded quantitative result"
  - "evidence"
  - "incomparability"
  - "named comparison basis"
  - "qualitative-first evaluation"
  - "uncertainty"
---

### C.17:5 - Retained-set and optional applied readings

#### C.17:5.1 - Diversity and illumination

`Diversity_P` describes coverage or dispersion of one declared retained set under a named measurement policy. A local policy may, for example:

- take the mean distance over distinct unordered pairs under a common descriptor map, distance Method and Scale that permits averaging. With `n ≥ 2` members each member pairs with `n − 1` others. Counting each pair once gives `n(n − 1)/2` pairs. An observed subset has its own mean. State its coverage. To recover the whole mean establish the sum over all pairs.
- report how much of a declared feature partition is covered, using a stated covering radius or k-cover rule.

The result identifies the retained set and membership rule, measurement-policy and Scale editions, descriptor or feature source editions, distance or covering definition, comparison window, and evidence. A distance matrix or coverage map can show the calculation. When sensitivity to the kernel, distance definition, covering threshold or admitted-member set can change the requested conclusion or decision, use an adequate existing analysis or make the needed comparison and report its consequence. Keep a result on a fixed basis qualified by that basis; claim robustness only with grounds for it.

To measure what adding candidate `h` would change, identify the retained set `S` against which that addition is assessed. When the declared Scale admits differences, the marginal reading `DeltaDiversity_P` (also written `ΔDiversity_P`) is

`DeltaDiversity_P(h | S) = Diversity_P(S plus h) - Diversity_P(S)`

Both readings must be defined on a common measurement basis. For an ordinal Scale, report the order it supports. For a starting set with no eligible pair, the mean pairwise distance is undefined unless the policy specifies an initialization convention.

Choose the two sets from the question. To recover an addition score used at admission, use the baseline on which it was calculated. To report an observed change between two dates, compare the set readings at those dates. For the change attributable to the admission, establish what the set would have supported without it. If another member left, the same final collection can result from displacement by the newcomer or from an independent departure. A record of a single insertion can suffice when the other members would have stayed in either case.

Once `h` belongs to `S`, adding that same member again leaves `S` unchanged. To measure the loss from removing `h` now, compare the present set with the set left without it. If a new candidate would displace an incumbent, compare the set before the replacement with the one that would remain after it. The addition score can still be reported when that is what the policy asks for.

For joint admissions compare the resulting collections or add successive changes with the baseline updated each time. The intermediate readings then cancel. For family coverage count the union of newly covered families and subtract families lost. Two additions can cover the same gap. For a threshold on the number of families represented, even incomplete classifications can suffice. First check that at least one joint classification fits the evidence. Count the families certainly represented for a lower bound and all those possibly represented for an upper bound. For the threshold alone, stop when either bound settles it. If the bounds straddle it, which memberships are possible together?

**When does adding a novel candidate raise mean pairwise distance?** Start with at least one eligible pair. Keep the old pairs and distances fixed and include all `n > 0` new pairs. The new mean is a weighted average of the old mean and the mean over those new pairs, weighted by the respective numbers of pairs. It rises exactly when the latter mean exceeds the former. Even a correct comparison with the closest match (§4.1) can leave this average unresolved. For a replacement, remove the departing member’s pairs and count the new pairs with the remaining members only. The value of keeping the candidate for future work requires a separate comparison of what the collections enable.

Illumination is a report over `Diversity_P`, such as a coverage map or QD-score summary. It is telemetry, not a primitive characteristic and not part of the default dominance set. Use `C.18` to maintain an Archive or Front and `C.19` to state any pool policy that uses these readings.

Optional retained-set readings include:

- `FamilyCoverage`: coverage of locally defined families under a named policy and Scale;
- `MinInterFamilyDistance`: the smallest distance among declared families, with descriptor map, distance definition, Scale, and family-representation rule;
- `AliasRisk`: a near-duplicate or alias diagnostic with collision policy, descriptor source edition, and Scale;
- `DescriptorVector`: an optional descriptor payload whose dimensions and interpretation the same local policy declares.

These readings characterize the named set. They do not admit sources, select members, or widen applicability. For naming candidate sets, apply `F.18`'s head-term-family anti-inflation rule.

#### C.17:5.2 - Optional applied characteristics

Choose an applied reading by the distinction you need to make. The six local rules below specify ways to obtain a reading when their assumptions fit. Use one only when the receiving question needs it and identify its bearer, rule, Scale, and evidence.

- **`ReframeDelta`.** Compare the earlier and later problem-frame epistemes. One local ordinal rule uses `None` for unchanged meaning, `Local` for a change of meaning within the same scope, `BoundaryShift` for a change in which activities, participants or outcomes lie within scope, and `Systemic` for replacing the governing explanation of how the whole achieves its purpose. Use the highest applicable category. Splitting a description can leave meaning unchanged. Cite the scope and causal differences. Judge Use-Value separately.
- **`Compositionality`.** The bearer is the design or episteme being assessed. One local rule requires reuse of at least a declared number of components and evidence of at least one new relation among them; it may return a boolean plus a separately defined structure reading. Cite the component graph and component provenance.
- **`Transferability`.** The bearer is the design, result, or episteme whose use is tested in one named receiving setting. One local ordinal Scale is `use unsupported | only part of the use supported, with stated loss | full stated use supported`. Distinguish a loss that limits this use from one that leaves the required conclusions intact. Try the receiving job from the inputs available there. Identify the steps the recipient can carry out and the conclusions that follow. Trace each needed premise to what establishes it in the receiving setting. Cite the evidence for that use and explain any loss. A justified correspondence may suffice (§9.3). Cite a pilot where the inference or the terms of use require one. Use an F.9 Bridge only when a relation between different reference-scheme senses obtains.
- **`DiversityOfSearch`.** The bearer is a finite set of dated Work attempts. Count distinct approach classes under a declared local typology, optionally as a rate over a stated time window, and cite the tagged Work and typology. Cosmetic variants do not create new classes.
- **`Time-to-First-Viable`.** Specify the start of the Work episode. Is the event producing a result that would pass, or obtaining a passing test? Establish a dated event of the required kind and exclude every earlier one (§9.2). A dated success alone gives an upper bound on the time to the first. Look for discarded attempts as well as survivors. A later test can bear on earlier viability if the original result and conditions can be recovered. If no event occurred by the cutoff, report `not yet obtained` or a right-censored duration. Missing earlier records can instead leave the date unresolved.
- **`Risk-BudgetedExperimentation`.** Compare exploratory use under the WorkPlan and in dated Work with the allowed budget in the same measure. For a positive budget report each requested ratio for which the planned or realized use is known. Otherwise compare amounts directly. Cite their basis and show overruns. The reading confers no authority.

Readings about actual attempts, elapsed time, or realized experimentation depend on dated Work; planned experimentation depends on a WorkPlan.

#### C.17:5.3 - Other domain characteristics

The six applied readings above are examples, not the extension boundary. A configuration may select other Characteristics already established for the current use—for example, time or cost to probe, evidence sufficiency, safety or ethical risk, option value, or regret risk. Keep each selected Characteristic's bearer, Scale, polarity, defining source, Method, and evidence. A safety or ethical must remains an eligibility condition through ConstraintFit; evidence sufficiency does not become creativity; and scope does not become another coordinate merely because every claim needs one.

When one comparison covers several components, attempts, or Work occurrences, identify the lawful aggregation separately for each Characteristic. For example, compatible costs may sum, all declared must-constraints may have to pass, a domain risk rule may use its own conservative combination, and evidence may be combined for a named assurance claim under `B.3`. If no declared aggregation supports the combined reading, keep the component results separate.

Any prior or default used for Novelty, evidence, risk, or another selected reading remains a separately supported model or policy claim with its source and edition.

