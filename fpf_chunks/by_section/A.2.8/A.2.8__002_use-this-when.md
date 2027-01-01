---
chunk_kind: "child"
pattern_id: "A.2.8"
pattern_title: "U.Commitment — Individual Duties to Act or Refrain"
section_id: "A.2.8:0"
section_title: "Use This When"
source_path: "FPF-Spec.md"
output_path: "by_section/A.2.8/A.2.8__002_use-this-when.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "A.2.8 — U.Commitment — Individual Duties to Act or Refrain"
  - "A.2.8:0 — Use This When"
line_start: 9647
line_end: 9658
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

### A.2.8:0 - Use This When

Use this pattern to decide whether an actual system or party has a duty to perform or avoid a specified action within a stated scope and time. The modality distinguishes obligation, recommendation-as-duty, and prohibition.

**Does this bearer have this duty now?** Start with the action or outcome at issue. Look up the rules for the activity. Find what puts a person or system under that duty, such as an agreement, an appointment or an event specified by those rules. If the terms name an office, check who held it when the duty arose and what happened at any handover (§4.3). If a ticket names a team, find out whether routing the ticket put that team under a duty. Identify the bearer and content under each applicable prescription. Test the basis each requires (§4.2). One current `U.Commitment` can establish the duty. To rule it out, cover the other possible grounds too.

**What goes wrong if missed.** A policy sentence, system-role kind, assignment, publication, ticket, interface description, or complete-looking record is treated as the duty itself. A named office is called responsible without a responsibility predicate. Evidence is made constitutive merely because the duty is auditable.

**What this buys.** The actual duty bearer, content, modality, scope, validity, constitutive rule, and instituting basis remain inspectable. Generic prescriptions stay usable as generic claims, while evidence and records can support claims about actual commitments.

**Not this pattern when.** Use `A.2.3` for promise content, `A.2.9` for the communicative Work that may institute a duty, and `A.2.8.PER` for permission or authorization. For responsibility, use an admitted domain responsibility predicate; if none exists, return its `A.6.RCD` missing governor. Use a gate pattern for admissibility and `A.15.1` for performed Work. If no current subject pattern defines how the proposed individual duty is instituted, return `missing-governor[individual commitment institution]` instead of completing a record by convention.

