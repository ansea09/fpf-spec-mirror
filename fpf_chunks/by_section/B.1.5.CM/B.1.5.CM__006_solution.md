---
chunk_kind: "child"
pattern_id: "B.1.5.CM"
pattern_title: "Construct and Qualify a Composite Method"
section_id: "B.1.5.CM:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/B.1.5.CM/B.1.5.CM__006_solution.md"
commit_sha: "e63a5140c4c2a88a604bbf739677adb742bd0ecc"
heading_path:
  - "B.1.5.CM — Construct and Qualify a Composite Method"
  - "B.1.5.CM:4 — Solution"
line_start: 48627
line_end: 48672
dependencies:
  - "A.3.1"
  - "B.1.5"
  - "B.1.5.EW"
  - "B.1.5.RS"
  - "C.32.MWA.PP"
keywords:
---

### B.1.5.CM:4 - Solution

**From the use to the parts and back.** Find what the recipient must be able to do. Work back to what that action needs. Find which available operations can supply it. Join them where their results are used. Follow the effects forward, including what one operation makes harder for another. Return the first unmet condition to the choice that can still change it. State what the combination achieves and what it requires. Use an existing arrangement directly where it already answers the question.

#### B.1.5.CM:4.1 - Pattern-Use Unfolding

1. **Name the receiving use.** State the result or preserved condition, situation family, intended users or performers, and any decision the result must inform. Identify the configuration or edition and time window when they change the claim or its use.
2. **Find contributions.** Start with an action that would complete the job or maintain the required condition. What must already be true for it to work? What must remain true while it runs? Separate what the caller can supply from what the Method must obtain or check (B.1.5 §4.1). For each unmet condition, look for operations whose effects would establish it. Work back through their requirements towards the means at hand. If each proposed start requires another missing result, find an outside supply or a different start (B.1.1 §4.4). Keep alternative ways of supplying one contribution separate from contributions needed together.

   **Build the connection.** Take the result one operation can actually supply. Where, when and by whom can it be used? Compare this with what the next operation needs. If the result falls short, can you move its use, preserve it until then or do the dependent work where it is available? If no operation fits, follow an attempted solution to the last effect it still produced. Could that effect supply what a different attempt lacked (C.39.INV §§4.1–4.4)? For simultaneous contributions, intersect the intervals in which each condition can hold, then check whether the required overlap is attainable with the shared means (B.1.4 §2.1, B.1.6).
3. **Preserve participant statuses.** Identify each Method under `A.3.1` where supported. Keep candidate accounts and other subjects at their existing statuses.
4. **Check how the parts work together.** State which relations the design needs and which already hold. Include composition, order or overlap, use of results, allocation, access to support, authority and correspondence to descriptions where relevant. Establish each relation on its own grounds.

   Follow a proposed use forward. What could each operation consume, delay or undo that another needs? If an effect expires or is destroyed before use, try changing the order. If both orders fail, locate the inputs and outputs that force the interference between production and use. Try separating the interfering effect from the work needed there (C.39.INV §4.4).

   **When can the participants choose a branch?** If they must start before the deciding information arrives, work back from each possible finding to preparations that still allow a satisfactory finish. Keep a common preparation or one the participants can select with their earlier information (C.43 §4.3). Include the time and authority needed to reverse provisional work. When a forecast exposes a conflict, return it while the participants can still change their commitments. Carry the consequences of any earlier commitments into the revision. See the choice before integration in §5.

   To support the whole design, show why its rule covers the admitted variation in inputs, choices and responses. Trace each possible outcome to the condition it secures, the permitted recovery or a declared stop. A stop can satisfy a duty to withhold a decision while leaving a delivery promise unfulfilled. Identify the entry conditions, interfaces, bounds, variations and reidentification rule the caller can rely on.
