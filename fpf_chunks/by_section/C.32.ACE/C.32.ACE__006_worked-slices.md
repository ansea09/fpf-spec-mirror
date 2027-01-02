---
chunk_kind: "child"
pattern_id: "C.32.ACE"
pattern_title: "Architecture Characteristic Eval Programs"
section_id: "C.32.ACE:5"
section_title: "Worked slices"
source_path: "FPF-Spec.md"
output_path: "by_section/C.32.ACE/C.32.ACE__006_worked-slices.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.32.ACE — Architecture Characteristic Eval Programs"
  - "C.32.ACE:5 — Worked slices"
line_start: 91055
line_end: 91080
dependencies:
  - "A.10"
  - "A.15.1"
  - "A.15.2"
  - "A.19"
  - "A.19.CPM"
  - "A.2.6"
  - "A.3.1"
  - "A.3.2"
  - "A.6.1"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.16.P"
  - "C.25"
  - "C.32"
  - "C.32.ACS"
  - "C.32.HCS"
  - "C.32.MLAO"
  - "C.32.PAD"
  - "E.13"
  - "E.22"
  - "E.23"
  - "G.5"
keywords:
  - "architectural fitness functions"
  - "architecture-characteristic eval program"
  - "comparison input"
  - "current-architecture evaluation"
  - "eval result"
  - "measurement boundary"
  - "missing-data policy"
  - "monitoring"
  - "parity frame"
  - "proxy risk"
---

### C.32.ACE:5 - Worked slices

**How much time is left for a cold start?** A team compares two designs for substitutability, evidence reuse and latency subject to a safety constraint. The latency test starts at receipt of a request and ends with delivery of the correct result. Include startup. The operating limit is 100 ms inclusive. On one design, under the specified workload, a warm request takes at most 70 ms and a cold start adds at most 10 ms. Together the bounds give 80 ms. Even if the second bound lapses, a bound of 20 ms extra would suffice. With the warm bound still in force, even 30 ms extra fits the limit. Check each changed interface for evidence reuse and establish the other criteria for the same design. Repeat for the other design. If the operator chooses the mode, include every mode left open.

**A change passes the functional test.** The reply is still correct. The architect predicts that both bounds will hold after this change if the design is followed. The team computes the margin as 100 ms less elapsed time and checks for a negative margin. A cold request takes 106 ms under the specified conditions. The margin is −6 ms. Which earlier ground has ceased to apply?

**Our response time passed the test. Can we add another step?** The design called for one lookup. A trace shows two, so the prediction for one lookup leaves the 106 ms result open. Suppose the team restores the single lookup and verifies that the implementation now follows the design in every respect relevant to the prediction. A cold request under the specified conditions now takes 96 ms. The margin is 4 ms. This request passes the 100 ms test and contradicts the predicted bound of 80 ms. Check the two component bounds and whether they cover the entire path.

Suppose the new step adds exactly 6 ms in sequence and leaves the rest unchanged. We need at most 94 ms for the rest. For the 96 ms request the total would be 102 ms. Suppose instead that 96 ms is only a reading with an error of at most 2 ms either way. It allows 94 to 98 ms for the rest. It still settles the present test and refutes the prediction. For the proposed change, 100 and 104 ms are both possible if both endpoints are attainable. If the design can take more than 94 ms for the rest under even one allowed condition, the addition defeats a guarantee of at most 100 ms. The reading alone leaves open whether that can happen. Look for a bound on the rest or an admissible violation. If a measurement can settle what remains open, choose its conditions and precision accordingly.

