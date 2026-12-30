---
chunk_kind: "child"
pattern_id: "A.21"
pattern_title: "Gate Decisions from Independent Check Results"
section_id: "A.21:5"
section_title: "Worked cases"
source_path: "FPF-Spec.md"
output_path: "by_section/A.21/A.21__007_worked-cases.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "A.21 — Gate Decisions from Independent Check Results"
  - "A.21:5 — Worked cases"
line_start: 45464
line_end: 45481
dependencies:
  - "A.10"
  - "A.15.5"
  - "A.2"
  - "A.2.1"
  - "A.2.6"
  - "A.20"
  - "B.3"
  - "C.3.2"
  - "E.17"
  - "E.18"
  - "F.17"
  - "F.19"
  - "F.6"
  - "F.9"
  - "G.11"
  - "G.6"
keywords:
---

### A.21:5 - Worked cases

#### A.21:5.1 - Ordinary local pass

To start `CalibrationCycle-17` before 16:00, `WorkshopEntryProfile-E5` requires a current calibration certificate for the wrench and a closed enclosure. Here `CalibrationCertificate-44` for `TorqueWrench-12` is current under `CalibrationRule-E3`. `WorkshopEnclosure-2` is closed under `EnclosureRule-E2`. Both checks were performed. Both results map to `pass`, so `WorkshopEntryGate-4` returns `pass`. The pass completes the assigned operator’s start conditions if the operating rule so provides and the authorization is current. Where a further release is required the same pass settles only the equipment question. Recheck if the instrument, certificate edition, enclosure state, profile edition or time window changes. Neither publication nor a replay record is required here.

#### A.21:5.2 - Unknown and failed checks

If the state of `WorkshopEnclosure-2` cannot be established, that application is `unknown`; it does not disappear as `abstain`. The profile maps it to `block`, so the action is “hold the cycle and inspect the enclosure”. If `CalibrationCertificate-44` is expired while the enclosure check passes, the certificate application maps to `block`; the passing enclosure result remains available for repair and need not be rerun unless its own recheck condition is met.

If inspection was not performed after the block was already known, record that check as `notRun`. It remains in the required set and cannot support `pass`.

**Which finding could change the trial?** Apply [§4.6](https://fpf.tools/A.21:4.6). A team wants to try a proposed method. A supplier ran three checks. Under the profile the result of check A bars the trial (`block`) and that of B limits it to a simulator (`degrade`). The team knows that C either requires supervision (`degrade`) or adds no restriction (`pass`). Only the supplier has that report. Predict the decision value with all findings available. Suppose any one check may be withdrawn and the other findings, mappings and restrictions stand. While A remains, predict `block`. Without A, B ensures `degrade`. To tell whether the profile would allow an **unsupervised** simulator trial then, get C’s finding while you can. If it never reaches the team, apply the profile’s rule for missing evidence before acting. If C could itself block the trial, even the value after withdrawal of A could depend on C.

#### A.21:5.3 - Conditional high-consequence extension

`RegulatedReleaseProfile-E9` adds `RegulatedConformance(Regulator-X, Rule-E9)` and evidence-completeness applications for `ReleaseLot-27`. Unknown regulator conformance maps to `block`. The profile cites Regulator X, Rule E9, the evidence tolerance, the refusal consequence, and the window. If the decision is published, apply E.24.PUB for the publication occurrence, form and carrier, adding E.17 when a source-backed reader face and return to source are needed. If reuse is claimed, supply the equivalence witness for the reused inputs; an audit record remains optional. Internal reuse alone does not require publication.

