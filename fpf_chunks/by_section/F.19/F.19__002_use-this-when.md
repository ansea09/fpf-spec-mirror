---
chunk_kind: "child"
pattern_id: "F.19"
pattern_title: "Rewrite Technical Prose So Readers Can Use It"
section_id: "F.19:0"
section_title: "Use this when"
source_path: "FPF-Spec.md"
output_path: "by_section/F.19/F.19__002_use-this-when.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "F.19 — Rewrite Technical Prose So Readers Can Use It"
  - "F.19:0 — Use this when"
line_start: 155913
line_end: 155952
dependencies:
  - "A.19.SPR"
  - "A.6.P"
  - "A.7"
  - "C.16.P"
  - "C.2.P"
  - "C.30.P"
  - "E.10"
  - "E.10.ARCH"
  - "E.11"
  - "E.18"
  - "E.19"
  - "E.21"
  - "E.22"
  - "E.23"
  - "E.8"
  - "F.18"
keywords:
---

### F.19:0 - Use this when

Use `F.19` when a bounded piece of technical prose is hard to use or when a reader can follow it clearly and still answer a different question from the one the work calls for.

**Where could I carry on reading in the same way and go wrong?** Follow the reasoning before polishing the words. Has the author changed the whole under consideration, what its model specifies, the range of cases, the branch, or the relation to follow? If the text teaches how to think, could someone get the right result yet miss the intended operation? An instruction may have selected the very object or operation the reader was to find. Use [Tracking structural coordinates in reasoning, C.39:4.3.5](https://fpf.tools/C.39:4.3.5) to locate the first affected operation or inference, recover the operation and decide what needs marking. An abrupt change can already be clear.

The sentence may be grammatical and every isolated statement may be true, yet the reader still has to invent a missing operand, accept an implausible relation, guess what a pronoun or relational noun refers to, interpret a list with no stated purpose, or wait through caveats and ornament before reaching the governing message.

Common signs are:

- a verb or relational noun whose needed participant is not cheaply recoverable;
- a sentence that credits something with an action it cannot perform or a property it cannot have, even just to deny it;
- a contrast, warning, or guard against a reading that no plausible intended reader has reason to make;
- one head or predicate imposed on unlike members;
- examples presented as a classification, or a catalogue presented instead of a proposition; and
- coordination repeated inside phrases and across clauses, or stacked modifiers, when one governing statement would do.

Item count is only a cue. Two coordinated members can already be needless, while a long inventory can be exact and useful when its kind, membership rule, and closure matter.

Matching kinds and individually relevant members do not by themselves justify a series: the reader must need to distinguish or retain the members together for the intended use.

Apply the same method to FPF pattern prose and to other technical prose whose accepted domain terms, relations, claim boundaries, or use conditions must survive simplification.

**What goes wrong if missed.** The prose looks careful while introducing relations, alternatives, or branches that the work does not need. A later author or generator may then copy that shape as an acceptable technical style.

**What this buys.** The passage puts the supported object, claim, and action where the reader can find them without first working through unnecessary caveats. The rewrite preserves required technical distinctions and removes invented foils, false agency, reference puzzles, and catalogue rhetoric.

**First useful move.** Read the request from the intended reader’s position. What must the reader recognize, understand, decide or do? Find the words the answer depends on. For a question about reasoning, follow the argument from what practitioners can do before they have an answer to the work they must do with it (§§4 and 4.6). Which passages would they need together? Read the selected passages with the premises they rely on. Choose words for the work the reader is doing (§4.3, step 7). Keep wording that already lets the reader make the required inference or choice.

**Not this pattern when.**

- If only one already-visible FPF word or head has an unresolved technical use, follow the `E.10` entry for that use.
- If the question is a durable reusable name, use `F.18`. When accurate words still suggest the wrong operation, use `F.18:4.3.2` to decide whether the reader needs another expression, another way to follow the subject or a distinction missing from the account.
- If the advice is clear but you still cannot tell what the proposed work contributes, whether the recipient can do it or what warrants asking for it, start with [C.11.DUA §4.1](https://fpf.tools/C.11.DUA:4.1) to find the work it requires and [C.11.DUA §4.2](https://fpf.tools/C.11.DUA:4.2) to weigh what it could accomplish against the burden. Return here for any wording repair it needs.
- If source prose is only being observed and not admitted into governed technical prose, keep the observation source-side.
- If evocation, rhythm, ambiguity, or parallelism is the declared work of a poem, quotation, ceremonial passage, or other expressive genre, do not flatten it into technical instruction. Apply `F.19` only to the technical claim or action that must remain recoverable.
- When the meaning and use are clear and only grammar or idiom remains in question, use the applicable language profile.

**Primary EntityOfConcern in plain terms.** The technical text the reader relies on. A report, explanation or instruction can occupy one sentence or table row. A single argument can run through several chapters.

