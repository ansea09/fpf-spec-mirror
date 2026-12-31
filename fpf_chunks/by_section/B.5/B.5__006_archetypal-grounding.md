---
chunk_kind: "child"
pattern_id: "B.5"
pattern_title: "Choose the Next Reasoning Contribution (Canonical Reasoning Cycle)"
section_id: "B.5:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5/B.5__006_archetypal-grounding.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "B.5 — Choose the Next Reasoning Contribution (Canonical Reasoning Cycle)"
  - "B.5:5 — Archetypal Grounding"
line_start: 52680
line_end: 52841
dependencies:
  - "A.10"
  - "B.5.1"
  - "B.5.2"
  - "B.5.4"
  - "B.5.EA"
  - "C.29"
keywords:
---

### B.5:5 - Archetypal Grounding

#### B.5:5.1 - A counterexample becomes a constructive mathematical question


An engineer models pairwise incompatibilities with a finite simple undirected graph and asks, “Does connectedness let us divide the vertices into two groups with every edge crossing between groups?”

The triangle serves as a counterexample to the proposed guarantee (§4.1) because it is connected and assigning two adjacent vertices to different groups forces the third to conflict with one of them. An engineer who also needs a way to make the division can now ask a further question. **What obstruction prevents the partition, and how can we return either the partition or a witness of failure?**

Build the tree by keeping an ordered waiting list. The neighbours of a vertex are the vertices joined to it by an edge.

1. Choose any unseen vertex as a root, mark it seen, give it depth 0 and put it on the waiting list.
2. Remove the first waiting vertex. For each of its unseen neighbours, mark that neighbour seen, record the removed vertex as its parent, give it the parent's depth plus 1, and append it to the waiting list. A seen vertex keeps its first parent and depth.
3. Repeat step 2 until the list is empty. If an unseen vertex remains, start a new root and repeat; this covers disconnected components and isolated vertices.

This is breadth-first search: a discovered vertex waits behind the vertices already waiting. The recorded parent edges form a tree in each component. Assign even-depth vertices to one group and odd-depth vertices to the other. If every graph edge joins opposite parities, these groups give the partition.

If an edge joins equal parities, write each endpoint's chain of parents back to the root. Keep the two paths up to their common vertex of greatest depth, discarding the shared part beyond it. The retained paths have an even total length; the extra edge closes a simple odd cycle. An odd cycle cannot alternate between two groups all the way around. Thus the procedure returns either a two-colouring or an odd-cycle witness.

For a worked traversal, take vertices A–F and edges AB, AC, BD, CE, DF and EF. Start at A and inspect neighbours alphabetically. The waiting list changes as follows; the processed vertex is the parent of each newly found vertex in that row.

| Processed vertex | Newly found vertices and depth | Waiting list after processing |
| --- | --- | --- |
| A | B, C at depth 1 | B, C |
| B | D at depth 2 | C, D |
| C | E at depth 2 | D, E |
| D | F at depth 3 | E, F |
| E | None; F was already seen | F |
| F | None | Empty |

A has depth 0, so the groups are {A,D,E} and {B,C,F}; each of the six edges crosses between them. Now add DE. Its endpoints both have depth 2. Their parent paths D–B–A and E–C–A, joined by DE, give the five-edge cycle D–B–A–C–E–D. The added edge therefore prevents the requested two-group partition.

**Change the question.** What can we do if a new conflict arrives after the graph becomes unavailable? Before losing it, keep one valid colouring and identify the connected component of each vertex. Within a component, choosing the group for one vertex forces every other choice along paths. Exchanging the two groups throughout that component works because no edge leaves it. These independent exchanges generate every colouring. An added conflict between vertices already apart needs no change. For two together, exchange one component if they belong to different ones. If they belong to the same component, the path between them forces them together in every two-colouring. If you must also exhibit the obstruction after losing the graph, retain the discovery edges. Follow them from the endpoints to their first common ancestor. The path and the new conflict give an odd cycle.

Suppose the supplier returned only the groups above. Before adding DE, the two paths A–B–D and A–C–E forced D and E together. With only edges AB, BD, AC and EF we could have received exactly the same groups and could separate D and E. Identical groups can thus conceal opposite answers about the added conflict. C.39.RO:5.2 asks what to prepare if the recipient may only choose among finished allocations.

