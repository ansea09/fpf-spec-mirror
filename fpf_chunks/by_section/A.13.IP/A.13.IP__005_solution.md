---
chunk_kind: "child"
pattern_id: "A.13.IP"
pattern_title: "Infer an Agent’s Policy or Aim from Its Actions"
section_id: "A.13.IP:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/A.13.IP/A.13.IP__005_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "A.13.IP — Infer an Agent’s Policy or Aim from Its Actions"
  - "A.13.IP:4 — Solution"
line_start: 33765
line_end: 33806
dependencies:
  - "A.13"
  - "A.6.CO"
  - "A.6.CO.RE"
  - "C.16.IR"
  - "C.28.CM"
  - "C.40"
keywords:
  - "Promise Theory"
  - "inverse planning"
  - "inverse reinforcement learning"
  - "revealed preference"
  - "reward identification"
---

### A.13.IP:4 - Solution

**What else could the agent have done?** Recover the choices from the agent’s position. Find different ways the observed action could have made sense, including ways that require no pursuit of the apparent aim. Change what those accounts depend on and work forward to the responses. Stop at the distinction your question actually needs.

#### A.13.IP:4.1 - Whose choice was visible?

Choose the occasion before the action became inevitable. [Who could change the course of events](https://fpf.tools/A.13:4.1)? Separate the agent’s proposal, another party’s selection, execution, the result and what you learnt about it. Follow the result back through possible substitutions. If the agent had no choice at that step, look earlier or elsewhere for the decision. You may still have learnt a constraint.

Use the rules, available resources and time to reconstruct what the agent could do. What could the agent observe directly, recall or learn from others by then? For a message, distinguish what was sent from what the agent could see. Look for an inquiry, a draft or a recorded comparison before the choice to find what it considered and what consequences it anticipated. If those traces are missing, keep alternative accounts of what it noticed and could foresee. Include continuing as before, asking, waiting and declining where possible. For a group, find the local choices and how they combined. Compare agents acting on different information before assuming the group pursued one aim. Distinguish what an agent was allowed to do from what it could actually do.

#### A.13.IP:4.2 - Construct rival accounts

Ask what the chosen course could have secured or prevented that a live alternative could not. Include later opportunities that would have disappeared. Use the differences to propose aims. Then try to explain the same choice without each proposed aim. Could a different end favour it? Could a familiar procedure, a binding constraint, a mistaken expectation, an unnoticed alternative or another agent’s intervention produce it? Look also for occasions on which the action was possible but absent. [Recover the actual contenders](https://fpf.tools/C.40:4.8.4) rather than assigning a preference over everything on offer.

For each account predict forward from the information and means available at the time. An agent following a routine may pursue no further aim. A **policy** here is a rule for responding to what the agent can distinguish, possibly using memory or choosing with stated probabilities. Would the proposed policy generate the observed sequence? If you propose an aim, show how pursuing it would lead to this policy. [What outcomes does the agent expect and which does it prefer](https://fpf.tools/C.43:4.7)? How does it compare immediate and later effects? What evidence supports its planning ability, effort and willingness to bear a cost?

Keep the same rule across the occasions on which you claim it held. If it could change, find what could have prompted that change and compare with a fixed rule responding to changed conditions. Where different paths to the record remain possible, [carry them through the comparison](https://fpf.tools/C.16.IR:4.2). If no account fits, reconsider the alternatives, the record and the assumed way of choosing. Do not select a motive by default.

#### A.13.IP:4.3 - How much does a choice reveal?

**If the agent takes a best option.** For each observed choice compare its anticipated consequences with those of each rival actually considered. What relative importance of the consequences would make the chosen course at least as good? Keep only comparisons supported by the same account of what the agent believed. Where several choices would tie, apply any known way of breaking ties.

For a common weighted sum of comparable scores, subtract each rival’s scores from the chosen scores. Weight the differences and require the sum to be nonnegative. Use the same weights in all those inequalities, with the restrictions warranted for that agent. If a rival would win a tie by a fixed priority, require a strictly positive sum against it. To find out whether a proposed new choice is possible, include its comparisons too. Solve the conditions together. For finitely many linear inequalities in finitely many real weights with known rational coefficients, you can eliminate one weight at a time. Isolate it in each inequality where it occurs, reversing the inequality when dividing by a negative number. Keep the other inequalities. Require every lower bound on this weight to be at most every upper bound, strictly less if either bound is strict. These comparisons suffice because, once the remaining weights are fixed, a value can then be chosen between the tightest bounds, at a shared inclusive endpoint, or on the permitted side if only one side is bounded. Repeat to check feasibility and recover a choice of weights in reverse order. To know what is forced, test the rival choices too. With uncertain consideration sets, repeat for each jointly possible history and keep each fit with the history that permits it. A set of weights remains possible if it fits at least one history. With one strict order and no numerical scores, [test the ranking directly](https://fpf.tools/C.40:4.8.4).

**If actions have probabilities.** For each account find how likely it makes the observed record, including any selection. For a finite set of possibilities, divide the histories into mutually exclusive paths covering them all. For example, a route can be closed and a dispatcher can intervene on the same trip. Count that combination once. For each path multiply the successive probabilities conditional on what came before, including the probability of obtaining this record on that path. At a zero factor stop that path with contribution zero. For this calculation there is no need to assign further probabilities conditional on that zero-probability history. Add the products. For a comparison within the selected sample, use the conditional distribution of the record and prior weights appropriate to that sample. To obtain these weights from population weights, multiply each by its account’s probability of selection and normalise if the total is finite and positive. In the finite case divide the joint probability of selection and the record by the probability of selection under that account. An account giving selection zero probability supplies no such conditional distribution. If selection itself is evidence, calculate the joint probability of selection and the record, counting selection once. For continuous observations use ranges or comparable densities. To [update relative support](https://fpf.tools/MMP.13:4), multiply each prior weight by its likelihood and divide by the sum of the products if finite and positive. Justify the initial weights and the model of observation. If two accounts assign the same probability to every observable event, including ranges of readings, those observations cannot change their relative support. For an evolving hidden condition, [predict the next state before updating on the next reading](https://fpf.tools/A.3.3.PI:4.4) under the appropriate order of action and observation.

**If an action buys a later opportunity.** How much of the attraction lies in the immediate reward and how much in the situation the action brings about? Even a complete rule for choosing can leave that split open. Suppose the agent maximises the expected discounted sum of bounded rewards. Keep the same feasible policies, expectations about transitions and rule for breaking ties. Check that the agent can still make exactly the same distinctions before each choice. A reward observed along the way can itself reveal which action to take.

Let the discount factor be γ, between zero and one inclusive. Assign each situation s a bounded value h(s). On each move from s to t add h(s) − γh(t) to the immediate reward. In the discounted sum the intermediate terms cancel. After n steps the change is h(start) − γⁿh(end). Over an infinite future with γ < 1, the last term tends to zero. Then the same amount is added to every course from a common start. The best choices cannot tell these rewards apart. On a finite horizon, check whether the discounted final adjustment is the same across courses or compensate for it in the terminal value. Equal expected adjustments across policies suffice for comparison in expectation.

#### A.13.IP:4.4 - Find the next informative occasion

Look first for evidence already available. Where would the accounts predict different actions or assign different probabilities to what could be observed? Try changing the available alternative, what the agent can learn, the cost of acting or what can be obtained later. To distinguish what matters now from what matters later, look for a change in the later opportunity at the same immediate terms. Establish which other conditions, including the rule for valuing outcomes, could really stay fixed. Compute the possible responses again. If the same reassignment in §4.3 still works across all the proposed settings, optimal choices alone will not distinguish those rewards. Check what a change of reward would reveal both to the agent before the next move and to the observer interpreting the record. Will the difference survive substitution, selection and reporting? If [asking or intervening](https://fpf.tools/C.28.CM:4.6.2) could change the policy, separate what you can learn about the old one from what you can now make possible.

When two accounts still allow a common response, observing it may leave both open. Work out which observations would exclude one, which would merely change their relative support and [which comparison is worth making](https://fpf.tools/C.11.DUA:4.2.3).

#### A.13.IP:4.5 - How far can you go without knowing the aim?

Put each remaining account in the proposed circumstances, not just the old ones. Include different responses where the agent could choose either way. A prediction is settled within the supported possibilities if at least one fits and all imply it. A common forecast need not identify the policy elsewhere, still less an intention. If the accounts predict different responses, can you [act on terms that work with any of them](https://fpf.tools/A.6.CO:4.2)? Otherwise seek a discriminating observation, arrange a fallback or ask the agent for an undertaking.

If the aim itself matters, report which alternatives remain and what evidence would distinguish them. Repeated conduct is no declaration of intent. Establish [any commitment or duty](https://fpf.tools/A.2.8:4.2) on its own grounds. An answer obtained now can create a new undertaking without establishing the earlier motive.

