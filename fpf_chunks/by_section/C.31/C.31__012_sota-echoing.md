---
chunk_kind: "child"
pattern_id: "C.31"
pattern_title: "Modularity and Reusable Structure Characteristics"
section_id: "C.31:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/C.31/C.31__012_sota-echoing.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.31 — Modularity and Reusable Structure Characteristics"
  - "C.31:11 — SoTA-Echoing"
line_start: 87554
line_end: 87574
dependencies:
  - "A.10"
  - "A.17"
  - "A.18"
  - "A.19"
  - "A.6.M"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.25"
  - "C.29"
  - "C.30"
  - "C.30.ASV"
  - "C.31"
  - "C.31.ASAP"
  - "C.31.IA"
  - "C.31.RSA"
  - "C.32"
  - "C.32.P2S"
  - "G.5"
keywords:
  - "ModularityVectorLite"
  - "bespoke residue"
  - "cohesion"
  - "coupling"
  - "evidence reuse"
  - "interface variation"
  - "modularity characteristics"
  - "reusable-structure characteristics"
  - "substitutability"
---

### C.31:11 - SoTA-Echoing

| Source or practice | Question and contribution | Adopt and adapt for C.31 | Rejected overread | Practitioner implication |
| --- | --- | --- | --- | --- |
| [Parnas on decomposition](https://www.cs.lafayette.edu/~gexia/cs301/resources/parnas.html) | Group processing stages or hide a changeable decision? A single decision can run through many stages. | Adopt the search for such decisions **before** dividing the work. Adapt the test to the recipient's choices (§4.1.1). | A name or a hierarchy of calls can conceal dependence on a format or order. | Try changing the decision while the recipient keeps every promised option. Reopen the boundary if the recipient must still know the decision (§5.1). |
| [Olteanu, Koch and Antova, §6.1](https://www.cs.cornell.edu/~lantova/papers/icdt2007_long.pdf#page=26) | Prime factorization of finite relations. | §4.1.1 derives forced joins when all acceptable designs must remain available. [C.31.IA §4.4](https://fpf.tools/C.31.IA:4.4) develops the comparison for a restricted offer. | Observed designs alone need not delimit support. | Establish the range before excluding a mix. |
| [Parnas on decomposition](https://www.cs.lafayette.edu/~gexia/cs301/resources/parnas.html) and [Kenig and Mizrahi, §1](https://doi.org/10.4230/LIPIcs.ICDT.2025.8) | Which decisions should be shared when the teams are fixed? | §4.1.1 adapts Parnas's distinction between system decisions and work left to the modules. We derive the lists of differences from failed transfers. Meeting every list is the hitting set problem as defined by Kenig and Mizrahi. | The test covers advance agreement on actual design decisions. A different interface or further negotiation changes the problem. | Trying one familiar agreement can cost less. Search when it would commit a valuable choice too early. Keeping only the needed settings may help, but even listing all failures can be costly. |
| [Haeupler and colleagues, §2](https://arxiv.org/pdf/1105.2397#page=3) and [Goranci, Henzinger and Peng, §1](https://arxiv.org/pdf/1702.01136#page=2) | Cycle detection and reachability between selected vertices. | In §4.1.1 keep the paths relevant to independent changes. | Preserving reachability alone can lose duration. | Look for a way back before admitting a step. |
| [Design structure matrices](https://dsmweb.org/design-structure-matrix-dsm/) | Where would joint design help? Clustering reveals dense internal ties. | Adopt grouping by typed dependencies (§4.5), then test for lost options (§4.1.1). | A single external dependency can obstruct every replacement. | On unexpected propagation look for missing entries and joint conditions that pairs alone cannot show. |
| [Cabigiosu and Camuffo, *Measuring Modularity*](https://doi.org/10.1109/TEM.2016.2614881) | Would another product measure suggest the same organization? The measure can affect the inference about suppliers. | Adopt comparing measures for the actual use (§§4.3, 4.5). | One index cannot establish how the groups work together. | When measures suggest different repairs, trace the design decision to the groups (§4.1.1). |
| [Jung and Simpson on modularity indices](https://doi.org/10.1080/09544828.2016.1252835) | Can our index distinguish the architectures in question? Some indices miss a common bus. | §4.5 adapts the comparison to the distinction needed for the repair. | Success on one architecture type need not transfer. | Check discrimination again before using the index on a new type of matrix. |
| [MOSA Implementation Guidebook, February 2025, Appendix C](https://www.cto.mil/wp-content/uploads/2025/03/MOSA-Implementation-Guidebook-27Feb2025-Cleared.pdf) | Can another supplier build a replacement? Interface information and rights to use it matter as well as standards. | Adapt that distinction to the checks of access, conformance and substitution (§§4.1, 4.5). | A compliant connector cannot qualify a product. | Recheck on changes to rights, suppliers or service (§5.1). Use actual acquisition terms for procurement. |
| [SEI, *Variability in Software Product Lines*](https://www.sei.cmu.edu/library/variability-in-software-product-lines/) and [the SPLE survey](https://arxiv.org/abs/2605.21353) | Which variations belong in the common design? A shared mechanism can save repeated work but incur support costs even where nobody exercises the option. | Adapt variability management to check what variants can actually be made, including exceptions (§4.5). | Counts of reused parts and tools alone cannot show the saving. | Reconsider a missing variant or two conflicting rules for a variation. Use C.31.RSA for the accounting. |
| [Conway, *How Do Committees Invent?*](https://melconway.com/Home/Committees_Paper.html) and [Colfer and Baldwin, *The mirroring hypothesis*, partial mirroring](https://doi.org/10.1093/icc/dtw027) | Who can explore a different interface? A division of design work can narrow the search. Knowledge can extend beyond assigned components. | §4.1.1 adapts Conway's test to the proposals that need joint investigation and uses the exceptions to look for actual means of coordination. | Reject inferring a module boundary from the organization chart or a technical dependence from a conversation. | Try reopening the decision while it is still possible to change both sides. Reconsider the explanation if the designers already had a way to do that (§5.1). |
| [Amdahl on parallel work](https://www.cs.cmu.edu/~18742/papers/Amdahl1967.pdf), [the fixed-work bound](https://cvw.cac.cornell.edu/parallel/efficiency/amdahls-law), [Yavits et al.](https://arxiv.org/abs/1306.3302) and [Lu](https://arxiv.org/abs/2603.20654) | Would more parallel work meet a deadline? Synchronization can outweigh the saving. The work or the relative rates can also change. | §4.5 adapts the fixed-work bound to exclude an inadequate split before costing every exchange. Compare what the added coordination actually delays. | Reject proportional improvement by counting workers, modules or processors. A limit on speedup does not predict a queue. | Recalculate if the load, sequential part or available rates change (§5.1). For a changed flow use E.18 or C.30.TFS-REL, for a disputed mathematical transfer C.29. |
| [Campbell on social indicators](https://www.sciencedirect.com/science/article/pii/014971897990048X) and [Manheim and Garrabrant on Goodhart effects](https://arxiv.org/abs/1803.04585) | Could pressure to improve the measure reward a different change from the one intended? | Adapt the incentive question to each measure (§4.7). Check for cases the measure can no longer reveal. | An accurate report of selected cases can mislead. | After a change to incentives or reporting, check the result against evidence that would still expose the loss. |

**Source-use and refresh.** A source row identifies a contribution and its limits. A historical method or result can support a use within its established premises; it does not establish the current comparative standing of an approach. When the question depends on present acquisition rules, a changed interface standard or newer comparative evidence, recover that basis through G.2 or the applicable source rule before relying on it. A source citation supplies no missing measurement, conformance test or decision premise.

Reopen only the dependent characteristic, comparison or repair when its source meaning, assumptions or applicable rule changes. For example, a changed substitution specification can alter InterfaceStandardizationShare and SubstitutabilityWidth while leaving an earlier counted population intact. A queueing-model change reopens the dependent bottleneck inference; it does not erase an independently observed dependency. Preserve unchanged source uses and bounded historical results.

