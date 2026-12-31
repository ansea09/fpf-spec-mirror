---
chunk_kind: "child"
pattern_id: "B.1.5.CM"
pattern_title: "Construct and Qualify a Composite Method"
section_id: "B.1.5.CM:5"
section_title: "Archetypal Grounding — C-EC-Release-v2"
source_path: "FPF-Spec.md"
output_path: "by_section/B.1.5.CM/B.1.5.CM__007_archetypal-grounding-c-ec-release-v2.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "B.1.5.CM — Construct and Qualify a Composite Method"
  - "B.1.5.CM:5 — Archetypal Grounding — C-EC-Release-v2"
line_start: 49070
line_end: 49118
dependencies:
  - "A.3.1"
  - "B.1.5"
  - "B.1.5.EW"
  - "B.1.5.RS"
  - "C.32.MWA.PP"
keywords:
---

### B.1.5.CM:5 - Archetypal Grounding — `C-EC-Release-v2`

The EC-417 project proposes `C-EC-Release-v2` as a whole for safety-relevant release coordination.

A waits for signed evidence before integration. B2 integrates from a versioned provisional edition, then compares it with the signed one. Assigning most preparation to the supplier can bring the safety engineer’s work within the peak limit ([C.32.MWA.PP §5.3](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c32mwapp53---possible-future-alternatives-a-b-and-b2)).

The proposed account states:

| Whole position | Proposed content |
| --- | --- |
| intended result | a release-authorizable evidence and integration state for one safety-relevant change |
| situation family | internal or supplier-originated hardware/software changes with versioned provisional or signed pinout evidence |
| invariant | on every route, obtain signed evidence before safety closure and authorization to release. Before closure reconcile the exact evidence edition used with the integration bundle and link the safety clauses to the applicable implementation revisions and verification results. After early integration on provisional evidence, allow for rollback, compare the two editions, repeat affected checks and perform any newly needed ones before closure |
| participants | identified `M-HW-Verify`, `M-SW-Integrate`, `M-Supplier-Approve`, and `M-Release-Authorize`; candidate reconciliation accounts remain separate |
| permitted variation | A only before integration. After early integration under B2, enter R if signed evidence is missing at the agreed `D-8` checkpoint. With the signature present but comparison or verification incomplete, withhold release and check feasibility and authority for any rescheduling. No R on that ground. |
| bounds and stops | confidentiality, human authority, at most `3.20 h` of safety-engineer work for this release per day (40% of eight hours), including verification and rework, signed evidence before closure and rollback within one hour until `D-1` |
| reidentification | compare the intended result, the invariant above, the status of each contribution as an identified method or a proposal, which evidence editions count for each use, who may decide what and when to stop, and the A/B2/R alternatives. A material change to any of these calls for a different account |

The four participant Methods are identified, but the proposed whole is not. Their co-use and the proposed order do not establish that they are Method parts. The relation sets therefore remain proposed:

- provisional-evidence integration at `D-21` and signed-evidence reconciliation at `D-8`;
- signed evidence and accepted safety result before release authorization;
- supplier preparation responsibility for `1.60 h` under B2;
- separate safety and release authority;
- PLM, rig, and provider-access conditions; and
- description correspondences from evidence version through integration bundle and verification result.

**What makes the proposal testable?** The WorkPlan covers up to three trials. Assignments, permission and authority for EC-417 cover only their stated uses and windows. Recheck coverage for each later release. At `D-21` the safety reviewer judges the entry evidence before the release decider chooses the branch. A stop before entry leaves no trial to count. Each use of an AI suggestion requires a fresh human review, even reuse in R. [The full EC-417 application, §16.9.5](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#fpfreference1695---5-build-the-repertoire-and-criteria-without-preselecting-an-architecture) distinguishes the grant, the dated decision, the exercise and its evidence.

**What if integration has already happened?** The team cannot go back to A. Withhold release on entering R and preserve the evidence and integration history. Work back from `D0` to check whether comparison, affected verification and fresh safety and release decisions can still fit. Count actual work and what remains on each day. Check any further board and rollback under FPF.Reference §16.9.8. Record whether the team retained, reversed or repeated integration. End R and AI support by `D0`. If closure is unresolved, withhold release and seek the authorized next slot. For later non-AI work apply FPF.Reference §16.9.5, including separate occurrence grounds and a new WorkPlan where coordination needs one.

**What failed?** Stop immediately on a breach of confidentiality, assignment, permission or authority. Reject a late AI action or an unsupported claim of later Work. Apply the series rule separately. Count an entered B2 trial once for a capacity failure, a supplier-pinout/integration-bundle mismatch failure or entry into R. Keep every reason. A successful recovery can save the release and still leave a failed trial.

After two distinct failed trials the authorized response is to return B2 for revision or reject further use. Check the mandate for that decision across releases (FPF.Reference §16.9.8). It grants no authority to revise or to accept safety evidence. To revise, establish which proposed connection failed. Identifying the whole Method remains a separate question (A.3.1).

#### B.1.5.CM:5.1 - Finish a Design Comparison Before a Trial Is Available

Suppose an earlier design use asks whether a designer can compare two proposals for release coordination. For each proposal, establish when the team needs signed evidence, what it must keep confidential and when it can wait (A), integrate early (B2) or enter recovery (R). The sources support that account, but whole identity and composition relations remain unresolved, and the team has no rig access, allocated effort or trial window. Return the traceable prospective account with those identity and relation limits. The receiving designer can compare the proposals and finish that question on the available content.

If the assignment is instead to devise a release procedure, start from what the release decider must establish at closure. Early integration from provisional information leaves a possible difference from the signed edition. Work back to the need to detect that difference, determine which checks it affects and supply their results before authorization. Use §4.1 to identify the observations still usable in that comparison. Repeat every check required at closure even where its result is predictable. Waiting for signed evidence can remove the provisional-to-signed comparison while changing the time available for integration. Choose an arrangement that satisfies the applicable time, access and authority conditions. State which evidence can be supplied from outside the Method and which verification the proposed rule requires within it.

A later opportunity with useful obtainable observations can warrant implementation or a trial and its coordination plan. The already selected three-release case above retains its WorkPlan, observations and stops.

#### B.1.5.CM:5.2 - Can we reuse a result after a change to the test generator’s inputs?

The team’s test generator uses the approved specification unless it finds a local rule that takes precedence. On this run it found none and used the delay limit in the specification. Adding an override can change the generated test even though the approved text is intact. By §4.1 the earlier negative finding was one of the inputs. Run the search with the override in place. Which test inputs and expected answers would the generator now supply? If only the latter changed and the program ran independently of them, compare the recorded responses again. If the program itself changed, establish which responses carry over separately.

Suppose the override lowers the permitted delay from ten seconds to eight. It leaves the stimulus and the program’s response unchanged. A recorded nine seconds changes the decision from pass to fail. A record that says only “passed” leaves the new decision open. Both seven seconds and nine would have passed. Recover the earlier timing or derive what that run established. Otherwise leave its revised verdict open. A new trial may answer a question about the current version. Run it if required or if its expected contribution warrants the cost (§4.1).

