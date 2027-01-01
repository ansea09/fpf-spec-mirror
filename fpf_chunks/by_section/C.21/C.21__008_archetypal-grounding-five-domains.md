---
chunk_kind: "child"
pattern_id: "C.21"
pattern_title: "Field Health & Structure (Discipline-CHR)"
section_id: "C.21:6"
section_title: "Archetypal Grounding (five domains)"
source_path: "FPF-Spec.md"
output_path: "by_section/C.21/C.21__008_archetypal-grounding-five-domains.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.21 — Field Health & Structure (Discipline-CHR)"
  - "C.21:6 — Archetypal Grounding (five domains)"
line_start: 71609
line_end: 71644
dependencies:
  - "A.10"
  - "A.17-A.18"
  - "A.19"
  - "A.2.6"
  - "B.3"
  - "C.16"
  - "C.2"
  - "C.2.1"
  - "C.20"
  - "E.24.PUB"
  - "F.9"
  - "G.0"
  - "G.10"
  - "G.11"
  - "G.12"
  - "G.2"
  - "G.4"
  - "G.5"
  - "G.6"
  - "G.9"
keywords:
  - "alignment"
  - "discipline"
  - "disruption"
  - "diversity"
  - "evidence resolution"
  - "field health"
  - "formal recognition"
  - "practice adoption"
  - "reproducibility"
  - "standardisation"
---

### C.21:6 - Archetypal Grounding (five domains)

#### C.21:6.1 - Computer vision: direct comparison without a Bridge

Two `ReproducibilityRate` results concern the same named set of tested benchmark claims in matching 24-month windows. They cite the same Characteristic and ratio Scale editions, the same `DHCMethodRef.edition`, and compatible model, calibration and independent-team conditions. The team can compare the rates for that set. If two reports tested different subsets of a common benchmark, state what was tested in each. An inference about the common benchmark population also depends on how the claims were selected. The source reports have different publication editions, but no distinct F.17 local senses are being related, so no F.9 relation is required.

**Which team reproduced enough findings?** The rate alone may leave open how many teams succeeded on each claim. Now follow each team across claims. Which did it attempt, after what preparation and with whose help? Running the supplier’s program can reproduce a score while leaving independent implementation untested.

For example, count a claim as replicated if at least one independent team reproduces it. Ten such teams each try the same three claims. The numbers succeeding are 10, 7 and 1 respectively. The rate is 3/3. How many teams reproduced at least two? All ten reproduced the first claim. If the team that reproduced the third was among the seven that reproduced the second, seven qualify. Otherwise eight do. The general calculation gives the same upper bound. Nine teams would need 18 passes and could account for at most 9 + 7 + 1 = 17. With only the three totals and no further restrictions, at least seven qualify, but you cannot name one yet. To nominate one, inspect up to three team records (after three failures every remaining team qualifies) or have the record holder pick from four agreed names ([C.2.2:4.3.1](https://fpf.tools/C.2.2:4.3.1)). Requiring **all three** changes the answer to zero or one.

**For a new assignment**, check whether the qualifying performances used the same preparation and help the team will have. To assess who can revise the supplier’s method, examine that work (C.22.1:7.1).

**A separate question about adoption.** Formal benchmark approval and actual benchmark adoption have separate results, `FormalRecognitionStatus` and `PracticeAdoptionRate`. Ten teams are eligible this quarter. Count a team as an adopter if it used the benchmark in a qualifying test during that quarter. The records establish use for four teams and no qualifying use for two. Either status remains possible for each of the other four, with no further joint restriction. Between four and eight of the ten could be adopters. A decision that requires at least six adopters is still open. Confirming qualifying use by two distinct teams among the four with unknown status would settle it even if the last two statuses remain unknown. The rate among the six teams with known status answers a different question.

#### C.21:6.2 - Biomedicine: evidence resolution without ratio substitution

An editor asks whether the corpus lets a reviewer locate support for each biomedical claim and how much support is cited. Choose the unit and the relation before asking for a count. `EvidenceUnitResolution = claim` under `ClinicalClaimSegmentation-3` says where support can be attached. `SupportAnchorsPerClaim = 2.4 anchors/claim` gives an average across the declared corpus. The same average can occur when some claims have no anchor, so inspect the claim-to-anchor links if coverage of every claim matters. Counting claims per artifact answers a question about documents.

#### C.21:6.3 - Software performance engineering: explicit cross-local use

The compared cells are `OpenTelemetry:SLO/latency-objective@E4` and `VendorB:SLO/service-level-target@E7`. For this example, take `F9-SPE-SLO-12` as an independently established directed F.9 Bridge from the OpenTelemetry cell to the VendorB cell under a satisfied predicate profile.

A separate C.2.1 bounded-use claim states suitability for “compare service-latency objective coverage in the 2026 survey” in that direction, using only rows with the aligned 30-day window and tolerating no rolling-window mismatch. The evidence loss note records that the target cell permits a different rolling-window convention; the comparison still requires current A.10 reliance on the bounded-use claim.

Count that directed relation once in the numerator of AlignmentDensity and the compared cells in the denominator (§4.1). The relation leaves other tracing-ecosystem comparisons open.

#### C.21:6.4 - Decision-making: entropy and concentration stay separate

For two independent selections of work from the same distribution, the chance of encountering different traditions is `1 − HHI`. For the expected information in the tradition of a single draw, use entropy (§4.1). Here the category set stays fixed at three.

**Both HHI and entropy can increase.** If the shares change from `1/2, 1/2, 0` to `3/4, 1/8, 1/8`, the leading share alone contributes `9/16` to HHI, above the old `1/2`. HHI reaches `19/32`, so the probability of drawing different traditions falls to `13/32`. The third tradition now has a share and entropy rises. Before the common normalization, `3 − (3/4) log₂ 6 > 1` bit because `6³ < 2⁸`.

#### C.21:6.5 - Evolutionary architecture: banded disruption

`DisruptionBalance` is computed over one declared corpus and method edition. Suppose the receiving policy prefers smaller distance to a target band, measured by the gap to its nearest edge outside the band and zero inside it. A rise that leaves the reading below the band improves its standing. The same rise starting above the band makes it worse. Use the band's actual distance rule (§4.2). Architecture decision records and fitness tests remain inputs or neighboring objects, not evidence that the field itself is healthy.

