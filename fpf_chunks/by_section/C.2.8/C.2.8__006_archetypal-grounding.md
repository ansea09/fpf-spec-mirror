---
chunk_kind: "child"
pattern_id: "C.2.8"
pattern_title: "ExtractableStructuralInformation — Structure This Reader Can Recover"
section_id: "C.2.8:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.2.8/C.2.8__006_archetypal-grounding.md"
commit_sha: "166b04736f760725f4d95c82e80434f0702da4b2"
heading_path:
  - "C.2.8 — ExtractableStructuralInformation — Structure This Reader Can Recover"
  - "C.2.8:5 — Archetypal Grounding"
line_start: 58286
line_end: 58344
dependencies:
  - "A.17"
  - "A.18"
  - "A.2.2"
  - "A.6.3.NAR"
  - "C.16"
  - "C.2.1"
  - "C.2.4"
  - "C.29"
  - "C.33"
  - "E.17.EFP"
  - "E.23.CDI"
keywords:
  - "bounded observer"
  - "description comparison"
  - "epiplexity"
  - "extractable structure"
  - "reader preparation"
  - "reading budget"
  - "structural information"
---

### C.2.8:5 - Archetypal Grounding

#### C.2.8:5.1 - Architecture account in prose and a diagram

For a service engineer tracing dependencies, does adding a diagram make the same four architecture claims easier to recover? Compare the expressions against what the engineer must recover. The prose states:

> The API returns “stored” only after the Store confirms a durable write. Reports read a Replica updated from Store and may lag by five minutes. A synchronous report query to Store was rejected because report bursts must not delay request writes. If required report freshness becomes one second, reconsider the replica update design.

A second expression adds this diagram while retaining those four sentences:

```text
API returns "stored" <--only after-- Store confirms durable write
Store --source of updates to--> Replica --read by--> Reports
```

The reader is an engineer familiar with durable writes and replicas. Select these four relations:

- the acknowledgment dependency;
- the report-source/lag relation;
- the rejected alternative with its reason;
- the reconsideration condition.

Both expressions expose the same claims; the described architecture is unchanged. Compare recovery with the same three-minute budget and source access. The diagram's presence alone establishes no advantage.

“Reports read the Replica” locates the source. Someone following the diagram alone could say this without knowing why the designers rejected queries to the Store. To test discovery, leave the choice of what to investigate open. To test the reason directly, ask what failure the design was intended to prevent. Look for the link between report bursts and delayed writes.

Suppose readers demonstrate three relations with prose and four with the combined expression. Name the additional relation. Did readers see a source paragraph only before the second reading? Did the same reader see both versions? Assistance or prior reading could explain the difference.

**Can they use the relations together?** Tighten freshness to one second while bursts can still delay writes. Can the reader reopen the update design without assuming direct queries are safe? Changing only a decorative arrow colour should leave the decision intact. A reader might recover the trigger and the reason separately but drop the reason on reopening. The count of four would miss that loss.

The account gives a reason to reconsider and leaves the replacement architecture open. C.33 can record the recovered structure and where to return for that next question. Adding a prerequisite explanation for readers unfamiliar with replication changes the account if it supplies new claims.

#### C.2.8:5.2 - A technical pattern's explicit plan

In C.2.4 §13.2 a planner can recover who isolates Pump P-17, replaces the seal and restores service only after LT-9 passes (AE4 for the planning use). Can a dispatcher recover permission to restore service **as soon as** it passes? The plan leaves that open. A reader who keeps the prerequisite and reports this gap has read the dependency correctly.

To perform LT-9 a maintainer also needs the procedure. Compare which required test relations that reader can recover with the available access. Check actual performance separately.

#### C.2.8:5.3 - An observer with a two-statement budget

Account E gives four edges. Form F lists each directed edge once, one per line, in any order. Order belongs to the expression. Observer O reads the first lines up to a fixed budget, then returns every two-edge path supported by those edges. Start with a budget of two lines.

| Expression | Statement order | Paths recovered out of A→B→C and A→D→C |
| --- | --- | --- |
| X1 | A→B, B→C, A→D, D→C | A→B→C (1 of 2) |
| X2 | A→B, A→D, B→C, D→C | None (0 of 2) |

Changing the order can also give O just the other path. Which one will a successor need? If the writer knows and can choose the order, two lines suffice. If either path may be requested after reading stops and access ends, **even raising the budget to three lines cannot suffice**. Each path needs both its lines and they share none. With four lines, both expressions work.

In general, for this procedure and a list of required two-edge paths present in the account, mark every edge they use. Any adequate prefix must contain all the marks. A writer free to reorder can put those distinct edges first, so their count gives the minimum. If the writer has to preserve the order, read through the last required edge. If the observer can infer unreported facts, revisit necessity (C.2.7 §4.1.2).

These results follow from the reading algorithm. Human comprehension and a Finzi estimate need their own evidence.

#### C.2.8:5.4 - A whole-framework architectural rationale

A framework maintainer has several individual pattern-quality results and needs to decide what they establish about the framework as a whole. E.4.FPF:3–4 explains the different questions: E.21 evaluates a pattern; E.2.DA evaluates whole-FPF Pillar adequacy. The selected structure is this relation between the two scopes and the corresponding return.

For a reader who can already use those evaluation questions, the existing rationale and direct links may be sufficient. A less prepared reader may need the questions explained before the links are useful. An ESI comparison checks recovery of that scope distinction and next return under stated preparation and access. Counting the account's headings would not answer it.

