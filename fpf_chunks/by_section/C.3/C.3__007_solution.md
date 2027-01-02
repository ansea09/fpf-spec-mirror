---
chunk_kind: "child"
pattern_id: "C.3"
pattern_title: "Kinds, Intent and Extent, and Typed Reasoning"
section_id: "C.3:5"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.3/C.3__007_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.3 — Kinds, Intent and Extent, and Typed Reasoning"
  - "C.3:5 — Solution"
line_start: 63166
line_end: 63189
dependencies:
  - "A.1"
  - "A.11"
  - "A.2.6"
  - "A.22"
  - "A.22.CGUS"
  - "A.6.0"
  - "A.7.1"
  - "A.8"
  - "B.3.5"
  - "C.2.1"
  - "C.29"
  - "C.3.1"
  - "C.3.2"
  - "C.3.3"
  - "C.3.5"
  - "C.3.A"
  - "E.24.UK"
  - "F.18"
  - "F.8"
  - "F.9"
keywords:
  - "KindSignature"
  - "SubkindOf preorder"
  - "admissibility"
  - "admitted U.Kind individual"
  - "distinct-kind KindBridge"
  - "membership distinction"
  - "optional extension"
  - "true/false/unknown judgment"
---

### C.3:5 - Solution

Use the lightest object that answers the current typed-reasoning question.

**What are we classifying or counting?** Establish what would count as the same candidate again. Can several records concern one individual, one design have many instances, or one observation cover several instances? A catalogue entry can denote one item, a design used for many items or a family of models. Apply the criterion to the intended unit. For a closed finite inventory of distinct admissible candidates, subtract the number of all actual nonmembers from the total to count members. Negative judgments alone can miss nonmembers among the unsettled cases ([C.3.2 §7](https://fpf.tools/C.3.2:7)). An exact total of nonmembers can settle the count even when their identities are unknown. Naming them requires grounds for their identities.

**Does the claim concern a kind or each of its members?** To resolve an unfamiliar claim, ask what the speaker or the form classifies. If it classifies the kind itself, apply the receiving criterion to that kind. If it classifies the members, look for the rule that covers them, or check all the relevant members when the question concerns a closed inventory. One member that fits can make the reading intelligible. A member of the narrower kind that fails the broader criterion can rule out inclusion within the claimed scope. The recipient’s question tells you which claim needs support. To establish what the speaker meant, consult the source’s rule, an example that distinguishes the readings, or the speaker. If the reading stays open, carry forward only the conclusions the supported readings share.

**Which distinction would let someone act?** If the request fixes a kind, apply its criterion. If you must choose a classification, take the information the recipient will have when acting. Before proposing a classification, group the cases the recipient cannot distinguish on that information. To test a proposal, find out who could issue the classification in time. Group the cases by what the classifier can tell in time. Which reports are valid throughout each group? Apply the reporting rule in force. If you can design the rule, try one valid report per group. Allow for every choice left to the classifier. Follow the possible reports through to the recipient, including silence if a report could arrive late. Regroup all cases by what the recipient can distinguish in time, even where different reports now look alike. What could still vary? For each possible case find the acceptable actions, including any grounds the recipient must provide. To guarantee an acceptable choice on this information alone, one action must work across the entire group. Otherwise every choice fails somewhere. If one works, the information suffices for that choice. Check that the recipient can find and carry it out in time and that the choices for the different groups can be provided together (C.43 §4.2).

If none works and the group is finite, remove cases one at a time whenever the rest still have no common action. Stop when no further removal is possible. An impossible case left alone calls for a change in what can be done or required. Otherwise any adequate classification must split this remaining group. For each case, take an action that works for all the others. Trace where that action fails in this case. Look for a difference there that could reach the recipient in time. If none can, identify what other information or action would help, or what change in the intended result would restore a choice. Check who could accept that change. Test any proposed distinction on the **original** group. Then follow the proposal through the whole exchange again. Could any other case give the recipient the same information? Check each resulting group for a common action. Distinguishing just one conflict may leave others. This comparison concerns the use of the distinction. It cannot establish that two kinds are identical. See F.19:4.3.1 for retaining the distinction in prose.

**Can I work from the old list?** Find the rule for deciding which items qualify when you need to use the list. Where possible, compare it with the rule used to compile the list. Could something qualify without appearing on the list? Look for a case outside the old criterion, an omission despite meeting it or a change since the list was made. If you can establish that every item qualifying at the time of use is on the list, you can restrict the search to it. Now ask whether every listed item still qualifies. If so, each of those entries is usable even if the list is incomplete. For one suitable candidate you may be able to stop at the first confirmed match. For all of them you still need coverage. With both directions established, the list gives exactly the membership needed. To count by rows also check for repetitions and grouped entries.

1. **Recover the kind.** Name the candidate domain, membership distinction and continuity rule (§1). A source change invites comparison. It cannot decide identity.
2. **Test inclusion (C.3.1).** Prove criterion entailment under an aligned interpretation or examine a deliberately closed finite domain exhaustively. Mutual inclusion can let you order equivalence groups without merging kinds.
3. **Use the right declaration (C.3.2).** For repeated use consider a `KindSignature`. Check candidate `ValueKind` and applicability first.
4. **Check the condition itself.** A quality, relation, construction, episteme, registration, certification, publication occurrence or legal status can decide membership. Apply its own pattern. Serving as evidence alone does not make it a condition.
5. **Separate applicability from the three membership judgements.** Outside applicability, report `not-applicable`. If applicability is unresolved, withhold classification. Within applicability report `true` for satisfaction, `false` for failure and `unknown` if unsettled. Missing facts elsewhere in a compound criterion leave an independently settled result intact. A guard can decline use without changing the result.
6. **Materialize an extension only for use.** A query, quantification, comparison or review may need the confirmed set (§4). Its rows create neither a collection nor a classification relation.
7. **Keep the subjects distinct.** Formality characterizes the declaration. Scope belongs to claims or capabilities. `U.Work` is a kind. Establish each dated `W : U.Work` independently of the plan, log, card, fields or carrier describing it.

Typed reasoning composes with F-G-R and USM in this order: recover kind compatibility; check claim-scope coverage; when the receiving use is candidate-bearing, check classification admissibility and, when admissible, the exact judgment; then apply support, assurance, freshness, and any justified bridge consequence required by the receiver.