5. **Test the positive branch.** Record an obtaining composition only when the whole and parts are identified as Methods and the required `B.1.5` relations are shown to obtain within the bounded claim.
6. **Return a prospective account where needed.** Show how the chosen contributions fit and which variations still serve the caller. Retain the conditions and open questions in §4.2 that affect that use.
7. **Settle the question.** A supported fragment can settle a question about one relation. For a failed combination, trace a violated condition back to the decisions that forced it. Restore freedom over one of them. Does the conflict still follow from the others alone? If so, leave that decision open and continue with the smaller set. Any repair under the same requirements must change at least one of the choices that together still force the conflict. Try such a change and rebuild the affected connections. To rule out the task, establish an obstruction common to all permitted constructions or exclude every alternative. Otherwise report what works and where the question remains open.
8. **Decide what a trial would settle.** If the design depends on a disputed assumption, find where competing accounts first predict observably different results. For an optional trial, would the observation contribute enough to the finding or decision in time to justify the burden (C.11.DUA §4.2)? Perform commissioned work under its agreed conditions or identify the obstacle and who can resolve it. Identify entry, acceptance, failure, authority and immediate stops. Count trials by the event that starts one. Retain each reason for failure even if a later recovery saves the job. Which observations across trials count towards revising the design, and who may decide? Prepare a WorkPlan where coordination needs one. Section 5 follows an entry decision through recovery to the decision about the series.

**Which tests need doing again?** Separate the observed answer, the answer required and the decision. Who builds the test, who runs it, who uses the comparison (B.1.5.EW §4.3)? Can the successor still do each of these or obtain the contribution in time? A change to a requirement can call for a new comparison with the old observation (A.6.0 §4.10.1). When the procedure changes too, what could have changed the observation itself?

For a deterministic calculation, hold the starting input and the rule for calling parts fixed. Mark every part used, including those that chose what to consult next. Compare the versions of the marked parts, their initial state and every external input or reply. Include the outcome of a search that established an absence. A missing record of the search can leave that outcome open. If these agree and the account covers everything that could influence that execution, the old answer follows. At the first supposed difference the same preceding answers would have led to the same next operation with the same inputs, hence the same answer.

**What can we still use if something differs?** Find the first operation whose inputs, state or rule could now differ. Work forward from there. What could it now return and which operation would that call next? A different search can reach parts never used before. Where the new work rejoins the old, establish agreement on everything that could still affect the answer before reusing the rest of the calculation (§5.2).

**Return to the design.** If the only change is to what counts as a pass and it could not affect how the test ran, compare the recorded response with the new requirement. If the record leaves that comparison open, look for further evidence about the same run or derive the verdict from what is known. A new trial can settle a question about the earlier run only if the two are linked in a way that warrants the inference. A required new run remains due even if predictable. A changed search can call for a trial outside the record (C.40 §4.8.1). To design a combination that preserves the grounds for predicting several results at once, use [C.40 §4.11.2](https://fpf.tools/C.40:4.11.2).

#### B.1.5.CM:4.2 - Record the Result

| Result position | Required content |
| --- | --- |
| use and whole semantics | Intended result or preserved condition and receiving use; the whole semantics needed for the returned claim, including operations or invariant, applicability, participants and any relevant variation, bounds or reidentification conditions. A prospective or partial result keeps missing identity or relation grounds explicit. |
| participant account | Each subject, kind or status, identity basis or open condition, and proposed contribution. |
| relation sets | Each load-bearing relation, its participants, truth status, grounds and any guard required for its receiving use. |
| branch verdict | Obtaining composition result, prospective candidate account, or partial result with decisive reason. |
| prospective content | The guards, adapters, alternatives, recovery, stops, burdens, variation points and unresolved conditions that change the intended contribution or receiving use. |
| continuation, when selected | Later Work and observations, any required authority, acceptance/failure and reconsideration condition; a realization/test WorkPlan where its coordination needs one. |

#### B.1.5.CM:4.3 - What Changes in Practice

A designer can now locate a condition the constituent Methods each meet in isolation but lose together. When a provisional start would save time, the designer can determine what must remain reversible and by when. A successor can locate the first check for which the earlier evidence no longer suffices and arrange it before losing access to the means of testing.

