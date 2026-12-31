---
chunk_kind: "child"
pattern_id: "C.29.BB"
pattern_title: "Construct a Balance across a Boundary"
section_id: "C.29.BB:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.29.BB/C.29.BB__005_solution.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "C.29.BB — Construct a Balance across a Boundary"
  - "C.29.BB:4 — Solution"
line_start: 81540
line_end: 81617
dependencies:
  - "A.3.3.TR"
  - "C.11.DUA"
  - "C.29.1"
  - "C.29.2"
  - "E.18.2"
keywords:
---

### C.29.BB:4 - Solution

*What must we account for, where and when? → Which parts can we add? → What crossed each boundary? → What changed inside? → Which transfers cancel? → Can we recover the requested amount at every required time?*

#### C.29.BB:4.1 - Choose an additive quantity and a common interval

Start from where and when the recipient needs the result. Follow one item or amount to the point of use. Test a doubtful inclusion by tracing who could use it there and when. For a physical inventory or a count specified independently of use, apply its own inclusion rule. Choose the quantity Q, its unit or counting rule and the interval. When the boundary is yours to choose, try treating a consequential exchange as an internal transfer by including both sides. Can you then recover the requested total from the larger amount and what was added? At a smaller boundary, net transfers and internal production or removal can establish the change in stock. To obtain an ending stock from that change, also establish the starting stock or a sufficient bound. An observation of the ending stock can settle the question directly. Choose the boundary whose terms and return to the requested quantity can be established. Let S consist of disjoint included parts, or account for overlap before summing.

For disjoint parts with amounts q_i, additivity means that Q(S) = sum q_i. What warrants adding them? For a count, assign each included member exactly once at the instant in question (§5.2). For physical storage, derive the additive amount from the material, state and physical law (§5.1). For averages, recover the underlying amounts with the appropriate weights (§5.3).

What can a total settle? If the question concerns the largest local value, vary the distribution while keeping the total fixed. Can the maximum change? Obtain the local values, a measurement of the maximum or a relation that determines it. For compliance with a limit everywhere, a justified upper bound may suffice (§5.3).

Keep all amounts on the same interval. A transfer that leaves one store before the endpoint but reaches another afterward requires an in-transit store or separate boundary crossings. For snapshots at different times, first recover their relation to the requested interval.

#### C.29.BB:4.2 - Identify transfers and internal production or removal

For each included part, distinguish the amount crossing into it, the amount crossing out, and the change created or removed within it under the quantity definition.

Orient each transfer once. When a transfer from part i to part j removes amount f from i and adds the same amount to j over the common interval, use -f and +f in their accounts. If a connector stores some of the quantity, its incoming and outgoing amounts can differ; represent that store or retain both crossings.

Production and removal depend on what is counted. Derive them from the physical law or from the conditions for entering and leaving the count. What can change the amount without crossing the chosen boundary? Count each change once. If losing membership already counts as an exit, leave that change out of internal removal (§5.2).

Do not set an unobserved term to zero merely because the first diagram omitted it. Use a supplied law, a justified approximation, a bound, or an unresolved term according to what the answer needs.

#### C.29.BB:4.3 - Combine the local balances

Write each included part's change using the terms. Sum those equations. Matching internal transfers cancel, leaving

    Q(S, t1) - Q(S, t0)
        = total inward transfer - total outward transfer
          + internal production - internal removal.

Where both local balances use the same internal transfer, its two terms cancel even while its value is unknown. Two independently kept records can disagree about that value. To reconcile them, check where each reading was taken and which events it includes. For a total, match the quantity, boundary and interval. For a particular batch or handover, link the records to that event, for instance by matching identifiers and times and accounting for any delay.

The transfer terms are amounts over the interval. A rate must be integrated over that interval, or multiplied by its duration when the rate is constant. The signs follow the boundary.

For a differentiable rate model, the corresponding instantaneous relation is

    dQ(S,t)/dt = inward rate - outward rate + production rate - removal rate.

Use the finite-interval form for discrete events or when a rate description adds no help. For a moving boundary find how fast the material crosses relative to the boundary. In a continuum subtract the boundary velocity from the material velocity, take the outward normal component, multiply by the amount per unit volume and integrate over the surface to obtain the net outward rate carried by the moving material (advection). Use this calculation where the fields are defined. Matching normal velocities make that contribution zero (§5.1). Can the quantity also move relative to the material? Include any such flux, for instance diffusion, under its own transport law.

**How much must we start with?** From the proposed schedule compute the cumulative net change `D(t)` from the start to each time the limits must hold. Include the start with `D = 0` and any intermediate state a transfer can expose. To keep the amount between `L(t)` and `U(t)`, the opening amount must lie in every interval `[L(t) − D(t), U(t) − D(t)]`. This follows by subtracting the same `D(t)` from the two limits on the amount at time `t`. Adding it back proves sufficiency for these limits. With finitely many checks, take the largest lower endpoint and the smallest upper one. Suppose the lower endpoint at `s` exceeds the upper one at `t`. No opening amount can support this schedule. With limits fixed, `D(t) − D(s)` must fall by at least that excess. Only changes between those two times affect the difference. If `t` comes first, increase the net gain from `t` to `s` instead. Check the revised schedule against all the limits. For a given opening amount and fixed changes, work the other way. The least constant upper limit that contains every required state is the opening amount plus the greatest cumulative net increase, or its supremum when there is no greatest one. The bound includes every state, and any smaller bound misses at least one. Check whether each part can realise the proposed schedule (§5.2).

