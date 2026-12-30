---
chunk_kind: "child"
pattern_id: "E.12"
pattern_title: "Didactic Primacy & Cognitive Ergonomics"
section_id: "E.12:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/E.12/E.12__005_solution.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "E.12 — Didactic Primacy & Cognitive Ergonomics"
  - "E.12:4 — Solution"
line_start: 130264
line_end: 130331
dependencies:
  - "C.11.DUA"
  - "E.13"
  - "E.2"
  - "E.9"
  - "F.19"
keywords:
  - "HF-Loop"
  - "Rationale Mandate"
  - "cognitive load"
  - "didactic"
  - "ergonomics"
  - "usability"
---

### E.12:4 - **Solution**

FPF makes **Didactic Primacy (Pillar P-2)** an architectural principle. The Rationale Mandate connects formal assurance to its cognitive benefit; the Human-Factor Loop investigates a concrete obstruction or doubtful demand.

#### E.12:4.1 - The Principle of Didactic Primacy

The primary purpose of the FPF is to enhance the cognitive capabilities (qualified holder ability under A.2.2) of a reasoning system, team, organization, or other acting holon in service of its objectives.

**What should become easier?** Consulting a rule, learning to choose it and using it later without help can call for different explanations. Compare the assistance each requires (§4.3). Any architectural decision that increases formal rigour at the cost of clarity or usability must explicitly justify the gain in reasoning that warrants this cost. A checked bound can let an experienced engineer rule out an infeasible operating mode today. That decision with the proof available can be the entire benefit of the work. To claim that the engineer has acquired a lasting ability, compare relevant performances over time with the aids available on the intended job.

#### E.12:4.2 - Mechanism 1: The Rationale Mandate

Every key assurance episteme or publication, such as an assurance case or proof publication, **MUST** contain a human-readable **`rationale`** component. Use B.3:4.2 to develop and inspect the assurance case's argument for the stated use; the rationale explains its practical and cognitive benefit.

*   **Nature:** The `rationale` is a narrative explanation of the cognitive benefit.
*   **Content:** It **MUST** answer: *"How does this level of formal assurance help the agent understand the problem better or make a more reliable decision?"*
*   **Purpose:** The author explains what the formal assurance helps the user understand or decide. An empty or perfunctory rationale indicates that the assurance work may be an exercise in formalism for its own sake.

Name the question or decision the assurance helps with. Trace the argument back to assumptions the user can check or state as conditions for this job. Set aside the support whose value is in question. What can the user still justify by other means? Show what becomes possible or more reliable with this support, even when the eventual choice stays the same. To claim that the work now takes less effort, compare the work required at comparable correctness, including preparation or help that the job calls for.

> **The "So What?" Test for Managers**
>
> When your team presents a complex, formally checked episteme or publication, ask them to explain its benefit in the `rationale`. For example, how does the formal work help you ship a better product, make a better investment, or avoid a critical risk? If the answer is not clear in the `rationale`, the formal work's claimed practical benefit remains unexplained.
>
> Use this question to keep the team's formal work focused on the value it is meant to create. Any assurance-level claim needs its own applicable `B.3.3` profile and result.

#### E.12:4.3 - Mechanism 2: The Human-Factor Loop (HF-Loop)

Use this inquiry when the working result gives reason to examine what a passage or workflow asks of its intended reader. Difficulty can be visible as delay, an unsuccessful attempt, excessive work or a fluent answer to a different question. A workload report or a smooth performance can justify looking closer. Establish what the reader was actually doing before attributing a cause.

