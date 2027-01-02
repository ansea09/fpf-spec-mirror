---
chunk_kind: "child"
pattern_id: "B.3.5"
pattern_title: "Assurance Grounding for Working-Model Relation Claims (CT2R-LOG)"
section_id: "B.3.5:intro"
section_title: "Intro"
source_path: "FPF-Spec.md"
output_path: "by_section/B.3.5/B.3.5__001_intro.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "B.3.5 — Assurance Grounding for Working-Model Relation Claims (CT2R-LOG)"
  - "B.3.5:intro — Intro"
line_start: 52057
line_end: 52072
dependencies:
  - "B.3"
  - "C.13"
  - "E.14"
keywords:
---

## B.3.5 - Assurance Grounding for Working-Model Relation Claims (CT2R-LOG)
> **Status:** Stable
> **Type:** Pattern

**At a glance.** B.3.5 helps an author connect a readable relation claim to the grounds a recipient must be able to inspect. Its elected profile covers structural parthood, collection belonging and other permitted claims such as the use of a lemma in a proof.

**Use this when.** Start from what the reader needs to decide or explain about the relation. If the relation has been supplied, establish its participants, meaning and grounds for that use. If you must design the account, choose the relations that can distinguish the required answers. Find out which grounds the recipient needs to inspect. A request to explain a relation may be met by showing the argument. Check separately whether the commission, an agreement or a rule prescribes CT2R-LOG for this assertion. Where the choice is open, check whether someone entitled to decide, such as the publisher or the recipient, has selected this profile (§4). For each assertion covered, supply the grounding and `validationMode` for its branch.

**What goes wrong if missed.** The readable relation and its assurance account collapse: authors either lose usable relation sentences, treat collection belonging as parthood, prohibit separately grounded parthood by label, or make a trace look like the cause of the claim.

**What this buys.** Working-Model relations stay readable, while an elected assurance branch supplies the right inspectable account without changing the relation kind.

**Ordinary boundary.** Here an *elected profile* includes one prescribed by a rule, agreement or commission as well as one selected by someone authorised to choose. Check which assertions it covers. If no profile applies to the assertion, stop when the claim and its grounds answer the reader’s question. Use `C.13` to construct a trace, `A.14` to distinguish mereological relations, `B.2` to reidentify a whole and `E.24.UK` to consider durable U-kindhood.

> **Can we reuse a trial after a change?** Check whether the argument for the whole family still applies. For a prediction from one run, would the revised method warrant the same answer on every path the evidence permits ([§4.1](https://fpf.tools/B.3.5:4.1))?

