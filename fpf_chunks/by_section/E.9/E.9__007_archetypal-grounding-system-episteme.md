---
chunk_kind: "child"
pattern_id: "E.9"
pattern_title: "Design-Rationale Record (DRR) for FPF Content Decisions"
section_id: "E.9:5"
section_title: "Archetypal Grounding (System / Episteme)"
source_path: "FPF-Spec.md"
output_path: "by_section/E.9/E.9__007_archetypal-grounding-system-episteme.md"
commit_sha: "c908946d226420652e76fedf91c15df0fa47c439"
heading_path:
  - "E.9 — Design-Rationale Record (DRR) for FPF Content Decisions"
  - "E.9:5 — Archetypal Grounding (System / Episteme)"
line_start: 110209
line_end: 110248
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

### E.9:5 - Archetypal Grounding (System / Episteme)

| Holon flavour | DRR analogue | Minimum kernel illustrated |
|---------------|--------------|-----------------------------|
| **`U.System`** (physical target) | The author compares options for a pump-motor change; the selected answer specifies brushless DC and exact control/maintenance loci. | The C.2.1 DRR episteme records inefficiency/plant-use problem, alternatives, energy-versus-cost/authority rationale, selected loci, control-schema and supplier consequences, and validation obligation. |
| **`U.Episteme`** (knowledge target) | The author compares options for a theory revision; the selected answer specifies a new axiom and exact theory/teaching loci. | The DRR episteme records conflicting data, alternatives, explanatory/Pillar rationale, selected distribution, predictions, curriculum consequences, and downstream validation obligation. |

#### E.9:5.1 - Decide what support a conversion pattern should carry

An author is revising the date-conversion explanation in E.8:4.2.1.1. The explanation already supplies the essential rule: use the applicable supplier guarantee to choose the date order before running the converter. North guarantees month/day/year, South day/month/year for the files at issue. The same text, `03/04/2026`, accordingly yields March 4 or April 3. The intended practitioner can run a converter with a supplied order. The author can follow that reasoning but has yet to decide whether the public method should prescribe a table, a per-row card or prose alone.

A first working note says: “Choose a standard date card; include source, raw value, order and converted value.” It proposes a form before establishing whether all four entries are independent user inputs or what their arrangement must let the reader do. Turning those words into a completed Decision would hide the open question.

The author constructs the raw/result expression and its unresolved cell shown in E.8:4.2.1.2. It keeps both possible results visible. Trying to select an output from the raw text alone fails. The supplier difference leads to the source-qualified comparison. This yields a more useful decision question: **which source-to-interpretation connection must the pattern explain, and which expression makes that connection usable without requiring unnecessary repeated entry?** The comparison shows which information must be available and which the user must enter. Removing repeated entry still requires access to the source information.

The author now compares three alternatives for practitioners with the same preparation:

| Alternative | What it supplies | What changes the decision |
| --- | --- | --- |
| Prose instruction and the current worked reasoning | The source-to-order selection and the mixed-order stop are already available. | It remains sufficient for a reader who can keep the small comparison in view; it does not prescribe a repeated record. |
| A four-field card manually completed for every row | An addressable per-row account can travel separately. | Within one qualified session, copying the fixed order and derived result adds work; separated use may instead need the source and guarantee return. |
| A source-qualified comparison in the explanation, with a use-relative working view | Both interpretations of the same raw text are inspectable together; the interpretation remains connected to its guarantee. | Its labels and context must remain recoverable if the table travels; a local single-source view may omit repeated displayed inputs only while the context supplies them. |

The comparison does not demonstrate that every reader is faster with a table. It establishes different supported operations and context dependencies. The author selects the third alternative for the explanatory example, retains the first as a sufficient compact use, and rejects the universal manual-card requirement. The selected pattern account has to teach the conditions of reducing the view and restoring the missing context.

A short decision account can now carry the useful result:

- **Problem frame:** the existing conversion method is available, but authors lack the worked choice between explanatory comparison and a mandatory record for each conversion.
- **Decision:** develop the expression-construction explanation in E.8:4.2.1.2, with the source-qualified comparison and a conditional reduced view. Preserve §4.2.1.1's source-to-order selection and stop if the order is unresolved and either it changes the date or the user requires the order itself. Do not prescribe a card for every row or change the converter's subject method.
- **Rationale:** the different outputs for identical raw text require an interpretation supplied by the applicable source. A juxtaposed comparison teaches this relation. Re-entering a value already supplied by the session is a separate burden with no additional contribution to that local operation. Detached reuse changes that judgement.
- **Consequences:** keep the guarantee's scope and source return beside the operation; restore row-level context for mixed or separated use. First draft the explanation and the expressions being compared at the named locus. Examine whether the intended reader can recover and apply the selection under the stated preparation. Do not claim observed learning, speed or universal usability from this construction.

These paragraphs supply the bounded content decision; they are not answers copied into every inspection row. Its exact grounds are the existing E.8 explanation, the stipulated supplier guarantees and the performed comparison. The related conversion operation remains unchanged. No new date kind, source-independent interpretation or general record schema is selected. A changed supplier guarantee reopens the affected interpretation; an actual reader failure would reopen the explanation or its support.

Now South changes to mixed orders without row-level information. Consider a new South row containing `03/04/2026`. The author can still settle the content decision to preserve the earlier results, represent the new unknown and stop that row's conversion pending a trustworthy interpretation. The missing date order does not prevent explaining that boundary. It does prevent choosing between March 4 and April 3 from this record alone. If the proposed public method instead promised to convert every row without obtaining such information, the author would have to change that promise or stop the dependent decision.

Suppose South then supplies a verified date of April 3 for that specific row. That is also the date the same characters gave in the earlier South files. What did the new evidence restore? The reader can use that date for this row. For the next South row with the same characters and no such evidence, either interpretation is still possible. The author can show how to use a separately confirmed result while keeping the instruction to stop an unresolved conversion. Restoring the old supplier-wide rule would give readers a way to make an unwarranted choice on the very next row.

E.9's four components and inspection content remain stable aids for making the final selection recoverable. The provisional card is not preserved merely because it was the first form used. Its useful source-to-interpretation distinction survives in the selected account, while unnecessary per-row manual entries are removed. Here E.9 applies to the choice of support for an author: the working expressions helped form the question and select an answer; the record preserves that supported answer for the next author.

