---
chunk_kind: "child"
pattern_id: "C.2.3"
pattern_title: "Formality of an Episteme"
section_id: "C.2.3:16"
section_title: "Worked examples"
source_path: "FPF-Spec.md"
output_path: "by_section/C.2.3/C.2.3__017_worked-examples.md"
commit_sha: "d3212970e4c6348277db705d37a2d7ec3b9ef787"
heading_path:
  - "C.2.3 — Formality of an Episteme"
  - "C.2.3:16 — Worked examples"
line_start: 57042
line_end: 57075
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

#### C.2.3:16.3 - Safety controller

A controller and plant model express discrete transitions, continuous evolution and the obligations connecting them. A proof of an invariant in higher-order logic can satisfy a requirement for an explicitly derived invariant under those assumptions. A checked dependent-type development can satisfy the same requirement. Choose between adequate options by compatibility, available proofs and application cost through C.19.2; there is no general requirement to replace HOL with a supposedly higher foundation. If the plant-assumption evidence is weak, retain that limitation even when the derivation is fully checked.

#### C.2.3:16.4 - Decision policy

A policy says that a request exceeds budget if its planned duration exceeds thirty minutes and meets this condition otherwise. For plan *p* with nonnegative real duration write `meetsBudget(p) iff plannedMinutes(p) ≤ 30`. This fixes the budget condition. **How can we automate it and later change the ceiling?**

Suppose plans specify whole seconds *s* exactly. Compare *s* with 1,800. For a revised limit of *c* rational minutes compare *s* with `floor(60c)`, using arithmetic that can hold the operands and result. For a plan that already exceeded 30 minutes, a lower limit needs no new calculation. For a plan that passed, the old verdict cannot distinguish 29 from 30 minutes if the new ceiling is 29. A service retaining *s* and accepting new limits can answer both questions. The recipient might depend on that service.

If instead the service rounds to the nearest second, 1,800 can represent both 1,799.9 and 1,800.1 seconds. The same program now accepts a plan the policy rejects. For a whole-second limit, ask the supplier to round the original duration **up** instead. The rounded duration exceeds the limit exactly when the unrounded duration does.

What if the supplier guarantees only an interval containing the duration and can give any such interval of the requested positive rational width? Even arbitrarily narrow replies cannot guarantee an exact answer for every real duration (C.29.2 §4.5). Seek a different comparison or agree how to handle undecided cases. Changing what counts as acceptable needs a policy decision.

Return to the plan. Has the input changed from planned to elapsed time? Who can notice and reopen the calculation? The formula's printed shape can survive a change in meaning. A budget verdict supplies only one eligibility condition. Permission to proceed is separate.

#### C.2.3:16.5 - Proof-bearing algorithm

An algorithm's dependent type states a length-preservation property, and its term expresses a derivation under the chosen type theory. Inspect the property and term, then recover the required checking result. A separate HOL proof of the same stated property may be equally sufficient for the recipient. If a new task instead requires reasoning about higher equalities or a specific univalent construction, it changes the apparatus requirement. That new requirement does not retrospectively make the earlier sufficient derivation less rigorous.

#### C.2.3:16.6 - Executable ML recipe

A training-and-evaluation recipe declares the inputs, parameters, operations and output interpretation needed to repeat a run. This supplies executable meaning. It does not express a proof of generalization merely because the harness is sophisticated. If the receiving use needs an empirical performance estimate, obtain the corresponding observations and inference. If it needs a formal property of the procedure, state and derive that property under a suitable model. The two continuations repair different gaps.

