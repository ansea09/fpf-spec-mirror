---
chunk_kind: "child"
pattern_id: "C.23"
pattern_title: "Use Evidence to Admit a Method Family for a Task (Method‑SoS‑LOG)"
section_id: "C.23:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.23/C.23__006_archetypal-grounding.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "C.23 — Use Evidence to Admit a Method Family for a Task (Method‑SoS‑LOG)"
  - "C.23:5 — Archetypal Grounding"
line_start: 72986
line_end: 73044
dependencies:
  - "A.10"
  - "B.3"
  - "C.18"
  - "C.19"
  - "C.22"
  - "E.10"
  - "E.18"
  - "G.11"
  - "G.4"
  - "G.5"
  - "G.6"
  - "G.8"
  - "G.9"
keywords:
  - "MethodFamily"
  - "abstain"
  - "admission rules"
  - "admit"
  - "degrade"
  - "evidence"
  - "selector"
---

### C.23:5 - Archetypal Grounding

**Which price should appear on the bill (§4.3)?** Paying a team for favourable benchmark counts can reward repeating the same easy cases. Suppose a method processes records in timestamp order. Every trial in the report used distinct timestamps. Increasing the count by repeating those trials would still miss a choice the method must make in service. In service a price change and a bill can carry the same time. The change must apply to this bill. Process the bill first and the customer pays the old price. Reverse the order and the customer pays the new price. How does the method settle ties, and what establishes that it applies the price change in time?

