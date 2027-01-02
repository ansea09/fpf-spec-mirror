---
chunk_kind: "child"
pattern_id: "A.2.3"
pattern_title: "U.PromiseContent — Promised Outcomes and Acceptance Criteria"
section_id: "A.2.3:5"
section_title: "Archetypal grounding (engineer‑manager friendly)"
source_path: "FPF-Spec.md"
output_path: "by_section/A.2.3/A.2.3__007_archetypal-grounding-engineer-manager-friendly.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.2.3 — U.PromiseContent — Promised Outcomes and Acceptance Criteria"
  - "A.2.3:5 — Archetypal grounding (engineer‑manager friendly)"
line_start: 7321
line_end: 7338
dependencies:
  - "A.2.2"
  - "A.2.8"
  - "A.6.C"
  - "A.6.P"
  - "E.10"
  - "F.12"
keywords:
  - "SLA"
  - "SLO"
  - "Work evidence"
  - "acceptance specification"
  - "access specification"
  - "claim scope"
  - "promise content"
  - "promised outcome"
  - "provider and consumer system-role kinds"
---

### A.2.3:5 - Archetypal grounding (engineer‑manager friendly)

Use the three offers below to read the acceptance clause. Storage availability can concern a population of requests, air pressure is promised at a particular place, and the passport deadline concerns one eligible application.

**Worked-case premise.** `E.24.UK` has already admitted the public `U.System` kind. Every entity named as a system in the rows below independently satisfies the complete A.1 criterion, including acting eligibility. If that premise cannot be established, keep the entity without system membership and stop only the provider-assignment, access-point, delivery-system, or Work-attribution claim that depends on it; other direct claims may continue under their subject patterns.

| Domain | Promise-content episteme | Provider and consumer assignments | Access specification | Delivery work | Evidence and evaluation |
| --- | --- | --- | --- | --- | --- |
| Cloud storage | Store and retrieve blobs up to 5 TB under declared criteria—for example, 99.9% availability and 99.999999999% durability (eleven nines); these values illustrate targets and are not defaults. | `CloudStoragePlatformSystem` holds `StorageProviderSystemRole`; `BackupControllerSystem` holds `StorageConsumerSystemRole`, each through an A.2.1 assignment occurrence and its declared species. | `S3ApiDescription-vX`, a `U.MethodDescription`; the endpoint is a separate bearer, treated as a `U.System` under the worked-case premise. | Dated PUT, GET, replication, and integrity-check Work occurrences participating in `PromiseContentUse`. | Suppose availability means the share of eligible retrievals that succeed during the month. Then 9,990 successes out of 10,000 meet the 99.9% target. For the separate durability target, inspect the object-loss measure over its stated period and the basis for the claimed probability. |
| Manufacturing utility | Deliver compressed air at 8 bar in Zone B under stated pressure, flow, and purity criteria. | `CompressedAirPlantSystem` holds `UtilityProviderSystemRole`; `LineBSystem` holds `UtilityConsumerSystemRole`, each through an A.2.1 assignment occurrence and its declared species. | `ZoneBManifoldAccessDescription`, a `U.MethodDescription`; the manifold is a separate bearer, treated as a `U.System` under the worked-case premise. | Dated compression and delivery Work occurrences. | Check the pressure at the Zone B delivery point under the promised flow. If the available reading is taken at the compressor, establish the delivery-point pressure from a local reading or a warranted pressure-drop calculation. Apply the purity criterion to the air delivered there. |
| Public passport service | Issue an admissible passport within 20 days under declared defect and eligibility criteria—for example, a limit of 1% on passports with defects. | `IssuingAgencySystem` holds `PassportIssuerSystemRole`; `ApplicantPersonSystem` holds `PassportApplicantSystemRole`, each through an A.2.1 assignment occurrence and its declared species. | `PassportApplicationAccessDescription`, a `U.MethodDescription`; portal and service-desk bearers are access-point `U.System` values under the worked-case premise when that boundary claim obtains. | Dated application-handling and passport-issuance Work occurrences. | The dates of this eligible application and its issuance settle whether the agency issued this passport by the applicant’s deadline. For the period target divide the number of eligible passports issued with at least one qualifying defect by all eligible passports issued in the period. Count each once. If none were issued, apply the agreed empty-period rule. |

**Key takeaway.** To test the promise, first find what the consumer may rely on. An individual delivery, a state at a specified place and time, and a proportion of eligible requests call for different evidence. Start from the promised unit and include eligible cases with no recorded delivery (§8.2). A claim about who did the work or which edition guided it needs separate grounds. Assignment, `PromiseContentUse`, evaluation, evidence, acceptance and publication retain their own participants. Any evaluation performed is itself `U.Work`.

**Locality replay.** In the cloud-storage row, identify `CloudStoragePromiseContent-v3`, `CloudStorageOfferScheme-2026`, and `EligibleStorageAccounts-EU-2026Q3` as the exact promise-content edition, its effective scheme, and its `U.ClaimScope`. The delivery record ties this account's PUT to the v3 offer during the stated interval. Another subscription could use the same endpoint under the v2 offer. With that delivery link, `PromiseContentUse(PUT-2026-07-14-1042, CloudStoragePromiseContent-v3, Interval-PUT-1042)` ties one dated delivery-work occurrence to that edition.

Name a selected model-use structure only in a receiving assertion or use that is model-local. If another catalog scheme is consumed, add the exact obtaining F.9 Bridge, the separate claim that it suits this bounded use, and the A.10 evidence-provenance relation with `RelianceDisposition=pass`. Use B.3 only if a named assurance claim about this use is current.

