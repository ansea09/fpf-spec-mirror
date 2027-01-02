---
chunk_kind: "child"
pattern_id: "A.3.1.QM"
pattern_title: "Qualify a Method for Its Intended Contribution"
section_id: "A.3.1.QM:5"
section_title: "Archetypal Grounding — EC-417 Individual Stops"
source_path: "FPF-Spec.md"
output_path: "by_section/A.3.1.QM/A.3.1.QM__007_archetypal-grounding-ec-417-individual-stops.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.3.1.QM — Qualify a Method for Its Intended Contribution"
  - "A.3.1.QM:5 — Archetypal Grounding — EC-417 Individual Stops"
line_start: 12358
line_end: 12383
dependencies:
  - "A.3.1"
  - "A.3.1.CC"
  - "A.3.1.DR"
  - "A.3.1.FT"
  - "A.3.1.MR"
  - "A.3.1.WT"
  - "C.39.RQ"
keywords:
---

### A.3.1.QM:5 - Archetypal Grounding — EC-417 Individual Stops

**Example of qualifying a contribution when the project may miss its target.** In EC-417 the project plans a release. Its rules call for signed supplier evidence before safety closure and reserve the decisions below for assigned human agents with the relevant permission or authority. The supplier agreement keeps confidential geometry outside the AI provider.

The team considering `M-Supplier-Approve` needs to know which revision the supplier approves or whether approval is missing. Can the team tell which revision a signed approval covers and stop in time if that approval is missing? A procedure that treated a signature for an earlier revision as approval of the present one would fail this test. Even with a suitable procedure, a team unable to obtain the decision in time would have to withhold release. These judgements concern different contributions.

The EC-417 dossier supplies four identified Methods and several candidate accounts. The following qualifications describe what each can contribute with the stated support. Check availability for the intended work before relying on it.

| Subject and prior status | Individual result | A.3.1.QM return |
| --- | --- | --- |
| `M-HW-Verify`, identified Method | accepts the affected change and pinout version; produces a verification result with named rig and hardware capability conditions | qualified with the stated rig and capability |
| `M-SW-Integrate`, identified Method | accepts explicitly versioned provisional or signed pinout evidence; its integration record preserves the exact edition, any provisional uncertainty, and the edition used; later signed evidence supersedes a provisional edition only for safety-closure reliance while the earlier use and provisional-to-signed relation remain traceable; software remains reversible until `D-1` | qualified under the evidence-version, history, closure-reliance, and reversibility conditions |
| `M-Supplier-Approve`, identified Method | returns signed approval for the revision at issue or explicitly stops for lack of approval. The work depends on supplier-configuration responsibility and access to the evidence | qualified to supply the approval or the explicit stop under the named access and responsibility conditions |
| `M-Release-Authorize`, identified Method | `ReleaseDecider-17` performs `W-ReleaseDecision-17` under `ASG-ReleaseDecision-17` with independently established `AUTH-ReleaseDecision-17`. The admitted human System checks the safety result and evidence against the release rule. Missing signed evidence bars release. | Within this assignment and authority the procedure qualifies to return release, withholding or the next slot under the stated verification and evidence rules (FPF.Reference §16.9.6). |
| `C-Evidence-Reconcile-Internal`, candidate account | eight internal cases support an account in which the versioned provisional edition, uncertainty, and earlier integration use remain traceable through reconciliation to later signed evidence before closure | retained as a candidate account; `A.3.1` identification remains open |
| `C-Evidence-Reconcile-Supplier`, candidate account | From four supplier cases the investigators predicted that a change in geometry from the supplier would require signed evidence for closure. In the held-out thirteenth case the team waited for a signature. To establish whether the signature was required in that case, check the rule then in force (FPF.Reference §16.9.4). | Retain the account. Method identity remains open. |
| `C-AI-Trace-Review`, candidate account | The AI provider suggests a link. For each suggestion the team uses, `TraceReviewer-17` must accept or reject it under `ASG-TraceReview-17` and `PERM-TraceAcceptReject-17`. The provider holds neither. In the recorded case the reviewer accepted the link (FPF.Reference §16.9.5). | Retain the human-governed account for proposing and reviewing links. Method identity remains open. |

**Example of widening the task.** Suppose the team also wants to identify gaps in evidence for every claim it must substantiate in this review. Start from the rules for the review and what the change could affect. For example, for each applicable safety clause, identify what the team has to show about the changed design. A claim with no suggested link could be missing from the reviewer's list, even if every suggestion on it received the right decision. Which claims have a verified link to adequate evidence? For each remaining claim in scope, examine the relevant sources. Finding adequate evidence there would expose a gap in the links or their verification. To establish a gap in the evidence, the team must rule out adequate support across all eligible sources, including permitted combinations of sources. The recorded acceptance settles one proposal. The team would have to arrange this additional work separately.

The `provider-default AI proposal` describes no identified Method or candidate Method account to qualify. The team can still judge the proposed disclosure. Sending confidential geometry to the provider would breach the supplier agreement, so this route is closed. The proposal also leaves the human decision maker, covering assignment and applicable permission or authority unspecified. Recover those facts before relying on any revised route that needs them.

`A-17` maps signed or explicitly provisional pinout-version fields into five stored integration bundles, preserving the edition, uncertainty and earlier use after signed evidence supersedes it for closure. For another bundle check the fields, schema edition and preserved history, or show that a verified schema rule covers it. This establishes a local connection.

The criterion for an individual contribution determines when to stop. A project asking only whether `M-HW-Verify` fits the stated verification task can finish with its qualification. A project investigating supplier reconciliation can retain `C-Evidence-Reconcile-Supplier` and keep the `A.3.1` identity question open. EC-417 continues to C.32.MWA.PP because the alternatives combine safety work, board meetings, evidence routing and recovery differently. The project still has to establish whether the participants can carry out that work together.

