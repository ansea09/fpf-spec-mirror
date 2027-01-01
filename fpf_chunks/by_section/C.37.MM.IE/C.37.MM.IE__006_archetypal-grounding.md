---
chunk_kind: "child"
pattern_id: "C.37.MM.IE"
pattern_title: "Design Independent Edits through Related Views"
section_id: "C.37.MM.IE:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.37.MM.IE/C.37.MM.IE__006_archetypal-grounding.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.37.MM.IE — Design Independent Edits through Related Views"
  - "C.37.MM.IE:5 — Archetypal Grounding"
line_start: 96851
line_end: 96880
dependencies:
  - "B.5.MR"
  - "C.36.RP"
  - "C.37.MM"
  - "C.39"
keywords:
---

### C.37.MM.IE:5 - Archetypal Grounding

#### C.37.MM.IE:5.1 - Can the drawing office trust two reversible edits?

A plan editor offers portrait or landscape on the page panel and a border on or off on the print panel. The source also records which of two title blocks the office will use on issue. Neither panel shows it. For each pair of settings both source models are valid. The office wants to try the settings in any order without affecting the choice it will recover on return.

The only installed commands work as follows. Changing the border preserves the title block. Changing orientation preserves it on an unbordered page but exchanges the blocks on a bordered page. Reselecting does nothing. Each panel alone can restore either of its settings and the whole source.

Start in portrait without a border. Add a border and then switch to landscape: the block changes. Switch first and add the border afterwards: the original block remains. The print settings agree. The office cannot promise the same source. By [§4.2](https://fpf.tools/C.37.MM.IE:4.2) the commands force two members at the same settings into one group. If the office installs a command that also preserves the block on bordered pages and can choose it instead, it can form one group per block. All eight sources now have a place.

What if each drafter may use either of two orientation commands on every change? One always preserves the block. The other always exchanges the blocks when the orientation changes. Both leave the source alone on reselection. With the border command unchanged, either installation on its own restores the source. But switch to landscape with one command and back with the other. The portrait now has the other title block. To let drafters change tools freely, [check the replies together](https://fpf.tools/C.37.MM.IE:4.3).

#### C.37.MM.IE:5.2 - What must survive a switch to a summary?

A maintenance planner can set a job sheet to detailed or summary form. There are two detailed layouts and just one summary. The summary generator discards the layout. From the summary the planner can restore either detailed layout. The editor can always leave the current sheet unchanged.

The planner first asks for the very same source back without any other record. Two detailed sources cannot pair with one summary. If the editor can remember the original layout separately, one mark value per layout suffices for exact restoration. At the single summary the editor needs both mark values to tell the two possible origins apart. But if either detail layout allows exactly the same checks, the planner can ask instead to preserve the checks. Both layouts supply the same row of [the table in §4.3](https://fpf.tools/C.37.MM.IE:4.3). In summary form only the job totals can be checked. One table covers all three sources. Returning from the summary to the first layout every time works.

Change the brief. One detailed form supports a check of each part against the issue register, the other a check of each shift against the roster. The summary still retains just the totals. The planner must recover exactly the previous choice of checks on returning to detail. The two tables now disagree in the detail row. At the sole summary the editor has to tell them apart. A mark with two values suffices. At the start in detail record which check the form supports. At a fresh start in summary either table may be chosen. On return to detail use the recorded choice. If one form can no longer be produced from the summary, even the record cannot secure the return to that form’s check.

#### C.37.MM.IE:5.3 - Would two summaries save any memory?

Offer a left-aligned and a centred summary, each allowing just the check of totals. Alignment is an internal layout choice, not another setting the user selects. Either detailed form may now produce either summary. Both summaries can still produce either detailed form. Both summaries therefore survive for both tables of §5.2.

Counting that overlap suggests two marks. Instead reserve the left-aligned summary for the parts check and the centred one for the shifts check. Pair each with its detailed form both ways, leaving the source unchanged on reselection. Each source now carries just one table. [Section 4.4](https://fpf.tools/C.37.MM.IE:4.4) gives one mark value, hence no extra memory. If the print service requires both detailed forms to produce the centred summary, the promise about checks requires both tables there again. The left-aligned summary can still serve as a start.

Allow either summary again. Making the left-aligned summary from either detailed sheet takes four seconds. All other edits take one second. Both times include any work on the mark. To preserve the checks without extra memory, the detailed forms must lead to different summaries. Otherwise how could we tell which check to restore? The pairing above attains four seconds.

With two mark values, remember the check. Choose either at a fresh start in summary and leave the sheet alone on reselection. After a visit to detail always return to the centred summary. Every edit now takes one second. If we need the **same sheet** back, a trip from the left-aligned summary to detail forces a four-second return even with memory ([§4.5](https://fpf.tools/C.37.MM.IE:4.5)).

