---
chunk_kind: "child"
pattern_id: "C.31.ASAP"
pattern_title: "Which Architecture Is Preferable Under Scale? (Scale Amenability)"
section_id: "C.31.ASAP:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.31.ASAP/C.31.ASAP__006_archetypal-grounding.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.31.ASAP — Which Architecture Is Preferable Under Scale? (Scale Amenability)"
  - "C.31.ASAP:5 — Archetypal Grounding"
line_start: 87577
line_end: 87626
dependencies:
  - "A.1.1"
  - "A.10"
  - "A.17"
  - "A.18"
  - "A.19"
  - "A.2.6"
  - "A.6.M"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.18.1"
  - "C.19.1"
  - "C.29"
  - "C.30"
  - "C.30.ASV"
  - "C.30.ILC"
  - "C.30.LCA"
  - "C.31"
  - "C.31.RSA"
  - "C.32"
  - "C.32.PAD"
  - "G.5"
  - "G.6"
  - "G.9"
keywords:
  - "architecture alternatives"
  - "architecture scale preference"
  - "coarse-graining"
  - "exception growth"
  - "scale amenability"
  - "scale probe"
  - "scale variable"
  - "scale window"
  - "waiver"
---

### C.31.ASAP:5 - Archetypal Grounding

| Archetype | Without C.31.ASAP | With C.31.ASAP |
| --- | --- | --- |
| Product-line platform | A team treats a platform name as grounds for lower rollout cost. | Compare the work or price for the planned varieties and volumes. Investigate a variation or exception when it can change that comparison. |
| Neural architecture block library | Reusing blocks is treated as reusable architecture by itself. | Take another planned use of a block. Check what changes at its interfaces and what extra adaptation it needs. Compare alternatives over the intended range of uses. State what you count and when you must check the original designs again. |
| Safety or certification reuse | Reusable evidence package is counted without validation boundary. | Evidence reuse remains tied to source-return. An evidence-validity or safety claim is tested under its applicable domain rule. Establish the relied-on source grounds; use `A.10` for a needed replayable source-to-use account, `G.6` for needed addressable provenance, and `B.3` when a named assurance claim is current. |
| Cross-scope residual | A frustration or complexity label is treated as scale mathematics. | Name the range being compared. Establish how the remaining loss changes over that range and what justifies any slope you report. Use C.29 if representation choice, transfer or reliance is unresolved. |

#### C.31.ASAP:5.1 - Comparing growth in exceptions and quoted prices over a rollout

```text
ScaleClaimTriage:
  architectureAlternativeSetRef: product-line platform alternative vs bespoke customer-specific variants
  describedHolonRef: the regulated deployment platform and its site-specific variants
  claimScopeRef: preference claim for 5 to 40 named regulated deployment sites inside the current qualification boundary
  selectedContextSliceRefs: the named site, jurisdiction, and qualification-window slices admitted by that claim scope
  modelUseStructureRef?: absent; no independently selected bounded-model-use structure changes this use
  scaleVariableRef: N_sites
  scaleWindowRef: 5 to 40 regulated deployment sites inside the current qualification window
  claimedPreferenceUnderScale: compare growth in interface variants and in approval exceptions. Under the proposed rule prefer the platform if both counts have smaller average increases per added site from 5 to 40 sites than their bespoke counterparts.
  scaleProbeEvidenceRef: six platform deployments using the ordinary interface within one qualification regime. The records identify the interface, local exceptions and work completed at those sites.
  expectedStableOrImprovingStructure: interface grammar, reusable test package, deployment work template
  exceptionGrowthRisk: jurisdiction-specific clauses and side-channel integrations may grow faster than sites
  sourceReturnCondition: the six sites support reuse under the recorded qualification regime. Before forecasting the seventh site, check the operations and interface it will use and the rules in its jurisdiction against the variant log and exception register. Reuse the package where the qualification covers them. Estimate any further work of adaptation or qualification where it does not
  relatedClaimGovernanceIfClaimed: C.31 for the characteristic; C.31.RSA for reusable-structure share; C.16 for measurement; A.19.CPM for comparison; G.5 for selected-set declaration; G.9 for parity; C.11 for local decision; A.10 for source recovery and bounded reliance; G.6 for addressable provenance; B.3 for a named assurance claim
  stopCondition: retain the supported local guidance and the untested-window hypothesis; establish comparison, evidence-validity or decision grounds for that further use
```

