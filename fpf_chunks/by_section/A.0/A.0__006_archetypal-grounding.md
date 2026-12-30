---
chunk_kind: "child"
pattern_id: "A.0"
pattern_title: "Generative Search Onboarding Glossary (NQD & E/E‑LOG)"
section_id: "A.0:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.0/A.0__006_archetypal-grounding.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "A.0 — Generative Search Onboarding Glossary (NQD & E/E‑LOG)"
  - "A.0:5 — Archetypal Grounding"
line_start: 2978
line_end: 2996
dependencies:
  - "A.19"
  - "A.19.DECLARED-SUBSTRATE-INTERPRETIVE-VIEW"
  - "A.19.SOURCE-SET-SPACE-SUBSTRATE"
  - "A.5"
  - "B.5"
  - "B.5.2.1"
  - "C.17"
  - "C.17-C.19"
  - "C.19"
  - "E.10"
  - "E.2"
  - "E.7"
  - "E.8"
  - "F.17"
  - "G.12"
  - "G.5"
  - "G.9"
  - "G.9-G.12"
  - "U.EpistemeRef"
keywords:
  - "& queries. novelty"
  - "BLP"
  - "CL^plane"
  - "DeclaredSubstrateInterpretiveView"
  - "OutcomeSpaceRef"
  - "ParetoOnly default"
  - "ReferencePlane"
  - "SearchSpaceRef"
  - "TypedSetViews"
  - "comparability"
  - "declared set result"
  - "explore/exploit (E/E-LOG)"
  - "explore/exploit (E/E‑LOG)"
  - "illumination map (report‑only telemetry)"
  - "novelty"
  - "parity run"
  - "quality-diversity (NQD)"
  - "quality‑diversity (NQD)"
  - "scale-probe"
  - "typed portfolio publication"
---

### A.0:5 - Archetypal Grounding
*Informative.* **What did the buyer miss?** A buyer needs to compare delivery dates. A service keeps the first offer per model. Submit two offers for the same model separately. Both pass. Submit them together with the later delivery date first. The service drops the earlier date as a duplicate. Reverse the order and the earlier date survives. Neither order gives the buyer both offers. Return to [§4.3](https://fpf.tools/A.0:4.3).

**Show‑A - SRE capacity plan (selector returns a set).**
*Frame.* The service team will choose how to raise Q4 headroom while meeting its latency commitment. This search is commissioned to keep alternatives available for that later choice.
*Shortlist from the team’s proposal archive under its headroom and latency criteria.* `{cache‑expansion, read‑replicas, query‑shaping, circuit‑breaker tuning, schema‑denorm}`. Suppose the cache-expansion proposal would move eligible reads to the edge and no other retained proposal covers that niche. This proposal then counts as a diversity contribution to this shortlist because it gives the service team a distinct way to address the load.
*Glossary in action.* Assess useful headroom at the required p95 latency and error rate (`U`). Check budget and risk limits (`C`). Compare with the current playbook for `N`. Under the team’s niche rule, edge caching adds one occupied niche (`DeltaDiversity_P`) to the shortlist’s coverage (`Diversity_P`). The E/E‑LOG policy allocates more effort to refining eligible lines once `H` niches are occupied and such lines meet their `graduationConditionRef` (C.19 §4). The team starts with exploration. Niche count alone cannot graduate a line or determine dominance.

**Show‑B - Policy search with QD archive (MAP‑Elites‑class).**
*Frame.* A robotics team uses its gait archive to distinguish the range of movements already represented from the performance of any one gait. It explores gaits that trade stability against energy use.
*Glossary in action.* `CharacteristicSpace = {step‑frequency, lateral‑stability}`, `ArchiveConfig = CVT grid`, `N` from descriptor distance, `U` = reward for meeting the gait task in these conditions, `Diversity_P` = coverage of the retained gait set under the declared grid policy. To interpret an occupied cell, recover how measured steps and stability were assigned to it. Two gaits in that cell may use different amounts of energy. To compare energy use for the same journey, check how much energy each used over that distance under comparable loads and conditions. If you measured power, add the energy used over successive intervals, multiplying the average power in each by its duration. **PortfolioMode=Archive** retains exploration evidence. Families include **MAP‑Elites (2015)**, **CMA‑ME/MAE (2020–)**, **Differentiable QD/MEGA (2022–)**, **QDax (2024)**; publish editions and policy‑ids; treat illumination as **report‑only telemetry**.

*(Optional)* **Show‑C - OEE parity (POET/Enhanced‑POET).**
A team is choosing controller–terrain pairs to seed its next search. A controller that fails on a new terrain can still provide the starting point for a successful adaptation there. Return the retained pairs with the transfer rule used. For archive coverage count the terrain cells represented by retained pairs. For exploration coverage include terrain cells tested even if no pair was retained. To compare transfer performance, use the same target terrains, adaptation budget and success condition.

**Show‑Epi - Evidence synthesis (U.Episteme).**
*Frame.* A living review compares causal identification methods for policy studies. In one district, applicants drew lots for places and winners took up the programme more often than losers. The reviewer can consider the draw as an instrument for participation if winning affects the outcome only through participation and does not deter anyone from taking part. A district that phased in the programme offers a different comparison: changes over time in participating and comparison districts, if their untreated trends would have been parallel. The shortlist records where each design is usable and why.
*Glossary in action.* `U` = ability of each design to identify the specified effect on its stated population under its assumptions, `C = ethics & data‑licence constraints`, `N = dissimilarity in **ClaimGraph** transformations`, `Diversity_P = coverage of identification niches in the archive`. `ReferencePlane = episteme`. Illumination/coverage stays **report‑only telemetry**; selection returns an unranked `Shortlist` from that archive for the review question, with the relevant identification niches stated for each method. When the receiving use calls for publication, publish a typed portfolio view of that result. *(Publish UTS rows only when **F.17**'s naming and reuse conditions hold; cite obtaining Bridges for cross‑domain semantic correspondence, with calibration and loss‑model pins when used or required under **G.Core:4.2.3**; edition‑pin the Descriptor/Distance defs used or required by the QD use.)*

