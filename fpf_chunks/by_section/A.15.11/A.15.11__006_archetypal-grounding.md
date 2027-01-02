---
chunk_kind: "child"
pattern_id: "A.15.11"
pattern_title: "Make Methods Noticeable in Work"
section_id: "A.15.11:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.15.11/A.15.11__006_archetypal-grounding.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.15.11 — Make Methods Noticeable in Work"
  - "A.15.11:5 — Archetypal Grounding"
line_start: 38923
line_end: 38986
dependencies:
  - "A.15"
  - "A.15.7"
  - "B.1.5.EW"
  - "C.11.CRC"
  - "C.11.DUA"
  - "C.40"
  - "C.40.CD"
  - "C.43"
  - "C.44"
  - "C.45"
  - "E.11"
  - "E.23.CAE"
  - "E.23.CDI"
keywords:
---

### A.15.11:5 - Archetypal Grounding

The cases below are constructed examples of the method, not measurements of its effectiveness.

#### A.15.11:5.1 - An optional report enters a portfolio decision

A team estimates six hours to add a chart to a weekly report. The existing report already supports the current staffing decision. Their planning sheet asks only how long the addition will take, so that estimate is taken as a reason to start implementation.

Before anyone starts building the chart, the planner puts a question beside the estimate. “Which decision would this addition improve compared with the report we already use?” The planner links an instruction that explains how to compare an attainable addition with the current arrangement (§4.2). For later additions the team can ask the same question before estimating the work. Preparing and using the question takes ten minutes.

For this staffing use, the team finds no improved decision and keeps the current report. Under the stated estimates, preparing and using the cue takes five hours and fifty minutes less effort than adding the chart. Who can use the time saved, and when? A different benefit of the chart would reopen the comparison.

For a one-off cue, suppose the only possible benefit is saving up to two minutes. Preparing and explaining it would take twenty minutes of equally valuable time. The planner can reject it before building or testing it.

Now change the report case: the new report is needed for an already accepted contractual obligation. The same optional-improvement question no longer settles whether to provide it. The team retains the obligation and compares ways to satisfy it. This contrast narrows the cue to optional additions and prevents an attractive cost comparison from silently changing the commitment.

#### A.15.11:5.2 - A model-review question reaches an assistant

An organization has an instruction for examining how data were recorded. Its assistant usually starts fitting a model as soon as a table arrives. The column label “measurement” does not reveal that some entries are selected or censored.

At the existing model-review step, the organization makes a question available: “What procedure produced each kind of record, including values omitted or reported only as bounds?” In this example the data documentation says that an entry “below 5” records any value under the instrument's reporting threshold.

The assistant obtains the relevant modeling instruction. For that record, it evaluates the proposed model's probability of a value below 5 instead of treating 5 as an observed value.

If the documentation instead says that values below 5 are absent from the dataset, there is no “below 5” row to count. Suppose every value at least 5 is retained and nothing else affects selection. For a probability among retained values, keep only the part of the requested range at or above 5. Divide its model probability by the model probability of a value at least 5, provided that denominator is positive. If the number omitted is also known, it supplies further information about the original population. The cue has exposed a condition to investigate; the modeling method determines the calculation. If documentation is unavailable, the result is a missing fact, not a guessed observation procedure.

The assistant's access to this question is part of the configured work. This case establishes neither parameter learning nor recognition without the provided question.

**Example of preparing my own cue before evidence disappears.** Suppose I can inspect the original reports now. For each of three samples A, B and C the result is either “below 5” or exactly 5. The export I will use later shows 5 for both and I will lose access to the originals. At review I will be asked how many results in a specified pair were reported as bounds. I can have the review tool remind me to check. What would let me answer?

If I know the pair now, I can record its count. Suppose the reviewer will choose between A with B and B with C later. Could I keep just the total for all three? Compare two possibilities. In one, only A was below 5. In the other, only C was. The total is one in both, yet the count for A and B changes from one to zero.

I could keep each sample's original mark or compute both pair counts now and label them. The counts alone can leave open which samples carried the marks. With one bound in each pair, B alone could have carried it, or A and C could each have carried one. If I also need the overall total, I must preserve that distinction too. If instead I can reopen the originals at review, a link to them may suffice.

Beside the export command I put the question “Which answers could I still give from the exported file alone?” When the pair counts suffice, I save them with the batch identifier and have the review tool open the counts for that batch. I check the link on a batch where a different pair would give a different answer.

**Could the prompt let the assistant skip a report?** Before export, ask how many of reports A and B say “below 5”. All four pairs of marks are possible. A service sees both marks and uses a fixed rule known to the assistant. Before opening either report, the assistant knows whether the service sent a prompt or chose silence. The assistant has no other clue to the marks.

How can we keep both reports necessary? With A fixed, changing B changes the count, so link the two possibilities for B (§4.3). Do the same with B fixed. Changing one mark at a time connects all four pairs. Prompt the same way on all four or on none. What if the assistant knows that B is an exact copy of A? With a constant prompt the count could still be either zero or two. Reading either report settles it. No choice of prompt can make both readings necessary for that answer.

Return to the four possible pairs. Now suppose the assistant has already read A and only the need to check B matters. You could prompt just when A says “below 5”. Giving that prompt before either reading would reveal A’s mark, so the assistant could get the count from the signal and B alone.

**Back to arranging the encounter.** Arrange the cue before evidence disappears so that someone can still save it. When the later cue brings the evidence back, can the recipient tell which question it answers? To observe independent work, find what choice remained open and what the performer actually used. Having to find out more does not show how they did it. Asking for the pair count supplies the question. The assistant may still notice what the export loses and devise a comparison. To attribute either choice, recover what the assistant did before anyone suggested it (§4.5). To find out who first thought to ask for the count, go back to the work before that question was put to the assistant.

#### A.15.11:5.3 - A teacher distinguishes noticing from movement capability

During a familiar dance figure, a learner remembers the sequence and follows the rhythm in a simpler version, but loses balance during a turn. At an agreed pause, the teacher asks the learner to compare the two versions and identify where continuing the figure becomes difficult.

The cue makes a coordination question available. It does not establish the cause of the loss or supply the bodily method that would repair it.

The teacher now needs a movement-practice method for examining the loss of balance and choosing a suitable exercise within the learner's limits. After practice, the relevant return is to the figure with its rhythm, balance and partner relations occurring together.

Repeating “notice your balance” may remind the learner of the difficulty. If they recognise it but cannot make the adjustment, repetition of the cue alone does not teach the missing skill.

For an artificial performer, the corresponding next contribution must be selected from its sensing, control and learning methods; a human first-person instruction is not automatically an executable robot instruction.

#### A.15.11:5.4 - A checklist supports a handover without claiming completeness

A laboratory's existing handover requires the recipient to know which sample each result concerns. A short execution check asks the producer to check that the identifiers on the result and specimen record uniquely identify the same sample before transfer. The action for an unresolved match is to recover that correspondence before using the result; a tick without that comparison supplies no assurance.

The identifier check can pass while the recipient cannot use the result because its unit or measurement condition is unclear. The handover therefore leaves room to name a concern outside the listed checks and obtain the relevant explanation. B.5.PI helps develop the question if neither the producer nor the recipient can yet state it.

The checklist remains useful for its selected condition; it is not enlarged into a claim that every possible problem has been excluded.

