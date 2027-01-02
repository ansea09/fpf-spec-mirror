---
chunk_kind: "child"
pattern_id: "A.19.ECS"
pattern_title: "CharacteristicSpace Construction: Define What Counts as Better"
section_id: "A.19.ECS:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/A.19.ECS/A.19.ECS__002_problem-frame.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.19.ECS — CharacteristicSpace Construction: Define What Counts as Better"
  - "A.19.ECS:1 — Problem frame"
line_start: 41394
line_end: 41421
dependencies:
  - "A.17-A.19"
  - "C.16"
  - "C.25"
  - "E.2.DA"
  - "E.21"
  - "E.22"
  - "E.23"
  - "E.8.ECSPF"
  - "E.9.DA"
  - "F.18"
  - "F.19"
keywords:
---

### A.19.ECS:1 - Problem frame

`A.19` says how a `CharacteristicSpace` is structured: declared characteristics, declared scales, slots, value sets, declared coordinate groups, and no hidden normalization or aggregation. `A.19.ECS` says how to make such a `CharacteristicSpace` for the evaluated object, so the object can be evaluated and `E.23` can run an improvement loop without inventing values.

The ordinary output is an evaluation characteristic-space specification: a grouped set of characteristics, scales, value meanings, evidence-basis rules, missingness rules, result-row shape, calibration points, coordinate-specific evidence payloads, protected trade-offs, status meanings, and stop or reopen conditions for one evaluated object kind and use scope.

**When to use another pattern.**

- If a suitable evaluation already exists, cite it and use `E.22` for question framing or `E.23` for repeated improvement.
- Use `A.17`, `A.18`, and `C.16` when the problem is one characteristic, one scale, or measurement admissibility and scale lawfulness.
- Use `C.16.P` first when candidate coordinate wording still hides whether the use under repair is a characteristic, scale, coordinate, score, metric label, quality-term repair, or subject-pattern relation.
- Use `A.19` when the problem is the structure of `CharacteristicSpace` itself.
- Use `C.25` when the evaluated EntityOfConcern is a composite engineering quality family that already fits Q-Bundle form.
- Use `F.18` when the problem is durable naming.
- Use `E.21`, `E.9.DA`, or `E.2.DA` when the evaluated EntityOfConcern is respectively one FPF pattern version, one `DRR`, or one FPF-level Pillar-adequacy evaluated EntityOfConcern.

**First useful move.** State what is being evaluated and for which use. If a test is prescribed, start from what it asks you to establish (§4.2, move 1). To find what the work depends on, follow the actual or proposed task to the step where someone would use the object. Compare what they could do with and without the object, allowing for any help they could use instead. If the result stays the same, check what help it took, what the user could establish independently and what options remained. If a difference matters for this use, trace it back to a property of the object. If no such difference emerges, a substitute may supply the same help. Trace the contribution the work uses back to what each supplies (§4.2, moves 1–3). A prescribed test may already identify the property. Look for ways the object could meet it or fall short (§4.2, move 2). What difference would that make to the recipient’s findings or choices? Establish which outcomes are possible in that domain and which inputs fall outside it. Use attainable cases to test the distinctions. Where a rule excludes an outcome, give the grounds for that exclusion. A case that has yet to be found leaves its attainability open.

**Existing-evaluation boundary.** If the answer is "use this existing evaluation" and the evaluated object kind, use scope, floor, protected trade-offs, and stop meanings are already recoverable, do not construct a new `CharacteristicSpace`.

**What goes wrong if missed.** A team says "improve this" and then chooses convenient scores. A scale set appears from nowhere. A low score can conceal that the evaluation does not apply to this kind of object. One visible value improves while the intended use gets worse. A review can say "better" but cannot say which object property changed, what trade-off was protected, or why improvement may stop.

**What this buys.** `A.19.ECS` gives improvement work a way to create the missing evaluation before the loop starts. It keeps `E.23` universal: `E.23` changes the object and asks an evaluation to re-evaluate it; `A.19.ECS` helps build that evaluation when none is yet adequate.

**Primary EntityOfConcern.** The primary EntityOfConcern is the construction of one evaluation `CharacteristicSpace` for one evaluated object kind and declared use.

**Intended reader.** The intended reader is an engineer, analyst, pattern author, evaluator, steward or method designer who must define what counts as improvement for an evaluated object before running an improvement loop.

