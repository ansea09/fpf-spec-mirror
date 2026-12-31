---
chunk_kind: "child"
pattern_id: "F.4"
pattern_title: "SystemRoleKindDescription — Describing an Exact System-Role Kind"
section_id: "F.4:7"
section_title: "Worked Cases"
source_path: "FPF-Spec.md"
output_path: "by_section/F.4/F.4__009_worked-cases.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "F.4 — SystemRoleKindDescription — Describing an Exact System-Role Kind"
  - "F.4:7 — Worked Cases"
line_start: 147057
line_end: 147098
dependencies:
  - "A.15"
  - "A.15.1"
  - "A.15.2"
  - "A.2"
  - "A.2.1"
  - "A.2.2"
  - "A.2.5"
  - "A.2.7"
  - "A.6.5"
  - "A.6.RSIR"
  - "A.7"
  - "C.2.1"
  - "C.3"
  - "C.3.2"
  - "E.10.D2"
  - "E.10.ROLE"
  - "E.24"
  - "F.10"
  - "F.14"
  - "F.15"
  - "F.18"
  - "F.5"
  - "F.9"
keywords:
  - "classification criterion"
  - "description episteme"
  - "effective scheme"
  - "local kind"
  - "non-inference boundary"
  - "system-role-kind description"
---

### F.4:7 - Worked Cases

#### F.4:7.1 - Pump Inspector System Role

`PumpInspectorSystemRoleKindDescription` is a C.2.1 episteme whose EntityOfConcern is the kind currently named `PumpInspectorSystemRole`. An admitted system counts when it obtains readings for the named pump and declared condition characteristics in the applicable inspection situation and returns the named pre-maintenance judgment from those readings. A maintenance technician, inspection robot or service team can be a member. Apply both conditions to the system the question names. The team can meet the criterion when a technician takes readings in the team’s inspection and another member uses those readings to return the team’s judgement on that pump. To classify the technician personally, establish what the technician does. A system that fails either condition is a non-member. A report is outside the domain.

`PlantA-PumpInspector-KindSignature-v4` and `Plant-A-Maintenance-Scheme` state the current definition and interpretation. Plant A provenance locates that definition; it does not identify the kind. The same kind continues through an aligned edition while the candidate range and two-part distinction continue; a material change to either calls for another kind.

To apply this definition, match the readings to the pump and inspection and trace their use in the judgement returned. A team might have taken fresh readings but sent a judgement copied from the previous inspection. Recover a missing predicate under A.6.RCD (`missing-governor`) or seek the missing decisive facts. If the rule applies, leave the answer `unknown` only while the missing facts could change it (§4.1). For a rule that requires the team to take readings, proof that it took none already rules the team out. Use A.6.F if the source hides the claims behind *function*.

The description says the kind concerns pump-condition inspection and does not denote repair. It may cite pump-inspection capability conditions or an inspection Method when a receiving Work claim needs them. Its boundary says that an inspection report is an episteme used through evaluation, evidence, source, or publication relations, not a system-role holder.

The description makes `PumpInspectorSystemRole` recognizable. It does not say that Robot-7 satisfies the kind, has an assignment, is capable of inspecting, has permission or readiness to inspect, enacted a Method, or performed Work. Those claims use C.3.2, A.2.1, A.2.2, A.2.8.PER, A.15, and the applicable evaluation or evidence relations.

#### F.4:7.2 - Reviewer System Role and Review Report

`ReviewerSystemRoleKindDescription` may describe the kind currently named `ReviewerSystemRole`. An admitted system counts when it compares the named pattern claims with each selected scale in the applicable review situation and returns the named reasoned judgment with the assessed values or defects. A person, team, or review service satisfying both conditions can be a member. A review report falls outside the candidate domain. A system that comments without applying the scales fails the test.

`PatternReview-2026-Reviewer-KindSignature-v2` states the current condition. The PatternReview source locates that definition; it does not identify the kind. The same kind continues only while the candidate range and substantive-review distinction continue under aligned editions.

This criterion requires evidence that the system made the comparison and returned the judgement. To check this, follow the reasons in the returned review back to the scales and the claims assessed. For attribution, use drafts, work records or witness accounts to check who made the comparisons and returned the judgement. If someone else sent it, establish whose judgement they were delivering and whether delivery counted as a return by that system. A prior appointment alone leaves both open. Compare A.2’s JournalReview case, where the criterion asks whether the candidate can supply the judgement. A candidate can satisfy that condition before doing this review. If a required predicate lacks a definition, return `missing-governor` under A.6.RCD. For missing facts apply §4 to the remaining evidence.

Alice's classification under that kind, any review appointment she holds, any dated review Work she performs, and any report used as evidence remain four separate claims. This compact description names none of their occurrence identities.

Use:

- A.2 with C.3 for the local kind and direct classification;
- F.4 for the description episteme;
- A.2.1 when a particular review assignment must be identified;
- A.13 followed by independent A.15.1 admission when a particular dated review Work occurrence is identified, and F.6 afterward when the claim also identifies the assignment under which that Work was performed; and
- A.10, B.3, G.6, or another direct relation for the report's evidence or assurance use.

The report is not a system-role holder and does not acquire an “evidence role.”

#### F.4:7.3 - Standard Used as a Specification or Source

The sentence “Standard S has the architecture-standard role in this Work” misclassifies the standard if it treats that episteme as a system-role holder. Establish which edition and clause the work uses. The designer could derive a limit from that clause. A reviewer could use it to check an independently proposed limit. Neither use tells us whether an applicable agreement or other authority requires compliance. If a separate claim classifies the system applying the standard, establish that it satisfies the stated system-role kind. If an assignment is claimed, identify the assignment separately.

#### F.4:7.4 - Access Role Is Not Automatically a System Role

RBAC *role* often names a permission grouping. If the current claim concerns permission or access standing, use the direct policy, deontic, access or status relation. Treat a local access term as a system-role kind only when A.2 and C.3 establish its candidate domain, work-facing membership distinction and identity. Classify a particular candidate when the receiving use needs that judgment. Permission and assignment remain separate.

