---
chunk_kind: "child"
pattern_id: "B.1.4"
pattern_title: "Specify Order-Sensitive or Temporal Aggregation (Γ_ctx, Γ_time)"
section_id: "B.1.4:5"
section_title: "Archetypal Grounding (Worked Slices)"
source_path: "FPF-Spec.md"
output_path: "by_section/B.1.4/B.1.4__008_archetypal-grounding-worked-slices.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "B.1.4 — Specify Order-Sensitive or Temporal Aggregation (Γ_ctx, Γ_time)"
  - "B.1.4:5 — Archetypal Grounding (Worked Slices)"
line_start: 48065
line_end: 48082
dependencies:
  - "A.14"
  - "A.15.1"
  - "A.15.2"
  - "A.3.1"
  - "A.3.2"
  - "A.3.4"
  - "B.1"
  - "B.1.1"
  - "B.1.6"
  - "B.2"
  - "B.2.P"
  - "C.13"
  - "C.2.1"
  - "C.27"
  - "C.27.TA"
  - "C.29"
  - "E.18"
  - "E.18.2"
keywords:
---

### B.1.4:5 - Archetypal Grounding (Worked Slices)

**Manufacturing sequence.** A frame is prepared, welded, inspected, painted and packed. For a planning or comparison question, specify the selected steps, precedence, any joins used and the required result. That order specification can be the sufficient B.1.4 result. Shop-floor Work occurrences use `A.15.1`; energy and material roll-ups use `B.1.6`; a changed frame state uses `A.3.4`.

**Paper edition history.** When draft, reviewed and camera-ready texts change claim content, EntityOfConcern or effective ReferenceScheme, C.2.1 identifies distinct epistemes and tests each claimed `EpistemeEditionRelation` independently. B.1.4 can return a bounded chronology over those identities, obtaining relations and relevant applicability or publication windows. The editions retain their distinct identities. If one unchanged episteme is needed over a proper interval, A.14 `PhaseOf` states that restriction. For continued use of evidence, provenance, refresh of related results and publication, see `B.3.4`, `A.10`, `G.11` and `E.17` respectively. Chronology establishes none of these.

**Cross-regime evidence window.** A dashboard combines observations from two operating regimes. Identify the observation sets, their subject populations or carriers, temporal reference and aggregation window. Choose the operation and the claim it is meant to support. Under `C.16`, establish the measurement meanings, specification, scale and unit semantics, model/calibration conditions and population or time basis needed for direct comparability.

Any cross-basis conversion or comparison retains its operation rule and loss or uncertainty conditions. Use `C.29` when a separate mathematical correspondence or reliance question remains. If the required compatibility is unestablished, retain separate results or narrow the claim rather than pool them as one supported aggregate.

**Order-dependent calculation.** Under §2.1, start with `x = 1` and combine `f(x) = x + 1` and `g(x) = 2x` by sequential application. Applying f then g gives `g(f(1)) = 4`. Applying g then f gives `f(g(1)) = 3`. An OrderSpec permitting both orders suffices to predict at least 3. Neither one answer nor independence follows. Here an exact reading of the result identifies the order. Now let `g(x) = x + 2`. Both orders give 4. The same reading leaves open which intermediate value occurred.

**Work-interval aggregate.** In this constructed case, independently admitted Work occurrences W1 and W2 occupy `[0,2)` and `[3,5)` hours under one declared clock reference, within window `[0,5)`. For covered time, take the union `[0,2) ∪ [3,5)`: its duration is 4 hours. For elapsed span from first start to last end, take the convex hull `[0,5)`: its duration is 5 hours, including the gap. These are different warranted answers to different questions, following the A.15.1:9.1 Work-interval profile.

The overlap rule in §2.1 would still count each covered instant once if the intervals overlapped. W1 and W2 keep their separate identities. Computing their span needs no common Work or `PhaseOf` relation. If W2 moves to `[4,6)` and the window includes both occurrences in full, coverage remains four hours. The work now ends too late for a deadline at hour five. Only the second schedule misses it if completion at five counts.

**Can we use a report through a change of supplier?** One report is usable from the start until withdrawal W. The team needs a report at release decision D. A new supplier’s report on the same test is issued before W. It becomes usable on receipt R and stays usable. Receipt follows issue. Apply the gap test in §2.1. With just these constraints, failure forces W and hence issue before D. Receipt can still follow D. Even requiring issue before D leaves this gap. Securing receipt before W closes it. Now a gap would force R before D and the new report would work. Yet D could precede R, leaving only the old report, or follow W, leaving only the new one. A reviewer who must name one report at D and cannot distinguish these cases can still be wrong. Knowing whether receipt has occurred suffices here. If it has, cite the new report. Otherwise the old one still holds.

