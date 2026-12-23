---
chunk_kind: "child"
pattern_id: "B.4.1"
pattern_title: "Publish Candidate Routes for a Stabilized Cue (RoutedCueSet)"
section_id: "B.4.1:13"
section_title: "Worked Route Sets"
source_path: "FPF-Spec.md"
output_path: "by_section/B.4.1/B.4.1__014_worked-route-sets.md"
commit_sha: "760d0c01aff92ffc95d8926d197f55f120b5b4d2"
heading_path:
  - "B.4.1 — Publish Candidate Routes for a Stabilized Cue (RoutedCueSet)"
  - "B.4.1:13 — Worked Route Sets"
line_start: 49213
line_end: 49238
dependencies:
  - "A.15"
  - "A.16"
  - "A.16.0"
  - "A.16.1"
  - "A.6.A"
  - "A.6.P"
  - "B.4"
  - "B.5.2"
  - "B.5.2.0"
  - "C.16.Q"
  - "C.2.2a"
  - "C.2.4"
  - "C.2.5"
  - "C.2.6"
  - "C.2.7"
  - "C.2.LS"
  - "C.22.1"
keywords:
---

### B.4.1:13 - Worked Route Sets

#### B.4.1:13.1 - Multi-route operator case
**Which question does a warning justify asking?** Find out what a recipient can change now. A question about immediate action calls for the available means and authority to act. A question about the cause calls for evidence that can distinguish explanations. A question about a duty calls for the rule or undertaking, the party it covers and the circumstances that bring it into effect. One warning can prompt all three inquiries.

After a configuration change, reported latency rises. The operator can publish these three routes if the recipients need all three inquiries:

- `ActionInvitationRoute`,
- `ProblemAbductionRoute`,
- and `CommitmentInquiryRoute`.

The investigator would need grounds for explaining the delay. The duty manager would need to know whether the clause applies and whether its trigger was reached within the window. An increase alone can occur entirely below a trigger. Use `A.2.8` for the resulting duty question. An authorized intervention can be appropriate before either the cause or the contractual duty is established.

Suppose the only question now is whom to notify. The record establishes that the trigger was reached at one of two service desks during the covered window, but leaves the desk unidentified. If the current rule sends alerts from both desks to the same manager, the operator can notify that manager now. If the rules require different recipients and restrict disclosure to the responsible one, the same record leaves the choice open until the desk can be identified or an authorized disposition valid in both cases is found. A commission to publish the continuations for later shifts still requires an available publication. Neither a route choice nor its publication establishes that the notification was sent.

#### B.4.1:13.2 - Inquiry case
Two reports measure “latency” from submission to reply and from worker start to reply. Match the same attempt and reply on a common time base. The difference is worker start minus submission time. To isolate time in a queue, measure from entry to exit. Check whether submission coincides with entry and worker start with exit. Recover missing times for this attempt where possible. Otherwise capture them on the next test and leave the old interval open. The editor can label the intervals as soon as their definitions are known.

Suppose a queue warning prompted the team to move waiting requests to another service. The next shift inherits the change and its rationale. If the new service records only worker start and reply, a long wait and no wait can now look alike. Match starts to original submissions to recover the full delays to start. To intervene within five minutes, the shift could use a warning from the submission service while the request is still waiting. Allow time for action after the warning. The recipient may never need the timestamp. To establish excessive **total** delay afterwards, submission and reply times alone may suffice.

#### B.4.1:13.3 - Invalid jump
It is invalid to treat a routed cue set as if it were a hypothesis, a gate, or a work plan. The route account records candidate continuations; the subject pattern governs the downstream result.

#### B.4.1:13.4 - Specialization-route and nonhuman-utility split
For a new task family, `ProblemAbductionRoute`, `TaskFamilySpecializationRoute` and `NonHumanUtilityRoute` may all remain live. Retain the facts required by CC-B.4.1-6 and any corridor entry conditions. The routes leave the prompt, selector and policy to be justified.

