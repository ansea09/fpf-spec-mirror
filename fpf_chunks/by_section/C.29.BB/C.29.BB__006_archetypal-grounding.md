---
chunk_kind: "child"
pattern_id: "C.29.BB"
pattern_title: "Construct a Balance across a Boundary"
section_id: "C.29.BB:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.29.BB/C.29.BB__006_archetypal-grounding.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.29.BB — Construct a Balance across a Boundary"
  - "C.29.BB:5 — Archetypal Grounding"
line_start: 82120
line_end: 82185
dependencies:
  - "A.3.3.TR"
  - "C.11.DUA"
  - "C.29.1"
  - "C.29.2"
  - "E.18.2"
keywords:
---

### C.29.BB:5 - Archetypal Grounding

#### C.29.BB:5.1 - A transfer line changes which balance answers the tank question

The operator asks how much liquid the two tanks contain when a delivery ends. Before looking up meter totals, draw the boundary around what the operator wants counted. If the connecting line can itself hold liquid, crossing from a tank into the line is different from arriving at the other tank. A second request for everything in the installation would put that same line inside the boundary. Take one liquid at constant density. Dividing each mass by that same density lets us add volumes in litres (§4.1). At the start, tank A holds 30 L and tank B holds 10 L. During the delivery an external supply adds 12 L to A and an external outlet removes 7 L from B.

First suppose the line transfers 15 L from A to B with no change in its liquid content. Then

    A: 30 + 12 - 15 = 27 L
    B: 10 + 15 - 7 = 18 L
    A+B: 40 + 12 - 7 = 45 L.

The internal 15 L cancels. The larger balance gives the combined amount without needing that internal transfer, while the separate balances give each tank's amount.

Now change the condition: the line begins empty, receives 15 L from A, delivers 13 L to B, and retains 2 L. The results become

    A: 27 L
    B: 10 + 13 - 7 = 16 L
    line: 0 + 15 - 13 = 2 L.

The two tanks contain 43 L. Their boundary excludes the line, so 15 L leaves that boundary and 13 L re-enters. The combined tank change is 12 - 7 - 15 + 13 = 3 L. Including the line gives 45 L and recovers the five-litre increase from the external exchanges alone.

Which account can the operator use (§4.4)? With both line meters, the tank boundary gives 43 L without measuring the amount in the line. With neither meter but a reading of the final line store, subtract 2 L from 45 L. Ignoring both crossings and the store would attribute all 45 L to the tanks.

If a piston moves with the liquid without leakage in a storage chamber, no liquid crosses its moving face. At a fixed section ahead of the piston, liquid can cross while the face is still behind that section. Check which of those boundaries the flow reading refers to before using it (§4.3). Now follow an imaginary surface moving with the liquid inside the chamber. A dissolved dye can diffuse across it when the concentration gradient has a component normal to that surface. A zero reading for bulk flow relative to that surface would leave the dye balance open.

If the line's increase is known only to lie between 0 and 2 L, the final tank total lies between 43 and 45 L. This bound settles a request for at least 42 L in the tanks. The admissible 2 L retained in the line leaves only 43 L in the tanks, which refutes a guarantee of 44 L for every filling allowed here. An empty line would leave 45 L. To decide whether one unknown filling delivered at least 44 L, determine whether the line retained at most 1 L. The 42 L guarantee already holds throughout.

Reverse the question. Suppose the tank measurements show 43 L at the end and the net recorded external inflow was 5 L. Starting from 40 L leaves 2 L to account for outside the tanks. If the line began empty and could have retained 0 to 2 L, unrecorded net outflow from tanks and line together could be anywhere from 0 to 2 L, assuming exact amounts and no production or removal inside. These data rule out unrecorded net outflow above 2 L. They still permit all 2 L to be in the line. To diagnose leakage, distinguish storage and other unrecorded exchanges.

#### C.29.BB:5.2 - Sending a job back changes the stage counts without adding a job

Count accepted jobs that have not yet been completed. Each job occupies one of two stages, including any processing position in that stage. Initially A contains 6 jobs and B contains 4. Counting a completion as an internal removal means we record no second exit for it (§4.2). A different rule is needed in a vessel where a reaction consumes one substance. Its amount can drop without an outlet, even when total mass stays fixed.

During an interval, 12 new jobs arrive at A, 9 move from A to B, and 7 are completed at B. With no other arrivals, completions or membership changes,

    A at end = 6 + 12 - 9 = 9
    B at end = 4 + 9 - 7 = 6
    unfinished total at end = 10 + 12 - 7 = 15.

The two stages can report 15 unfinished jobs from the starting total, arrivals and completions before comparing their handover records. If A logged nine departures and B logged eight receipts, the total still answers the question about unfinished jobs under the stated counting rule. Nine jobs actually crossed in this case, so B's count is short by one. If a counter diagnostic establishes that B missed one receipt and counted the others correctly, its corrected total agrees with the nine transfers. To determine which jobs were received, compare identifiers and handover times or use equivalent evidence for those jobs. The two recorded totals alone leave the cause of the difference open.

A limit of 12 unfinished jobs is therefore exceeded at the endpoint. To locate the first excess or check a specified earlier time, use the event history or a bound on its prefixes.

**What capacity would cover the whole interval?** If all 12 arrivals precede the seven completions, the largest unfinished count is 22. Can the same totals fit a limit of 15? Complete the four jobs at B, move three from A and complete them at B. Three unfinished jobs remain. Admit the twelve arrivals and make the remaining six transfers. The total never exceeds 15 and must reach 15 at the end. With enough room and time at each stage, 15 is therefore the least possible peak. Keeping the first order and a limit of 15 would instead require an opening count of at most three, since the rise is twelve. Starting with ten rules it out (§4.3).

If 2 of B's remaining jobs return to A for rework before the endpoint, the stage totals become 11 and 4; the unfinished total remains 15. The extra work is consequential, but moving the same jobs changes their distribution rather than their count.

If the question instead counts separately created work orders, specify that new population and its creation rule. A parent job and two newly opened orders cannot be mixed into the earlier job count without changing its meaning. The next operations-management question may need workload or completion-time modeling in addition to this balance.

#### C.29.BB:5.3 - Two wrong local amounts can give the right total

Two computational cells store amounts 10 and 20. One step adds 5 from outside to cell A, removes 2 from cell B, and transfers 3 from A to B. Using one transfer amount gives

    A' = 10 + 5 - 3 = 12
    B' = 20 + 3 - 2 = 21
    A' + B' = 33 = 30 + 5 - 2.

Suppose A subtracts 3 but B adds 2.9. The resulting total is 32.9; the inconsistent interface updates lose 0.1 in that step. Repairing the shared amount restores the aggregate balance. Whether the transfer approximates the intended transport well remains a separate question.

Now let both sides use 2.9. The result is A'=12.1, B'=20.9 and total 33. The aggregate balance holds, but the supplied transfer of 3 requires the local values 12 and 21. The two entries for the internal transfer cancel in the sum even when both are wrong. To check the local results, compare each entry with the specified transfer.

If the cells store average densities, first multiply by their volumes to obtain the amounts. Summing unequal-volume cells' densities would test another quantity.

A total can settle a different question from the one asked (§4.1). Take two equal samples heated separately, each with the same constant heat capacity and no other changes in stored energy. The change in their combined stored energy is proportional to the sum of their temperature changes. Rises of 2 and 2 degrees, or 1 and 3 degrees, give the same sum. Only the first pair meets a limit of 2 degrees on every rise. We need more than the sum to assure that limit.

