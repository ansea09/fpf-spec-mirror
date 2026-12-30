---
chunk_kind: "child"
pattern_id: "F.6"
pattern_title: "SystemRoleAssignment and Performed-Work Attribution Check"
section_id: "F.6:0"
section_title: "Use This When"
source_path: "FPF-Spec.md"
output_path: "by_section/F.6/F.6__002_use-this-when.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "F.6 — SystemRoleAssignment and Performed-Work Attribution Check"
  - "F.6:0 — Use This When"
line_start: 147052
line_end: 147080
dependencies:
  - "A.1.1"
  - "A.10"
  - "A.13"
  - "A.15"
  - "A.15.1"
  - "A.15.4"
  - "A.2"
  - "A.2.1"
  - "A.2.2"
  - "A.2.5"
  - "A.3"
  - "A.6.9"
  - "A.6.REL"
  - "C.3.3"
  - "E.10.ROLE"
  - "E.17"
  - "F.18"
  - "F.4"
  - "F.5"
  - "F.9"
keywords:
  - "already admitted U.Work"
  - "complete post-admission A.13/A.15.1/F.6 basis"
  - "conditional profile"
  - "deprecated performedBy compatibility only"
  - "direct case fact"
  - "exact Work-assignment relation"
  - "holder equality"
  - "performedUnderAssignment"
  - "same obtaining A.13 assignment"
  - "separate evidence"
  - "temporal coverage"
---

### F.6:0 - Use This When

**Plain name.** Check whether this already admitted Work was performed under this exact system-role assignment.

Use F.6 only after A.15.1 has independently admitted a dated `U.Work` occurrence, and when you need to decide whether it was performed under a particular assignment occurrence from the `U.SystemRoleAssignment` family. When it was, the direct world-side performed-under-assignment relation obtains. A separate assertion or record can identify the two occurrences and state that relation.

Typical moments:

- a work record says “Alice reviewed”, “Robot-7 inspected”, or “the operations team approved”, but the assignment occurrence is missing;
- a MethodDescription names a system-role kind and the project must connect actual Work to the assigned performer;
- source wording says `RoleEnactment`, “played the role”, or `Holder#Role:Context@Window`;
- a stronger appointment has a commission, position, or locus participant and must retain that occurrence identity during attribution;
- an attribution claim names a report instead of the Work's already admitted performer System;
- a corresponding kind or assignment from another context is used to stand in for the actual assignment occurrence.

**Primary EntityOfConcern.** One obtaining `performedUnderAssignment` relation occurrence between a `U.Work` occurrence and an assignment occurrence whose species is declared under `U.SystemRoleAssignment`.

**Primary working reader.** An engineer, operator, Method author, manager or FPF author can use this check to decide whether an attribution is sufficiently grounded for its next use.

**First useful move.** Confirm that A.15.1 has already admitted the exact dated Work without using an F.6 conclusion. Name that Work and the assignment occurrence under which it is said to have been performed. Recover the assignment’s declared species and participant values. Confirm that the actual performer has the A.13 core for this action and any scope, working situation and window needed by the attribution use. Check that this is the same assignment occurrence that obtains under A.13. Evidence supports those core facts; a characteristic profile enters only for a consumed Grade, autonomy or profile result, criterion-dependent characteristic, or assurance use.

Trace the assigned contribution through the actual start and conduct of the work, including where the result went if that helps identify the undertaking (§4.2). Confirm holder equality and interval coverage; those checks alone do not create the link. If the facts leave the pair undecided, leave it unresolved. If they rule this pair out, say so. Retain independently admitted Work while its admission grounds hold; apply section 4.2's premise-recheck rule when the same finding also defeats one of those grounds. When the case establishes the pair and the required grounds hold, say that the holder System performed the Work under that assignment.

**What goes wrong if missed.** Assignment is treated as proof of Work, a label replaces the assignment occurrence, a generic assignment duplicate erases a stronger appointment, or a log or report is made the performer. When several assignments overlap, interval coverage then attributes the same Work to all of them even though the exact pair was never established.

**What this buys.** Attribution is one relation between the Work and assignment occurrences. The holder System remains the actor, the assignment occurrence remains linked to its species and participant values, and Work, Method, capability, state, result, evidence, publication, and cross-context use remain separate.

**Not this pattern when.** Use `A.2` for the system-role kind and classification, `A.2.1` for assignment species and occurrence identity, `A.2.5` for assignment state, `A.2.2` for capability, and `A.15.1` for the Work occurrence. Use the direct evidence, source-reliance, publication, access, authority, permission, responsibility, status, gate, or decision pattern when that relation is current. Use `E.10.ROLE` and `A.6.RSIR` when *role* denotes another object or relation position.

