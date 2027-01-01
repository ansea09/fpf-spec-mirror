---
chunk_kind: "child"
pattern_id: "B.1.4"
pattern_title: "Specify Order-Sensitive or Temporal Aggregation (Γ_ctx, Γ_time)"
section_id: "B.1.4:8.2"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/B.1.4/B.1.4__014_sota-echoing.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "B.1.4 — Specify Order-Sensitive or Temporal Aggregation (Γ_ctx, Γ_time)"
  - "B.1.4:8.2 — SoTA-Echoing"
line_start: 48358
line_end: 48367
dependencies:
  - "A.14"
  - "A.15.1"
  - "A.15.2"
  - "A.3.1"
  - "A.3.2"
  - "A.3.4"
  - "B.1"
  - "B.1.1"
  - "B.1.6"
  - "B.2"
  - "B.2.P"
  - "C.13"
  - "C.2.1"
  - "C.27"
  - "C.27.TA"
  - "C.29"
  - "E.18"
  - "E.18.2"
keywords:
---

### B.1.4:8.2 - SoTA-Echoing

For Work intervals, A.15.1:9.1 distinguishes union for coverage from convex hull for elapsed span. C.27.TA:0 and :4.2 supply the bearer, time reference and interval. With the same total duration of covered time, a longer gap can delay completion past a deadline (§§2.1 and 5). Likewise a partial order may answer one question while leaving the numerical result of applying the operations open.

The gap test in §2.1 uses two established results. A history up to a decision contains every predecessor of each event it includes, the **consistent cut** condition of [Mittal et al., §2](https://users.ece.utexas.edu/~garg/dist/ipdps04.pdf#page=5). The implications can be applied by forward chaining as in [Dowling and Gallier](https://www.sciencedirect.com/science/article/pii/0743106684900141). The extra implication from all prerequisites to withdrawal follows here from **assuming failure**. It would be wrong as a claim about normal operation.

For a fixed count, the proof of [Amarilli et al., Lemma 21](https://pierre.senellart.com/publications/amarilli2019computing.pdf#page=12) uses the same property of prefixes closed under predecessors. The two sets of marks suffice for one count. For several counts, §2.1 adapts [precedence constraints and earliest deadlines](https://people.cs.pitt.edu/~melhem/courses/3530/L1.pdf#page=5) to one position per report. The exchange argument establishes feasibility for these position intervals.

Revisit the rule when the question, input identities, time reference, relations or law of combination change. The derivations give conditional results. The examples show how to identify the events, orders and windows. Empirical comparisons of notations require their own evidence.