Search for tied records before filtering. If the supplier generated only distinct times, removing a filter cannot recover a tie ([C.40 §4.2.10](https://fpf.tools/C.40:4.2.10)). For an authorised replay use different prices and bill one unit. Keep the timestamps equal. Where either record can arrive first, try both orders from the same initial state and observe which price takes effect for the bill.

An old-price bill under the stated conditions would refute the guarantee when the prices differ. Two correct bills settle those runs. To settle the ordering question for all ties, establish that the price change always takes precedence and the bill uses the resulting price throughout the stated use. A separate requirement for a service record still applies.

The following are constructed branch examples. For each later branch, stipulate that the named family and policy editions resolve and R0 passes; the QD case also passes R0.QD. Every Admit below additionally requires the complete R1 Eligibility, evidence and Acceptance basis. If a stipulated prerequisite is missing, use the early-Abstain result in §4.2.1 instead.

**Continuous dynamics (ODE task).**

*S2 excerpt.* `DataShape=ODE; stiff?=unknown; Hamiltonian=unknown; Size≈10^3; Objective={↓error@ratio, ↑throughput@ratio}; Jacobian_sparsity=high; Missingness=MAR`. A declared safety predicate tests the required ordinal safety level.

*Families.* `Implicit‑BDF` vs `Explicit‑RK` vs `Symplectic`.

*Rules.*

- `Implicit‑BDF`: with `Jacobian_sparsity=high`, its declared unknown-handling branch permits `Degrade(probe-only)` under exploration policy `EE-ODE-1` and Acceptance-bound guards `Probe-ODE-1`. The report retains the benchmark result for the tested inputs. It leaves stiffness on the present input open. If later observations establish `stiff?=true` and `Hamiltonian=false`, and the complete R1 basis for the intended use holds, that new input can receive `Admit`; the original unknown is not silently converted to true.
- `Explicit‑RK`: requires `stiff?=false` for ordinary use. Its declared unknown branch permits `Degrade(sandbox)` provided the sandbox meets R2. In this family the fallback branch `RK-stop` returns `Abstain` when no declared restriction can meet all the conditions or when no rule settles the choice.

Suppose the same family’s exploration policy also limits this task to a budgeted probe. A sandbox restricts **where** the method runs. A probe limit restricts **what** can run and at what cost. If the family declares a `probe-only` branch with an enforced sandbox condition and both sets of guards hold, that branch can express the joint restriction. If the only declared `Degrade` branches allow unrestricted work in the sandbox or a probe outside it, neither branch respects both restrictions. Return `Abstain` through `RK-stop` for that use. The set of modes stays the same.
- `Symplectic`: requires `Hamiltonian=true`; its declared branch for the live `unknown` returns `Abstain`, without reporting a false Hamiltonian judgement.



> Rackauckas and Nie (2017) describe **DifferentialEquations.jl** as a common problem-and-solve interface for different differential-equation methods. That interface illustrates how task description can remain stable while solver choice varies. The C.23 admission conditions above are FPF's conditions. ([Journal of Open Research Software][17])

**Planning/scheduling (MIP task).**

*S2 excerpt.* `DataShape=MIP; NoiseModel=deterministic; Objective={↓cost@ratio, ↑service_level@ordinal}; Size≈10^5 vars; convex_relaxation=available`.

*Families.* `MILP (branch‑and‑bound)`, `Constraint‑Programming`, `Heuristic meta‑search`.

*Rules.*

- `MILP`: **Eligibility** requires `convex_relaxation=available`. The cited benchmark establishes the performance condition on the task types covered by this family row. With the remaining stipulated R1 conditions met, the result is `Admit`.
- `Constraint‑Programming`: independent evaluators reproduced the stated result, and the ordinal `service_level≥B` Acceptance predicate is met. Baseline parity is an additional CAL condition, not a missing R0 minimum in this example. Its declared failure behavior permits `Degrade(scope-narrow)` while parity is unresolved, provided the narrowed use passes the applicable checks in R2. If that parity basis were required by R0, the result would be `Abstain`.
- `Heuristic meta‑search`: the available demonstrations explain how to search. There is no evidence yet of a run on the intended tasks. Here the AcceptanceClause requires such a run for ordinary use. R0 does not. The clause and family policy decide between a permitted `Degrade(sandbox)` branch and `Abstain` for the proposed use.

*Using these results.* Hand the dispatcher the admission decision and permitted conditions for each family. `Degrade(sandbox)` establishes eligibility under the stated trial conditions. Establish the authorization and resources the trial needs before committing to run it. To report that the trial occurred, use evidence of its actual performance. Before selecting it for ordinary work, establish its eligibility for that use. A shortlist can retain alternatives eligible for the same intended use. To claim that a member is non-dominated, compare performance on cost and service under the stated order and common conditions (C.18:4.4). The admission results above provide no such comparison.

> Dunning, Huchette and Lubin (2017) describe **JuMP** as a modeling language that separates model expression from optimization-solver choice. This supplies a concrete software example of preserving a problem description while considering different solvers. ([SIAM Review][18])

**QD archive (policy search).**

*S2 excerpt.* `PortfolioMode=Archive; CharacteristicSpaceRef(d=2); ArchiveConfig(CVT, res=1k cells, K=1, DistanceDefRef.edition=v2, InsertionPolicyRef=dyn‑elite); EmitterPolicyRef=v3; DominanceRegime=ParetoOnly`.

*Rules.* After `Admit`, G.5 declares a `Shortlist` drawn from the QD archive, with exact members, ordering and basis under G.5:4.4b–4.4e. The archive remains its source. Illumination is reported separately; changes to `DistanceDef` or the emitter are editioned in SCR; dominance remains **ParetoOnly**.

**Open‑ended GeneratorFamily (POET‑class).**

*S2 excerpt.* `GeneratorIntent{GeneratorFamilyRef=GF‑01, EnvironmentValidityRegion=EVR‑A, TransferRulesRef=TR‑A, CoverageMetric=…}; PortfolioMode=Archive`.

*Rules.* After `Admit`, G.5 declares a `Shortlist` over eligible `{environment, method}` pairs with its source and selection basis. If TR‑A leaves transfer uncertain instead, R7 permits `Degrade(scope-narrow)` only where the policy allows it and the narrower use is feasible. Telemetry publishes the declared **coverage and regret** with their edition and policy basis. This use requires no QD search or illumination report. If a later receiving use needs **IlluminationSummary**, obtain its C.17:5.1 measurement basis and retain the governing policy id on improvements.

[17]: https://openresearchsoftware.metajnl.com/articles/10.5334/jors.151 "DifferentialEquations.jl – A Performant and Feature-Rich … "
[18]: https://mlubin.github.io/pdf/jump-sirev.pdf "JuMP: A Modeling Language for Mathematical Optimization"

