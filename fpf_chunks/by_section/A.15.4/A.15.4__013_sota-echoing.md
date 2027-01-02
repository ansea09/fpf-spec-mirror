---
chunk_kind: "child"
pattern_id: "A.15.4"
pattern_title: "Work-Relevant Appearance-Based Reliance Repair"
section_id: "A.15.4:8"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/A.15.4/A.15.4__013_sota-echoing.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.15.4 — Work-Relevant Appearance-Based Reliance Repair"
  - "A.15.4:8 — SoTA-Echoing"
line_start: 36539
line_end: 36553
dependencies:
  - "A.10"
  - "A.13"
  - "A.15"
  - "A.15.1"
  - "A.15.5"
  - "A.16.0"
  - "A.2.1"
  - "A.2.5"
  - "A.2.8"
  - "A.2.8.PER"
  - "A.2.9"
  - "A.20"
  - "A.21"
  - "A.6"
  - "A.6.B"
  - "A.6.C"
  - "B.3"
  - "C.2.1"
  - "E.10"
  - "E.10.MOVE"
  - "E.17"
  - "E.17.EFP"
  - "F.6"
keywords:
  - "allowed or blocked use"
  - "appearance-based reliance"
  - "copied approval"
  - "credential"
  - "dashboard"
  - "exact attempted use"
  - "generated explanation"
  - "governing pattern and direct object"
  - "optional comparison rows"
  - "orientation and source-finding"
  - "prerequisites"
  - "project-side reference"
  - "publication face"
---

### A.15.4:8 - SoTA-Echoing



| Claim need | Source contribution | Named source | FPF application | Shortcut rejected |
| --- | --- | --- | --- | --- |
| What has a policy answer settled? | Cedar can deny because a prohibition applied or because no permission matched. Its diagnostics can distinguish the two. With caching enabled, a repeated OpenFGA check can still use earlier data. | [Cedar, authorization algorithm](https://docs.cedarpolicy.com/auth/authorization.html) and [OpenFGA, consistency modes and caching](https://openfga.dev/docs/interacting/consistency). | Adopt the distinction between a decision and its grounds. Adapt it in §3.4 to recover what could change the decision and which check can reach the changed source. | The same immediate action can call for different remedies. Recheck freshness after a change in the source or the way it is queried. |
| Whose status was checked? | A credential holder can present claims about someone else. Status entries can address different purposes, and the verifier must resolve conflicts under the applicable rule. | [W3C Verifiable Credentials Data Model 2.0 §§1.2, 4.10](https://www.w3.org/TR/vc-data-model-2.0/#status) and [Bitstring Status List 1.0](https://www.w3.org/TR/vc-bitstring-status-list/) for one way of checking entries. | Adopt the role and status distinctions. In §§3.5 and 3.1 trace the claim to the assignment or proposed action. The review deadline and access rules belong to the case. | A revocation check alone cannot exclude suspension. Reopen when the status purpose, required link or rule changes. |
| Provenance and attestation marks need a checked link to the underlying assertions and a defined scope for using those assertions as evidence. | C2PA 2.4 binds provenance assertions to assets through signed claims and defines validation of their bindings and signatures. SLSA v1.2 build provenance describes a build's inputs, builder and execution; verification checks the artifact and provenance against trusted identities and expected values. in-toto Statement v1 binds a typed predicate to artifact subjects identified by digest. | [C2PA Specifications 2.4](https://spec.c2pa.org/specifications/specifications/2.4/specs/C2PA_Specification.html); [SLSA v1.2 build provenance](https://slsa.dev/spec/v1.2/build-provenance) and [artifact verification](https://slsa.dev/spec/v1.2/verifying-artifacts); [in-toto Statement v1](https://github.com/in-toto/attestation/blob/main/spec/v1/statement.md). | Follow the mark to the independently established provenance or process-trace relation. Use A.10 for bounded reliance on it and the direct subject pattern for any further truth, release, permission, gate or Work claim. | Use validated provenance as evidence within its supported scope; reject inferring truth, release authorization, deontic permission, gate passage, assurance or work occurrence from a mark alone. |
| Did the deployment take place? | In GitHub Actions, approval can leave other protection rules to satisfy before a job can proceed. Some configurations also allow a bypass while jobs are pending. | [GitHub Actions, Reviewing deployments](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/review-deployments). | Adapt the distinction in §§3.5 and 3.1. Recover the applicable conditions, decision and actual performance separately. Check the configured exceptions before inferring which route was taken. | Approval alone leaves execution open. A completed run can leave the approval route open. Recheck after a change in protection rules. |

**Source scope and FPF application.** The FPF applications and rejected shortcuts above are this pattern's adaptation of the cited contributions. Use §3 to identify the relation or result required for the intended reliance, then inspect the relevant content and case facts under its authority, evidence and currentness conditions. Verified provenance may support a Work claim within its recorded scope; a visible mark alone is insufficient.



