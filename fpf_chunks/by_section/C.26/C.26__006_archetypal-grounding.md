---
chunk_kind: "child"
pattern_id: "C.26"
pattern_title: "Quantum-Like Modeling Lens"
section_id: "C.26:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.26/C.26__006_archetypal-grounding.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.26 — Quantum-Like Modeling Lens"
  - "C.26:5 — Archetypal Grounding"
line_start: 75002
line_end: 75063
dependencies:
  - "A.10"
  - "A.15"
  - "A.19"
  - "A.3"
  - "A.6"
  - "A.6.3.CSC"
  - "A.6.3.RT"
  - "A.6.P"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.18"
  - "C.19"
  - "C.25"
  - "C.26.1"
  - "C.26.1-C.26.3"
  - "C.26.2"
  - "C.26.3"
  - "E.17"
  - "E.17.EFP"
  - "E.24.PUB"
  - "E.8"
  - "E.9"
  - "F.9"
keywords:
  - "QL-NQ"
  - "QL-lite"
  - "QQ equality"
  - "incompatible probes"
  - "instrument update"
  - "minimal admissible output"
  - "order effect"
  - "probe frame"
  - "quantum-like"
  - "source-loss coarsening"
  - "state export"
---

### C.26:5 - Archetypal Grounding

If publishing a measure can change the work it measures, what would justify using it in the next decision? For example, a reliability dashboard says "Ready" after a new readiness metric is published. Before publication, teams treated incidents as local triage. After publication, they change priorities to satisfy the metric, while unmeasured recovery work gets delayed.

The delivery system, teams, dashboard, incident-handling cycle, and release decision form one operational situation. The dashboard is not only a window; it is part of the work ecology because it changes attention, escalation, and behavior.

The ordinary account uses C.16 and A.15 for the metric and changed work, A.10 for evidence use, and B.3 only if the release-assurance question is current. Its useful result is to treat the dashboard as evidence affected by publication and behavior, not as a passive readiness read. No surviving contextual-model obstruction is supplied, so this case returns without QL wording.

A large state-space model is too expensive for triage, so the team uses four typed operational states. Use the direct modeling and state-abstraction method to establish the retained distinctions, loss, bounded use, and reopen trigger. Reduction to four states does not activate C.26; a named residual contextual-model obstruction would be a separate premise.

**What difference does the corrected reading make?**

| False reading | Repair | Consequence for the decision |
| --- | --- | --- |
| Dashboard passively shows release readiness. | The dashboard reports the recorded checks. Examine whether publication also changed how the work was performed or recorded. | Use checks that bear on the release decision. If reporting practices changed, establish which readings remain comparable. |
| Workshop discovered the boundary. | Establish whether the workshop record contains a proposal or a decision by participants authorized to settle the boundary for this use. | An agreement can govern the cases within its scope. To establish earlier use, or the workshop’s effect on practice, examine the relevant work. |
| Service is healthy because latency is green. | The latency reading meets its bound. The service commitment also covers the currency of information shown to customers. | Check that condition before confirming the joint commitment. A verified breach already settles a decision requiring both. |
| Summary preserves architecture state. | Trace a connection the next team needs through the original design and the summary. For a handover, derive who, if anyone, must retry a failed payment and under what conditions from the summary and the rules available to the team. Compare with the duty in the design for each failure covered (§4.5). | Use it where the retained distinctions support the receiving decision; consult or reconstruct omitted detail when that decision depends on it. |

Did the service meet all release checks at the end of week W? The recorded decision to reprioritize work after publication and the work log showing its enactment during W explain the change of priorities (C.16 and A.15). To decide about release, match the timestamped results to the required checks at the required times. One failure settles this joint rule. Confirm a pass when every required condition is supported. Where both verdicts remain possible, look for evidence of the condition that could change the answer.

#### C.26:5.1 - Matching local distributions can still block a joint model

In this constructed mathematical example, a modeler wants to export three specified pair-measurement distributions as one probability distribution over binary variables A, B and C. Only the pair measurements AB, BC and AC are available in the stipulated model. The proposed export requires each repeated variable to have one shared meaning and value across its two pair accounts; this is an explicit assumption of the comparison, not an inference from a repeated label.

The following probabilities are stipulated model inputs, not observed frequencies:

| Pair | 00 | 01 | 10 | 11 |
| --- | ---: | ---: | ---: | ---: |
| AB | 1/8 | 3/8 | 3/8 | 1/8 |
| BC | 1/8 | 3/8 | 3/8 | 1/8 |
| AC | 1/8 | 3/8 | 3/8 | 1/8 |