The six deliveries establish the observed counts there. To calculate each average, subtract the count at five sites from the count at forty and divide by the 35 additional sites. Do this for both alternatives with the same starting and ending mix of sites. Compare like rates. The six observed sites alone do not give the missing counts. To claim a smaller increase at every expansion, justify the comparison at every step. For each count, an upper bound on every platform increment below a lower bound on every bespoke increment would suffice. Base the comparison on applicable bounds, comparable observations or defensible forecasts for both alternatives. Check which variations in configuration or jurisdiction could change the verdict. A price comparison answers another question.

Suppose both suppliers offer the same required service for five to forty sites during the quotation period. The shared platform costs 18 units to prepare the common interface and 2 per ordinary site. The bespoke offer costs 5 per site. At five ordinary sites the quoted totals are 28 and 25. At six they tie. From seven through forty ordinary sites the platform costs less. This follows from the two binding offers for that range. The six installations alone would not establish those prices.

At eight sites the ordinary prices are 34 and 40. Under the same offers one site needing a different connector adds a one-time charge of 12 to the platform total and is included in the bespoke price. The comparison then favors the bespoke offer at 40 against 46. If the eighth site's connector is unknown and the other seven are ordinary, its interface specification settles which offer is less expensive. An assertion about actual expenditure still needs the charges incurred. An architecture choice can also depend on service or assurance conditions beyond price. At twelve sites with at most one such surcharge, the platform quote is either 42 or 54 against 60. Its price advantage then holds with either connector. These binding totals settle the purchaser’s quoted price. If the cheaper offer leaves local rewiring to site technicians, ask whose budget bears that work. Include it when comparing the purchaser’s full rollout cost or total delivery effort. A higher supplier cost that is covered by the fixed price need not change which invoice is lower.

Changing the number of sites varies a quantity in the same model. To compare a site with the enterprise it belongs to, trace which work they share. A service that is cheaper for every site can cost more overall if the enterprise also has to fund a central team. Leaving each site's jurisdiction open changes what the model specifies even at a fixed site count (§4.4).

#### C.31.ASAP:5.2 - Near-miss lowering slice

Near-miss: a team says the platform architecture should win because it has an 82 percent reusable-structure share, an RG-like coarse description, and "less bespoke debt" than the local variant.

Lowering replay:

- Identify the feature of the proposed platform on which the preference depends. For a preference based on exception-handling effort, recover which variants require an exception and how much work it adds.
- The team's reported 82 percent gives a starting point for checking the claim. Recover the counting unit, population and records to establish the share. Even an established share can correspond to 41 of 50 or 82 of 100. It supplies an absolute count only with an adequate denominator and precision. For a scale preference, establish how the counted reuse affects the characteristic compared over the proposed deployments.
- An RG-like phrase alone supplies no mathematical correspondence or scale-preference evidence. Find what the model groups together, such as deployments, interface variants or local exceptions. Test which comparisons still hold and whether the preference could change among cases the model treats alike (§4.8). Use C.29 if representation choice, transfer or reliance remains unresolved.
- If a scale probe defeats the expected advantage, revise the comparison. If the preference holds, trace the proposed departure to the service the site needs or a rule that applies there. Check whether the local variant meets that need and whether the departure is allowed (§4.6). Leave justified exceptions out of the debt note.

Report the 82 percent as the team's statement until its basis is established. Preserve a verified accounting result within that basis. If compatible rollout plans favor different alternatives, identify the conditions for each preference and what the present decision requires.

