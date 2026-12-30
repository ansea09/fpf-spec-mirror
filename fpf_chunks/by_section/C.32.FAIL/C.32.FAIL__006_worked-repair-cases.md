---
chunk_kind: "child"
pattern_id: "C.32.FAIL"
pattern_title: "Architecture Failure Recognition and Repair"
section_id: "C.32.FAIL:5"
section_title: "Worked Repair Cases"
source_path: "FPF-Spec.md"
output_path: "by_section/C.32.FAIL/C.32.FAIL__006_worked-repair-cases.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "C.32.FAIL — Architecture Failure Recognition and Repair"
  - "C.32.FAIL:5 — Worked Repair Cases"
line_start: 92472
line_end: 92487
dependencies:
  - "A.10"
  - "A.13"
  - "A.15.1"
  - "A.19.CPM"
  - "A.19.SelectorMechanism"
  - "A.2"
  - "A.2.1"
  - "A.20"
  - "A.21"
  - "A.6.F"
  - "A.6.M"
  - "A.6.P"
  - "A.6.RCD"
  - "B.3"
  - "C.11"
  - "C.18"
  - "C.19"
  - "C.19.1"
  - "C.27"
  - "C.29"
  - "C.3"
  - "C.30"
  - "C.30.AD"
  - "C.30.ASV"
  - "C.30.P"
  - "C.31"
  - "C.32"
  - "C.32.CONWAY"
  - "C.32.MLAO"
  - "C.32.P2S"
  - "C.32.PAD"
  - "E.10"
  - "E.10.ROLE"
  - "E.17"
  - "E.18"
  - "E.18.NET"
  - "E.24.PUB"
  - "F.6"
  - "G.5"
keywords:
  - "architecture failure cue"
  - "architecture repair cue"
  - "candidate repair"
  - "repair-entry family"
  - "selected-structure relation"
  - "source overread"
  - "stressed architecture object"
---

### C.32.FAIL:5 - Worked Repair Cases

C.32.FAIL is a repair-entry pattern. It takes a recognizable warning cue and returns one typed repair action over a selected architecture object. It is useful only when the repair action changes architecture handling.

**Can the temperature-estimator model be used as an installed module?** A model file is being treated as a module in a product architecture. The repair cue names the candidate module-interface relation, blocks the file-equals-module overread, and recovers interface behavior, admissible-use conditions, change policy, and evidence-decay boundary. Safety assurance follows only through its subject pattern. “This file describes the proposed temperature estimator. To substitute it for the installed module, I need an implementation accepted at the controller’s input and output interfaces under its timing limits.” If the file itself is executable, the reviewer can test that implementation with the relevant interface and timing conditions.

**Why are delivery exceptions increasing?** Local records show shorter delivery effort and more exceptions requiring evidence. Check which variants were delivered and which obligations created the exceptions. If a new contract requires an on-site check under either design, keep that check in both candidates. If variant-specific fields repeatedly force reviewers to reconstruct common evidence, a qualified shared rule and a local check may remove that work. Use [C.32.MLAO](https://fpf.tools/C.32.MLAO:4) to develop alternatives and establish what the comparison must cover for the affected deliveries. The count still serves a request for the number of recorded exceptions even while their cause is open.

**What happens to coordination costs when responsibility moves?** A stream-aligned team improves local delivery flow, but release testing and evidence responsibility remain shared. Trace a release through the shared test. Who now supplies its evidence? Whose wait or recheck changed? Relate the change in coordination to the affected teams, module interfaces and evidence requirements. A proposed responsibility retargeting names its direct predicate, the current and proposed participants, and the occurrence to replace. Return `missing-governor` only when no applicable predicate governs the relation; leave an unestablished application premise unresolved. Ordinary work organization, Method or plan structure, local kind, separate System-classification judgment, assignment, enactor relation, and actual Work network remain separate. C.32.CONWAY supplies only the architecture-influence synthesis frame or qualified pair row; it supplies none of those other facts.

**What, if anything, did the generator improve?** Where possible, compare the highest-scoring blueprint and the incumbent on the same task under the same scoring rule. Investigate how the changed connections could account for a difference. Check the effect in use and any operating constraint the score omits. Recover alternatives where the comparison needs them (§4). A publication can retain the proposal and its unresolved conditions under its own rules.

**Can we rely on the maintenance dashboard?** Trace the proposed isolation of one asset through the actual dependencies. Does the graph still show the connections that determine which operations would lose service? Check what the freshness scores date and what could have changed since then. Return timing and evidence claims to their subject patterns.

**Two placements that fail.** A searched AI workflow adds a verification function after model output, but the edge device has no resource margin and the cloud placement violates latency. Check which resources and time the verification actually needs. Look for another placement with C.32. Candidate repairs can, for example, add a local bearer, split verification into local and cloud steps, change deployment placement, or reject the configuration for the current evolution window. A narrower verification promise belongs to a changed remit. The responsible authority must accept it before the reduced demand can govern a deployment.

