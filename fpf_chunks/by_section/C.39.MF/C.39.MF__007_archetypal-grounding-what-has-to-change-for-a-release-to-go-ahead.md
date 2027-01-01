---
chunk_kind: "child"
pattern_id: "C.39.MF"
pattern_title: "Choose and Reopen a Method Development Focus"
section_id: "C.39.MF:5"
section_title: "Archetypal Grounding — What has to change for a release to go ahead?"
source_path: "FPF-Spec.md"
output_path: "by_section/C.39.MF/C.39.MF__007_archetypal-grounding-what-has-to-change-for-a-release-to-go-ahead.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.39.MF — Choose and Reopen a Method Development Focus"
  - "C.39.MF:5 — Archetypal Grounding — What has to change for a release to go ahead?"
line_start: 102310
line_end: 102344
dependencies:
  - "A.15.6"
  - "A.3.1"
  - "C.11"
  - "C.39"
  - "G.5"
keywords:
---

### C.39.MF:5 - Archetypal Grounding — What has to change for a release to go ahead?

In the EC-417 release scenario, eight of twenty releases reopened. The package is commonly called the “release methodology”, so the first proposal is to replace it as one Method.

Three management questions expose different subjects in this scenario:

| Management question | Subject and claim | Boundary |
| --- | --- | --- |
| project scheduling | The release WorkPlan states intended integration at `D-21`, signed evidence at `D-8`, release at `D0`, and required people and rig time. | These are intended Work and resource claims; the schedule establishes no performed release Work. |
| recurring checks and approvals | The four identified Methods below supply reusable verification, integration, supplier-approval, and authorization actions; the reconciliation accounts remain candidates. | Keep each Method or account as its own subject; recurrence and co-use establish no composite Method. |
| closure of the pinout-evidence question | What does the release rule say must be shown about the pinout the supplier signed and the revision the team used in integration? Can the team show it? | Recover the relevant evidence and acceptance rule; the record itself establishes neither satisfaction nor release authority. |

The status inventory contains four identified Methods: `M-HW-Verify`, `M-SW-Integrate`, `M-Supplier-Approve`, and `M-Release-Authorize`. It also contains candidate accounts `C-Evidence-Reconcile-Internal`, `C-Evidence-Reconcile-Supplier`, and `C-AI-Trace-Review`. `C-EC-Release-v2` is only a proposed-whole account.

The PLM, CI, test rig, AI provider, safety capability, and supplier responsibility are support, System, capability, access, or assignment subjects rather than Method candidates by position.

| Focus option | Result |
| --- | --- |
| one Method: `C-EC-Release-v2` | the project has no grounds to rely on this whole as an established Method for the current release |
| established release-Method family | rejected because no governed family membership is supplied |
| project-local `LG-EC417-ReleaseMethods` grouping | retained only as a comparison locator; no family claim |
| `C-AI-Trace-Review` | a trace suggestion could locate a missing link to an approved revision. It cannot determine whether integration may precede signature. |
| relations among verification, integration, approval and release | investigate which evidence integration requires and when it must be available |
| test-rig support decision | retained as a rival non-Method return, but evidence does not make it the sole focus |

Integration is planned before signature. If signature must come first, even perfect tracing and immediate rig access leave the schedule infeasible. If provisional integration is allowed, check whether reconciliation and the remaining work can finish before release. Recover the rule before committing to that schedule. If access could lapse while the team finds out, check whether it can hold a slot usable under either rule. The schedule alone leaves the causes of the eight reopenings open.

Suppose provisional integration is allowed. The engineer can reconcile the signed pinout with the integrated revision from the two original records. The release team could see only a summary showing the latest revision. Compare two integration histories with the same summary and the same revision signed for this release. Try one integration with that signed revision and one with an earlier one. If the release rule calls for proof that the team used the signed revision, only the first history has the match the team must show. The summary alone cannot establish it. Try showing the integrated and signed revisions separately. Try the comparison with the release team’s access and time allowance. Include the time to receive the engineer’s authorised finding if the team relies on it. If the team can use the comparison in time, the remedy can retain the method. If no retained information distinguishes the two histories, changing the display alone cannot recover which revision was used.

**What did our shortlist exclude (§4.1)?** Both revisions can now be retrieved instantly, but the signed one arrives with eight working days left. Reconciliation takes two days and must finish before five uninterrupted days of rig tests. Only the first five days are booked. Even immediate access to the records leaves only three booked days after reconciliation. The project had authorised changes to tracing alone.

The team can extend that booking through day seven. The supplier can sign two working days earlier, but only after an earlier review. Both dates can move. No other changes can affect the timing, and either plan fits the budget. With the extension alone, the team can test on days three to seven. With both dates moved, it can finish reconciliation before day one and test on days one to five. An earlier review alone leaves the old signature date. An earlier signature alone is forbidden. The team can reopen just the booking, or both the review and signature dates. No one of the three has to change in every solution. If the review date becomes fixed, the booking extension becomes necessary. If the extension is then unavailable, the project needs another plan or a different commitment. A proposal to constitute a single release Method would pose a separate design question.

The team also agreed to investigate rig access if two of the next three comparable delays occur with all required evidence ready and the rig unavailable. Check access now if this release already depends on it.

