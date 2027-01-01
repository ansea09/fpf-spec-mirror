---
chunk_kind: "child"
pattern_id: "E.4.PFR"
pattern_title: "Pattern-Framework Relation and Edition Discipline"
section_id: "E.4.PFR:intro"
section_title: "Intro"
source_path: "FPF-Spec.md"
output_path: "by_section/E.4.PFR/E.4.PFR__001_intro.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "E.4.PFR — Pattern-Framework Relation and Edition Discipline"
  - "E.4.PFR:intro — Intro"
line_start: 121075
line_end: 121100
dependencies:
  - "A.10"
  - "A.6.0"
  - "A.6.5"
  - "A.6.6"
  - "A.6.P"
  - "A.6.RCD"
  - "B.3"
  - "C.2.1"
  - "C.32.PAD"
  - "C.33"
  - "C.34"
  - "C.35"
  - "E.11"
  - "E.11.PUR"
  - "E.17"
  - "E.2.DA"
  - "E.21"
  - "E.22"
  - "E.23"
  - "E.24.PUB"
  - "E.4"
  - "E.4.DPF.DA"
  - "E.4.FPF"
  - "E.4.PFAD"
  - "E.5.3"
  - "E.9"
  - "F.0.2"
  - "F.1"
  - "F.18"
  - "G.11"
  - "G.2"
  - "G.3"
  - "G.5"
keywords:
---

## E.4.PFR - Pattern-Framework Relation and Edition Discipline

> **Type:** Architectural (A)
> **Status:** Stable
> **Normativity:** Normative unless marked informative.

**Use this when** you need to establish what two passages define or constrain for the same use, even if they currently give the same answer. You may also need a stable row for one relation when maintaining a framework, comparing editions, assessing a change, repairing a publication or dependency, or updating the work. The relation may concern patterns, framework editions, publication or access carriers, source packs, decisions, generated carriers or quality results.

**Begin with the assertion.** With only two passages, try using each for the same job. Trace a step in that job to what it needs. Compare what each passage supplies with the rule for accepting it (§§3.1, 3.3, A.6.P §4.1). State the subject assertion in ordinary C.2.1 form. Name the subject or claim, identify the relation function and the ClaimGraph that defines or constrains it, and give the polarity and current fact or condition. If two passages appear to set the same rule, compare their contributions (§3.1). Stop there if the assertion answers the question. A maintainer or tool may need a standard record (§3.2). For a question about the premise or criterion actually used, establish the use under §3.5 even if nobody needs a record. For a requested family of bases see §3.6.

**Primary object.** A subject assertion to establish or reuse, optionally represented by one `PatternFrameworkRelationRecord@Context` for a named framework-maintenance use.

The assertion, relation row, pattern description, relation kind or occurrence, framework edition, publication occurrence, form, carrier, access route, source use, Work, evidence, assurance, and currentness result remain distinct.

**Primary reader.** A framework author or maintainer who must state one relation or edition claim now and decide whether a named maintenance use justifies a reusable row. A tool may consume the row. That fact alone does not make the tool an actor in the subject claim represented by the row.

Ordinary authoring stays light. Edition and framework-maintenance consumers can compare relation functions, inspect compatibility and dependency effects, preserve blocked stronger readings, and reopen only affected uses.

**When to stop or use another method.** If a readable subject assertion closes the task, use C.2.1 and stop.

Use E.11.PUR for pattern-use recommendations, E.17 and E.24.PUB for publication, C.33 and C.34 for selected-structure capture and preservation, C.35 for exact-result admission to an intended architecture use, and the exact subject pattern for the direct relation.

For direct source reliance or bounded source selection and synthesis, use the source route in E.4.DPF:4. Use G.2 only for a broad, refreshable CG-Frame pack.

E.4.PFR does not define a generic governance relation, pattern owner, mandatory relation-record layer, workflow, runtime route, API call, build dependency, or performed Work.

