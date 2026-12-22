---
chunk_kind: "child"
pattern_id: "A.2"
pattern_title: "System-Role Kinds and Assignments"
section_id: "A.2:7"
section_title: "Working Guidance"
source_path: "FPF-Spec.md"
output_path: "by_section/A.2/A.2__009_working-guidance.md"
commit_sha: "4f2ece17f0a03994781037126715cf2840540941"
heading_path:
  - "A.2 — System-Role Kinds and Assignments"
  - "A.2:7 — Working Guidance"
line_start: 5382
line_end: 5393
dependencies:
  - "A.1"
  - "A.15"
  - "A.2.1"
  - "A.2.5"
  - "A.2.7"
  - "A.6.REL"
  - "A.6.RSIR"
  - "C.3"
  - "C.3.1"
  - "C.3.2"
  - "E.10.ROLE"
  - "F.4-F.6"
keywords:
  - "U.SystemRoleAssignment"
  - "ambiguous role wording"
  - "assignment"
  - "holder System"
  - "local System classification"
  - "system-role kind"
  - "work-facing contribution"
---

### A.2:7 - Working Guidance

1. Identify the candidate and confirm its independent A.1 admission as `U.System`.
2. Recover the local kind by saying which systems can count, which work-facing condition separates members from relevant non-members, and what changes preserve that distinction. Record practice or source provenance only when it helps find or compare the definition.
3. Declare or select the exact `KindSignature` edition and its direct governed feature criteria.
4. Check candidate and slice applicability before forming the judgment. For an admissible pair evaluate the exact signature and return `true`, `false` or, if still unsettled, `unknown`.
5. Add an assignment only when an occurrence of a declared assignment species actually obtains.
6. State each claim about state, capability, Method, Work, responsibility, commitment, permission, authority, evidence, or reliance through the pattern that defines or constrains it.
7. Establish subkind inclusion from the aligned criteria or by exhaustive comparison on a declared common finite domain (C.3.1). Keep both classifications independent of the proposed edge.
8. For cross-local use, compare the C.3 definitions first. Reuse the same kind when its distinction continues; when two kinds are present, keep both kinds distinct and establish only the exact C.3.3 kind relation, any needed F.9 local-sense relation, and bounded-use claim actually consumed. In either branch, establish assignments independently; reusing the kind neither creates assignments nor licenses their substitution or merger.
9. If a technical use of *role* still hides another object, use E.10.ROLE and continue with the recovered subject pattern. If the relation itself is unclear, use A.6.P; return `missing-governor` through A.6.RCD only for a recovered relation lacking an applicable governor.