For allocation, establish which items and prohibitions the vertices and edges represent. If three items may share in pairs but never all together, no edge expresses that restriction. Retain it separately. A colouring meeting it can supply an allocation. A mandatory odd cycle still rules one out. Now check each proposed exchange against the added condition.

For practice, change the graph. Include disconnected components. Ask for a partition or a witness of failure and an explanation of the obstruction, with the assistance permitted in the intended work. If the learner is to devise the revision method, give the changed allocation problem before showing the exchange or supplying a program that performs it.

#### B.5:5.2 - A physical question changes the representation

In a constructed engineering case, a cabinet contains two components. The intended question concerns the hottest component, but a proposed lumped model reports only their arithmetic mean temperature.

Let the modeled component temperatures be T1 and T2, with mean m = (T1 + T2)/2. The states (20,80) and (50,50), in degrees Celsius, both give m = 50. Their maxima are 80 and 50. A stipulated threshold of 60 therefore gives different classifications. On a state set containing both pairs, no function of m can recover the maximum or that classification.

A constructive repair retains the signed contrast d = (T1 − T2)/2. Then T1 = m + d, T2 = m − d, and max(T1,T2) = m + |d|. If an independently supported bound |d| ≤ Δ holds for the physical conditions, m + Δ is an upper bound within that model. Otherwise the contrast has to be estimated or measured, or the inference restricted.

For the next physical inquiry, ask: which temperature differences are possible under the loading, coupling and time window; how well does one temperature represent each component; and what measurements and error bounds cover the hottest relevant region? Compare a direct measurement, a two-state model and a qualified conservative bound by the evidence each requires and the decision each can support. Use existing adequate physical knowledge before selecting another experiment.

The mathematical argument exposes the lost information. For physical use, justify the two-temperature approximation. A more accurate fit to the same mean cannot settle that lost distinction. The first useful return is the changed quantity and representation question plus the physical premise that would distinguish the continuations.

The two states settle what the model leaves open. To assess the engineer’s judgement (§4.5), look for a previous attempt with no hint of the missing distinction. If needed, give the proposed model and the question about the cabinet before anyone suggests comparing states with the same mean. Can the engineer notice what the mean leaves open? Explaining the comparison after seeing it and revising the physical theory of the cabinet are further, different tasks.

#### B.5:5.3 - The hypothesis-led route remains short

A service has unexplained latency spikes. B.5.2 supplies a qualified backup-interaction conjecture and serious rivals. Derive an observable contrast between backup and comparison intervals, accounting for traffic and other relevant conditions. Did the timing method remain comparable across the two kinds of interval (§4.1.2)? If the requisite observations exist and support the comparison, compare them under the domain's inference Method. A qualified conjecture and a specified missing test can finish a request for a hypothesis. An investigation already commissioned still needs its result or the grounds that prevent completion.

A separately qualified operational workaround may answer the immediate service question. Using it does not require pretending that the causal explanation is established or rerunning a sufficient result through every reasoning contribution.

#### B.5:5.4 - A relaxed problem supports a different use

A planner must choose whole jobs for one worker's four-hour window. At most one A-job is available; it takes three hours and has stipulated value 5. At most two B-jobs are available; each takes two hours and has stipulated value 3. For this constructed problem the values and durations add, and the question is which choice satisfying the stated availability and time limits has greatest value. The reader needs elementary algebra and can enumerate the few integer choices.

Let x and y count A- and B-jobs. Require x in {0,1}, y in {0,1,2} and 3x + 2y <= 4. Maximize V = 5x + 3y. Suppose an AI-assisted planning service sends a solver the same problem with real variables, 0 <= x <= 1 and 0 <= y <= 2. The solver returns x = 1, y = 0.5, V = 6.5. To find who dropped integrality, trace the restriction to whole job counts from the planner’s request through the service’s translation to the input actually solved.

Recover what that calculation establishes. From the relaxed time constraint, y <= (4 - 3x)/2, so V <= 6 + 0.5x <= 6.5. The returned real-valued pair attains this bound. This is an optimum of the relaxation. The proposed half B-job is excluded by the intended whole-job condition.