1. **Recover the working question.** Read the recipient's commission beside the task they actually received. Identify who had to decide or explain what, which objects and conditions mattered, and which choices the instructions or ordinary help already supplied. Follow the difference to its consequence for the intended work. If the author used a model, work back from a claim or choice the reader must justify. What distinction in the work could change it or its grounds? Follow that feature through the modelling assumptions and the author’s explanation. Check related features together where the conclusion depends on their combination. Read that explanation back, using only what readers can identify, measure or do in their own situation. Compare each step with the intended method. Where the original derivation is unknown, distinguish a possible interpretation from what the source establishes.

   Preserve the relevant assurance and control conditions. If the suspected demand cannot change a worthwhile result, C.11.DUA can justify stopping the inquiry at that limit.
2. **Inspect the initial attempt before explaining.** Retain what the reader understood and did with the published passage, task inputs and ordinary permitted support. Include a successful answer to a different task when it helps locate the change of question.

   Distinguish an implicit condition, a missing stated prerequisite and an unavoidable subject question.

   Choose the inquirer for this question; profession, competence, assignment and amendment authority remain distinct.
3. **Compare an alternative for the original use.** Look for an operation the reader already uses on this material. What does it let the reader establish or change? Try to reach the required inference through that operation (EXD.3 §4.1.1). If a new operation is necessary, show how to perform it and when to use it. Make a hidden condition explicit, remove an unnecessary demand or restore a choice the reader was commissioned to make. What could the recipient conclude or do on the earlier grounds? Which of those choices can the new grounds rule out, and which new choices do they justify? Distinguish a change to the wording or help from a change to the work assigned.

   Keep the commissioned task, ordinary prerequisites and assurance requirements constant when comparing expressions. If the previous assignment asked for a different result, record that difference and judge the repaired assignment against the original commission. Use F.19 on the connected passage. When considering a shorter entry to a pattern or Reference, compare what the same kind of reader can find, justify and adapt by each route. Include the effort of retrieving a missing explanation. For independent use after instruction, observe a later attempt with the aids the work permits. Leave the choice of method open when selecting it is part of the claim.

   Evaluate the attainable inquiry's burden under C.11.DUA.
4. **Qualify the evidence.** An expert walkthrough judges recovery from the public text; it is not an observed reader response.

   Preserve the first attempt and the support available to the reader at the time. Unaided recognition requires an unaided first attempt. In a practice with ordinary help, observe what the reader can do with that help. A repeat after the reviewer's explanation shows performance under the changed conditions.

   Psychometric or causal conclusions require their own selected domain methods and data.
5. **Stop with the supported result.** Return a justified wording/content repair, no change, or the exact evidence limit and any worthwhile next question.

   The inquiry proposes; the applicable content/amendment authority decides. Use E.9 for a substantive FPF decision and its lighter wording route for ordinary editorial repair. Neither a role title nor a DRR implements or authorizes an amendment by itself.

#### E.12:4.4 - A result-reuse passage examined at equal conditions

Here the commission is to answer the same question from the available grounds. E.11.PUR §4.2.1 asks whether the earlier result still answers it, using the direct result pattern to compare its EntityOfConcern/edition, question/use, source/dependency conditions and qualification/currentness boundary.

E.11.PUR says “Where they still match, cite and use that contribution.” It preserves the required A.10 reliance and G.11 currentness checks, and reopens the affected question when a condition changes.

Compare that wording with “Where its subject and edition, question and use, source and dependency conditions, qualification and currentness still match, cite and use that contribution.” Keep the same preceding list and subsequent rules. Both instructions require reuse on the stated condition. Replacing *where* with *only where* would instead specify a prerequisite and leave open what to do when it holds.

An expert can recover all four comparison duties from the preceding list. A separately commissioned independent performance would still be due even if the earlier answer sufficed for this question. No reader observation or workload measurement is asserted by this example.

If an actual initial attempt instead misses the reuse condition, retain that response and examine whether the explicit alternative repairs that miss.

If the reader lacks an expressly required subject prerequisite, or the difficult step is deciding whether the source remains applicable, making the sentence shorter does not justify deleting that condition.

A second attempt after explaining the list can support only a qualified assisted-reading result. Stop at the demonstrated repair, no-change result or exact limit of that comparison.

