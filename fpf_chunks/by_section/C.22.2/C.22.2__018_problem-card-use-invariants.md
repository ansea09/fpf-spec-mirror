---
chunk_kind: "child"
pattern_id: "C.22.2"
pattern_title: "ProblemCard"
section_id: "C.22.2:17"
section_title: "Problem-Card Use Invariants"
source_path: "FPF-Spec.md"
output_path: "by_section/C.22.2/C.22.2__018_problem-card-use-invariants.md"
commit_sha: "891e266e252832781c8ffc078cddff0eb0a77958"
heading_path:
  - "C.22.2 — ProblemCard"
  - "C.22.2:17 — Problem-Card Use Invariants"
line_start: 68580
line_end: 68588
dependencies:
  - "A.10"
  - "A.15"
  - "A.15.5"
  - "A.19"
  - "A.21"
  - "A.6.3"
  - "A.6.3.RT"
  - "A.6.4"
  - "A.6.P"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.16.Q"
  - "C.18"
  - "C.19"
  - "C.2.1"
  - "C.2.P"
  - "C.22"
  - "C.22.1"
  - "C.22.PFR"
  - "C.24"
  - "C.25"
  - "C.27"
  - "C.28"
  - "C.29"
  - "C.32.P2S"
  - "E.10"
  - "E.10.MOVE"
  - "E.16"
  - "E.17"
  - "E.17.ID.CR"
  - "E.18"
  - "E.18.1"
  - "E.2"
  - "E.9"
  - "F.9"
  - "G.11"
  - "G.5"
  - "G.6"
  - "G.9"
keywords:
---

### C.22.2:17 - Problem-Card Use Invariants

Apply the checks in §2.7 to every form of the card. In particular, preserve these distinctions through a handover.

* Several PFRs can share one card only if a direct pattern identifies a joint concern. One PFR may also need several cards (§20.1b).
* A claim can be denied, lose support or expire under G.11 while the actual Problem continues (C.22.PFR). Keep the claim, its support and reliance, forecasts and claims about available methods separate.
* `P2W-ready` qualifies the input to P2W. The card cannot authorize action or decide an outside claim (§2.3). Its scope and any A.15.6 Work references qualify claims or relations. A carrier, organization or setting by itself constitutes neither the card nor a PFR.
* If a claim is stale, an unknown blocks use, the representation changes or the governing pattern is missing, state what follows. Refresh, retire, limit the use, return `abstainOrNoChange` or identify the exact relation to reconsider.

