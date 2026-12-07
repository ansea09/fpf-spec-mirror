---
chunk_kind: "child"
pattern_id: "B.5.3"
pattern_title: "Interpret Domain Vocabulary for an FPF Claim (Domain-Concept Bridge)"
section_id: "B.5.3:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.3/B.5.3__006_archetypal-grounding.md"
commit_sha: "67094a75d46fb290a7b23d79f1748c6966346309"
heading_path:
  - "B.5.3 — Interpret Domain Vocabulary for an FPF Claim (Domain-Concept Bridge)"
  - "B.5.3:5 — Archetypal Grounding"
line_start: 52808
line_end: 52846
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
* "Macrostate" makes a source-local claim about a state description or characteristic bundle over, for example, pressure, volume, temperature, and particle amount. State the scheme and units; recover an F.17 cell and its basis relation when the receiving claim needs them, and add a durable term row only when reuse needs one.
* In [Reynolds and Colonna's control-volume formulation](https://www.cambridge.org/core/books/abs/thermodynamics/control-volume-energy-analysis/420AFDFE9F5A1CA8ACE69378F42A4F2A), "control volume" denotes a selected region of space. Identify its boundary and the matter and energy transfers across it considered by the model. An engineer could say, “If we choose the outer surface of this casing as part of our control-volume boundary, heat leaving through that surface counts as an outward transfer in our energy balance.”


Physical-system claims in this example use `A.1` for system identity. `A.14` distinguishes the part and whole relations claimed; `A.22` defines how to identify a selected organization of established constituents and direct relations. `A.3.4` identifies an actual bounded change when one is claimed. Use `B.1.6` for any work-resource aggregation needed here and `C.16` for measured characteristics.

The control-volume boundary and exchange claims require the thermodynamic rule. If that rule is unavailable, retain the local description and name the missing rule rather than asserting the relation.


What this achieves:

* Domain constraints become reviewable without turning every domain word into a root kind.
* Verification can use the pattern that defines or constrains the recovered value: boundary discipline for a control volume, characteristic-space discipline for state variables, system-role-assignment discipline when an assignment is claimed, and publication-use or evidence-use discipline for reports and dashboards.
* The heat engine remains the same System across the accounts that discuss it. Any F.9 relation states how two distinct local meanings correspond; the named receiving-use claim states which losses block that use.

The same expression can be reused in an architecture view, a requirements document, and a simulation model only after each local claim identifies its value. If the claims use distinct local meanings, test any required F.9 relation and its receiving use separately.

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
| **Magic synonym** | A table says "sensor = component" and is treated as identity or permission. | Recover each local claim and the FPF value used. If two distinct cells must be related, test the F.9 relation and judge the named use separately. |
| **Role-for-everything** | Evidence, status, local meaning, responsibility, and document use are all called roles. | Apply E.10.ROLE, then name the value or relation and use the pattern that defines or constrains it. A local system-role kind or assignment is only one possible result. |
| **Description collapse** | A diagram label is treated as the entity, interface, or method. | Keep entity, description episteme, conventions for reading the representation, and publication form distinct. |