For the whole-job question, x = 0 permits at most y = 2 and value 6. With x = 1, the remaining hour permits y = 0 and value 5. Two B-jobs therefore attain the integer optimum 6. Check that the selected jobs fit the constraints and compare the best value for x = 0 with the best value for x = 1.

The relaxation also answers a threshold question. Every allowed whole-job choice is feasible for the relaxation, so none can reach 7. For this problem the whole-job values are integers. The upper bound of 6.5 therefore bounds their values by 6. Two B-jobs fit and attain 6. Taken together, that feasible assignment and the bound prove optimality for the original question, even without the preceding enumeration. The relaxed allocation itself contains a half job and cannot be scheduled as a whole-job assignment.

With five hours instead, the same argument gives V <= 7.5 + 0.5x <= 8. The choice x = 1, y = 1 attains value 8 in both formulations. The planner can use that relaxed optimum as the whole-job answer because this returned choice satisfies the integer conditions.

A planner can use assisted optimization while specifying whole jobs, recovering the constraints solved and deciding whether an answer is attainable. Developing the optimization Method also calls for construction and proof. Changing the window or divisibility rule can change whether the returned optimum is usable. To assess the learner’s own choice of formulation, check who set the constraints in earlier work. If the service chose them, the learner may still be able to explain the bound. If further evidence of choice matters, leave the formulation open with the changed terms.

An AI-assisted report could supply the requested optimum and proof while leaving open who found the proof. A service could use a specialist and a checker, or an automated prover. To attribute the reasoning, recover the work that produced the argument (§4.5).

#### B.5:5.5 - Understand which composition a theory permits

A practitioner wants one input to feed two operations. Let `X`, `Y` and `Z` be distinct atomic types, with available operations `f: X → Y` and `g: X → Z`. A cartesian account supplies copying, `Δ_X(x) = (x,x)`. The composite `(f × g) ∘ Δ_X` returns `(f(x),g(x))` from one input.

Compare an account generated by `f`, `g`, identities, serial composition, tensoring and exchange of factors. Here `f ⊗ g` runs the two operations on separately supplied inputs, `X ⊗ X`. Every permitted generator preserves the number of atomic factors; composition and tensoring preserve that property. Therefore those operations cannot construct `X → Y ⊗ Z`. A second supplied input changes the task to one on `X ⊗ X`. To get both results on the original input, adding a permitted copying operation would suffice.