Return to the single lookup without the extra step. If the request instead takes 103 ms end to end even with one lookup under the assumed conditions, enforcing the lookup rule alone will not repair this case. Reconsider the prediction behind that rule. To extend a pass to every request we need a bound or coverage of the full range ([§4](https://fpf.tools/C.32.ACE:4)).

**Changing the promise.** For a different promise that every applicable request finishes in under 100 ms, one verified 240 ms request in the required operating conditions violates the promise. A computed 240 ms case in the design model defeats that model’s guarantee if the case is admitted. A claim about the installation needs grounds connecting the case and the response to that installation. For a requirement that at least 95 percent of this period’s requests finish in under 100 ms, a complete period of 99 requests at 50 ms and one at 240 ms passes. With a known total below 20, a single slow request defeats the 95 percent requirement, since it accounts for more than five percent. With 20 or more requests and the remaining times unknown, it can leave the verdict open. Keep the operating requirement when exploring alternatives. A candidate that fails it can still help explain the resource or interface trade-off. A different requirement needs a decision by whoever can change the commitment.

**One forbidden dependency, again.** A structural rule forbids static references from billing to private catalogue tables. Count each distinct source–target pair once. One old reference to a private price table is tolerated until removed. A patch removes it and adds a reference to a private discount table. The total stays at one. Compare the source and target of each reference with the exception. The patch fails the check for new violations. Apply just the removal instead. The exception lapses. Restoring the price reference later would then fail too. A scan of static references alone leaves open which calls the running system can make ([§4](https://fpf.tools/C.32.ACE:4), step 6).

**BIM digital twin.** The operator must be able to withdraw a filter along its prescribed service path. Compare two proposed placements against the same as-maintained geometry and the same clearance requirement. Both show an access hatch. In one, a fixed beam crosses the filter’s required travel, so that placement fails the modelled access test. An unobstructed service path can settle the clearance row for the other placement. To rely on the result for the installed room, establish that the geometry used for the test still describes it.

**Method-family architecture.** A review-Method family has ACS rows for evidence reuse and change reach. If source wording also says “role substitutability,” use `E.10.ROLE` and `C.32.ACS` to bind the exact recovered subject and predicate—such as substitutability among local system-role kinds under A.2.7, not among holders or assignments—before ACE evaluates it. A separate C.25 bundle covers teachability. ACE defines a batch evaluation over three Method variants. One variant loses on teachability but reveals a reusable evidence relation; C.32 may use it as a stepping stone.

If the comparison asks whether a learner can design a review, determine which criteria, alternatives and checks the teaching material already supplied. For independent design, check what an earlier attempt and the record of help already establish. For a new assessment, give the learner the work and the commission, leaving the design choices under assessment open. Obtain the learner’s proposal before suggesting what to look for or showing others’ designs. Establish which choices the learner made and on what grounds. Choosing correctly among supplied alternatives can demonstrate their use. A design the learner developed and justified, with its available help recorded, provides evidence for that part of the design claim. The three Method variants in the evaluation alone establish no learning effect.

**Can the workflow refresh its evidence?** Two AI workflows with different tool access answer the same tasks correctly from the same records. Both could be using old copies. Trace each workflow’s access, retrieval rule and use of a record through to the answer due. Could a permitted revision change the required exact answer while leaving the deciding agent’s information unchanged at that point? That defeats a guarantee. If several answers would do, can the agent obtain one justified throughout the cases still open? For a past response, check retrieval and decision records from that occasion. If these leave the version open, a new response need not reveal it. To compare how the workflows now handle a change, use any sufficient evidence or, if needed, compare responses to the same consequential revision supplied through each usual source under comparable conditions (§4, step 6). Trace which version each actually used before crediting the update. This comparison leaves latency across the workload, control over tool use and rollback to their own checks.

**Hospital escalation.** A hospital escalation team has ACS rows for decision latency, accountability clarity, and evidence custody. Any source “role continuity” or “role-boundary” criterion first goes through `E.10.ROLE` and `C.32.ACS`, which binds the exact subject and predicate—such as continuity of assignment occurrences and their holder Systems, or a boundary among exact participant relations. ACE evaluates two recovered architecture variants under the same incident scenarios and handoff evidence window. Test the required staffing coverage and safety constraints in both, including any shift change that could leave an escalation unattended. The result can feed comparison or the next synthesis pass; staffing choice remains with the receiving decision pattern.

