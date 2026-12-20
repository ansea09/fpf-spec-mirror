---
chunk_kind: "child"
pattern_id: "A.2.8"
pattern_title: "U.Commitment — Individual Duties to Act or Refrain"
section_id: "A.2.8:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.2.8/A.2.8__008_archetypal-grounding.md"
commit_sha: "166b04736f760725f4d95c82e80434f0702da4b2"
heading_path:
  - "A.2.8 — U.Commitment — Individual Duties to Act or Refrain"
  - "A.2.8:5 — Archetypal Grounding"
line_start: 9186
line_end: 9220
dependencies:
  - "A.10"
  - "A.15.1"
  - "A.2"
  - "A.2.1"
  - "A.2.3"
  - "A.2.6"
  - "A.2.8.PER"
  - "A.2.9"
  - "A.6.B"
  - "A.6.C"
  - "A.6.RCD"
  - "A.7"
  - "C.3"
  - "F.6"
keywords:
  - "actual bearer"
  - "constitutive rule"
  - "do not identify an individual bearer or institute a duty"
  - "individual duty"
  - "instituting basis"
  - "obligation"
  - "prohibition"
  - "recommendation-as-duty"
  - "validity interval"
---

### A.2.8:5 - Archetypal Grounding

#### A.2.8:5.1 - Incident Response

Current `IncidentResponsePolicy-2026` says that systems assigned to `ProviderSystemRole` are subject to a four-hour incident-response prescription. That policy and its kind reference remain generic content.

`OpsTeamProviderAssignment-2026` is an assignment occurrence with admitted System `OpsTeam` as holder; its species is declared under `U.SystemRoleAssignment`. If the policy contains the holder-application rule, speech act `SA-Issue-IncidentDuty-2026 : U.SpeechAct` is the policy-recognized instituting Work, and the predicate is satisfied, then `IncidentResponseCommitment-2026 : U.Commitment` obtains with `OpsTeam` as duty bearer. Its modality is `MUST`; its referents include `SVC-SLO-RESP-4H` and the Sev-1 applicability claim; its scope is `IncidentManagement`; and its validity window is the interval established by the rule.

The commitment assertion may cite `E-SLO-RESP-1`, incident tickets, timestamps, and the selected clock source for adjudication. Those values make reliance testable; `SA-Issue-IncidentDuty-2026` remains the policy-recognized instituting Work.

If `OpsTeamProviderAssignment-2026` ends and `RecoveryTeamProviderAssignment-2026` begins, apply the constitutive rule's continuity conditions. When the rule ties duty continuity to the assignment, the OpsTeam commitment ends and a RecoveryTeam commitment begins only after its own required basis and facts obtain. If the rule instead preserves the duty for the same system across a replacement assignment, the continuity decision says so. Any duty that obtains under §4.2 for a different bearer has another occurrence identity.

**Example of an open case.** A covered incident occurs at 08:00. A response is due four hours after occurrence. At 10:00 the provider changes and the incident still awaits a response. Under a rule keeping open cases with the original provider, OpsTeam still owes the response by noon. Under a rule ending that duty and instituting a RecoveryTeam duty for open cases on the original clock, RecoveryTeam owes it by noon. If OpsTeam's duty ends and RecoveryTeam takes only new incidents, neither duty covers the outstanding response after 10:00. Check who else, if anyone, has undertaken to meet the noon deadline.

Likewise, a second policy-recognized act reissuing the same uninterrupted duty identifies another commitment only when the constitutive rule makes that instituting basis identity-bearing; otherwise the new act is a new ground or record for the continuing occurrence.

A policy-recognized speech act can also institute `ShutdownNoticeCommitment-7` directly for admitted system `PlantController-7`.

`IncidentResponseCommitment-2026` can obtain while no incident-ownership responsibility relation exists. Conversely, an admitted `MaintenanceActionResponsibilityRelation@Plant` can obtain while no `U.Commitment` obtains. Both can obtain for the same system and interval only as separately identified relations with separate predicates, participants, bases, and occurrence identities.

If the corpus lacks the constitutive rule or the required instituting-relation predicate, return `missing-governor[individual commitment institution]`. If the available facts establish that the rule's required instituting act did not occur, `IncidentResponseCommitment-2026` does not obtain under §4.2. If deciding evidence is unavailable, reliance on the commitment assertion is `unknown`.

#### A.2.8:5.2 - Protocol Rule

**Example of finding the bearer of a prescription.** A protocol description says “Participants MUST follow the state machine; invalid traces are rejected; traces are retained for audit.” Which duties can you derive?

- Recover the state machine and its safety or progress properties as L-claims. Identify the A-claims that determine which traces are admissible.
- The first clause prescribes conformance for participants. Identify the state-machine rules it incorporates.
- For the second clause, separate the admission rule, any duty to enforce it and any report of enforcement (A.6.B §4.2). Who must ensure rejection? Whether anyone actually rejected a trace is a further question requiring evidence.
- The last clause leaves the keeper of the traces unnamed. Check separately what the policy requires and what anyone actually retained. If retention is required, find the rule that assigns it. An archive operator could bear that duty.
- For each proposed individual duty, apply §4.2 and cite the exact content that bearer must satisfy.
- Use trace carriers and evidence claims for later adjudication.

A `ParticipantImplementerSystemRole` reference in the policy names a kind. Identify the actual bearer and apply the constitutive rule with its required basis before asserting the individual commitment.

