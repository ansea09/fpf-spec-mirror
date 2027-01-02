---
chunk_kind: "child"
pattern_id: "C.39.SC"
pattern_title: "Track Structural Coordinates in Reasoning"
section_id: "C.39.SC:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.39.SC/C.39.SC__006_archetypal-grounding.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.39.SC — Track Structural Coordinates in Reasoning"
  - "C.39.SC:5 — Archetypal Grounding"
line_start: 100605
line_end: 100636
dependencies:
  - "A.17"
  - "A.18"
  - "A.6.3.RT.OE.LR"
  - "C.39"
  - "C.39.MC"
  - "C.39.PAR"
keywords:
---

### C.39.SC:5 - Archetypal Grounding

#### C.39.SC:5.1 - Could the exhibit have reached the gallery that night?

A registrar sees a collection notice, confirmation of transfer to a depot and an overnight delivery service to the gallery. Could the three describe one journey? The collection covers a large crate for the east depot or a small one for the west. The depot network handles both sizes at both sites. That night the east depot could send only a small crate to the gallery, the west only a large one. No repacking or transfer between depots was possible before departure.

To follow one crate, match the depot where collection ends to the place where onward delivery starts. Matching the two destinations would compare a depot with the gallery. From collection to storage we can get to **east large** or **west small**. From storage to delivery we can start from **east small** or **west large**. Listing the two depots and the two sizes separately on each side gives identical answers. Yet we cannot make the journey (§4.3). Among those two distinctions we need both: the first reachable position shares its depot with the first departure and its size with the second. A single earlier check of whether the collected crate fits its own depot’s departure would also expose the impossibility (§4.1).

What did “large” mean? If the carriers use different size limits, use their rules to find the dimensions each description allows. Could the same crate meet both descriptions? Disjoint ranges rule this out. If the descriptions refer to the same unchanged crate and their ranges overlap, retain the dimensions compatible with both. A common grade can hide a width that matters at the loading door. If the answer still depends on the width of this crate, look for a measurement or a bound that settles it. If the carrier grades only closed crates and this exhibit travels on an open frame, check the carrier’s rules for that load on that journey and whether the frame with the exhibit could pass through the loading door. We may have to withdraw our verdict without any change in the journey (§4.2).

For a different use of the same comparison, suppose both crates have left for their depots. The first carrier writes “large crate for east, small crate for west” and the second keeps sizes and destinations on different pages. To copy the first carrier’s description into this two-page format without losing the pairs, give each reported pair a distinct number while they are still together. If you know which crate each pair describes and the crates have numbers that identify them throughout this journey, you can use those numbers. Put each number beside the size on one page and the destination on the other. Matching the numbers recovers the pairs the carrier reported. Identifying a particular crate also takes evidence linking the pair to that crate on this journey. Now suppose you have only the second carrier’s pages, with no shared numbers and the entries in unrelated orders. Both lists can be copied without error and still leave the pairing open. Numbering the rows now would only record a guess. To recover what the first carrier reported, look for the original message or another source that preserves its pairings. To establish where each crate was sent, look for a loading record or someone who saw it being dispatched. To establish arrival, look for evidence at the destination.

**Can we omit who made each entry (§4.3.1)?** Suppose any number of entries can share a reference. The registrar wants every size and depot pair recorded under a common reference. Try `size(r,s,p)` and `depot(r,d,q)`, with the recorder last. Reports omitting the recorder give `(r,s)` and `(r,d)`. Match on `r` and return `(s,d)`. Expanding the rows supplies both entries regardless of who made them.

Now require the same recorder. Use `p` twice in the trial. The reports stay the same. Expanding them allows different recorders. What counts as one recorder here? Two operators could act for the same registry. Once the unit is clear, the reports still fit both one recorder making both entries and two recorders making one each. Only the first case qualifies the pair. A rule ensuring one recorder per reference would restore the inference.

#### C.39.SC:5.2 - Can I take the same conclusion out of both branches?

Two reconstructions of a manuscript survive. In the first, the author added a correction in the margin before copying the sheet. In the second, a later editor inserted it after copying. Only the first reconstruction dates the correction before copying. Only the second attributes it to the editor. Can we report an editorial correction before copying?

Hold the reconstruction fixed across both premises. The two ranges do not intersect (§4.4). We can still say that someone corrected the text if these reconstructions exhaust the possibilities. Establishing who did it would require another distinction. If the editor could have made an earlier insertion too, reconsider the range before ruling out the proposed reading. Discovery of a similar phrase elsewhere suggests a search. To carry its date across, what would show that it was the source of this very insertion (§4.3)?

#### C.39.SC:5.3 - Was one failure enough?

A publisher accepts a chart exactly when its screen and print copies both pass inspection. Both checks were completed on each of two charts. Each chart failed exactly one check. The publisher drops the print check for these charts. A chart now qualifies exactly when its screen copy meets the same screen standard as before. The publisher accepts an earlier screen result for the unchanged copy. Do both charts qualify?

**Model.** A failure count cannot tell us. The first chart could have failed only in print and the second only on screen. Reverse the failures and the answer about each chart reverses. If both failed only in print, both now qualify. For the new verdict we need the screen result or grounds from which to recover it.

**Procedure.** Suppose instead that the reviewer stopped at the first failure. We know only the order and which check failed first. Assume the order does not affect either result. A failure in print would now leave the screen result open if print came first. If screen came first, reaching print would itself show that the screen check passed. Now plan the inspection while you can still choose the order. If access ends with the review and only print might be waived, start with screen. A screen failure rules the chart out under either rule. After a pass, go on to print for the present decision. If the publisher could instead waive either check and the checks can vary independently, neither order guarantees the answer. If the first check failed and were then waived, the other could go either way. If permitted, complete both checks before access ends. If the equipment stops before the second check, can you run that check first in another permitted pass before access ends? Use that result if the repeat preserves what you needed to test and the results are stable. If you cannot recover the missing result, leave the verdict that depends on it open (§4.4).

**Expression.** Put the same completed checks in a grid or report them by chart, retaining which checks were skipped. One form may be quicker to scan. Neither supplies an unperformed check. On hearing about the waiver, return both to the publication decision and to any request for redrawing. Even when the chart still fails, the grounds for a particular correction may have gone (§4.4).

