---
chunk_kind: "child"
pattern_id: "B.5.TU"
pattern_title: "Construct a Use of an Unfamiliar Theory"
section_id: "B.5.TU:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.TU/B.5.TU__006_archetypal-grounding.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "B.5.TU — Construct a Use of an Unfamiliar Theory"
  - "B.5.TU:5 — Archetypal Grounding"
line_start: 56146
line_end: 56196
dependencies:
  - "A.15.9"
  - "A.6.3.RT"
  - "B.5"
  - "B.5.RA"
  - "B.5.RC"
  - "B.5.RR"
  - "C.29"
keywords:
---

### B.5.TU:5 - Archetypal Grounding

#### B.5.TU:5.1 - Discover whether one input is enough

A practitioner wants to use two available operations, `f: X -> Y` and `g: X -> Z`, on one input. The letters name distinct atomic types. The question is whether the chosen composition rules can produce both results from that input.

In a cartesian account, a copying operation `Delta_X: X -> X x X` supplies the pair of inputs. First copy, then apply the two operations: `(f x g) after Delta_X` sends `x` to `(f(x), g(x))`. The input of the parallel operation is supplied.

Compare a resource-sensitive account generated only by `f`, `g`, identities, serial composition, tensoring and exchange of factors. Tensoring `f` with `g` takes `X tensor X` to `Y tensor Z`: it requires two inputs. Each given generator preserves the number of atomic factors, and serial composition, tensoring and exchange preserve that property. These rules therefore cannot construct `X -> Y tensor Z`. Supplying another input changes the starting problem. Adding a permitted copying operation would suffice on the original input. This is a result about the stated generated account.

**Keep the one input and change what we copy.** Now we are allowed to change the operations, provided we obtain both answers for each input x. We may consume x once to obtain a reusable reading r(x). The two later operations receive only that reading. What must the reading tell us?

For a finite set of inputs with known answers, group the inputs by reading. Within each group both f and g must be constant. Otherwise identical readings require different outputs. If we can implement lookup tables, the test also gives the construction. For each reading enter the group’s common f value in one table and its g value in the other. Copy the reading and look up both answers. In symbols, find u and v with `f = u ∘ r` and `g = v ∘ r`.

If free to design the reading, assign one mark to each distinct pair of answers. This attains the minimum because different pairs must have different marks. For example, asking both “at least 10?” and “above 10?” for an integer requires three marks when values below, at and above 10 all occur. A tool reporting only the first verdict merges 10 and 11. Duplicating that verdict cannot recover the second.

Before committing the only specimen to a destructive assay, establish whether the assay can deliver the required distinctions. If the order requires both assays themselves, the tables cannot replace them. Dividing the specimen may supply both inputs if the assays admit the resulting portions.

