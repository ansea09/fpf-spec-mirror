---
chunk_kind: "child"
pattern_id: "C.22.1"
pattern_title: "Task-family adaptation signature"
section_id: "C.22.1:9"
section_title: "Worked moment"
source_path: "FPF-Spec.md"
output_path: "by_section/C.22.1/C.22.1__010_worked-moment.md"
commit_sha: "4f2ece17f0a03994781037126715cf2840540941"
heading_path:
  - "C.22.1 — Task-family adaptation signature"
  - "C.22.1:9 — Worked moment"
line_start: 67516
line_end: 67555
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

**Example of changing the search itself.** A customer requests a pair of materials. Exactly one material in stock is bad, possibly any one on each occasion. Before choosing a test the technician knows only the procedure, possible pairs and one reliable message determined by the pair. They can test a separate sample of one material reliably. The customer then names the pair. Supply a good member.

Test a member. Supply it if good, the other otherwise. Testing outside could return “good” with either member bad. So every pair sharing a message must contain the test material.

**For AB, AC and BC**, ask whether A occurs. Test A if yes, B otherwise. A generator limited to yes-or-no questions suffices.

**Now allow three replies.** The old solution still works. Can the successor now build every assignment of tests? In pair order three successful designs use

`B C B`, `A A B` and `A C C`.

Try keeping each repeated choice (C.39.SMS §4.3.4). **A C B** needs three replies because each reply selects one test. To generate any deterministic assignment, choose a member per pair, group pairs by that test and send its name. This attains the minimum reply count, the number of distinct tests. Change a generator limited to two replies and any evaluator still rejecting three.

**What if this still fails?** Suppose the generator always chooses the higher member in one strict ranking. All three designs are possible with `B>C>A`, `A>B>C` or `C>A>B`. Any two comparison results fit some ranking. A C B would require `A>B>C>A`. Inspect proposals before filtering. If the ranking binds, try letting specialists name tests independently. If the generator already emits it, find who stops it (§7.1, C.40 §4.2.1).

**When must even the old solution change?** Add DE. Keeping A C B takes four replies now. Free to choose again, we need two test options for AB, AC, BC since no material is common to all three, and another for DE. Send the first applicable name from A, B, D. Can the technician receive it and perform that test?

Suppose each test needs its own fixture. Knowing the pair, a supplier always managed with two fixtures by fitting the right one. Fixing them before anyone knows the pair takes at least three. Fit A, B, D if possible or check whether the message leaves time to fit the indicated fixture.

**Change what the customer can report.** If they know the bad material, one bit suffices even without testing. Is the alphabetically first member good? On disclosure supply it if yes, the other otherwise.

**Back to messages determined by the pair.** One specialist per pair chooses either test. Agree on the code after their choices but before the request. How many replies suffice for **every** design? Mark both tests in each pair’s row, one column per test. Independent choices need four. A C B D uses four and naming the tests suffices (C.39.SMS §4.6.1).

Under one ranking, join paired materials. In each connected component the lowest never wins. Start with any one lowest and repeatedly rank a neighbour above those ranked. Each addition wins a pair. The maximum across rankings thus equals materials minus components, here three. Fixing fixtures before the specialists choose takes all five under either rule. Each could win.

**What if a request offers more than two possible tests for the one permitted trial?** Keep one strict ranking. Each request takes its highest test. To maximise the number of distinct winners, build the ranking lowest first. Rank a starting set in any order, then repeatedly rank the sole unranked test of any request. It wins that request. If we finish, only starting tests can go unchosen. Conversely, start with all nonwinners of any ranking. Add the winners lowest first, each via a request it wins. The maximum is therefore the number of tests minus the smallest sufficient starting size.

Try an empty start. When stuck, some remaining test must join the start. Try each in turn. Drop starts as large as the smallest success so far. On a finite table this can take exponential work. If interrupted, count winners in any completed ranking for a lower bound. For an upper bound cover all permitted choices with as few rows and columns as possible ([C.39.SMS §4.6.1](https://fpf.tools/C.39.SMS:4.6.1)). Any cover gives an upper bound.

**Back to acquisition.** To see whether the successor can redesign the selection rule, ask for more distinct winners than one ranking permits. First establish that independent choices can meet the request with the available replies and fixtures. Did the successor invent the assignment, change the generator or revise the evaluation? What could they do before preparation with comparable help? Keep the first attempt before suggesting how to group pairs or what to try. Check what the successor still had to devise if someone supplied the design.

**Comparing adaptation costs.** In a different example, setups A and B adapt to one catalyst-search family. Require at least 80 accepted predictions on the same 100 held-out cases under a fixed rule at round end. Both start with the same corpus, neither previously exposed to these cases. Count time from starting adaptation and all adaptation and evaluation calls.

A first passes after 2 hours and 120 calls, B after 6 hours and 480 calls. Both finish at 85/100. These are observed costs to first pass. Neither minimum cost nor a budget guaranteeing another pass follows. Could A do it in 120 calls without a supplier choosing its configuration for this task? Start before that choice and count its calls too, for both setups. To infer acquisition, establish prior performance under comparable conditions. A failure followed by a pass brackets the observed change between checks.

**Transfer?** Use the same 100 cases of an adjacent family before and after. A rises from 60 to 70 passes. At least ten former failures now pass and at most all forty. Either fits. Retain sixty or thirty earlier successes respectively. B stays at 60 yet might have gained and lost forty. Match individual results (C.2.2:4.3). For causes account for repeated testing, other training and help (§8). Retention beyond the run and a repeatable new solution class remain untested.

If A had different prior exposure, reopen that comparison. Keep the observed histories. Choosing a setup requires the selector’s rule.

