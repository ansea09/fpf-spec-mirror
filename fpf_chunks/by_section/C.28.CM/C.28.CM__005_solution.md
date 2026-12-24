---
chunk_kind: "child"
pattern_id: "C.28.CM"
pattern_title: "Construct and Challenge a Causal Model"
section_id: "C.28.CM:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.28.CM/C.28.CM__005_solution.md"
commit_sha: "891e266e252832781c8ffc078cddff0eb0a77958"
heading_path:
  - "C.28.CM — Construct and Challenge a Causal Model"
  - "C.28.CM:4 — Solution"
line_start: 73081
line_end: 73206
dependencies:
  - "A.15.9"
  - "B.5.2"
  - "B.5.FM"
  - "C.11.DUA"
  - "C.16"
  - "C.27"
  - "C.28"
  - "C.28.MR"
  - "C.29"
keywords:
---

### C.28.CM:4 - Solution

Construct the account around the question, then challenge the relations on which its useful consequence depends. The following moves can return to one another. A discovered measurement error may change the outcome definition; a missing mechanism may change the question.

#### C.28.CM:4.1 - Fix the contrast and the time that matter

State what needs explaining or changing. Name the outcome and the cases it concerns, the relevant time, and any proposed action or comparison. “Why did this queue start?”, “Why does it remain?” and “What will shorten it now?” can require different mechanisms.

Distinguish an observed comparison from an intervention query. Observing X=x supplies information about the mechanisms already operating. Imposing X=x replaces a mechanism. For a question about a past case under another action, use factual observations to constrain the underlying conditions of that case. In the alternative, recompute the quantities that depend on the changed action. An outcome observed in the factual case is evidence about that case and may take a different value under the alternative. C.28.MR develops the calculation and C.28 determines what supports its use.

Choose a contrast that can answer the recipient's question. Two accounts can justify the same immediate protection while explaining the onset or persistence of the trouble differently. The common action can settle today's protection. For a request to explain the trouble, derive what the accounts establish in common and which disputed mechanism still matters. Use C.11.DUA when deciding whether obtaining further evidence warrants its cost.

#### C.28.CM:4.2 - Turn the story into variables with subject meaning

Choose quantities or distinctions that can vary across the relevant cases or times. Give each a meaning, possible values and observation time. A particular late delivery is a case; its lateness is a value of a selected variable. Whether a variable is binary, ordinal or continuous depends on the question and measurement.

Separate the subject quantity from its registration when that difference matters. For example, distinguish an identifier present in the submitted report, a log entry reporting its absence, and inclusion of that report in an incident sample. Recover how the observation is produced through C.16 when needed. A copied ticket is another report of the same event, not another occurrence of it.

When the question concerns a whole, work back from its outcome to the activities, handoffs or physical interactions through which it is produced. Select the constituents whose differences could change the explanation or the consequence being asked about. For example, a publisher adds one reviewer qualified for initial review and final approval. Assigning that reviewer to the first review or to final approval counts as the same staffing increase. If final approval is the only queue limiting completion, the two assignments can yield different publication dates. Keep the assignment and the handoff in the model when the difference matters. If all allowed assignments meet the requested deadline under supported bounds, the coarser description can settle that threshold. A request to explain why a particular issue waited can still require the stage and the history of its handoff.

#### C.28.CM:4.3 - Propose mechanisms and serious alternatives

For each consequential relation, explain how changing a proposed cause could change its effect under the relevant conditions. Use the process arrangement, physical law, subject theory, observations or qualified source that supports that proposal. Mark a conjecture as such. A chronological sequence can suggest a mechanism while leaving common causes unresolved.

Construct another account when it remains materially plausible: for example, another cause, a common influence, a recording difference, or a model in which the proposed direct influence is absent. Causes may coexist. An account of overload need not remove an effect of missing information. Keep the outcome and horizon comparable, and specify the same intervention in each model when that is the question.

A directed arrow X → Y represents a proposed direct causal influence in the chosen model. “Direct” is relative to the variables retained. Explain a consequential omitted influence as carefully as an included one: excluding it may be what makes the answer follow.

