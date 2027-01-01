---
chunk_kind: "child"
pattern_id: "E.15"
pattern_title: "Pattern Change, Edition Continuity, and Impact Analysis"
section_id: "E.15:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/E.15/E.15__005_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "E.15 — Pattern Change, Edition Continuity, and Impact Analysis"
  - "E.15:4 — Solution"
line_start: 133156
line_end: 133255
dependencies:
  - "C.18"
  - "C.19"
  - "E.10"
  - "E.19"
  - "E.21"
  - "E.22"
  - "E.23"
  - "E.24.PUB"
  - "E.8"
  - "E.9"
  - "F.0.1"
  - "F.1"
  - "F.15"
  - "F.9"
keywords:
---

### E.15:4 - Solution

#### E.15:4.1 - Recover the actual change

1. **Name the change question and receiving use.** For design, identify the predecessor and the change the new edition must achieve. Work through material alternatives when their consequences differ. To determine an actual change or establish continuity, identify both exact editions or recoverable source values. Add a ClaimScope, ReferenceScheme, model-use structure, or other qualifier when the receiving use depends on it.
2. **When a candidate exists, read the changed passage in both wholes.** Inspect enough of each pattern to understand what the passage does in each edition.
3. **Describe what changes for the practitioner.** Ask separately whether the change alters recognition or entry, required inputs, the first or later action, applicability or stop conditions, returned result, grounds for the judgement, normative claims, ontology, dependent uses, or assurance needed for reliance.
4. **Classify only after that comparison.** Choose the smallest Delta-Class in §4.3 that matches the observed effect. The planned label, commit subject, or amount of changed text is evidence to inspect, not the answer.

Keep wording, examples, informative rationale, normative conditions, and public naming distinct; changing one does not silently change the others. Keep `ClaimScope` and `WorkScope` distinct when both are current.

If an exact predecessor value needed for this comparison is unavailable, return that bounded continuity gap. Do not reconstruct it from a later edition, a title, or a remembered summary.

#### E.15:4.2 - Find the affected reach

Start with the changed claim or instruction and ask who uses it to read, act, check, decide, derive another statement, or preserve a public name. Search results and Relations entries help discover candidates, but neither proves dependence.

For every plausible consumer, decide one of three things:

* **depends:** the repair affects what a reader can recognise, explain, choose, do or verify, the grounds or limits of that use, or the public reference needed to recover it,
* **mentions only:** the citation or description leaves all those uses intact,
* **unresolved:** the dependency cannot yet be decided from recoverable content.

A practitioner can still choose the same action after losing the reason for it or the ability to tell when to choose another. If the repair starts in an example, trace the disputed step to the rule it illustrates and to other uses of the same premise. For an impact assessment, identify which uses need what change. A known repair may await its authorized maintainer even though its need is settled. When the commission includes implementation, make or arrange the authorized repairs and verify their effects. Reuse an earlier result without rechecking it only when its conclusion and conditions remain unchanged and the changed premise lies outside its actual dependency. Reopen the smallest affected premise, consumer, example, check, or result; do not rerun an unrelated whole programme merely because an edition number changed.

