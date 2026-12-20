---
chunk_kind: "child"
pattern_id: "C.22.1"
pattern_title: "Task-family adaptation signature"
section_id: "C.22.1:9"
section_title: "Worked moment"
source_path: "FPF-Spec.md"
output_path: "by_section/C.22.1/C.22.1__010_worked-moment.md"
commit_sha: "ec1bd0cc4847a8e611ef8a69feb65b2bb674d0ec"
heading_path:
  - "C.22.1 — Task-family adaptation signature"
  - "C.22.1:9 — Worked moment"
line_start: 67600
line_end: 67633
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

**Now allow three replies.** The old question still works. Suppose the technician wants to test A for AB, C for AC and B for BC. Can the successor design the question? Before the pair is disclosed, each reply must lead to one test. Two replies cannot select three different tests.

Work backwards. Choose a member to test for each pair. Group the pairs by the test chosen and send its name. This generates every deterministic test assignment possible here, up to how the replies are worded. The minimum number of replies for an assignment equals the number of distinct tests it uses. If the generator can propose only yes-or-no questions, change how it forms questions or use another generator. An evaluator that still rejects three replies must change too.

**When must even the old solution change?** Return to supplying any good member of the pair. The technician is free to choose the tests again. Add DE. Keeping the three assignments just requested would require a fourth reply. The three original pairs share no material, so they need at least two tests to choose from. DE needs a third. The customer can send the first member of the list A, B, D that belongs to the pair. The technician still makes one test. Can they receive all three replies and perform the indicated test?

**Could the same technician cover all four orders?** Suppose each material requires its own test fixture. In earlier trials the supplier knew the order and fitted two fixtures, including the one needed for that order. The technician succeeded every time. Now suppose the fixtures must be fixed in place before anyone knows the order. Two cannot suffice, even with the right question. Fit A, B and D if the bench permits it. Otherwise try changing the terms. Could the technician obtain and fit the indicated fixture after the message in time for the test?

**Which restriction matters?** Change what the customer can report in the four-order problem. Suppose the customer knows which material is bad and can say whether the first member of the pair in alphabetical order is good. One bit now suffices. Once the pair is disclosed, supply the first member if the answer was yes and the other otherwise. This works even without the test result.

**Whose choices must the code allow?** Return to messages determined by the pair alone. One specialist per pair chooses either test independently. Agree on the code **after** seeing their choices, before the order. Count distinct tests for that design. How many replies suffice for **every** design? Mark both materials in each pair’s row ([C.39.SMS §4.6.1](https://fpf.tools/C.39.SMS:4.6.1)). For AB, AC, BC and DE four replies naming the tests suffice. A, C, B, D require four.

**Keep every mark.** Now a lead sets one strict ranking. Everyone picks the higher member. A, C, B would put A above B above C above A.

How many replies cover **all rankings** if we can adapt the code to each? In any finite list join materials paired together. In each connected component the lowest never wins. Rank any one lowest there, then repeatedly add a neighbour of those ranked, above them. Every addition wins a pair. Subtract the number of components from the number of materials. Here ABC and DE give three replies. Under either rule, fixing **fixtures** before anyone chooses still takes all five. Each could win.

**Back to the acquisition claim.** Supplying the assignment of a test to each pair would test use of instructions. If the successor must invent it, preserve the first attempt before suggesting how to group the orders. Did they change the proposals, the evaluation or both? What could they do before preparation with comparable help?

**Comparing costs of adaptation.** In a different example, two research setups, A and B, adapt to the same catalyst-search family. The declared threshold is at least 80 accepted predictions out of the same 100 held-out cases under a fixed validation rule. Both start with the same training corpus and no prior exposure to those held-out cases. Time starts when adaptation begins; the budget counts all adaptation and evaluation calls. The rule checks threshold attainment at the end of each round.

A first passes a scheduled check after 2 hours and 120 calls, B after 6 hours and 480 calls. Both finish at 85/100. The histories show what each setup spent by its first observed pass. The records alone give neither the least cost nor a budget that guarantees another pass. Suppose the supplier chose the starting configuration for A to suit this task. Could A reach the threshold in 120 calls without that help? Start before that choice and count the calls needed to make it as well. Apply the same budget boundary to B before comparing them. To conclude that either acquired the capability during adaptation, establish how it performed beforehand under comparable conditions. A failed check followed by a pass brackets the observed change at the declared checkpoints.

Now test both setups on an adjacent family, using the same 100 cases from that family before and after adaptation. A goes from 60 passes to 70. Between 10 and 40 cases now pass that previously failed. At least ten are needed for the gain, and only forty previously failed. Both limits are possible from these totals alone. Keep all sixty previous passes or only thirty. B stays at 60, consistent with gaining and losing as many as forty. To find which cases changed, match the individual results ([C.2.2:4.3](https://fpf.tools/C.2.2:4.3)). To assess what caused the change, account for repeat testing, other training and assistance (§8). Retention beyond the run and a repeatable new solution class remain untested.

If A’s prior exposure proves different, reopen the equal-exposure comparison. Keep the observed histories. Choosing a setup requires the selector’s rule.

