---
chunk_kind: "child"
pattern_id: "C.3.A"
pattern_title: "Typed Guard Macros for Kinds + USM (Annex)"
section_id: "C.3.A:7"
section_title: "Decision trees (informative)"
source_path: "FPF-Spec.md"
output_path: "by_section/C.3.A/C.3.A__008_decision-trees-informative.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.3.A — Typed Guard Macros for Kinds + USM (Annex)"
  - "C.3.A:7 — Decision trees (informative)"
line_start: 64500
line_end: 64529
dependencies:
  - "A.15"
  - "A.15.1"
  - "A.2.6"
  - "C.2.2"
  - "C.2.3"
  - "C.3"
  - "C.3.1-C.3.5"
keywords:
  - "ESG"
  - "Method-Work"
  - "assurance"
  - "declaration compatibility"
  - "exact candidate judgment"
  - "guard refusal"
  - "regulatory"
  - "true/false/unknown"
---

### C.3.A:7 - Decision trees (informative)

**D1 — Admit a quantified claim.**

For a universal rule, establish that every receiving case falls under it. For other quantifiers establish the needed inference (§4.1). Check Scope, time, R, freshness and policy. For individual use take D2.

**D2 — Apply the claim to a candidate.**

Identify the candidate. After §4.1 steps 1–3 ask whether this candidate can be judged here. Apply §4.2 steps 3–7. A refusal for lack of support leaves a different task from a known failure.

**D3 — Compose or cross a context.**

Producer to consumer? Use §4.3. For successive stages check the reachable inputs to the next stage. For a delivery promise follow through to the result. Cross-context claim? Use §4.6 and translate scope where required. Establish the status of each actual candidate under the receiving declaration before allowing use.

**D4 — Publish a union.**

Use §4.5 for independent lines supporting the same claim. Keep the exact supported union, line-specific judgements and bridge consequences. With a shared essential premise, use a case argument and check that premise wherever it is needed (A.2.6 §7.3).

**D5 — Reconsider a refusal after a change, or check for cases that never reached you.**

For a question about coverage start at step 3, even if no refusal is on record. If the rule has not changed, apply it to the facts and time of each use in question.

*What was refused? What did we actually test? Would the same reason still suffice? Which candidates never got this far? Who can now make the missing check?*

1. Recover what stopped the use. Distinguish a skipped check from one performed without settling the matter. A check never performed supplies neither `false` nor a judgement of `unknown`.
2. Follow E-01 under the new terms. Reuse an earlier result only with its applicable grounds. One surviving disqualifier suffices to refuse. Removing one clears only that objection. For a change in which additional properties a candidate must have, see [C.3.4 §5](https://fpf.tools/C.3.4:5). For a new decision on an old occurrence, seek evidence about that occurrence. A fresh trial can answer a different question.
3. If responsible for **every** eligible case, look before the old selection too (C.3 §5). Could a case now needed have been refused at entry, filtered out before the guard or impossible for the old producer to offer? Take an actual omission if known. Otherwise compare the receiving criterion with what the producer can supply and earlier filters pass. Try a newly eligible case if possible. Also try varying a feature that both the old and new criteria leave open but the producer or a filter restricts. Follow the case to the first step that could keep it out. Check whether the cause still applies. Find who can change the admission rule, selection or production step in time. Make the change within your remit or bring the missing case and its consequences to whoever can decide. If the producer cannot supply the missing result, work back from what the recipient must be able to accept and by when (§4.3). Who else could supply it, or what input or operation would let this producer do so? Check that they have the means and authority in time. Recheck both the newly admitted cases and the promise to cover the whole receiving domain (§4.3).

A missing report may call for recovering an existing result, arranging a check that was never made or finding a producer that can handle the candidate. Establish where the loss occurred before asking for a repeat (§9, E1).