For an equation-based model, write the relevant mechanisms in a form such as Y=f(X,U), where U represents inputs left outside that mechanism. Specify shared inputs or their dependence when needed. A graph supplies qualitative restrictions; it does not supply an omitted functional form, effect size or disturbance law. Ask for these only when the receiving calculation needs them.

#### C.28.CM:4.4 - Inspect the whole relevant structure

For a **directed acyclic graph (DAG)**, trace paths between distinct endpoints, allowing travel either way along an edge and no repeated nodes. Include common causes, intermediate mechanisms, measurement and selection. A common cause can coexist with a causal path. Two arrowheads meeting at an internal node make it a collider on that path. Its role may differ on another path.

Given a conditioning set W disjoint from the endpoints, a path is open if every internal noncollider is outside W and every collider is in W or has a descendant in W. With no open path the endpoints are d-separated. Under the graph's Markov property this implies conditional independence. An open path permits dependence. Inferring structure from independences needs adequate data and further assumptions, often faithfulness (no extra independences).

**Check the graph without listing paths.** To check which dependencies the graph permits in a selected sample, include selection in W. Analysing only reports conditions on reporting even if no such column enters the regression. Mark W and all its ancestors by following parent links. Start at each source as if arriving from a child. For each visit remember the node and the direction of arrival. Expand each such pair only once.

| Arrive from | Send the search to |
| --- | --- |
| A child | Outside W, to all parents and children. In W, stop this visit. |
| A parent | To children if outside W. Also to parents whenever marked, including in W. |

Only turning from one incoming arrow to another needs the collider mark. All other passages require staying outside W. Reaching any target establishes an open connection. Exhausting the search without reaching one gives d-separation. With parent and child lists, marking and both visits together take work linear in nodes plus edges.

For example, take the following DAG with no other edges:

~~~text
Z → X → M → Y
Z → Y
X → S ← Y
S → D
~~~

Condition on Z to block X ← Z → Y while retaining X → M → Y. Add M and both routes close. On X → S ← Y the visit from X cannot turn to Y until S is marked. Selecting on S or on its child D marks S and opens the third route.

For a total effect, one sufficient back-door test uses a measured adjustment set excluding descendants of X in the original causal DAG. With that set as W run the separation search after removing arrows **out of X**, to test paths entering X. Separation there permits adjustment under the causal premises with suitable data and overlap. Establish separately whether the sample supports those comparisons and how to recover the target population. Selection on a descendant such as S above can distort them. A failed test leaves other identification methods open (C.28).

For feedback, separate times where justified. An outcome today can affect tomorrow's workload. Check initial conditions and omitted influences. Simultaneous feedback at equilibrium requires an appropriate cyclic model, solution conditions and separation rule.

#### C.28.CM:4.5 - Derive a consequence that can distinguish the accounts

Work the same question through each retained model. Start with a direction, a possible or impossible outcome, a conditional independence, or an observation that one account can explain only by adding another premise. Show which relation makes the consequence follow.

Keep three operations distinct. Conditioning restricts attention using an observed value. Intervention replaces the specified mechanism. Omitting a variable from a report or marginalizing it out leaves its possible influence in the subject model. Treating all three as “fix the variable” can reverse the conclusion.

When the mechanisms are specified, C.28.MR derives an intervention consequence while retaining the relevant other mechanisms and underlying inputs. Use C.29 when expressing or computing the model requires further mathematical construction. If the needed function or input law is missing, return that gap along with any qualitative result that survives.

Two graphs may entail the same observed independences. Two mechanisms may produce the same measurements in the available range. Retain both when the present material does not distinguish them. A causal-discovery procedure can contribute within its declared model class and assumptions; its returned graph does not remove those conditions.

#### C.28.CM:4.6 - Challenge the consequence with available evidence