An undeclared consumer can depend on the changed premise, and a declared dependency can be unused in the current question. Check actual and declared reach when the distinction matters. [Find the direct uses of the changed grounds](https://fpf.tools/A.10.1:4.4) within the [scope of the inquiry](https://fpf.tools/A.10.1:4.3). Change a shared premise everywhere it enters the same inference. If one reason survives removal of another, check what happens when the proposed changes take effect together.

#### E.15:4.3 - Classify the actual delta

| Class | Actual effect | Ordinary response |
| --- | --- | --- |
| **Δ-0 — editorial repair** | Spelling, punctuation, formatting, or wording changes while recognition, meaning, actions, conditions, results, checks, and dependent uses remain the same. | For a candidate, verify the affected wording or structure and that the reader can still make the same inference or move. If correction is commissioned, make and check the direct repair. |
| **Δ-1 — didactic re-expression** | Order, examples, or explanation changes while the same practitioner situation, action, grounds, normative conditions, result, and ontology remain recoverable. | Verify idea preservation and read the whole changed pattern for recognition, plain language, and action continuity. |
| **Δ-2 — normative clarification or refinement** | A previously intended rule becomes more explicit, bounded, or checkable, and semantic continuity is claimed, but affected instructions, checks, or consumers may need repair. | State the continuity claim, inspect the affected reach, and supply the equivalence or preservation evidence that the claim needs. Use a DRR when the refinement selects a material content decision. |
| **Δ-3 — semantic change** | Admissible inputs, actions, conditions, results, normative meaning, ontology, public identity, or dependency claims change. | Identify the semantic decision, affected dependencies and conclusions that rely on the changed premise. An impact assessment can return these consequences and the work they require. When implementing the change, repair that reach and recheck the dependent conclusions. |

These are impact classes, not mandatory version-number syntax. If a publication uses SemVer or another version policy, map the already justified compatibility decision into that policy. Do not infer the class from `major`, `minor`, or `patch`.

Refine, rephrase, split, merge, generalize, constrain, rename, add, and retire remain useful edit descriptions. None has a fixed Delta-Class without its actual effect. A split that preserves every use may be Δ-1; a one-word change that reverses an obligation is Δ-3.

#### E.15:4.4 - Choose the least costly adequate route

**Direct bounded repair.** Use the understood correction when no live trade-off could change the choice. Within the commission check its dependent uses. For a claim about actual users, establish what happened to them. An explicit commission to compare alternatives or supply a repeatable search still stands.

**Alternative comparison.** Compare the serious alternatives when the choice is open, including a current SoTA contribution that could change it. State what the alternatives differ on and which intended use decides among non-dominated candidates. If the available designs leave a use unsupported, try changing the feature that prevents it and test the result (C.40 §4.1). Use C.17 to judge novelty or diversity against the relevant basis. Use C.18 if you need to establish which alternatives were produced or retained. Use C.19 if you still have to decide which lines of work to pursue. E.22 and E.21 frame and evaluate pattern qualities.

Keep hard constraints separate from quality comparisons. A failed identity rule, broken reference, missing required result, or unreadable first action is a defect to repair, not a low score to trade away. Compare readability, precision, assurance cost, breadth, or other qualities on their applicable scales. If the commission delegates selection, choose on the stated intended use and protected trade-offs. A commission to compare can end by reporting the alternatives those grounds leave open and what turns on the choice. Keep heterogeneous values on their declared scales.

**Return a decision gap.** If the repair depends on an unresolved ontology, authority, source choice, or architecture decision, return that exact gap to its pattern or decision record. More variants do not compensate for a missing governing distinction.

#### E.15:4.5 - Preserve the predecessor by independent probes

For a material rewrite, derive a predecessor-use inventory from the predecessor before relying on the author's preservation map. Include each distinct working situation, first move, input, condition, warrant, result, prohibition, example function, consequence, source-derived contribution, and consumer-facing promise that the predecessor carried. For a method, try it from the material the reader would have before seeing the answer. Which inputs and operations did the reader have to find or devise? Follow how the text helped them obtain each one, including any move supplied only in a diagram or example. When the aim is to recover a way of working, also start from the question that led to the pattern. What could participants in the original practice ask, invent and justify? On what information and authority? Compare that with the argument available in each edition, especially across a change of mathematical model, language or way of reasoning (C.47 §4). Both editions can leave the same need unanswered.

Then test each probe against the candidate:

* **preserved:** the same practical or semantic function remains;
* **changed intentionally:** the successor decision names the new function and why;
* **moved:** an exact current locus still supplies it without making discovery worse;
* **retired:** an explicit decision removes it and states the affected use;
* **lost or unresolved:** repair it or return it before claiming continuity.

For text copied unchanged, identity can establish preservation of wording. To establish preservation of a working function, compare the reader's question, referents, conditions and available support before and after the move. A passage that still names the same operation can lead its new recipient to do a different job. For a deletion, compression, move or rewrite, follow each affected predecessor function to its destination. For any preparation covered by the continuity claim, show how someone who could obtain the result before can still obtain it on the required grounds. If a route disappears, check for another that works with that preparation. When the reader is promised a later choice, check that the alternatives remain open together until that choice. Try the entire continuation using only what readers will still have or can still recover in time after any permitted loss of information. To establish loss, find a supported starting point where all adequate routes fail. Check separately for newly allowed errors and for a usable way to begin under the conditions the new edition promises.

The independent inventory need not become a permanent row-by-row file when the receiving workflow needs only the verified candidate and aggregate result, but the inspection must be complete.

#### E.15:4.6 - Check the candidate proportionately

When advice or its premises change, recover the grounds at the practitioner’s point of choice. If they fall short, vary a condition the advice leaves open. Follow the effect on the recommendation and its uses. Select checks for the actual change and intended conclusion. A small Δ-0 repair may need one focused check. A Δ-2 or Δ-3 change may require semantic, ontological, consumer, source, preservation, or independent quality checks. Reuse a current check result when candidate, question, conclusion, and conditions are unchanged.

After a material ontological or formal repair, read the **whole changed pattern** for what an intended practitioner can recover from the publication and its stated prerequisites. In this expert reading, derive the affected steps as in §4.5. Mark anything supplied from the author’s private knowledge. Where actual reader performance matters, use F.19 to assess existing evidence and obtain a further reading if a consequential question about performance still calls for it or a separate commission requires it.

Check whether readers can recover the situation, choice, grounds, limits and result from the publication and its stated prerequisites. Keep a term, formula or qualification when it helps them follow the reasoning or distinguish where it applies, even if they would take the same first step. Remove wording that adds nothing to that understanding or use.

Author-side use of E.10, E.19, or E.21 questions is development evidence. It does not become the independent review, complete quality result, admission, or landing conclusion that a later use may require.

#### E.15:4.7 - Keep one useful change account

Use the receiving workflow's existing record. A compact change account normally needs only:

| Question | Minimum useful answer |
| --- | --- |
| What changed? | Exact predecessor and candidate, changed loci, and the effect described in ordinary language. |
| How material is it? | Delta-Class with the reason from §4.3, not the desired label. |
| What may be affected? | Dependent loci and unresolved reach; mention-only citations need no repair recital. |
| What was preserved? | Material predecessor functions and any intentional change, move, or retirement. |
| Why this repair? | Direct repair reason, or alternatives and intended-use trade-off when there was a choice. |
| What was checked? | The focused or whole-pattern results required for the claimed conclusion. |
| What reopens? | Only a source, premise, consumer, or condition whose change could invalidate the result. |

These answers may live in a DRR, review package, campaign result, source-use account, or landing preservation result as that workflow requires. Cite an existing E.21 or E.22 evaluation, F.15 result, source-use record, or decision instead of copying it. Do not mint a dedicated authoring trace, publish a work log with the pattern, or treat a file or publication occurrence as proof that the change was performed well.

#### E.15:4.8 - Edition continuity and stop rule

Keep accepted historical editions immutable and recoverable. A successor does not rewrite what an earlier edition meant. A source-edition change reopens only claims and actions that relied on the changed source value; reassess those uses even if the conclusion can stand. Reuse unaffected premises.

An impact assessment can finish with its conclusions about affected uses, required repairs, unresolved dependencies and material predecessor functions. When implementation is commissioned, finish when the candidate answers the change question, the repairs within scope have been made or their unresolved conditions reported, and the checks support the claimed Delta-Class and continuity. Identify any established change still awaiting the responsible maintainer. Publication, acceptance, registration and landing require their own grounds.

For continued use, ask what could go wrong if a premise changed while the text stayed the same. Look for grounds to expect a change, such as a planned revision or a history of changes at the source. Trace the first affected use back to where someone could notice the change in time (B.3.4 §4.1). Would the revised arrangement hide that signal (B.4 §4.4)? Schedule a living refresh only for a high-value claim likely to change and only when someone will use the signal. Name the trigger and affected claim. Retain any review interval required by an applicable publication or maintenance obligation.

