---
chunk_kind: "child"
pattern_id: "B.3"
pattern_title: "Is This Claim Supported for This Use? — Trust and Assurance Calculus"
section_id: "B.3:6"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/B.3/B.3__007_archetypal-grounding.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "B.3 — Is This Claim Supported for This Use? — Trust and Assurance Calculus"
  - "B.3:6 — Archetypal Grounding"
line_start: 51655
line_end: 51696
dependencies:
  - "A.10"
  - "A.15.1"
  - "A.17"
  - "A.18"
  - "A.2.4"
  - "A.2.6"
  - "A.21"
  - "A.22"
  - "A.6.1"
  - "B.1.5"
  - "C.16"
  - "C.16.Q"
  - "C.2.1"
  - "C.28"
  - "C.29"
  - "E.17"
  - "E.24.PUB"
  - "F.10"
  - "G.11"
  - "G.5"
  - "G.6"
keywords:
---

### B.3:6 - Archetypal Grounding

#### B.3:6.1 - Calculated case: two necessary independent conditions

Target claim: “The protection function succeeds on a demand.” Assurance use: a bounded reliability argument for a named design decision.

The domain model requires both sensor detection and actuator response. Separate tests alone cannot establish independence on a shared demand. Each has estimated probability `0.9` under the same stated demand class and qualification window. Under the declared independence assumption, the joint probability is:

```text
0.9 × 0.9 = 0.81
```

On the independence assumption, treating `min(0.9, 0.9) = 0.9` as the joint probability would overstate it. Even with unknown dependence, joint success cannot be more likely than either necessary event. On these marginal estimates its probability is at most `0.9`. For a more demanding decision, establish the dependence or obtain other sufficient bounds. A different question asks how many items a series of stages can pass per hour. If every item must pass every stage, each capacity bounds throughput from above. To use the smallest capacity as the rate itself, show how to run all stages together at that rate, with the required inputs, timing and transfers (§4.4).

Return to the protection function. Success requires both events, so its probability is at most `0.81` under the stated model and estimates. This rules out a required minimum above `0.81`. For a minimum of `0.80`, the assessor needs to bound the remaining failures. If the probability that both events occur and the function still fails is at most `0.01`, the model gives a lower bound of `0.80` for success. With no such bound, the upper bound alone leaves that acceptance open. To claim equality with `0.81`, establish zero probability of failure with both conditions present. For a decision about the actual design, establish how well the estimates and the dependence assumption apply to its demand class, including uncertainty that could change the decision.

#### B.3:6.2 - Routed-away case: dashboard status

“The dashboard approves launch.” Which decision does it display? For example, `GD-17` records that release candidate R passed the gate. Apply A.21 and the release or permission rule. If the display identifies no decision, approval remains unresolved. Neither question calls for assurance.

#### B.3:6.3 - Episteme credibility with a compact result

An engineer wants to use model edition M’s prediction of response Y in a reversible design comparison. The validation compared predictions with observations over the required region. Its error bounds meet the comparison’s tolerance.

Return `supported-for-use` for this comparison within that region and validity window. Cite the claim, validation, A.2.4 first-use classification and direct support relation, A.10 provenance path and expiry condition. A correction to the validation reopens the dependent conclusion. Insufficient coverage or tolerance calls for a narrower or unresolved result. Release, safety and operation remain open. Here the engineer can inspect the inference through `basisRefs` without knowing who performed the validation.

To design the assessment for future comparisons, ask what the prediction must decide. For a strict ranking, a predicted advantage greater than the absolute error bound on the difference establishes its sign. A common offset cancels. For an absolute limit that offset can matter. Check whether the validation covers the quantity and range needed in each case (B.3.3 §3.3, worked case in §9).

Suppose the comparison is useful only if results arrive before the design meeting. The accuracy evidence alone leaves timeliness open. Check the timing under the very conditions for which the error bound holds (§4.4).

**Which validation can we cite?** For the original error claim suppose two laboratories have independently provided adequate validations and the rule accepts either. We learn that exactly one was withdrawn without any adverse finding. The notice leaves both identities possible. The error claim still has support under that rule. We cannot name a particular report as current. To meet an additional requirement to supply a current validation by name, recover the identity in time. If the two validations relied on the same calibration and that calibration is withdrawn, check both arguments again (§4.8).

#### B.3:6.4 - Order-sensitive Method case

An assurance argument relies on a manufacturing sequence whose result can change when two steps are reversed. To establish what a specified order would achieve, recover the order, any applicable joins and the rule that gives their consequence. For a claim about an actual batch, an applicable final inspection may answer directly. To establish how the batch was produced, use A.15.1 to identify the relevant work, its order and its contribution. To establish which steps are constituents of one reusable Method, use B.1.5.

Use A.22 only if a separately selected organization contributes another needed premise; then identify its constituents, obtaining relations, applied constraints and use frame. The assurance result cites only the results and structure it relies on.

**Was the warning about the original sequence justified?** The two operations require 40 and 30 minutes of the same operator’s exclusive attention, with no shared work. The original plan allows one hour and requires both in that hour. Under these terms 70 minutes of work cannot fit. The team then moves the first operation to an earlier shift and succeeds. This leaves the original calculation intact. To credit the warning for the change, ask what the team would have done without it (§4.8).

**Can a passing test hide a wrong boundary?** A service takes the running program’s answer as the reference answer. Suppose the rule for admission calls for a strict inequality. The program accepts equality and the service reports no discrepancy. Apply the admission rule directly to the boundary input and compare the verdict with the program’s raw answer. Any revision that still accepts that input under the same rule repeats the error, even if it too passes the copied test (§4.9).

