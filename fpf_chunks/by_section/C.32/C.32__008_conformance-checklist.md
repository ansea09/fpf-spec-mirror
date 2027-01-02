---
chunk_kind: "child"
pattern_id: "C.32"
pattern_title: "Architecture Candidate Synthesis"
section_id: "C.32:7"
section_title: "Conformance Checklist"
source_path: "FPF-Spec.md"
output_path: "by_section/C.32/C.32__008_conformance-checklist.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.32 — Architecture Candidate Synthesis"
  - "C.32:7 — Conformance Checklist"
line_start: 89037
line_end: 89049
dependencies:
  - "A.10"
  - "A.15"
  - "A.19.CPM"
  - "A.19.SelectorMechanism"
  - "A.22"
  - "A.3.4"
  - "A.6.F"
  - "A.6.M"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.16.P"
  - "C.18"
  - "C.19"
  - "C.19.1"
  - "C.25"
  - "C.30"
  - "C.30.ASV"
  - "C.30.ILC"
  - "C.30.LCA"
  - "C.30.P"
  - "C.30.TFS-REL"
  - "C.31"
  - "C.31.ASAP"
  - "C.32.ACE"
  - "C.32.ACS"
  - "C.32.CONWAY"
  - "C.32.FAIL"
  - "C.32.HCS"
  - "C.32.LCA"
  - "C.32.MLAO"
  - "C.32.MWA"
  - "C.32.P2S"
  - "C.32.PAD"
  - "E.18"
  - "E.22"
  - "E.23"
  - "G.5"
  - "U.Structure"
keywords:
  - "CandidateArchitecturePalette@Project"
  - "architecture candidate synthesis"
  - "architecture characteristics"
  - "retained alternatives"
  - "selected structures"
  - "trade-off front"
---

### C.32:7 - Conformance Checklist

| ID | Requirement | Purpose |
|---|---|---|
| `CC-C32-1` | The use names one synthesis question and intended palette use. For each configuration it identifies the described holon and the current architecture relations and selected structures that matter to this question. Add ClaimScope or a bounded model-use structure when the synthesis depends on it (§1). | Keeps the palette local without a generic context premise. |
| `CC-C32-2` | For each candidate, trace how the structures contribute together. Use the account, the rules of the field and any sources the recipient can consult in time (§4, step 5). Which contributions or connections, if any, still have to be established? | Prevents one-structure optimization from masquerading as synthesis. |
| `CC-C32-3` | Architecture characteristics and any quality bundles are named before candidate comparison. | Keeps functional demand distinct from architecture trade-offs. |
| `CC-C32-4` | Each candidate configuration names selected structure changes, expected gain, known loss, and constraint fit. | Makes the candidate actionable. |
| `CC-C32-5` | Compressed, generated or view-derived candidates carry a source-return condition when omitted distinctions change their receiving use. | Keeps dependent source-use or decision claims tied to recoverable grounds. |
| `CC-C32-6` | Archive, front, pool-treatment, G.5 result declaration, publication availability, local choice, and decision uses have named patterns for the next questions. | Keeps synthesis separate from downstream receiving claims. |
| `CC-C32-7` | Each configuration explains how its selected structures work together toward the required result and which dependencies constrain it. | Makes the synthesis usable beyond a list of parts. |
| `CC-C32-8` | When a source limits which designs can be explored or how the designers can realise one, consult [C.32.CONWAY §4.1.1](https://fpf.tools/C.32.CONWAY:4.1.1) before relying on Conway’s law, mirroring or the inverse maneuver. Identify the kind of source and the direct relation or precise provisional status. Recover the C.30 relation or modal claim for each architecture involved, including both for a correspondence. Establish acting, Work and transformation facts separately. | Distinguishes a constraint on the design search from one on the use of a design and allows for both. |

