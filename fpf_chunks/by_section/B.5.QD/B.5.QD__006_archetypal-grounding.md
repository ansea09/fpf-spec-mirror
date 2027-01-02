---
chunk_kind: "child"
pattern_id: "B.5.QD"
pattern_title: "Develop a Question from a Result or Construction"
section_id: "B.5.QD:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.QD/B.5.QD__006_archetypal-grounding.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "B.5.QD — Develop a Question from a Result or Construction"
  - "B.5.QD:5 — Archetypal Grounding"
line_start: 56837
line_end: 56909
dependencies:
  - "B.5.MPC"
  - "B.5.RA"
  - "B.5.RR"
  - "C.11.DUA"
  - "C.39"
  - "C.40"
  - "E.10.INT"
keywords:
---

### B.5.QD:5 - Archetypal Grounding

**Can a quick check and a complete decision trade places?** Apply [§4.2](https://fpf.tools/B.5.QD:4.2) to a portable instrument built by adding modules of nonnegative mass. Some selections already exceed the mass limit. Rejecting those leaves every completable selection. Of two selections of equal mass, one is complete and within all limits. The other still needs a module heavier than the remaining allowance. A mass check cannot decide both. Suppose checking every possible completion in a finite kit fits the design review but only weighing fits the earlier screening deadline. The complete procedure can screen at the review. The early screen and the exact decision require opposite rankings. Does screening first save more work on discarded designs than it costs to weigh them all?

**What can we learn before the deadline for testing?** For example, suppose you can settle only whether P can do X. Starting at either no in the table leads you to ask about Q on Z or R on Y. Both checks would take too long.

| Method | Task X | Task Y | Task Z |
| --- | --- | --- | --- |
| P | ? | No | Yes |
| Q | No | Yes | ? |
| R | Yes | ? | Yes |

Matching predicts **yes**. Follow the links from P through Z to R and on to X. Ranking predicts **no**. Task Y puts P below Q, and even Q falls short of X.

Now suppose the service merely withheld Q for X and you have no other grounds for that no. Change it to a question mark. Rank P below Q below R. Set the minimum for Z at P’s rating and for Y at Q’s. You could set the minimum for X at R’s rating or lower it to P’s. Both choices fit the remaining evidence, yet they disagree about P on X. A no for P on X still rules out matching. A yes now leaves both rules possible.

To see what two tests together could establish, allow time to check both P and Q on X. Matching still requires P to qualify and Q to fail, since Q shares Y’s label and P cannot do Y. Ranking allows either answer for each method separately. But Q ranks above P. If P qualifies, ranking requires Q to qualify too. Start with P. After a no you can stop. After a yes, check Q. Either answer rules out one rule.

Use §4.2.1 again if the evidence for a refusal or the time available changes.

#### B.5.QD:5.1 - From a false graph claim to a construction or obstruction

An engineer represents pairwise incompatibilities by a finite simple undirected graph. The proposed claim is that connectedness suffices to divide the vertices into two groups so every edge crosses between groups.

A triangle refutes the claim. Assign A to the first group and its neighbour B to the second. The third vertex C is adjacent to both, so neither group is available. The failure concerns the universal claim, not the ability to divide any graph: a four-vertex cycle A-B-C-D-A admits groups {A,C} and {B,D}.

Follow the failed operation. Along a path, successive vertices can alternate between the two groups. Returning around an odd cycle forces its final edge to join vertices assigned to the same group. That identifies an obstruction worth seeking.

The next question is: **For a given finite simple undirected graph, can we construct the division or return an odd cycle that explains why it is impossible?** The answer form serves both allocation and diagnosis.

B.5:5.1 supplies the broader construction. Traverse each component by breadth-first search and assign groups by even or odd depth. If every edge joins opposite parities, the assignment works. An edge joining equal parities combines with the two parent paths up to their last shared vertex to give a simple odd cycle. The construction therefore answers the new question for the stated graph class.

The new procedure also works on disconnected graphs by treating each component, including isolated vertices. For a real allocation, determine which combinations the graph rules out. A restriction on three items together can leave each pair permissible. The allocation question can then require a richer model. A two-colouring that satisfies all the actual restrictions still supplies a feasible allocation. A two-colouring that violates the triple restriction leaves open whether a different allocation works.

#### B.5.QD:5.2 - From a position to a sufficient state or useful bound

**Form the question (§4.2.2).** I can locate a moving point on a line. Take two motions through the same position. I can wait and locate the point again. What could I tell now about where it will be two seconds later?

Use an inertial frame with no net force during that interval and the classical relation q(t) = q(0) + v(0)t. At q(0) = 0 the two motions can have velocities +1 and −1 metre per second. They give q(2) = +2 and −2 metres respectively. Agreement in position now leaves the prediction open.

One next question is **what information completes the state for this prediction?** Under this model, initial velocity together with position suffices. Obtaining velocity could use an available displacement over a known interval of constant velocity. A.3.3 and C.16 develop state and measurement when those contributions are needed.

Another question is cheaper if the decision only asks whether the point stays within three metres of its starting position for the next two seconds. Suppose the available information bounds the initial velocity between -1 and +1 metre per second. Then the displacement magnitude is at most (1 metre per second)t throughout that interval, so the point stays within two metres. The bound answers the decision without acquiring a more specific velocity.

The two questions support different uses. If an actuator must meet the point at a specified position, the bound can be insufficient and the state question becomes useful. If the net force becomes nonzero during the interval, revise the model and its prediction. The construction of the question has located the relevant missing contribution in each case.

#### B.5.QD:5.3 - A successful cumulative computation opens an interval question

For an array of integers, start at `S[0] = 0` and accumulate `S[i+1] = S[i] + a[i]` without overflow. Each `S[i]` sums the entries before position i. For `[2,−1,3,4]` we obtain `[0,2,1,4,8]`.

We needed only the total 8. **What else can we find quickly?** Number the boundaries 0 through n. For `0 ≤ l ≤ r ≤ n`, interval `[l,r)` contains positions l through r−1. Splitting the first r entries at l gives the interval sum `S[r] − S[l]`. The last two entries give `S[4] − S[2] = 7`.

With all the prefixes stored, each answer costs two lookups and a subtraction. Changing entry i by d adds d to every S[j] for j > i. Check that the differences, updates and resulting values also fit the arithmetic. Frequent changes raise another question. Which arrangement of data suits this mix of updates and queries?

**Suppose we inherit only sums for certain intervals.** The totals for `[0,2)`, `[1,3)`, `[2,4)` and `[0,4)` cover every entry. Each entry belongs to a different combination of intervals. What could still escape us?

Add 1 to the first entry. To preserve the first sum, subtract 1 from the next entry. Continue restoring sums. We get `[3,−2,4,3]`. All four totals still agree. Which interval could expose the change?

**Now try to generate a variant.** Suppose an editor can add or subtract 1 throughout any listed interval, as often as needed. Can we raise just the first entry by 1? Use the changes we just found as weights. Every edit preserves the alternating sum `a[0] − a[1] + a[2] − a[3]`. The proposed edit changes it.

**How can we find the hidden choice in a long list?** The common argument in §4.2 applies to arbitrary groups. Consecutive intervals also give a way to construct either the operation or the obstruction. Link the boundaries of each listed interval, separately for measurements and edits.

* **Path from l to r.** Each step contributes the prefix at arrival minus the prefix at departure. Intermediate prefixes cancel. Add intervals traversed to the right and subtract those traversed to the left. On measurement links combine the sums. On edit links apply the signed changes. To see their combined effect at one entry, give each boundary a mark of 1 if it lies to the right of that entry and 0 otherwise. Each step adds the arrival mark minus the departure mark to the entry. The net change is 1 inside `[l,r)` and 0 outside.
* **No path.** Mark r and every boundary reachable from r with ones and all others with zeros. At each entry take the right mark minus the left. The differences sum to zero over every listed interval and to 1 from l to r. They give the hidden changes or the weights of §4.2.

Thus for unrestricted integers and these operations alone, a path is necessary and sufficient. Here odd and even boundaries are separate. Reading `[0,1)` distinguishes the arrays. Allowing that edit enables every interval edit. For instance, lower the first entry and raise both to raise just the second.

Label connected groups by following links from each unvisited boundary. Keep the first link to each new boundary to recover paths. Can we edit every interval whose sum we can find? If each measurement link has an edit path between its ends, replace every step by such a path. A link without a path gives a counterexample. Exchange drawings to test the converse. Both hold exactly when the groupings agree.

To gain all intervals from c groups, add available links joining still separate groups. Each can remove at most one separation, so c−1 successful joins are necessary and sufficient. If the available links run out first, some consecutive boundaries remain separate.

With increases alone a path requiring subtraction can fail as an edit. For arbitrary groups even the arithmetic matters. From all pair sums of three integers, halve the sum of the three totals and subtract the opposite pair to find each entry. Yet adding or subtracting 1 on a pair always changes the grand total by an even number.