Compare the consequence with a relevant observation, contrasting case, or argument about the modeled process. Different predictions can suggest a test. To offer it as feasible here, establish who can authorize and perform the intervention, who can observe the response, and whether the necessary access, equipment and time are available. A suitable earlier observation can settle the comparison. A newly commissioned test requires its own result. First check that the observation concerns the modeled variable, cases and time. A contradiction can arise from the mechanism, measurement, implementation of a proposed action, or a changed operating condition.

Distinguish a contradicted implication, an untested implication and compatibility with the inspected material. A graph with no relevant testable implication cannot acquire support merely from an absence of contradiction. Conversely, failure to reject an implied independence does not establish the graph. Deterministic constraints, measurement error, missing cases and sampling uncertainty can all change the interpretation.

Revise only as far as the finding warrants. Preserve a valid observation when its causal interpretation fails. Restore a rival when its rejected premise changes. If an additional study could change the answer, C.28:4.8 helps specify the evidence question and C.11.DUA helps choose whether to obtain it. A useful model may end with an unresolved distinction.

##### C.28.CM:4.6.1 - What can the response still tell us about the past?

*What do I want to change? What do I want to learn about the way things were? If I make that change, what could I still find out?*

**Try the change in the model first.** Consider two accounts that give different answers about the past. In each, work out what the intervention changes, what persists and what the investigator could observe during and after it. Include the evidence the investigator will still have from before it. Could both accounts leave the investigator with exactly this evidence? If so, it cannot decide between those answers with certainty. A result possible in both accounts can still favour one if there are grounds for comparing its likelihood.

Start with a change to one fact about the past. What else would that change? Include records that will arrive later. If a total would give the change away, try varying the contributions together while keeping that total fixed. Check whether each account is possible under the mechanisms and evidence. To establish a definite answer, check that it holds across the whole range of accounts that fit. First establish that at least one does.

**Can a later investigation recover the difference?** If both accounts predict the reading you obtain, that reading alone cannot settle the question. Look for a surviving difference that another observation could reveal. This can be outside the changed system. Someone may have kept a specimen, a record or an independent observation. Check what it establishes about this occasion and who can still get it.

**When can we show that waiting would lose the answer?** Check what each later investigation can reach. Suppose the two histories leave identical records and everything you can still examine in the same state. What tests can you perform? What can each test show, and in what state can it leave the system? Suppose you can establish from the mechanisms that the available tests depend only on the current state. Suppose also that this state and the test determine which readings are possible and, for each reading, which states can follow.

Now choose a test. You can perform it in either history and obtain the same reading with the same resulting state. After that result you face the same problem again. Even choosing each test in light of all the earlier answers cannot guarantee a distinction. This argument needs a reason why the two histories can stay indistinguishable through **any available test**. Identical readings from a single test do not by themselves establish this.

