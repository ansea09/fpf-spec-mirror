---
chunk_kind: "child"
pattern_id: "B.5.3"
pattern_title: "Interpret Domain Vocabulary for an FPF Claim (Domain-Concept Bridge)"
section_id: "B.5.3:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.3/B.5.3__006_archetypal-grounding.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "B.5.3 — Interpret Domain Vocabulary for an FPF Claim (Domain-Concept Bridge)"
  - "B.5.3:5 — Archetypal Grounding"
line_start: 57653
line_end: 57692
dependencies:
  - "A.13"
  - "A.15"
  - "A.2"
  - "A.6.5"
  - "A.7"
  - "B.3.3"
  - "C.2.1"
  - "C.3"
  - "E.10.ROLE"
  - "E.17"
  - "E.24.UK"
  - "F.0.1"
  - "F.1"
  - "F.17"
  - "F.2"
  - "F.3"
  - "F.5"
  - "F.7"
  - "F.8"
  - "F.9"
keywords:
  - "F.17 cell"
  - "basis relation"
  - "bounded use and loss"
  - "direct relation"
  - "domain vocabulary"
  - "source-local meaning"
---

### B.5.3:5 - **Archetypal Grounding**

An engine report uses “system” for the working gas. The equipment register uses it for the engine. Which energy transfers belong in the engineer’s balance? First recover the boundary used in the source.

* During a closed-valve part of the cycle a fixed mass of gas expands against the piston. For a balance on that gas, work done on the piston crosses the system boundary. For a balance on gas and piston together, the same exchange is internal. Use the boundary of the subject whose energy change the engineer needs.
* “Macrostate” can denote a state description or characteristic bundle over pressure, volume, temperature and particle amount. State the scheme and units. For a balance, trace each value to its observation, derivation or assumption. For each state of the fixed mass of gas, check that the values describe that sample at the intended time. Convert units and reconcile conventions before combining values. Keep the balance conditional on any assumptions.
* In [Reynolds and Colonna's control-volume formulation](https://www.cambridge.org/core/books/abs/thermodynamics/control-volume-energy-analysis/420AFDFE9F5A1CA8ACE69378F42A4F2A), "control volume" denotes a selected region of space. Identify its boundary and the matter and energy transfers across it considered by the model. An engineer could say, “If we choose the outer surface of this casing as part of our control-volume boundary, heat leaving through that surface counts as an outward transfer in our energy balance.”


Physical-system claims in this example use `A.1` for system identity. `A.14` distinguishes the part and whole relations claimed; `A.22` defines how to identify a selected organization of established constituents and direct relations. `A.3.4` identifies an actual bounded change when one is claimed. Use `B.1.6` for any work-resource aggregation needed here and `C.16` for measured characteristics.

The control-volume boundary and exchange claims require the thermodynamic rule. If that rule is unavailable, retain the local description and name the missing rule rather than asserting the relation.


The reports may concern the same engine. The gas and the gas with the piston are different subjects of the balances. A change of label cannot move the work term across that boundary.

**Which process slowed down?** Return to the rise from 8 to 40 ms in [B.5.2.0 §13.5](https://fpf.tools/B.5.2.0:13.5). Suppose a monitor labels the interval from sending a request to receiving the reply “service delay”. For two comparable requests let that time be processing plus the rest of the trip, with no overlap. Even exact readings allow either of these changes.

* Processing stays at 6 ms and the rest grows from 2 to 34 ms.
* Processing grows from 6 to 38 ms and the rest stays at 2 ms.

Here the increase is 32 ms. An upper bound below 32 ms on the increase in the rest would establish slower processing. A limit of “at most 32 ms” on that increase still allows the first account here.

**Conformance Checklist**

* **CC-B5.3.1 (Recover the FPF value used by the claim):** The result names the FPF value or relation used by the claim before treating a preferred expression as reusable.
* **CC-B5.3.2 (No kindhood by spelling):** A local expression, dotted name, table row, or diagram label does not become a U-kind. Recover a needed kind's candidate domain and membership distinction under C.3; use E.24.UK for another durable public FPF U-kind.
* **CC-B5.3.3 (Role boundary):** When *role* wording changes the claim, E.10.ROLE first recovers whether it means a local system-role kind, classification, assignment, participation, responsibility, or ordinary language. Each resulting claim then uses its FPF pattern.
* **CC-B5.3.4 (Relation and use boundary):** Claim an F.9 Bridge only when its endpoint cells and predicate make it obtain. Judge the named use separately under F.9:4.2, retaining its direction, correspondence rule, loss tolerance, polarity, and any required same-use reliance or assurance result. State other applicability and return conditions when they qualify the use; shared spelling proves none of them.
* **CC-B5.3.5 (Description boundary):** When the claim depends on distinguishing the described entity, description episteme, publication form, or carrier, use the description or publication pattern to recover that distinction.

**Common Anti-Patterns and How to Avoid Them**

| Anti-Pattern | What it looks like | Better FPF move |
| :--- | :--- | :--- |
| **Subtype explosion** | Every domain expression becomes a new root kind. | Keep the source-local wording when it suffices. Use C.3 for a needed kind and E.24.UK for a proposed durable public FPF U-kind. |
| **Magic synonym** | A table says "sensor = component" and is treated as identity or permission. | Recover each local claim and the FPF value used. Does “sensor” identify the device, a measurement capability, a publication about the sensor or the assignment of a system to the sensing role? If two distinct cells must be related, test the F.9 relation and judge the named use separately. |
| **Role-for-everything** | Evidence, status, local meaning, responsibility, and document use are all called roles. | Apply E.10.ROLE, then name the value or relation and use the pattern that defines or constrains it. A local system-role kind or assignment is only one possible result. |
| **Description collapse** | A diagram label is treated as the entity, interface, or method. | Keep entity, description episteme, conventions for reading the representation, and publication form distinct. |

