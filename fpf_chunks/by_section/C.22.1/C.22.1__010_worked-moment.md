---
chunk_kind: "child"
pattern_id: "C.22.1"
pattern_title: "Task-family adaptation signature"
section_id: "C.22.1:9"
section_title: "Worked moment"
source_path: "FPF-Spec.md"
output_path: "by_section/C.22.1/C.22.1__010_worked-moment.md"
commit_sha: "2786c31a715796ffa75f147e62516624684f0c21"
heading_path:
  - "C.22.1 — Task-family adaptation signature"
  - "C.22.1:9 — Worked moment"
line_start: 67570
line_end: 67593
dependencies:
  - "A.15"
  - "C.19.1"
  - "C.22"
  - "C.22.1"
  - "C.24"
  - "E.10"
  - "E.16"
  - "E.23"
  - "G.11"
  - "G.5"
  - "G.9"
keywords:
  - "adaptation signature"
  - "budget-to-threshold"
  - "corridor entry"
  - "downside field"
  - "prior exposure"
  - "retention"
  - "stepping stone"
  - "task-family specialization"
  - "time-to-threshold"
  - "transfer"
---

### C.22.1:9 - Worked moment

**Changing the search itself.** Suppose a customer chooses a pair of materials. Exactly one material in stock is bad. Any material could be bad on any order. The customer sends one reliable message determined solely by the pair. Before choosing the test the technician knows only the agreed procedure, the list of possible orders and that message. The technician can then reliably test a separate sample of one material. The customer discloses the pair after the test. Knowing the pair, test and result, the technician must supply a good member of the pair.

To guarantee this, the test must concern a member of the pair. If a material outside the pair tests good, either member could be bad. With a member of the pair, supply it if good and the other if bad. All pairs sharing a message must therefore have a material in common.

For orders AB, AC and BC the early reply can be yes or no. Ask whether the pair contains A. Test A if it does and B otherwise. A service that generates only yes-or-no questions can find this solution.

**Now let the customer allow three replies.** The old question still works. Suppose the customer also adds DE. No material belongs to all three old pairs. So the technician must be able to test at least two different materials, one per order. DE requires a third option, still with only one test per order. The evaluator can now accept questions with three replies, but the old generator can never propose one. A successor could generate groups by choosing test materials instead. A covers AB and AC, B covers BC and D covers DE. Have the customer send the first letter on the list A, B, D that belongs to the pair. Check that the technician can receive any of the three letters and test the indicated material.

**Could the same technician cover all four orders?** Suppose each material requires its own test fixture. In earlier trials the supplier knew the order and fitted two fixtures, including the one needed for that order. The technician succeeded every time. Now suppose the fixtures must be fixed in place before anyone knows the order. Two cannot suffice, even with the right question. Fit A, B and D if the bench permits it. Otherwise try changing the terms. Could the technician obtain and fit the indicated fixture after the message in time for the test?

**Which restriction matters?** Change what the customer can report in the four-order problem. Suppose the customer knows which material is bad and can say whether the first member of the pair in alphabetical order is good. One bit now suffices. Once the pair is disclosed, supply the first member if the answer was yes and the other otherwise. This works even without the test result.

**Back to the acquisition claim.** Supplying that grouping would test use of instructions. If the successor must invent it, preserve the first attempt before suggesting how to group the orders. Did they change the proposals, the evaluation or both? What could they do before preparation with comparable help?

**Comparing costs of adaptation.** In a different example, two research setups, A and B, adapt to the same catalyst-search family. The declared threshold is at least 80 accepted predictions out of the same 100 held-out cases under a fixed validation rule. Both start with the same training corpus and no prior exposure to those held-out cases. Time starts when adaptation begins; the budget counts all adaptation and evaluation calls. The rule checks threshold attainment at the end of each round.

A first passes a scheduled check after 2 hours and 120 calls, B after 6 hours and 480 calls. Both finish at 85/100. The histories show what each setup spent by its first observed pass. The records alone give neither the least cost nor a budget that guarantees another pass. Suppose the supplier chose the starting configuration for A to suit this task. Could A reach the threshold in 120 calls without that help? Start before that choice and count the calls needed to make it as well. Apply the same budget boundary to B before comparing them. To conclude that either acquired the capability during adaptation, establish how it performed beforehand under comparable conditions. A failed check followed by a pass brackets the observed change at the declared checkpoints.

Now test both setups on an adjacent family, using the same 100 cases from that family before and after adaptation. A goes from 60 passes to 70. Between 10 and 40 cases now pass that previously failed. At least ten are needed for the gain, and only forty previously failed. Both limits are possible from these totals alone. Keep all sixty previous passes or only thirty. B stays at 60, consistent with gaining and losing as many as forty. To find which cases changed, match the individual results ([C.2.2:4.3](https://fpf.tools/C.2.2:4.3)). To assess what caused the change, account for repeat testing, other training and assistance (§8). Retention beyond the run and a repeatable new solution class remain untested.

If A’s prior exposure proves different, reopen the equal-exposure comparison. Keep the observed histories. Choosing a setup requires the selector’s rule.