Trace each use of a shared input. Check whether the theory permits the required reuse and whether the practitioner can supply it. When only the answers are due, test what can be recovered from a result that can be shared (§4.3). The cartesian construction and its contrast with tensor composition come from [Baez and Stay, §2.3](https://arxiv.org/html/0903.0340v3); the input-count argument makes the stated restricted case inspectable.

#### B.5.TU:5.2 - Use variational mechanics to answer a motion question

An engineer wants to understand what a variational account predicts for an ideal carriage coasting along a straight horizontal track. Adopt a one-dimensional nonrelativistic free-particle model: positive mass `m`, negligible resistance and no applied driving force during the interval. Its Lagrangian is `L(q, v) = m*v*v/2`. For this case, the action is the time integral of that quantity along a proposed path. The physical model supplies this choice of Lagrangian.

The mechanical rule selects paths of stationary action: for every small path variation that leaves the endpoint positions fixed, the first-order change of action must vanish. The calculation below finds that path and shows that, for this free particle, it minimizes the action. Reproducing the calculation uses differentiation and definite integration; the displayed action identity can also be obtained as a supplied mathematical result.

Let the carriage pass `q=0` at time `0` and `q=d` at positive elapsed time `T`. Recover the operations hidden by “calculate the action”: choose a position function `q(t)`, differentiate it to obtain velocity, evaluate `L` on those values, then integrate over time. This is the constructive use developed in [SICM, §§1.3–1.4](https://mitp-content-server.mit.edu/books/content/sectbyfn/books_pres_0/9579/sicm_edition_2.zip/chapter001.html). The following one-dimensional case uses it.

To obtain a first path, try a line. The endpoint at time zero fixes its intercept at zero and the other fixes the slope at `d/T`. Thus `q_0(t)=d*t/T`. To vary it without moving the endpoints, multiply a factor vanishing at the start by one vanishing at the finish. Using dimensionless factors `t/T` and `1-t/T`, try paths
`q_a(t)=d*t/T + a*(t/T)*(1-t/T)`, where `a` is a length. Every path has the endpoint positions. Its velocity is `v_a(t)=(d+a*(1-2*t/T))/T`. Substitution and integration give
`S_a = m*(d*d+a*a/3)/(2*T)`.
For `m=1 kg`, `d=2 m` and `T=1 s`, the straight path has action `2 J s`; `a=1 m` gives `13/6 J s`.

This comparison favors the straight path within the chosen family. The general argument is also short. For any continuously differentiable added displacement `eta(t)` that is zero at both endpoints, the cross term integrates to `(m*d/T)*(eta(T)-eta(0))=0`. Thus the change in action is `(m/2)*integral(eta'(t)^2 dt)`, which is nonnegative. The straight path minimizes this action among those paths.

A nonzero `eta` with these endpoints has a nonzero derivative somewhere and, by continuity of the derivative, on a whole interval. Write the resulting positive change as `K`. Along the paths `q_0+c*eta`, the action is `S[q_0]+c*c*K`, whose derivative at `c=1` is `2*K>0`. Thus a nonzero displacement from `q_0` cannot be stationary. The selected motion has constant velocity `d/T`.

In the adopted model, stationary action selects the constant-velocity motion between the given endpoints in the given time. To compute the action by integrating the stated Lagrangian, supply the path derivative as its velocity argument. For the family above you can instead evaluate `S_a` directly from `m`, `d`, `a` and `T`. The `a*a/3` term accounts for the variation in velocity that you would miss by using just the average `d/T`. Evaluating `S_a` reproduces the two numerical values. The argument with arbitrary `eta` supplies the wider conclusion.

Suppose the engineer asks whether the same undriven model permits the two-metre trip to begin and end at rest. Its constant velocity would have to be zero throughout, so it cannot produce that displacement. This answers the feasibility question. If the engineer must also design a carriage that makes the trip, identify how it could accelerate and decelerate, model the forces available, and check the design against the required endpoints and time. A finer calculation in the undriven model would preserve the original obstruction.

#### B.5.TU:5.3 - Keep a useful bound when the optimizer cannot be enacted

A planner learning optimization must choose the highest-value combination of whole jobs that fits four available hours. At most one A-job is available, taking three hours for stipulated value 5. At most two B-jobs are available, each taking two hours for value 3. Durations and values add in this constructed problem.

A linear relaxation permits real counts `0 <= x <= 1`, `0 <= y <= 2` with `3*x+2*y <= 4`. It returns `x=1, y=0.5`, value `6.5`. Recover the argument: the time condition gives `y <= (4-3*x)/2`, so `5*x+3*y <= 6+0.5*x <= 6.5`; the returned pair attains that limit.

For the whole-job choice, two B-jobs fit and give value 6. Every whole-job value is an integer and the relaxation admits every whole-job arrangement. Its upper bound of 6.5 therefore establishes that none can exceed 6. The feasible choice and the bound together prove optimality. Direct enumeration gives the same conclusion here. With A selected, no B fits and the value is 5. Without A, at most two B-jobs fit. If the planner asks only whether 7 is attainable, the bound alone rules it out.

The use of the theory changes with the question. Selecting work needs an attainable arrangement; excluding a target can use a bound. The practitioner needs to recover that relation before deciding whether a further optimization step is useful. B.5:5.4 also works the changed five-hour case.

