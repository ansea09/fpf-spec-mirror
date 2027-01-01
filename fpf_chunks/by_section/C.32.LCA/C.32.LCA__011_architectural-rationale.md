---
chunk_kind: "child"
pattern_id: "C.32.LCA"
pattern_title: "Construct and Compare a Control Architecture"
section_id: "C.32.LCA:10"
section_title: "Architectural Rationale"
source_path: "FPF-Spec.md"
output_path: "by_section/C.32.LCA/C.32.LCA__011_architectural-rationale.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.32.LCA — Construct and Compare a Control Architecture"
  - "C.32.LCA:10 — Architectural Rationale"
line_start: 89359
line_end: 89370
dependencies:
  - "A.3.3.PI"
  - "B.2.5"
  - "C.30.LCA"
  - "C.32"
  - "C.32.MWA.PP"
keywords:
---

### C.32.LCA:10 - Architectural Rationale

The arrangement is constructed from joint use because the consequence belongs to the connected system or work. To rely on a local result for the whole, check that the receiver can use it and that the rest of the arrangement can supply the conditions it needs. Keep any independent use of the result (§4.8).

Different time demands justify considering a division, not prescribing one. Compare the computation, waiting or coordination saved by separating decisions with what it takes to keep the necessary connections, including timely measurements, commands, authority and responses. Check that the resulting choices still work together. Limiting the applied target lets a designer keep the qualified controller (§5.1). Faster messaging alone cannot give the editor authority to approve a change (§5.2).

Goal revision belongs in the architecture because feedback can make the selected outcome unattainable or no longer useful. Its authority remains distinct from the ability to compute another plan. This prevents a fast local optimization from silently changing the promise made to another participant.

Model-based guarantees and organizational commitments remain different contributions. Both can constrain a design, but their grounds and failure responses differ. That distinction makes the common method transferable without importing a control theorem into an enterprise through matching labels.

The current arrangement can itself become the subject of a slower development activity. That does not identify every operational goal revision with architecture development: choosing another authorized destination can preserve the arrangement, whereas moving decision rights or changing the available interventions changes it.

