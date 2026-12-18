---
chunk_kind: "child"
pattern_id: "B.4.1"
pattern_title: "Publish Candidate Routes for a Stabilized Cue (RoutedCueSet)"
section_id: "B.4.1:13"
section_title: "Worked Route Sets"
source_path: "FPF-Spec.md"
output_path: "by_section/B.4.1/B.4.1__014_worked-route-sets.md"
commit_sha: "61422ebbcebd40e5d5b9b37b3e800fb8c12d4802"
heading_path:
  - "B.4.1 — Publish Candidate Routes for a Stabilized Cue (RoutedCueSet)"
  - "B.4.1:13 — Worked Route Sets"
line_start: 48759
line_end: 48782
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

An operator is asked what a service-latency alert warrants. As a cue for investigating the delay, the rise recorded after the configuration change warrants asking what caused it. The response-time clause may apply to a particular service and incident window. To compare possible continuations for the recipients, the operator may publish a route set containing:

- `ActionInvitationRoute`,
- `ProblemAbductionRoute`,
- and `CommitmentInquiryRoute`.

The investigator would need grounds for explaining the delay. The duty manager would need to know whether the clause applies and whether its trigger was reached within the window. An increase alone can occur entirely below a trigger. Use `A.2.8` for the resulting duty question. An authorized intervention can be appropriate before either the cause or the contractual duty is established.

Suppose the only question now is whom to notify. The record establishes that the trigger was reached at one of two service desks during the covered window, but leaves the desk unidentified. If the current rule sends alerts from both desks to the same manager, the operator can notify that manager now. If the rules require different recipients and restrict disclosure to the responsible one, the same record leaves the choice open until the desk can be identified or an authorized disposition valid in both cases is found. A commission to publish the continuations for later shifts still requires an available publication. Neither a route choice nor its publication establishes that the notification was sent.

#### B.4.1:13.2 - Inquiry case
Two service reports use “latency” for different intervals. One measures from submission to reply; the other starts its clock when a worker takes the request. Tell the investigator which timestamps each report used. If the event records are available, subtract the two start times for the same request to recover its queueing time. That may explain the discrepancy without running a new test. A test that records both timestamps can resolve the question for later requests when the old records omit one. The report editor can label the two intervals as soon as their definitions are known.

#### B.4.1:13.3 - Invalid jump
It is invalid to treat a routed cue set as if it were a hypothesis, a gate, or a work plan. The route account records candidate continuations; the subject pattern governs the downstream result.

#### B.4.1:13.4 - Specialization-route and nonhuman-utility split
A routed cue set for a new task family may keep `ProblemAbductionRoute`, `TaskFamilySpecializationRoute`, and `NonHumanUtilityRoute` live together. The point is to preserve the declared task family, utility target, any qualifying budget conditions, any unresolved facts needed for use or selection, and any relevant corridor-entry conditions without presenting those candidates as a justified prompt, selector, or policy choice.