Each row sums to one. Each variable has probability 1/2 of either value in both accounts where it appears. Every local outcome is possible, so checking only allowed assignments leaves all eight binary triples available. These local checks do not establish a joint probability law.

Use C.29 for the declared mathematical correspondence and C.29.1 for the proposed transfer: projecting the joint distribution onto each pair must recover that row. The missing comparison is whether any such joint distribution exists. This is the probabilistic global-section question in [Abramsky and Brandenburger, §§2.4–3 and 4.3](https://arxiv.org/pdf/1102.0264). A measurement or cross-context meaning claim would separately need its C.16 or F.9 basis.

**Derive the obstruction.** For one binary triple, let D count unequal pairs. If all three values agree, D = 0; otherwise one differs from the other two and D = 2. Every probability distribution on triples therefore has E[D] ≤ 2. The supplied pair accounts instead require

    E[D] = P(A != B) + P(B != C) + P(A != C)
         = 3/4 + 3/4 + 3/4 = 9/4.

Thus no nonnegative joint probability distribution reproduces all three rows under the stated identification. This is a probabilistic no-global-section result; it does not say that no individual triple is locally possible.

**Use the result.** Keep the pair accounts separate and reject the proposed joint export. A statistic needing that joint law remains unsupported. Changing the pair laws, the shared-variable assumption or the requested statistic reopens the comparison; adding a joint table without that change cannot repair it. The construction establishes no observed probe effect, physical quantum realization or empirical adequacy.

**Compare an unobstructed case.** Give each of the six nonconstant triples probability 1/6 and give 000 and 111 probability zero. Every pair then has probabilities (1/6, 1/3, 1/3, 1/6). These revised local laws have the displayed joint model. Pairwise availability alone therefore does not activate C.26.

The first useful result here is the exact obstruction to the live joint-export proposal. Ordinary probability theory or C.29.1 can supply the same argument; use an already adequate argument directly without an extra QL note. The C.26 contribution is this named contextual-model comparison, not a claim that QL is the only or faster way to compute it.

**Agreement on pairs can still leave a choice open.** Now give each of the four answers on each pair probability 1/4. A uniform draw from 000, 011, 101, 110 reproduces every pair. So does a uniform draw from 111, 100, 010, 001. Each pair occurs once in each list. Suppose one action pays one unit for an even number of ones and nothing otherwise. The other pays half a unit for sure. The first list favours the first action, the second list the other. The extreme probabilities for an even count are zero and one. To decide, we could ask how often the count is even, if we can obtain that information without altering the procedure (§4). Recovering the entire law is unnecessary.

#### C.26:5.2 - When would a third question settle more than a second?

Suppose A always gets yes when first. B gets yes half the time when first. The probabilities of two yeses are 1/2 in AB and 1/4 in BA. A fixed pair of answers cannot give both. The projective model can. Start on the yes axis of A and put the yes axis of B at 45 degrees to it in a plane. Each switch then gives the other yes with probability 1/2 after either answer. In AB the disagreement probability is 1/2. In BA the observed yes then no accounts for 1/4. To reach 1/2, no then yes must account for another 1/4. **Among those who first said no to B, half should say yes to A.** A rule that always answers yes to A after that no fits the same screened results and predicts all of them will.

Asking the previously omitted question can distinguish those two predictions. Now let the ordinary rule also give yes to half of that group. It can remember the first answer and give it again on the third question. Even complete two-question tables would leave these accounts tied.

Apply §4.6 to **no on A and yes on B**. In AB this has probability zero because A always gets yes first. In BA its probability is 1/2 − 1/4 = 1/4. Both facts are already available under screening. The lower bound on a change of answer is 2(0 − 1/2)² = 1/2 and the upper bound is 1/2. Under projection, half of all starts in each three-question order must give a change. With faithful recall none will. To test the difference, keep the start comparable and continue to the third question after either answer. An observed sample proportion still needs an uncertainty assessment. A well-supported rate of change below one half would challenge this update rule without choosing between other possible instruments.

**Can we rule out the model before asking again?** In another proposed pair of screened tables let a = 0.92, u = 0.90, b = 0.45 and v = 0.37. AB allows disagreement from 0.02 to 0.10 and BA from 0.08 to 0.63. The QQ equality alone still allows 0.08 to 0.10. But a repeat would have to change with probability at most 2 × 0.10 × 0.90 = 0.18. The two observed probabilities of two yeses require at least 2(√0.90 − √0.37)², about 0.232. No repeat rate can meet both requirements. If these are the exact probabilities for the stated procedure, another question is unnecessary for this rejection (§4.6).

