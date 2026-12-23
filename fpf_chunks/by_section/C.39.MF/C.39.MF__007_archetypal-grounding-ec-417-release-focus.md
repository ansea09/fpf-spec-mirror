---
chunk_kind: "child"
pattern_id: "C.39.MF"
pattern_title: "Choose and Reopen a Method Development Focus"
section_id: "C.39.MF:5"
section_title: "Archetypal Grounding — EC-417 Release Focus"
source_path: "FPF-Spec.md"
output_path: "by_section/C.39.MF/C.39.MF__007_archetypal-grounding-ec-417-release-focus.md"
commit_sha: "c908946d226420652e76fedf91c15df0fa47c439"
heading_path:
  - "C.39.MF — Choose and Reopen a Method Development Focus"
  - "C.39.MF:5 — Archetypal Grounding — EC-417 Release Focus"
line_start: 92455
line_end: 92485
dependencies:
  - "A.15.6"
  - "A.3.1"
  - "C.11"
  - "C.39"
  - "G.5"
keywords:
---

### C.39.MF:5 - Archetypal Grounding — EC-417 Release Focus

In the EC-417 release scenario, eight of twenty releases reopened. The package is commonly called the “release methodology”, so the first proposal is to replace it as one Method.

Three management questions expose different subjects in this scenario:

| Management question | Subject and claim | Boundary |
| --- | --- | --- |
| project scheduling | The release WorkPlan states intended integration at `D-21`, signed evidence at `D-8`, release at `D0`, and required people and rig time. | These are intended Work and resource claims; the schedule establishes no performed release Work. |
| recurring checks and approvals | The four identified Methods below supply reusable verification, integration, supplier-approval, and authorization actions; the reconciliation accounts remain candidates. | Keep each Method or account as its own subject; recurrence and co-use establish no composite Method. |
| closure of the pinout-evidence question | The claim to settle is whether the signed pinout and the version used in integration satisfy the release's evidence condition. | Recover the relevant evidence and acceptance rule; the record itself establishes neither satisfaction nor release authority. |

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

Integration is planned before signature. If signature must come first, even perfect tracing and immediate rig access leave the schedule infeasible. If provisional integration is allowed, check whether reconciliation and the remaining work can finish before release. So recover the applicable rule first. The schedule alone leaves the causes of the eight reopenings open.

With the rule known, reconsider tracing, rig access or the plan where they could change the decision. A proposal to constitute a single release Method would pose a separate design question.

The team also agreed to investigate rig access if two of the next three comparable delays occur with all required evidence ready and the rig unavailable. Check access now if this release already depends on it.