This calculation holds for changes fixed independently of the opening amount. For one opening amount that must work across several such histories, intersect their intervals too. If an action depends on a reading or the stock itself, follow the changes that can actually ensue from each starting amount and available response ([C.43 §4.3](https://fpf.tools/C.43:4.3)).

A closed boundary eliminates crossing terms only when the model excludes those exchanges. To conclude that Q stays constant when nothing crosses the boundary, also show that creation and removal inside cancel over every interval in question.

#### C.29.BB:4.4 - Redraw the boundary by reclassifying the same exchanges

When enlarging S, include the added stores and their changes. Transfers between the old and added parts become internal only if both sides now refer to the same amount over the interval. The new exterior crossings remain.

When shrinking S, formerly internal transfers can become inputs or outputs. A direct balance around the smaller region uses those crossings. To recover its amount by subtraction, use the larger total and the amount in the removed region at the same time under compatible counting conventions. A direct reading or a justified bound can also settle what the recipient asks.

In both descriptions the larger total must equal the sum over its disjoint parts. Compare changes after matching transfers cancel. This can expose an omitted store without resolving every internal rate (§5.1).

**Did the quantity move, or did the boundary move?** Compare both scopes at one instant. Their common part cancels in the difference. Add the amount in the new scope alone and subtract the amount in the old scope alone. This can explain a change with no transfer at all.

If both time and scope change, first balance the old scope over the interval. Then apply the scope difference at the end. This requires a reading or reconstruction for both scopes then. If only successive arrangements are known, balance each interval on its own scope and account for each change of membership where it occurred. Establish the order at a boundary change if it affects attribution. The [advective flux relative to a moving boundary](https://fpf.tools/C.29.BB:4.3) already includes what the boundary sweeps across. Adding that amount again would count it twice.

#### C.29.BB:4.5 - Use uncertainty or discrepancy to choose the next move

Substitute the available amounts and compute the requested consequence. If some terms are bounded, propagate the bounds through the signed sum. Combining separate extremes can give an outer bound even when those extremes cannot occur together. Use it when it settles the requested threshold. For an attainable value or a guarantee that the outer bound leaves open, use the jointly allowed transfers and stores. A permitted case can refute the guarantee.

For observations, subtract the change predicted by the recorded transfers and internal terms from the observed change in storage. Propagate their uncertainties and shared constraints into a range for this discrepancy. If the range excludes zero, the records and balance cannot agree under those assumptions. If it contains zero, establish whether jointly admissible values actually give zero before claiming agreement is possible. Equal unrecorded inflow and outflow can cancel even when the discrepancy is exactly zero.

**What could settle the discrepancy?** Keep the reported balance fixed. Vary one uncertain contribution and derive the compensating change the other terms would have to supply. Can they supply it together? Eliminate impossible explanations. If the finding, its grounds or the action depends on distinguishing two remaining explanations, try a boundary or an interval that includes one of the compensating changes and excludes the other. If the two always occur together, seek a separate reading of one contribution. Derive the readings each explanation now permits, including measurement errors. Where the ranges are disjoint, a reliable reading can distinguish the two. Where they overlap, work out which conclusions and actions remain justified for a reading in the overlap ([B.5.MPC.R §4.3](https://fpf.tools/B.5.MPC.R:4.3)).

Resolve a remaining term when the commission requires it or when it could change the answer enough to justify the work. A bound that settles the decision is a usable result. If only the decision is due and it tolerates the remaining uncertainty, you can leave the cause open. If an explanation is also due, return to the evidence it needs.

#### C.29.BB:4.6 - Check the computed change in the total and use the result

When implementing a partitioned calculation, represent a shared transfer consistently on both sides. Use the same orientation, interval and quantity conversion. Recover total amounts with the cell volumes or population weights before comparing them. To find how much must be kept available at once, include each temporary store from the moment it receives a contribution until it can release it. [Compare keeping, forwarding and regenerating it](https://fpf.tools/MMP.22:4.4) if the computation can change.

Derive the aggregate change from the proposed updates. If a numerical approximation changes the balance, determine whether the discrepancy fits the receiving use or repair the update. Matching the total change can leave the amounts on both sides of a transfer wrong. To use the local results, also justify the accuracy of the transfer and the local updates.

Return the total, bound or identified missing contribution with the quantity, boundary and assumptions needed to use it. For a further question about a local maximum, delay or available action, retain or recover the component information or other grounds that the new question requires. A direct law or bound can already settle it.

