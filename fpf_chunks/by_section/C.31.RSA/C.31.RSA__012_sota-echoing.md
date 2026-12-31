---
chunk_kind: "child"
pattern_id: "C.31.RSA"
pattern_title: "Reusable Structure Accounting"
section_id: "C.31.RSA:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/C.31.RSA/C.31.RSA__012_sota-echoing.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "C.31.RSA — Reusable Structure Accounting"
  - "C.31.RSA:11 — SoTA-Echoing"
line_start: 87026
line_end: 87043
dependencies:
  - "A.10"
  - "A.19"
  - "A.6.M"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.27"
  - "C.28"
  - "C.29"
  - "C.30"
  - "C.30.ASV"
  - "C.31"
  - "C.31.ASAP"
  - "G.5"
  - "G.6"
keywords:
  - "accounting basis"
  - "bespoke residue"
  - "refactoring opportunity"
  - "report-only share"
  - "reusable share"
  - "reusable-structure accounting"
  - "source return"
---

### C.31.RSA:11 - SoTA-Echoing

| Question | Source and scope | What to use | What the alternative misses | When to return |
| --- | --- | --- | --- | --- |
| What does the reported share cover? | C.25 and C.16 | Keep the population, measure, period, mechanism and evidence for each quality claim separate (§4.3). | The same share can conceal different operating costs (§5.2). | Recount when the unit or population changes. Reopen the quality claim when the mechanism or operating conditions change. |
| Are the views counting the same thing? | [ISO/IEC/IEEE 42010:2022, scope](https://www.iso.org/standard/74393.html) and the [conceptual model](https://www.iso-architecture.org/ieee-1471/cm/) concern descriptions. | Use the viewpoints, model kinds and correspondences to locate the structures. Trace the contributions themselves before adding (§4.4). | Even conforming views can describe the same work twice. | Resolve a change of correspondence through C.30.AD, C.30.ASV and E.17.0. |
| Which substitutions does the common interface support? | [MOSA](https://www.cto.mil/sea/mosa/) [guide §§2.1, 3.2.3, Table D-1](https://www.cto.mil/wp-content/uploads/2025/03/MOSA-Implementation-Guidebook-27Feb2025-Cleared.pdf) and Android’s [Generic Kernel Image](https://source.android.com/docs/core/architecture/kernel/generic-kernel-image) | Take conformance checks from MOSA. Android separates the common kernel from vendor modules and [limits the interface guarantee](https://source.android.com/docs/core/architecture/kernel/stable-kmi) by branch and supported symbols. Apply those two questions together in §§4.0 and 4.5. | [Compatible releases](https://source.android.com/docs/core/architecture/kernel/gki-versioning) can differ as binaries. Counting interfaces as reused binaries overstates reuse. An open interface alone establishes no choice of supplier. | When the version or actual dependency changes, check substitution with A.6.M and retest affected uses. G.5 covers the supplier set and C.11 the purchase. |
| Does a repeated cluster represent reuse? | Eppinger and Browning, *Design Structure Matrix Methods and Applications*, product architecture | Trace typed dependencies through actual instances (§4.0). | Equal counts or similar partitions can come from independent implementations. | If the relation changes, revisit the modularity claim with C.31 and the count with C.16, A.18 and C.29. |
| Should we optimize the share? | Goodhart’s and Campbell’s warnings about targets | Compare gains with work displaced into integration (§§4.5, 5.2). | Rewarding the count alone can reward moving cost out of view. | When incentives change, check the work behind the reported count again. |
| Is the old boundary still useful? | Parnas’s information-hiding criterion as applied in C.31 §4.1.1 | Ask which change the boundary was meant to hide and trace actual dependencies (§§4.0, 4.5). Reconsider the result when they change (§4.7). | The public interface can stay fixed while a local workaround creates a new dependence. | Reopen affected uses when that dependence changes. |
| Should we share a design, a version or only the procedure? | Bachmann and Clements, [*Variability in Software Product Lines*, §§4–5](https://www.sei.cmu.edu/documents/753/2005_005_001_14600.pdf) | Adopt the distinction between the cost of providing variation and that of exercising it. For a family, recover when the variation can be chosen and with what information (§4.0). | Providing a choice per delivery fails if production commits earlier (§5.1). | Revisit the split when the assortment or the point of commitment changes. Use C.32 for redesign and C.31.ASAP for scale preference. |
| Can the evidence travel with the argument? | [GSN v3](https://scsc.uk/gsn) and [OntoGSN](https://arxiv.org/abs/2506.11023) | Follow the links from the claim to its evidence and context. Recheck coverage at the new site (§§4.5, 5.1). | Reusing a queryable argument can reproduce an expired premise. | Use A.10 and G.6 for replay and provenance and B.3 for assurance when the claim, context or validity period changes. |
| What survives replacement of a block? | GonzoML’s vocabulary of architecture operations, applied in §5.3 | Resolve what the names denote. Trace the topology, flows, memory placement and evaluation procedure separately (§4.0). | Repeated names and a better benchmark can hide a changed dependency. | Resolve changed meanings through C.30.STRAT, changed flows through C.30.TFS-REL, and causal attribution through C.28. |

A source can define the test for conformity while leaving open the origin of the article and the cost of reuse. Choose the evidence for the question actually asked.

If a new fact changes a reuse claim, return to §4.7. Keep independently supported historical counts.

