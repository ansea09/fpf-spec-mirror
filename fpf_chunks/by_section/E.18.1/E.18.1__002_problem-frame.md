---
chunk_kind: "child"
pattern_id: "E.18.1"
pattern_title: "P2W Problem-to-Work Carry-Through"
section_id: "E.18.1:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/E.18.1/E.18.1__002_problem-frame.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "E.18.1 — P2W Problem-to-Work Carry-Through"
  - "E.18.1:1 — Problem frame"
line_start: 140096
line_end: 140142
dependencies:
  - "A.15"
  - "A.15.PROD"
  - "A.19.CPM"
  - "A.19.SelectorMechanism"
  - "A.20"
  - "A.21"
  - "A.3.1"
  - "A.3.2"
  - "A.3.4"
  - "A.6.0"
  - "A.6.1"
  - "A.6.P"
  - "A.6.P.WMR"
  - "A.6.RCD"
  - "A.6.REL"
  - "C.16"
  - "C.18"
  - "C.19"
  - "C.22.2"
  - "C.29"
  - "E.11.PUA"
  - "E.11.PUR"
  - "E.18"
  - "E.18.3"
  - "F.17"
  - "F.18"
  - "F.8"
  - "F.9"
  - "G.11"
  - "G.2"
  - "G.5"
  - "G.9"
  - "U.Mechanism"
  - "U.Method"
  - "U.MethodDescription"
  - "U.Signature"
keywords:
---

### E.18.1:1 - Problem frame

Use this pattern when an accepted `ProblemCard@Context` can guide work, but the next FPF use is unsettled. Check that the card names a use and says what would count as improvement or how to test acceptance ([C.22.2 §2.1](https://fpf.tools/C.22.2:2.1)). Start with the finding or action the card calls for. Trace it back to what each participant would have to contribute. Where the card leaves that open, use §§4.0 and 4.2 to find a question whose answer could change the work or its justification.

Distinguish method selection, planning, dated work, actual change and interpretation. For each question carry the supported answer or what leaves it open. Where answers must work together, show what they justify together.

**What does the accepted distinction change?** Look for two situations that differ in what the card asks you to preserve. Would the same action serve both, even where the same law and means apply? Follow its consequences through the work to the recipient's use. The action may still serve both while the evidence needed to judge success differs. Keep the difference where it first matters and check that those who must act on it can tell in time. If the distinction makes no difference for this use, explain why.

If you lack a way to produce or establish the effect, [Principles-to-Work](https://fpf.tools/C.39.PTW:4) helps you devise and justify one. If you have a general method and still need to know what this job will take, [refine the method and the plan together](https://fpf.tools/C.39.MWP:4). Bring the supported proposal or the reason it fails back to the same distinction. A failed proposal can leave the agreed problem intact. If even achieving the specified effect would miss the intended use, trace where that use was lost and reopen the formulation when the loss originates there.

Distinguish the accepted ProblemCard, the subjects of the questions answered by the cited patterns, and the materials that describe those claims. The **accepted ProblemCard** is the `EntityOfConcern` of a materialized P2W note. The note is identified under `C.2.1` by its ClaimGraph, the accepted card, and its effective reference scheme; its ClaimGraph names the receiving use and designates a separately identified viewpoint or model-use structure only when the claim uses that object and its organization changes how the receiving claim is interpreted.

Each cited PatternID locates the Solution passage needed for the question about its **subject EntityOfConcern**. A practitioner or another capable system applies that guidance to the project entity or relation—for example, a System, episteme, Method, Work occurrence, or direct relation. When source wording says *role*, apply E.10.ROLE before treating it as a local system-role kind, separate System-classification judgment, assignment occurrence, participation or functioning relation, ordinary non-use, or missing-governor case.

The **compact note, diagram, plan, trace, and publication** are epistemes or publication-side values that describe, constrain, or make those claims inspectable. Later method enactment or dated work can change or preserve a subject EntityOfConcern; improving a P2W note or completing its fields does not establish that subject change, work occurrence, evidence, acceptance, or result.

**When P2W helps.** Use P2W only when keeping the accepted distinction changes which relation you assert, what result you write, or whether you continue, split, stop, or return. If the relation and result are already settled and another P2W note would add nothing to the requested result, use the supported answer directly.

E.11.PUA can begin with one practical question and a selected pattern. Obtain what its `Solution` can supply and use it to answer that question. An answer sufficient for the entire request can finish without a `ProblemCard@Context`. When it supplies a premise for a wider decision or action, use it in that decision or action.

E.18.1 begins only when the wider work-facing continuation depends on preserving accepted problem-side material. PUA may support one pattern inspection inside a P2W flow, but it does not replace the accepted-problem carry-through.


#### E.18.1:1.1 - Use this when

- an accepted `ProblemCard@Context` names a working problem and the team needs a way to choose its next use of FPF toward method, planning, performed work, or result interpretation;
- an invariant, `U.Signature(profile=FormalSubstrate)`, `PrincipleFrame`, mechanism-position, method-position, `A.15.2 U.WorkPlan` or plan-item wording cue, performed-work, result-record, or source-currentness cue is present, but the FPF kind or relation to use next is still unsettled;
- a transformation-flow structure, mathematical path relation in a graph-shaped description, flow diagram, principle scheme, scenario, functional description, or source publication helps the team think, while the next FPF use still lacks an FPF kind or relation named by value;
- a result artifact, telemetry line, acceptance record, quality-evaluation record, done-state update, feedback pin, or integration claim needs to be unpacked before it can guide the next FPF use.

#### E.18.1:1.2 - What goes wrong if missed

The team jumps from a convincing problem-side formulation into downstream language without naming the FPF relation being used. The work then looks responsive to the accepted problem, but the next record is unclear, the result phrase becomes too broad, and the team has no basis for deciding which earlier uses to reopen when a measurement or source currentness changes.

#### E.18.1:1.3 - What this buys

Keep the accepted distinction in view. Identify the practical question it changes, reuse answers that still hold and obtain the missing contributions. Combine them for the conclusion or decision that needs them together. A gap limits the claims that depend on it. Revisit those claims when their grounds or conditions of use change.

Add the compact note only when a recipient or a later use needs to recover that path. The accepted problem-side distinction remains useful without becoming hidden permission to start work.

#### E.18.1:1.4 - Not this pattern when

- without an accepted problem-side record use `E.11.PUA` for a direct question. Use `C.22.2` or the appropriate problem-side method when the problem itself still needs formulation;
- the FPF kind under repair, relation, and record to write are already settled; use the applicable pattern directly;
- the requested output is a local project procedure, schedule, or work-management method; use the relevant work, planning, method, gate, or operational-management pattern;
- the requested record or claim is an evidence case, assurance case, gate record, decision record, architecture description, publication-use claim, or wording-use repair; recover the relation and apply the pattern whose Solution answers that evidence, assurance, gate, decision, description, publication-use, or wording question.

