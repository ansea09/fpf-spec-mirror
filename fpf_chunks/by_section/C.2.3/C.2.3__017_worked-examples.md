---
chunk_kind: "child"
pattern_id: "C.2.3"
pattern_title: "Formality of an Episteme"
section_id: "C.2.3:16"
section_title: "Worked examples"
source_path: "FPF-Spec.md"
output_path: "by_section/C.2.3/C.2.3__017_worked-examples.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.2.3 — Formality of an Episteme"
  - "C.2.3:16 — Worked examples"
line_start: 61079
line_end: 61122
dependencies:
  - "A.16"
  - "A.18"
  - "A.19"
  - "B.3"
  - "C.19.2"
  - "C.2"
  - "C.2.2"
  - "C.2.4"
  - "C.2.7"
  - "C.2.LS"
  - "C.39"
  - "F.9"
keywords:
  - "Formality assessment"
  - "expression properties"
  - "language-state separation"
  - "local ordinal scale"
  - "partial order"
  - "proof"
  - "specification"
---

### C.2.3:16 - Worked examples

#### C.2.3:16.1 - Research hypothesis

A short note proposes a scaling law with stable terms and acceptance conditions in prose. That can be enough to decide which measurement to attempt. Writing the relation with explicit variables, units and parameter conditions enables a quantitative comparison. The expression becomes more determinate in those respects; the fit to observations remains a separate question. A poor fit is not repaired by making the same formula typographically more formal.

#### C.2.3:16.2 - Interface specification

An interface specification declares preconditions, postconditions and invariants with their types and interpretation. It can be used to compare designs before an implementation exists. A faithful executable reference model adds the ability to run scenarios. A running implementation that omits the postcondition does not dominate that specification: the two expressions supply different contributions. To claim conformance, connect the implementation behavior to the required postcondition and supply the needed argument or test.

**From prose through pseudocode to a program and its proof.** “All chapters need a responsible editor.” The publisher has a complete, finite, nonempty list of chapters and a complete list of eligible editors for each. One editor could take several chapters. The publisher wants to know whether it is possible to cover the book. Try a first chapter that only Anne can take and a second that only Ben can take. The answer turns on whether the same editor must take both. Locate that choice in the publishing agreement or take this split assignment to whoever can decide. Seeing one editor successfully handle an earlier book would not settle it.

Suppose the rule allows a separate appointment for each chapter and no choice limits another. Try to assign the chapters. An empty list leaves a chapter uncovered. Otherwise take the first eligible editor on each list. That works because appointing someone to one chapter leaves all the other lists available. For the narrower question of feasibility, pseudocode can now say “For each chapter, return no if its list is empty. After the loop return yes.” The reader needs to know that returning ends the procedure.

For a tuple `eligible` of ordinary Python tuples, one per chapter, the expression `all(len(editors) > 0 for editors in eligible)` computes the verdict. With the usual built-ins, the length test denotes nonemptiness. The whole expression denotes the conjunction of those tests. Evaluation finishes on the stated finite data with sufficient resources. An assignment supplies a member of each list. Conversely, choosing the first member as above constructs an assignment whenever the expression returns true. This is a proof in words of the equivalence under the stated assumptions. Expressing the proof in a calculus and obtaining a successful check of that expression are further contributions.

On the two lists naming only Anne for one chapter and only Ben for the other, the program returns true. Suppose one editor must take the book and eligibility for each chapter suffices for the whole assignment. Start with the first chapter’s list. For each remaining chapter cross off every editor missing from its list, matching each editor by identity across lists. Anyone left can take the book on these assumptions. An empty remainder rules out a common editor. When different editors are allowed, a single editor is still allowed if eligible for every chapter. So the plans allowed by this policy are exactly the plans that fit at least one of our two readings. Only the policy settles the publisher’s freedom to use the split assignment. If an editor can take just one chapter, two chapters with only Anne on both lists expose a different missing constraint.

Here the prose supplies a construction the Boolean program omits. The program supplies execution rules the note omits. They can be used together. Check the connection too. Treating a list that has yet to arrive as an empty list can turn a lack of information into a false refusal.

#### C.2.3:16.3 - Safety controller

A controller and plant model express discrete transitions, continuous evolution and the obligations connecting them. A proof of an invariant in higher-order logic can satisfy a requirement for an explicitly derived invariant under those assumptions. A checked dependent-type development can satisfy the same requirement. Choose between adequate options by compatibility, available proofs and application cost through C.19.2; there is no general requirement to replace HOL with a supposedly higher foundation. If the plant-assumption evidence is weak, retain that limitation even when the derivation is fully checked.

#### C.2.3:16.4 - Decision policy

A request meets the time budget if its planned duration is at most thirty minutes. For plan *p* with nonnegative real duration write `meetsBudget(p) iff plannedMinutes(p) ≤ 30`. To automate that check, start by finding out how the service gets the duration. To change the ceiling later, check which comparisons the service can still make.

For plans specified in whole seconds *s*, compare *s* with 1,800. For a revised limit of *c* rational minutes compare *s* with `floor(60c)` (§4.5), using arithmetic that can hold the operands and result. A failure at 30 minutes settles failure at 29. A pass leaves both 29 and 30 minutes possible. A service retaining *s* and accepting new limits can settle that question.

If instead the service rounds to the nearest second, 1,800 can represent both 1,799.9 and 1,800.1 seconds. The same program now accepts a plan the policy rejects. For a whole-second limit, ask the supplier to round the original duration **up** instead. The rounded duration exceeds the limit exactly when the unrounded duration does.

What if the supplier guarantees only an interval containing the duration and can give any such interval of the requested positive rational width? Even arbitrarily narrow replies cannot guarantee an exact answer for every real duration (C.29.2 §4.5). Seek a different comparison or agree how to handle undecided cases. Changing what counts as acceptable needs a policy decision.

Return to the plan. Trace the input to the estimate on the request or to the start and finish records. Inspect which field the service uses even when the values agree. Try planned and elapsed times on opposite sides of the limit. Identify who can notice the difference and reopen the calculation. The formula can look the same while its meaning changes. Meeting the time budget is only one condition for eligibility. Permission to proceed is separate.

#### C.2.3:16.5 - Proof-bearing algorithm

An algorithm's dependent type states a length-preservation property, and its term expresses a derivation under the chosen type theory. Inspect the property and term, then recover the required checking result. A separate HOL proof of the same stated property may be equally sufficient for the recipient. If a new task instead requires reasoning about higher equalities or a specific univalent construction, check whether the chosen apparatus can express those operations or provide the specified construction. The earlier derivation retains its rigour for the question it settled.

#### C.2.3:16.6 - Executable ML recipe

A training-and-evaluation recipe declares the inputs, parameters, operations and output interpretation needed to repeat a run. This supplies executable meaning. It does not express a proof of generalization merely because the harness is sophisticated. If the receiving use needs an empirical performance estimate, obtain the corresponding observations and inference. If it needs a formal property of the procedure, state and derive that property under a suitable model. The two continuations repair different gaps.

