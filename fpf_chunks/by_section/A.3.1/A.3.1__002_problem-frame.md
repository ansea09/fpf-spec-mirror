---
chunk_kind: "child"
pattern_id: "A.3.1"
pattern_title: "U.Method: Reusable Way of Doing with Explicit Applicability"
section_id: "A.3.1:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/A.3.1/A.3.1__002_problem-frame.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "A.3.1 — U.Method: Reusable Way of Doing with Explicit Applicability"
  - "A.3.1:1 — Problem frame"
line_start: 10974
line_end: 11003
dependencies:
  - "A.1"
  - "A.1.1"
  - "A.15.1"
  - "A.15.2"
  - "A.22"
  - "A.3"
  - "A.3.2"
  - "A.6.1"
  - "A.6.5"
  - "A.6.RCD"
  - "A.6.REL"
  - "B.1.5"
  - "C.2.1"
  - "C.2.P.DR"
  - "C.29.1"
  - "C.3.1"
  - "C.3.2"
  - "C.39"
  - "E.18"
  - "E.18.1"
  - "E.20"
  - "F.9"
  - "G.5"
keywords:
---

### A.3.1:1 - Problem frame

Use this pattern when a project needs to say **how something is done in principle**.

When observed performances or evidence about performances may show a reusable way that needs recovery, use `A.3.1.MR` first. It returns one source-traceable provisional account per candidate, a record-only result, or a named blocker. Include a distinguishing question only when it changes recovery or the receiving use.

For reusable-way claims proposed or described in documentary guidance, use `A.3.1.DR` when their source meaning or status needs recovery. Choose by the source's role in the question: a document can contain both guidance and performance evidence.

When you need a new way of working, start from the job. Find out where the performer starts, what they must deliver and what others may need while the work is under way. If the job itself is in question, imagine omitting or changing a step and trace the consequences. Check those consequences against the work and any agreements. Involve the people concerned where their knowledge or choice is needed (§4.1). Construct the way in §4.1, then identify it under this pattern. If a candidate is already supplied, go directly to the identification or comparison the project needs.

Typical moments:

* a team infers method identity solely from code, a BPMN diagram, or a solver model, or treats a workflow description as evidence of performed Work;
* a practice, procedure, protocol, proof script, optimization model, control strategy, or recipe is intended for reuse across many runs;
* two descriptions look different but may describe the same way of doing;
* a graph, query, table, dashboard or checklist predicate is read as a sequence of instructions;
* a developer needs to revise a method and has only the instructions for using it (§4.5.1).

**Primary EntityOfConcern.** The `EntityOfConcern` is the `U.Method`: one reusable way of doing the work. Its meaning includes the kinds of participants and how they take part, when the method applies, what it requires at the start, the intended results, what the performer must keep working or within limits and when, and any other bounds. Cite an exact effective reference scheme and local senses only when their variation changes that method meaning.

`U.Method` is a non-agentive holon kind: methods can have submethods, compose into whole methods, and participate as submethods of larger methods. A step label or step description is not a method part unless the recovered object is itself a `U.Method`.

**First useful move.** Start with the work at hand or a request the method is meant to cover. Trace what the performer can do with the information and means available to them. Identify which choices are theirs. If the way is missing, identify what the job must achieve or maintain and what others need along the way. Work back from each result to operations that could supply it. If no operation comes to mind, look for work that already supplies part of the result (§4.1). For a known method, say how the performer obtains the result. Which participants does the method require? Where does it apply? What can vary while the way of doing the work stays the same? Cite the effective reference scheme and local senses when their meanings affect that answer.

**What goes wrong if missed.** Readers may mistake a diagram for work authorization, a query plan for performed work, a program for proof of operational success, or a graph path for a route actually followed.

**What this buys.** The project can reuse, compare, describe, plan, enact and audit a way of working while recognising it across different descriptions and runs.

**Not this pattern when.** If the sentence is about a document or representation that describes a method, schedules work, reports dated Work, declares a mechanism, presents a mathematical lens, cites evidence, decides a gate, asserts authority, or publishes a view, use the pattern that defines or tests that claim. When method-description membership is in question, apply A.3.2's same-individual test to the already identified claim-bearing episteme; a carrier or representation is not thereby linked directly to the Method. State any planning, enactment, realization, evidence, gate, authority, publication, or representation relation only under its subject pattern when it obtains.

