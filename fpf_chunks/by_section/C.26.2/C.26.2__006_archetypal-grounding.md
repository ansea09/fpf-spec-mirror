---
chunk_kind: "child"
pattern_id: "C.26.2"
pattern_title: "Enacted Distributed State Evidence"
section_id: "C.26.2:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.26.2/C.26.2__006_archetypal-grounding.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.26.2 — Enacted Distributed State Evidence"
  - "C.26.2:5 — Archetypal Grounding"
line_start: 76250
line_end: 76295
dependencies:
  - "A.10"
  - "A.15"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.26"
  - "C.26.1"
  - "C.26.3"
  - "E.17.EFP"
  - "F.9"
keywords:
---

### C.26.2:5 - Archetypal Grounding

To infer a coordinated response from several teams’ actions, look for the connection among those actions during the period in question. In this incident example, the independently identified incident-response System includes Release, Support and Operations teams. Between 14:00 and 14:30, their deployment logs show non-critical releases held, support-routing records show incident traffic redirected, and rollback artifacts are prepared. No written freeze decision is found for that interval. Later survey answers about whether "we had decided to freeze release" conflict.

The bearer is that incident-response System during the stated half-hour. Preparing rollback and changing support routing are observed work; logs, messages and artifact records make those actions inspectable. The observations are not replaced by the later survey.

The incident coordinator can report the three actions as consistent with freeze preparation during this half-hour. To report a coordinated response, use work records that connect them. For example, one incident entry could link the release hold to the request to redirect support traffic and to the rollback prepared for the held deployment. Check who supplied the link and what it records. A common incident tag assigned afterwards could group independent responses. Evidence that teams acted on an instruction linking their tasks would support coordination even if the actions occurred in sequence. A claim that all three teams were ready together has a different test: a trustworthy joint observation can establish readiness at its recorded instant. To report readiness throughout the half-hour, establish how long it held.

An unwritten directive, playbook, shared alarm or dashboard effect remains a rival explanation; the case does not establish a separate causal mechanism. If a playbook fully explains the actions needed by the receiving use, retain that ordinary account.

If a next-day plan relies on the posture persisting, obtain the additional support for that later window. The half-hour reading supplies neither persistence nor release-readiness assurance.

**Could the coordinator have started the rollback?** For this incident require a hold, support rerouting and preparation for the held version, all in force together. Suppose execution records tie all three to the same instruction and confirm that they held at 14:18. This establishes coordination and readiness at that instant. Three survey answers saying that each happened during the half-hour would also fit preparation after the hold ended.

Now suppose that, before receiving the records, the coordinator had just two opportunities to issue a start, at 14:10 and 14:18. The coordinator must issue it once while all three teams are ready. Delivery is immediate. The teams cannot defer an early start. In one possible course they are ready only at the first opportunity, in the other only at the second. Until 14:20 the coordinator has only a display that is identical in both courses. A usable occasion exists on each course, yet the coordinator can neither safely start at 14:10 nor safely wait. The later record settles which course occurred.

One trustworthy indication at 14:10 of whether all three are ready then would suffice if these are the only two courses. It tells the coordinator to start or wait. If readiness could also disappear before delivery, check each order through receipt and use again (§4.7). Before asking the small team for a further report, check what the request could disclose about individual responses and how it might affect the next one.

#### C.26.2:5.1 - Which team needed the compatibility result?

One team tests compatibility and another measures performance. A shared morning list and independent checks could yield the same afternoon list of joint successes as screening by the first team. Suppose only passing proposals advance under screening. Pick a proposal that passed compatibility and went on to performance testing. If performance testing started before the compatibility result existed, that result could not have admitted the proposal. It could still have affected a later choice. A later start alone leaves both accounts open. For a proposal that failed, a performance test on that same version would rule out strict screening regardless of the time. If the test never started, we still need to find out why.

Now the scheduler’s trace shows a compatibility verdict read and used to admit work. That establishes use by the scheduler. The performance team sees only the filtered queue. Each entry used to name the version tested. A team member once left out the version and sent just the product name. The recipient recovered the tested version from a local index. To distinguish a workaround from a change in routine, inspect the next job with two candidate versions. Did both teams agree to rely on the index and actually use it, or did they resume sending the version? Use §4.3.1 to trace what travelled with the work.

**Which change could we keep?** For a controlled comparison, use the same ten requests for each pairing. Each requires the release version tested for compatibility. Count how many versions can be identified in time. With a product name alone, the original team can recover all ten versions from its index. A replacement team has access to the right index entry for only six. No other source can identify the other four in time. Both can use explicit version numbers.

| Performance team | Send product and version | Send product alone | Change in versions identifiable in time |
| --- | ---: | ---: | ---: |
| Original | 10 | 10 | 0 |
| Replacement | 10 | 6 | −4 |

Starting at the top left, either change alone leaves all ten versions identifiable. Changing the rule with the replacement leaves four unidentified. Its effect differs by −4 − 0 = −4. If all ten jobs are required, retain the version in the handoff or restore timely access for the replacement. To claim actual completion, follow the identified versions into the tests. A successful lookup establishes only that the team could select them.

#### C.26.2:5.2 - How much can the observations support?

| Case | Supported C.26.2 reading | Near miss or neighboring-pattern handoff |
| --- | --- | --- |
| Incident release freeze | Teams stop releases, prepare rollback evidence, redirect support work and change escalation. | A clear command can explain the freeze. It changes what may be inferred about spontaneous agreement, not whether the observed freeze occurred. |
| Service-mesh throttling regime | Route changes, saturation traces, retry patterns and on-call routines show a coordinated throttling state under policy P. | A controller rule may adequately explain the same state. Reuse that account when it answers the receiving question. |
| Market expectation shift | Pricing, support inquiries, partner messages and risk notes move together after a public signal. | A shared stimulus can account for parallel movement without establishing changed expectations or coordination among participants. Preserve only the supported claim and the bearer's established kind. |
| Team "already decided" posture | Backlog changes, review comments and assignments can establish what the team is doing. The same pattern may follow a standing rule or a newly adopted decision. | For a claim about the practice, use the traces covering it. For a claim that the team made a decision, establish who could decide and what they did, or leave that history open. |
| Survey of culture | Survey answers conflict, but work traces show a stable escalation habit. | Treat the survey as a probe and state any export loss in its answers. Check them against the work. |
| Dashboard-following organization | Teams coordinate around the public metric after it becomes visible. | The induced pattern can still be an enacted-state claim. Use `C.26.1` when the metric's output is being taken to describe an unaffected state. |

Return to §4.10. In the market case, were the prices quotes or prices of completed trades? To report a change in transaction prices, establish which trades took place and when. To attribute a shift of expectation to participants, seek evidence of what they anticipated and how this entered their choices. A common public signal could have produced independent changes.

