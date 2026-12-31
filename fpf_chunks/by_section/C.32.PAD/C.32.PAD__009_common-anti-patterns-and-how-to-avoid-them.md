---
chunk_kind: "child"
pattern_id: "C.32.PAD"
pattern_title: "Project Architecture Decision After Candidate Synthesis"
section_id: "C.32.PAD:8"
section_title: "Common Anti-Patterns and How to Avoid Them"
source_path: "FPF-Spec.md"
output_path: "by_section/C.32.PAD/C.32.PAD__009_common-anti-patterns-and-how-to-avoid-them.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.32.PAD — Project Architecture Decision After Candidate Synthesis"
  - "C.32.PAD:8 — Common Anti-Patterns and How to Avoid Them"
line_start: 93257
line_end: 93270
dependencies:
  - "A.1.STM"
  - "A.10"
  - "A.15"
  - "A.15.6"
  - "A.19.CPM"
  - "A.19.SelectorMechanism"
  - "A.2"
  - "A.2.1"
  - "A.21"
  - "B.2"
  - "B.2.P"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.25"
  - "C.29"
  - "C.30"
  - "C.30.AD"
  - "C.30.ASV"
  - "C.30.TFS-REL"
  - "C.31"
  - "C.31.ASAP"
  - "C.32"
  - "C.32.ACE"
  - "C.32.ACS"
  - "C.32.ADA"
  - "C.32.ADR"
  - "C.32.CONWAY"
  - "C.32.FAIL"
  - "C.32.MLAO"
  - "C.32.P2S"
  - "E.11.PUR"
  - "E.17"
  - "E.18.NET"
  - "E.24.PUB"
  - "E.8"
  - "G.5"
keywords:
  - "ArchitectureDecisionRelation@Project"
  - "accepted loss"
  - "affected selected structure"
  - "architect-developer split"
  - "architecture-characteristic trade-off"
  - "method-use instruction"
  - "project architecture decision"
  - "reopen condition"
  - "selected architecture option"
---

### C.32.PAD:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Symptom | Repair |
|---|---|---|
| `ADRBeforeDecisionRelation` | The team starts from an ADR template and fills prose before the selected option, trade-off, and work consequences are recoverable. | Develop the selected option, grounds, trade-off and consequences while drafting; preserve proposal versus actual decision status. Use `C.32.ADR` for the needed description, without requiring a second record. |
| `CandidateWinnerByMetric` | One score, benchmark, or eval reading is treated as the architecture decision. | Recover the missing criterion, evaluation or comparison basis through its applicable pattern. Decide only when the affected structures, trade-offs and accepted losses support the intended use. |
| `StructureOnlyDecision` | The decision names a target structure but leaves teams unable to tell what they can change independently. | Try a change each team wants to make. Trace its effects through the connections and resources the teams share. Check permitted changes together (§4). State the expected effect, shared conditions, readiness and scope of independent choice. Cite a specific Method when the decision fixes it. Separate planned assignments from current ones and identify performers and their classification where those facts matter. Add responsibility, authority, permission, or commitment only under its independent direct predicate. If no predicate is admitted, record the missing governor. If actual Work is claimed, recover each performer through A.13 and let A.15.1 independently admit the `U.Work`. Add an F.6 ref only when precise assignment-bound attribution is consumed; its absence or failure alone leaves independently admitted Work intact. Recheck any admission premise questioned by the same finding and its dependent conclusions. |
| `MethodOnlyDecision` | The decision names a style, pattern or tool. Developers cannot tell how the parts are supposed to work together. | Trace the reason for choosing that method back to what the arrangement must achieve. Identify the required structures and the gains and losses expected from them. Use `C.30`, `C.30.ASV` or `C.32` if the intended arrangement is unclear. |
| `FrozenArchitectureDecision` | The decision has no source-return or reopen condition. | Trace the choice to a premise that could change. Identify what would undermine the choice or call for another look at the source (§4, step 12). State how to recognise that change and who can reconsider or supersede the decision. |
| `LensOrQBundleAsDecisionAuthority` | A view, structural-information lens, measurement row, Q-Bundle, or eval reading is treated as if it selected the architecture. | Use the subject predicate for the source: the mathematical rule and, when representation choice, transfer or reliance is unresolved, `C.29`; `C.25` for Q-Bundle, `C.16` for measurement, `C.32.ACE` for eval, and PAD for the actual decision relation. |
| `GovernanceByImplication` | Teams are expected to follow the decision, but no readiness, gate, evidence, assurance, or governance exit is named. | Check which steps need permission, evidence or a separate decision and when (§4, steps 8–11). Identify the rules and who can establish readiness or grant approval. Keep that determination separate from the design decision. |
| `ProjectSelectionOrRoleByDecision` | A PAD field is treated as proof that a project selected a System, or that the System gains a kind, classification, or assignment because the decision names it. | Keep the decision designation and every direct fact; recover role wording through `E.10.ROLE`, apply A.15.6, A.2, and A.2.1 independently, and construct or reuse the sufficient local compound claim only when needed. Return `missing-substrate[project-selection-conjunction]` only for unavailable required semantics, preserving separate unknown or failed case facts. |
| `NetworkOrInfluenceByCitation` | A cited network record, C.32.CONWAY frame or pair row, or PAD decision is treated as a network member, cross-flow occurrence, architecture-influence occurrence, performer, or actual structure effect. | Restore the exact E.18.NET network and direct relation patterns, use C.30.TFS-REL for architecture use, and keep expected structure effect modal until C.30 independently establishes the actual architecture relation. |

