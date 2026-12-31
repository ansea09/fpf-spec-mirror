---
chunk_kind: "child"
pattern_id: "A.6.4"
pattern_title: "EntityOfConcern Retargeting: Judge a Bounded Use Across Different Entities"
section_id: "A.6.4:5"
section_title: "Archetypal Grounding (Tell-Show-Show)"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.4/A.6.4__006_archetypal-grounding-tell-show-show.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "A.6.4 — EntityOfConcern Retargeting: Judge a Bounded Use Across Different Entities"
  - "A.6.4:5 — Archetypal Grounding (Tell-Show-Show)"
line_start: 24678
line_end: 24699
dependencies:
  - "A.10"
  - "A.15"
  - "A.20"
  - "A.6.0"
  - "A.6.1"
  - "A.6.2"
  - "A.6.3"
  - "A.6.3.RT"
  - "A.6.5"
  - "A.7"
  - "B.3"
  - "C.2"
  - "C.2.1"
  - "C.29"
  - "C.29.PO"
  - "C.3"
  - "E.10.D2"
  - "E.17"
  - "E.24.PUB"
  - "F.9"
keywords:
---

### A.6.4:5 - Archetypal Grounding (Tell-Show-Show)

**Can we reuse the order check from another project?** One team plans to run an early check on proposed sequences before paying for a detailed review. The source account X concerns the first project and the receiving account Y concerns the second. Their only ordering constraints here are mandatory precedences. Each milestone must occur once.

In the first project, analysis A must precede a staff briefing B, which must precede release C. In the second, A must precede a deposit D in the archive, which must precede C. The briefing can come anywhere. The transfer rule r matches A, B and C by their agreed functions and compares their forced precedences. On these endpoints two such arrows are equivalent if they use the same matching and comparison. Each agreement supplies its own requirements.

**Can we keep all the old reasons for rejection?** The team proposes (affirmative q) that every sequence allowed in the second project passes the first project’s check on the shared milestones. So the team could reject a proposal that fails it, leaving deposit to the local review. But the second project permits B, A, D, C. The old check sees B, A, C and rejects it. The judgement is `fails`.

**What part can we keep?** Both projects require A before C, through different intermediate steps. That is the only shared precedence. Reject any sequence placing C before A. For this narrower use the judgement is `satisfies`. The old sequence A, B, C still has a completion, A, B, D, C. But A, B, C, D would pass the same early check and violate the new agreement. Check the actual placement of D before approval. Removing the two written rules that failed to transfer would have removed the useful A-before-C test as well. C.29.PO §4.2.2 shows how to find all such tests without listing every sequence.

**Which routing claims carry over from the cabinet to the proposed structure?** X reports tests of cabinet `Cab-7` under configuration K, with L→1 and R→2, layout `Layout-7` and manufacturer `Maker-7`. A distinct definition Z specifies the functional `U.Structure` `Route-A` by L→1, R→2 and M→3. Y concerns `Route-A` and selects its declared L and R pairs. Identify X, Y and Z independently under C.2.1.

In a finite table, `TestedRowProjection : X -> Y` matches named inputs and takes their declared outputs from Z. Use the same endpoints and rowwise equality of the rule for equivalence. A fault checklist needs only the output number to inspect for L and R under K. For this use q affirms that the outputs agree and the checklist can omit layout, maker and M. They agree on both inputs, so the judgement is `satisfies`. Inspect 1 for L and 2 for R. Any mismatch gives `fails`. Otherwise a missing observation needed for the comparison gives `cannot decide`. Recheck after a change of configuration or inputs.

**Who selected L and R?** An engineer may have requested just those inputs. A test service may instead have tried all three and returned only the matches. The same table can hide a failure on M. To claim coverage, compare the requested inputs with the full test history. If the service chose which inputs to try, did it apply a supplied rule or devise one? To claim use, see which results shaped the checklist. A claim that the cabinet realizes the whole structure also needs a realization criterion and grounds covering M.

**Does a Fourier transform change the object under discussion?** A time series and its transform can both concern sampled signal `Signal-17` (A.6.3.RT). Parseval’s equality under the applicable normalization supports an energy comparison. Use C.29 if the correspondence or its limits are in doubt.

Suppose instead the receiving episteme concerns a distinct spectral distribution `Spectrum-17`, giving only the squared magnitudes of a discrete Fourier transform. Consider a record with a single unit sample and zeros everywhere else. Move the unit to a different position in the record. Each Fourier coefficient still has the same magnitude, since only one term contributes and its phase factor has magnitude one. The full complex transform with its sampling convention would distinguish the records. The squared magnitudes cannot tell us when the pulse occurred. For a frequency peak, check how `r` assigns frequencies to bins. If `q` concerns comparing the strongest bins of two records in general, we need their relative strengths and comparable frequency scales. Equal total energy alone leaves the peak frequency open. Two spectra can concentrate that energy in different bins.

**When can a prediction stand in for an observation?** A technician wants to use fitted model M to report deflection at two calibration loads. The acceptance procedure allows the substitution if the prediction at each load lies within 0.25 mm of a held-out measurement. Dataset D records held-out readings of 4.0 and 8.0 mm at those loads. M predicts 4.1 and 8.2 mm. The two discrepancies, 0.1 and 0.2 mm, satisfy the procedure, so the technician may use M for that report. For a certificate requiring the measured values, read them from D. To extend the substitution to another load, establish its accuracy there.