**Go back to the last choice before the loss.** Which observation could you make then? Could you change the order of the work so that the response itself reveals the difference? Try each possible report, including an inconclusive one if that can happen. At each choice, check that one course still works for all the cases the person choosing cannot yet distinguish ([C.27.RTA:4.4](https://fpf.tools/C.27.RTA:4.4)). If you have to explain a past event as well as restore a function, follow both questions through to the end. Identifying an earlier state still leaves you to establish how it contributed to the event (§4.7).

##### C.28.CM:4.6.2 - What if asking changes the answer?

*Which decision would be made in ordinary work? What does asking for a decision change? What does the advice add after that? Which of these procedures will we use?*

**Put the question into the model.** Work back to the first point where the alternatives could differ. Knowing that a proposal will be inspected can change how it is prepared. The request can give a clue, require a commitment or delay action. Trace those changes through the action, its outcome and which cases you get to see. Would moving the question help? A later report can reflect what the recipient has learned from the advice. Sorting cases by that report can put different kinds of cases in the groups you intend to compare.

If you need the ordinary proposal, look for evidence produced in ordinary work. How did it come to be recorded? Was the choice still open? What else could have produced the entry? Can the agent who must act on the proposal obtain it in time? An investigator might discover the proposal afterwards. Asking may give you a new proposal instead. You can design a rule for using **that** answer without treating it as the earlier choice (C.28:4.10).

**Which comparison answers the question?** Compare giving advice with the relevant alternative. If you ask first in both, you learn what the advice adds *after asking*, provided the comparison supports a causal inference. To find out what the same advice would add in ordinary work, look for a comparison without the question. Where permitted, one design randomly assigns both asking and giving advice independently before either can affect the work. Use comparable starts, distinguish assignment from receipt and follow the assigned cases, including refusals. Allow for effects on other cases. Repeating the work with the same participant after a hint may leave no unprompted attempt.

**Can the conclusion travel?** Where a difference of means answers the question, take one population, outcome and horizon. Let A and B be the means under the two alternatives without asking. Let A′ and B′ be their counterparts with the same prior question. These are the means the procedures would produce, not necessarily the averages among those who chose them. Establish each contrast you use from the design, the mechanisms and the observations (C.28 §§4.4–4.6). Evidence can bound a difference directly even when you cannot estimate the two means separately. Subtracting the two gains gives

`(A′ − B′) − (A − B) = (A′ − A) − (B′ − B)`.

Asking can shift both results substantially and leave the gain unchanged. What matters here is **how differently asking affects the two alternatives**. A small average effect of asking across them can hide opposite shifts. Which responses to the question could differ between the courses? Follow them to the outcome. A shift common to both cancels on this scale. Bound what remains from the supported range of each differing consequence and their possible combinations. Include estimation uncertainty. If no defensible limits follow, leave the transfer open. Finding little change when the question is moved earlier gives a comparison of timings. Both can differ from never asking. Failure to detect a difference does not establish equality.

**How far could the question reach?** In each alternative trace every way the question could affect the outcome, including anticipation and effects through others. Whose results are beyond its reach? Use the work arrangements and available records to justify upper bounds p and q on the respective shares of the target population it could affect. Use the same population weights as for the means. Count uncertain cases as reachable. A list of respondents can miss effects on others.

Suppose all outcomes lie in a common interval of width W. In the first alternative, asking can shift any one outcome by at most W. At least a fraction 1 − p cannot shift at all. The mean therefore moves by at most pW in either direction. Likewise the other mean moves by at most qW. Even if the two shifts go opposite ways, the gain can change by at most `(p + q)W`. Compare that allowance with the margin that matters to the decision. A wide bound can leave room for a better one.

If the gain after asking lies between L and U and the unequal shift on the right lies between d and e, the gain without asking lies between L − e and U − d. To get the lower limit, subtract the largest plausible extra shift from the smallest plausible measured gain. Reverse the choices for the upper limit. Use bounds that hold together. Shared constraints can narrow this range. If every value in it warrants the same decision on this ground, it suffices. If it straddles a decision boundary, check what values are jointly possible before concluding that the choice is open. For other outcome comparisons derive the required relation on their own terms.

**What if the advice uses the answer?** Without asking, that rule may be impossible to run. Compare asking and tailoring the advice with a feasible course without asking. This answers the question about changing the whole service. To isolate the value of using the reply, compare two courses with the same request, one using the answer and one proceeding without it, if both are permissible. Check when the recipient can anticipate the difference. If that changes the reply, the comparison includes that change too. A result about the whole service can stand when these separate contributions remain unknown.

#### C.28.CM:4.7 - Return the model with the use it can support

Give the recipient the question, the relevant mechanisms and alternatives, their source basis and assumptions, the derived consequence, and the uncertainty that changes its use. A short explanation can carry this result; no universal record form is required.

Recognition can stop at “these two accounts imply different responses”. Consequential reliance requires the corresponding subject and evidential grounds. C.28 qualifies causal support. A causal estimate needs its identification or design basis; a bound needs its derivation and an estimation result only where it relies on estimated quantities. A controlled direct effect is a different query from a total effect. A claim about the cause of one historical outcome or responsibility also needs its chosen concept and subject standard; a population effect does not settle it.

Return the next useful contribution by what it must establish: for example, whether a log reflects an actual omission, whether a controller reads a display, or whether an apparent AI effect survives comparable task selection. Temporary mitigation can remain available under its own evidence, costs and authority while the causal question is open.

