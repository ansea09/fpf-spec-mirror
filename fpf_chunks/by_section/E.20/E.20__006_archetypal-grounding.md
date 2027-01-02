---
chunk_kind: "child"
pattern_id: "E.20"
pattern_title: "Mechanism Introduction Protocol: Introduce or Revise FPF Mechanisms"
section_id: "E.20:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/E.20/E.20__006_archetypal-grounding.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "E.20 — Mechanism Introduction Protocol: Introduce or Revise FPF Mechanisms"
  - "E.20:5 — Archetypal Grounding"
line_start: 143202
line_end: 143214
dependencies:
  - "A.15.3"
  - "A.6.1"
  - "A.6.7"
  - "E.10"
  - "E.15"
  - "E.18"
  - "E.19"
  - "E.8"
  - "E.9"
  - "F.18"
  - "G.2"
  - "G.Core"
  - "G.x"
keywords:
  - "MIP-run manifest"
  - "alias docking"
  - "authoring protocol"
  - "declaration-local operation members"
  - "governing-definition assignment"
  - "mechanism introduction"
  - "planned baseline"
  - "resolvable MechanismDefinitionRef"
  - "suite boundary"
  - "trigger triage"
  - "wiring"
---

### E.20:5 - Archetypal Grounding

**Optional citation, no suite or mechanism change.** A suite description adds only an optional citation of an already-introduced `U.Mechanism` episteme by its `MechanismDefinitionRef`. Its admitted membership, denotation, closure, conditions, pins, protocol semantics, and relied-on neighboring relations remain unchanged. Name the suite-governing locus and stop. This citation opens neither a new mechanism declaration target nor a MIP-run manifest. A membership addition instead uses the suite-change branch.

|  | Working rule | Add a mechanism to an existing suite *variant* | Introduce a new mechanism family + suite |
|---|---|---|---|
| **Scene** | Mechanisms evolve: new stages appear, methods mature, and planning records need to remain citeable. | A team needs a further stage in an existing suite variant without changing the kernel suite. A declared mechanism outside the variant already supplies the operation. The team also wants the choice fixed in a plan and bound for execution. | A new domain needs a mechanism family or species not yet present in any existing mechanism-profile cluster (for characterization: `A.19.*`), plus a suite that composes several distinct mechanisms with a P2W hook. |
| **Definition-locus assignment** | Each changed item has one governing definition. Make the change there. | 1) The target in the next row already exists. Resolve the declaration and its edition. 2) Add that member and its step to the variant at the suite definition. 3) Pin the variant in one WorkPlan. 4) Bind the chosen method through a `GPatternExtension`. | 1) Add the new operation-family declaration and archetypal grounding under the subject pattern. 2) Add `A.6.7.<FamilyKey>` describing the suite. 3) State suite-specific planned values inside one WorkPlan. 4) Here the team also publishes a synthesis and binds it for use, so add the corresponding SoTA packs and wiring modules. |
| **Resolvable target first** | No suite treats a dangling designator or reservation stub as an introduced mechanism. | Resolve the existing declaration in the required edition. Admit the mechanism only if it has been introduced. A reservation alone leaves membership open. | Create each mechanism target first; then publish suite membership by `MechanismDeclarationRef` with resolvable editions. |
| **Suite discipline** | Suites are descriptive: membership, conditions, pins, protocols; not mechanisms and not gates. | Add the stage to the variant’s `suite_protocols`. Here the protocol must provide a receiver for every admissible output of the preceding stage. Can the new stage take them all? If it cannot, who may choose a receiver, and can that person or system choose one in time that accepts every output still possible on the information available (§4.6)? Publication and telemetry remain outside the suite. | The new suite defines shared conditions and allowed pipelines and tests the transfers under §4.6 without duplicating mechanism semantics. |
| **P2W planning-to-work boundary** | One exact WorkPlan is the planning record; §4.7 governs its declaration-local rows, while the execution evidence may establish some or all of the values actually used. | The WorkPlan pins the chosen suite variant and any method or specification references; use declaration-local rows only for existing members under A.15.3. No row carries launch values or decision logs. | Declaration-local rows for existing members under A.15.3 state planned fillers and pins that downstream flows cite through the exact WorkPlan edition. |
| **SoTA updates** | A new method need not change the kernel. Who chose it and what remains to be bound? | Here the requester chooses. The plan fixes the scoring method by an edition-pinned reference. The `GPatternExtension` binds that method for execution. The kernel definition still applies. A method change calls for checking both plan and wiring. | The family ships method packs and wiring modules; the identity-bearing content of each introduced `U.Mechanism` remains at its mechanism-subject pattern. |