Check which inputs or further operations the receiving practice permits. [Baez and Stay, §2.3](https://arxiv.org/pdf/0903.0340) distinguish cartesian and monoidal structure. The construction above shows where the distinction affects feasibility. Here marking each output separately would miss that the second construction needs two separately supplied inputs. To apply both operations to the same original, we would also have to supply its value at both inputs (§4.2). Matching outputs alone need not establish which inputs were used.

#### B.5:5.6 - Model the heat path before commissioning a calculation

An engineer is asked whether a stronger external fan can bring an overheating component below 65 °C. In this constructed case, inspection finds the component attached to a metal case through a pad; the fan blows over the outside of the case.

Begin by tracing where heat is generated and how it could leave. The pad suggests a path from component to case, followed by transfer to the surrounding air. Keep the component, the case at the attachment and the air distinguishable: they can have different temperatures, and the proposed fan change acts at the case–air part of that path. Treating the whole device as one temperature would hide the difference relevant to this decision.

Try a steady heat-transfer account first. Assume constant component heating and approximate all generated heat as passing through the pad to the case, with an unchanged linear conductance along that path. The physical premise is that, for a fixed conductance, carrying the same heat per second requires the same temperature difference. [OpenStax, University Physics volume 2, §1.6, equation 1.9](https://openstax.org/books/university-physics-volume-2/pages/1-6-mechanisms-of-heat-transfer) explains that relation for a uniform conducting layer. Approximating this assembly by such a path is the engineer's model choice; inspect bypass paths and contact behavior when assessing it.

Model the case as losing heat only to that air through temperature-driven transfer. At equal case and air temperatures this outward transfer is zero, so a steady case receiving positive heat must remain warmer than the air. The fan increases exchange with the air; air temperature is the ideal lower limit for the case in this model. The same [OpenStax section, introduction and “Convection”](https://openstax.org/books/university-physics-volume-2/pages/1-6-mechanisms-of-heat-transfer) explains the temperature-difference dependence and fan-driven exchange.

Suppose the steady readings are 80 °C at the component, 25 °C at the case attachment and 20 °C in the surrounding air. Take these values as exact for the first conditional calculation. The component–case difference is 55 °C. Under the proposed model it remains 55 °C when only external cooling changes. Even ideal cooling of the case to the 20 °C air therefore leaves the component at 75 °C. Improving only this part of the heat path cannot meet the 65 °C target under those assumptions.

This result redirects the design question toward the component–case path, a new direct heat path or reduced heating. It also identifies what could invalidate the estimate: airflow onto the component changes the assumed path, while temperature-dependent heating or conductance changes the fixed-difference argument. For the real device, check measurement uncertainty and those assumptions before relying on the bound. If the load can vary, establish whether the constant heating assumed in the calculation covers the conditions of use (§4.1.2).

Suppose a test rig permits a trial of the stronger fan at the same load and air temperature. Before the trial the engineer predicts the same 55 °C difference once temperatures settle (§4.2). Suppose the new difference is 50 °C and the two measurements of the difference each have an error of at most 1 °C. The ranges 54–56 and 49–51 °C do not overlap. That rules out a constant difference within those error bounds. Did the heating power change, did some heat bypass the pad or did the path itself change? Check power and the heat paths before using the old bound for this setting. A matching difference would also fit a change in power and conductance in the same proportion.

A useful specialist request is now: 'Given this assembly and load, can the component stay below 65 °C after improving its contact to the case; which additional observations would settle that?' The engineer can request that model and calculation without first specifying its equations.

#### B.5:5.7 - Recover an argument, then change its starting point

A reader can use elementary algebra and wants to understand and adapt the claim that the sum of the first n positive odd integers is n squared, for a nonnegative integer n. Let S(n) denote that sum, with S(0) = 0.

Work backward from the formula. It is enough to establish its initial value and how it changes when one term is added. The next odd integer after the first n terms is 2n + 1, so S(n + 1) = S(n) + 2n + 1. The proposed value has the same change: (n + 1) squared - n squared = 2n + 1. Both start at zero. Repeating that step establishes S(n) = n squared for every finite n.

A square of n by n unit cells makes the same step visible. Add one row of n cells and an adjoining column of n + 1 cells; the resulting square has side n + 1. The added cells give 2n + 1. Counting the cells and the algebraic recurrence explain the same increase in different expressions.

Now the requested sum has n terms beginning at 3: 3 + 5 + ... + (2n + 1). Recover which premise changed. These are the first n + 1 positive odd integers with the initial 1 removed. The retained argument therefore gives S(n + 1) - 1 = (n + 1) squared - 1 = n squared + 2n. For four terms, 3 + 5 + 7 + 9 = 24; the old n-squared formula would give 16.

The reusable contribution is the initial-value and increment argument. It lets the reader obtain the changed sum by identifying the changed range and reusing the established result. A different progression would require recovering its increment before selecting another formula.

#### B.5:5.8 - An available report exposes a previously unknown condition of use

In a constructed case, a coordinator asks whether an automatically produced attendance report can be sent to course leaders. The available material consists of one report, a copy of its source data and the documented transformation. No list of possible defects has been supplied.

Read one row and recover how it was produced. The transformation counts attendance records grouped by the participant's displayed name. Ask a course leader to demonstrate the intended use: deciding whom to contact about missing sessions. This makes the relevant unit a participant, while the calculation groups by a name. The first question is now whether those identify the same thing in this use.

Construct a contrast from that relation. Two different participants called Alex, each present once, yield the same name and count as one Alex present twice. The report alone cannot tell the leader whom to contact. This conclusion follows from the grouping rule; it does not establish that a collision occurred in the course. A source check can establish whether that condition holds for the present cohort.

The data documentation also describes a stable participant identifier, making a previously unconsidered continuation expressible: group by that identifier and retain a suitable display label.

For this correction, the identifier must track the participant for the relevant period, and the receiving leader must be permitted to see the resulting information. Those are questions for the data owner and the arrangement. If the owner is unavailable today, the analyst can inspect the transformation and prepare a proposed change; that work supplies neither the missing qualification nor permission.

Suppose the owner might be available. The analyst can request help now. A qualified reply establishing both conditions could let the analyst use the revised grouping. What else must the leader know to identify everyone to contact? If the same silence could mean either that the owner is away or that the identifiers fail the check, the analyst cannot rely on the identifiers in either event on that evidence alone (§4.1.2).

A qualified manual source may support today's contact decision, or the dependent decision may have to wait. If the leader only needs the total number of attendances, check whether every attendance in scope contributes exactly once to the reported counts and no other entries contribute. If so, add those counts. Sharing a name does not change that sum.

Suppose the owner establishes that no displayed name is shared by different participants. This settles the question of collisions between people. To group one participant’s work across the period, also establish a stable name or a reliable correspondence between that person’s names. For the contact decision, compare who was expected at each session with evidence of attendance at that session, accounting for possible recording gaps. Adding an enrolled participant who never attended can change the contact list while leaving every attendance record unchanged. When only a count of attendances is required, a complete record with one entry per attendance can suffice. Comparing those claims prevents both an unwarranted release and unnecessary work.

The reusable move was to recover an operation from accessible material, connect its output with a demonstrated use, derive a contrast from the mismatched identities and construct a changed continuation. Neither the receiving criterion nor the alternatives had to be fully specified beforehand.

#### B.5:5.9 - Inquiry obtains a distinction before there is an intervention to choose

In a second constructed case, a researcher has measurement traces with an occasional unexplained step. There is no proposed intervention, known cause or useful list of future actions. An accessible inquiry is to inspect one raw trace and reconstruct how the instrument's software obtains the displayed quantity. This can reveal a measurement operation or a distinction that the present account omits; it does not promise an explanation of the phenomenon.

In this case the reconstruction finds that the display subtracts a reference value which can be updated during recording. Holding the raw reading fixed while changing the reference produces a step in the displayed quantity. This derives a candidate explanation from an exposed operation. It is not evidence that such an update caused the observed event.

The next useful contribution is to compare the reference-update record and raw readings with the display at that event, accounting for timing and measurement conditions. If those records do not exist, arranging to retain them in a later observation may make the distinction testable. B.5.2 and the domain research Method govern rival explanations and their assessment.

Had the software exposed no such operation, the inspection could finish with a more precise measurement account and an unresolved question. Further work would need an attainable contribution and grounds. The value of the initial inspection was its plausible access to the measurement process at modest cost, not advance knowledge of the reference update. The inquiry's result concerns understanding; an operational change need not follow.

#### B.5:5.10 - Find the first operation in a construction

A stand specification calls for a portable display. Its assembly rules allow a compatible upright to be joined to a base and a compatible panel to be attached to that upright. These rules identify the connections to check. To find the assembly order, ask which intermediate assembly each fitting operation needs. If fitting the panel requires the upright to be secured to the base, fit the upright first. If either connection can be made first and the other remains accessible, both orders are candidates. Check the resulting design against the specification's portability requirement.

If the supplied panel does not fit, the next contribution is a compatible panel, an adapter with its connection rules, or another assembly design. The construction result here is the assembly design. Whether the erected stand is stable needs its physical-design argument. Check the order again if attaching one part blocks access to the other fitting. Both connections could be possible separately and the proposed order still fail (§4.2).

#### B.5:5.11 - What can a successor recover?

A fitter asks which pump the instruction to disconnect “P” refers to. A unique, current designation “P” on the pump can settle that question. At another installation a successor needs the mass of liquid delivered to the user. Here is how the first engineer might explain the discovery (§4.3).

“My meter gave the mass discharged by P. Could the unit deliver different amounts with that same reading? Where could liquid go between this meter and the customer’s outlet? I followed the installed pipe and found a branch. With the valves in their operating positions it carried some liquid back to the pump. I checked the rest of the run. There was no other inlet or outlet and the amount in the pipes stayed constant.”

Subtract the amount returned from the discharge over the same interval. The successor must establish the paths in use and any change in storage at the new site. With the same two outlets, no other inflow and a pipe filling during that interval, subtract the increase in its contents as well. A diagram showing a return line alone leaves open whether anything flowed through it.

If the successor relies on a drawing, check whether they can obtain and read the applicable edition in time. If access or a reader for its format is missing, look for another authorized way to recover the layout. What evidence would establish which paths carried flow in use (§§4.1.2, 4.3)?

