---
chunk_kind: "child"
pattern_id: "G.6"
pattern_title: "Evidence Graph and Provenance Ledger: Citable Evidence-Provenance Paths"
section_id: "G.6:1"
section_title: "Problem Frame"
source_path: "FPF-Spec.md"
output_path: "by_section/G.6/G.6__002_problem-frame.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "G.6 — Evidence Graph and Provenance Ledger: Citable Evidence-Provenance Paths"
  - "G.6:1 — Problem Frame"
line_start: 159180
line_end: 159195
dependencies:
  - "A.10"
  - "A.10.1"
  - "A.13"
  - "A.15.1"
  - "A.15.PROD"
  - "A.2.1"
  - "A.2.4"
  - "A.6.1"
  - "B.1.6"
  - "B.3"
  - "B.3.4"
  - "C.16"
  - "C.2.1"
  - "C.28"
  - "C.29"
  - "C.3.3"
  - "E.17"
  - "E.18"
  - "E.18.2"
  - "E.24.PUB"
  - "F.10"
  - "F.6"
  - "F.9"
  - "G.11"
  - "G.4"
  - "G.5"
  - "G.7"
  - "G.9"
keywords:
  - "EvidenceGraph"
  - "NotCarried"
  - "PathCitationRecord"
  - "PathId"
  - "PathSliceId"
  - "actual-use relation"
  - "direct governors"
  - "downstream work"
  - "exact direct relations"
  - "exact represented objects"
  - "local refresh"
  - "obtaining claims"
  - "provenance ledger"
  - "representation correspondence"
  - "source/currentness"
  - "unresolved gaps"
---

### G.6:1 - Problem Frame

Use this pattern when even one recipient needs a stable reference to a chain of facts, such as a measurement, an acceptance judgement and a decision. Start with the conclusion that user wants to check. Follow the reasoning back to its premises. For a decision based on observations, trace what was actually observed, how it was judged and what the decision maker used. A request about one step may need only part of this account.

**Primary `EntityOfConcern`.** G.6 concerns an addressable provenance representation: one `EvidenceGraph`, its `PathId` or `PathSliceId`, and any ledger entry that makes the path replayable. G.6 governs path identity, slicing, citation and refresh of the representation. The represented facts remain governed by their subject patterns.

**First useful move.** Identify the claim being relied on or the particular use to check. Read the cited reason, find the observation or earlier conclusion it uses and follow the account back to its source (§4.3). If there is no citation, start from the activity that could have supplied the result and check what reached the user. List the exact object refs and direct relation refs needed to replay the claim or use. For each relation, identify the rule that governs it and cite the claim that it holds. Only then draw the path. Keep an unresolved relation as a gap; do not turn it into a graph edge asserted as obtaining.

**What goes wrong if missed.** Reading a graph as proof of the facts it depicts can make an unperformed method look like Work, a co-listed System or entity look like a participant or Work performer, a carrier look like a produced result, a measurement or verdict look like generic evidence, or a provenance edge look like the world-side relation itself.

**What this buys.** A downstream user can cite one path and recover its supporting facts, their qualifications and the direct relations that connect them. A changed premise can be traced to every dependent path within the established coverage.

**When to use a different pattern.** For a missing fact or relation, use the subject pattern in §4.1. A request to show where the evidence stops can end with the supported part and the gap. Use A.10 alone for a local source-to-use account that needs no addressable chain.

Here `path` means a path in a descriptive provenance graph, not an action route.

