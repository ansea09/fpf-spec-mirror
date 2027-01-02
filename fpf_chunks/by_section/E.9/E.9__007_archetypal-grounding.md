---
chunk_kind: "child"
pattern_id: "E.9"
pattern_title: "Design-Rationale Record (DRR) for FPF Content Decisions"
section_id: "E.9:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/E.9/E.9__007_archetypal-grounding.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "E.9 — Design-Rationale Record (DRR) for FPF Content Decisions"
  - "E.9:5 — Archetypal Grounding"
line_start: 125804
line_end: 125840
dependencies:
  - "A.10"
  - "A.15.1"
  - "A.6.1"
  - "C.2.1"
  - "C.2.P"
  - "C.29"
  - "E.10"
  - "E.19"
  - "E.2"
  - "E.22"
  - "E.23"
  - "E.24.PUB"
  - "E.5.4"
  - "E.8"
  - "E.9"
  - "E.9.DA"
  - "F.10"
  - "F.19"
  - "G.11"
  - "G.6"
keywords:
---

### E.9:5 - Archetypal Grounding

Suppose we are deciding what FPF should teach about carrying a result forward. For a finding about a system, [E.5.4 §5](https://fpf.tools/E.5.4:5) asks whether the measured part is still in the relevant state. For a claim about a record, it asks which event the date records. Both uses require grounds connecting the earlier result to the present question. Record why one rule can serve both and what each use must establish afresh. Keep the common test in that pattern’s §4 and show those different grounds in §5. Reconsider that choice if an intended use requires a step the common test omits. A rule for accepting that particular part or a decision on the date of the photograph would answer a different question.

#### E.9:5.1 - Decide what support a conversion pattern should carry

An author uses E.8:4.2.1.1 to revise a date-conversion instruction. The practitioner already knows to choose the date order from the applicable supplier guarantee before running the converter. North guarantees month/day/year, South day/month/year for the files at issue. The same text, `03/04/2026`, accordingly yields March 4 or April 3. The intended practitioner can run a converter with a supplied order. The author can follow that reasoning but has yet to decide whether the public method should prescribe a table, a per-row card or prose alone.

A first working note says: “Choose a standard date card; include source, raw value, order and converted value.” It proposes a form before establishing whether all four entries are independent user inputs or what their arrangement must let the reader do. Turning those words into a completed Decision would hide the open question.

The author starts with the two columns in [E.8 §5.3](https://fpf.tools/E.8:5.3). The cell for the result still admits two readings. Trying to select an output from the raw text alone fails. The supplier difference leads to the source-qualified comparison. This yields a more useful decision question: **which source-to-interpretation connection must the pattern explain, and which expression makes that connection usable without requiring unnecessary repeated entry?** The comparison shows what must be available to select the order. Trace what the file, session and converter already supply. Only a missing input that the user has to provide calls for an entry. Removing repeated entry still requires access to the source information.

The author now compares three alternatives for practitioners with the same preparation:

| Alternative | What it supplies | What changes the decision |
| --- | --- | --- |
| Prose instruction and the current worked reasoning | The source-to-order selection and the mixed-order stop are already available. | It remains sufficient for a reader who can keep the small comparison in view; it does not prescribe a repeated record. |
| A four-field card manually completed for every row | An addressable per-row account can travel separately. | Within one qualified session, copying the fixed order and derived result adds work; separated use may instead need the source and guarantee return. |
| A source-qualified comparison in the explanation, with a use-relative working view | Both interpretations of the same raw text are inspectable together; the interpretation remains connected to its guarantee. | Its labels and context must remain recoverable if the table travels; a local single-source view may omit repeated displayed inputs only while the context supplies them. |

The comparison does not demonstrate that every reader is faster with a table. It establishes different supported operations and context dependencies. The author selects the third alternative for the explanatory example, retains the first as a sufficient compact use, and rejects the universal manual-card requirement. The selected pattern account has to teach the conditions of reducing the view and restoring the missing context.

A short decision account can now carry the useful result:

- **Problem frame:** the existing conversion method is available, but authors lack the worked choice between explanatory comparison and a mandatory record for each conversion.
- **Decision:** explain how to choose the expression in E.8:4.2.1.2. Show the source-qualified comparison and the conditional reduced view in [E.8 §5.3](https://fpf.tools/E.8:5.3). Choose the date order for each row from the guarantee that covers its source and edition. Use a verified date when it answers the request. If the remaining interpretations yield different dates and no independent evidence settles the date, stop that conversion. Keep any separate request for the order open until it too is settled. Do not prescribe a card for every row or change the converter's subject method.
- **Rationale:** the different outputs for identical raw text require an interpretation supplied by the applicable source. A juxtaposed comparison teaches this relation. Re-entering a value already supplied by the session is a separate burden with no additional contribution to that local operation. Detached reuse changes that judgement.
- **Consequences:** keep the guarantee's scope and source return beside the operation; restore row-level context for mixed or separated use. First draft the explanation and the expressions being compared at the named locus. Using only the stated preparation and the information available at each step, show which orders remain possible for each row and whether they or independent evidence settle the date. Repeat for a detached row with only what travels with it and what its recipient can retrieve in time. Do not claim observed learning, speed or universal usability from this construction.

These paragraphs supply the bounded content decision; they are not answers copied into every inspection row. Its exact grounds are the existing E.8 explanation, the stipulated supplier guarantees and the performed comparison. The related conversion operation remains unchanged. No new date kind, source-independent interpretation or general record schema is selected. A changed supplier guarantee reopens the affected interpretation; an actual reader failure would reopen the explanation or its support.

Now South changes to mixed orders without row-level information. Consider a new South row containing `03/04/2026`. “The source order for this row is unknown” can be a valid investigation result. “Convert this row using day/month/year” would require the missing premise. The author can still settle the content decision to preserve the earlier results, represent the new unknown and stop that row's conversion pending a trustworthy interpretation. The missing date order does not prevent explaining that boundary. It does prevent choosing between March 4 and April 3 from this record alone. If the proposed public method instead promised to convert every row without obtaining such information, the author would have to stop the dependent decision until the missing support was secured or whoever could change the promise agreed to revise it.

Suppose South then supplies a verified date of April 3 for that specific row. That is also the date the same characters gave in the earlier South files. What did the new evidence restore? The reader can use that date for this row. For the next South row with the same characters and no such evidence, either interpretation is still possible. The author can show how to use a separately confirmed result while keeping the instruction to stop an unresolved conversion. Restoring the old supplier-wide rule would give readers a way to make an unwarranted choice on the very next row.

E.9's four components and inspection content remain stable aids for making the final selection recoverable. The provisional card is not preserved merely because it was the first form used. Its useful source-to-interpretation distinction survives in the selected account, while unnecessary per-row manual entries are removed. Here E.9 applies to the choice of support for an author: the working expressions helped form the question and select an answer; the record preserves that supported answer for the next author.

