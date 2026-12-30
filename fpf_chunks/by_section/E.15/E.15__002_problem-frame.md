---
chunk_kind: "child"
pattern_id: "E.15"
pattern_title: "Pattern Change, Edition Continuity, and Impact Analysis"
section_id: "E.15:1"
section_title: "Problem Frame"
source_path: "FPF-Spec.md"
output_path: "by_section/E.15/E.15__002_problem-frame.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "E.15 — Pattern Change, Edition Continuity, and Impact Analysis"
  - "E.15:1 — Problem Frame"
line_start: 131119
line_end: 131132
dependencies:
  - "C.18"
  - "C.19"
  - "E.10"
  - "E.19"
  - "E.21"
  - "E.22"
  - "E.23"
  - "E.24.PUB"
  - "E.8"
  - "E.9"
  - "F.0.1"
  - "F.1"
  - "F.15"
  - "F.9"
keywords:
---

### E.15:1 - Problem Frame

Use this pattern when an existing FPF pattern is being corrected, clarified, reorganized, refreshed from current sources, split, merged, renamed, or changed semantically, and someone needs to know what may continue and what must be reconsidered.

The primary `EntityOfConcern`—the thing being changed—is one existing FPF pattern edition. The candidate is its proposed successor. For a proposed replacement, give the candidate with a bounded account of what changed, which uses it affects, which predecessor contributions remain and what has been checked. When asked to assess the effects of someone else’s candidate, return that account on the proposed editions. Put that account in the decision, review, campaign, or landing result that needs it; this pattern does not require a separate trace object.

**First useful move.** For a replacement still to be developed, identify what the recipient needs to retain or gain from the change. Try the old explanation under the new conditions, starting with what the reader has. Find the first claim or operation that now lacks support, if any (§4.5). Try supplying that premise, changing the operation or making an existing explanation reachable there (E.8 §4.2). If the content already suffices, try the direct repair under §4.4. Where there are consequentially different possible repairs, compare them for that use. When assessing an actual candidate, put it beside its predecessor and state what changes for the reader.

> A reader or user who relied on `<predecessor passage>` may now read, do, check, or conclude `<difference>`.

If the answer is “nothing”, test it against the affected passages. An impact assessment can end with that finding. When an editorial repair is commissioned, make and check the smallest adequate change. If the answer is uncertain because several materially different repairs remain plausible, open the alternative-comparison branch.

For a first pattern seed with no predecessor, use E.8 and the patterns that govern the subject. Do not use E.15 merely to run a wording check, make a design decision, perform a quality review, publish a pattern, or land a candidate: F.19 with E.10 cues, E.9, E.19 or E.21, E.24.PUB, and the landing process own those distinct questions. Return here when one of those activities changes an existing pattern edition and edition continuity or affected use is in question.

