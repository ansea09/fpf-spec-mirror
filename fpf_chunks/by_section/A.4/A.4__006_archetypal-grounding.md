---
chunk_kind: "child"
pattern_id: "A.4"
pattern_title: "Compare a System's Intended Design with Its Operating Conditions"
section_id: "A.4:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.4/A.4__006_archetypal-grounding.md"
commit_sha: "471664ac441f48c38a36064dddaed493e9ed5740"
heading_path:
  - "A.4 — Compare a System's Intended Design with Its Operating Conditions"
  - "A.4:5 — Archetypal Grounding"
line_start: 15622
line_end: 15669
dependencies:
  - "A.1"
  - "A.1.1"
  - "A.3.4"
  - "B.4"
  - "C.2.1"
  - "C.27"
keywords:
  - "comparison criterion"
  - "conformance"
  - "design account"
  - "discrepancy"
  - "missing basis"
  - "operating facts"
---

### A.4:5 - Archetypal Grounding

#### A.4:5.1 - One continuing pump, two selected design accounts

In this constructed case, `Pump37` operates under condition set C. A justified domain comparison uses exact flow values in L/min under those matched conditions. The available observation is 105. Account D1 requires at least 100; account D2 requires at least 110.

| Selected basis | Comparison | Bounded result |
|---|---|---|
| D1, C, minimum 100 L/min | 105 ≥ 100 | This flow requirement is met. |
| D2, C, minimum 110 L/min | 105 < 110 | Flow misses this requirement by 5 L/min. |
| D2 under C, observation under C′, with no justified translation | The comparison premise is missing. | Unresolved comparison, not a failed pump or a false design. |

Selecting D2 changes the comparison basis; it does not physically change Pump37. Editing D1 into D2 changes the account's claim content. Its historical edition relation, if claimed, must independently obtain. The discrepancy against D2 may justify a later response question, but supplies neither change authority nor a requirement to revise the design.

**What does the flow test tell us about cooling?** Under D1 the design team expects a circuit with this pump to hold a machine below its temperature limit at full load. The pump meets the flow minimum throughout the trial. The machine overheats. The load, inlet temperature and other stated conditions all match. Tracing the coolant, the team finds that some bypasses the machine. Flow at the pump did not establish delivery to the machine. The team uses the machine’s heat balance to predict its temperature from the flow through it. Can the team set the bypass so that the two accounts predict distinguishable temperatures at the same load and inlet temperature? Keep the test within the stated range of both predictions. Measure both flows and the temperature. Return to [step 1](https://fpf.tools/A.4:4).

**How much uncertainty can we accept?** Now replace the exact observation with an estimate of `105 L/min`. Its justified coverage interval is `97–113 L/min`, and the minimum requirement remains `100 L/min`. Simple acceptance accepts the point value. A selected rule requiring the entire interval to satisfy the minimum withholds acceptance because `97 < 100`. Both use the same observation. The second result does not establish that the pump delivers less than 100. This is why step 4 distinguishes an evidential limit from an established discrepancy, and step 5 leaves any response to its own authority.

To choose between the two rules, suppose only one range of readings would change from acceptance to rejection. In a model of 1,000 comparable submissions, expect one deficient pump and nine conforming pumps in that range. Tightening the rule would prevent one false acceptance at the price of nine more false rejections on average. If both rules meet the agreed risk limits and only the two error costs matter, each fixed per error, tightening saves money exactly when a false acceptance costs more than nine times a false rejection (§4, step 2).

#### A.4:5.2 - Distinguish the actual event and its next use

| Working situation | Correct exit |
|---|---|
| A pump circulates coolant while its CAD account is edited. | Compare the observed circulation of the continuing pump with the selected design claim. Check whether the edit changes that claim, its expression or both. If the question attributes the circulation to dated Work, establish that occurrence, its performer and its relation to the circulation. |
| An author cites an unchanged theorem. | Use the direct episteme-use rule for the citation; the cited theorem remains unchanged. |
| An unused pump weathers. | A.3.4 can qualify the actual material change without invented Work. If later design conformance matters, compare the resulting condition with the selected criterion. |
| A sensor measurement produces a new observation record. | Use the observation as warranted input to the comparison. Measurement and result do not by themselves establish target change. |
| A pump's internal control System performs maintenance. | A.12 distinguishes acting and changed participants. The System's identity rule can preserve the same pump; compare its relevant resulting facts if the intended use requires it. |

#### A.4:5.3 - Example of replacing two pump readings with one number

Suppose a pump must deliver at least 100 L/min at each of two scheduled checks. A meter measures both flows exactly. After the second check a recorder sends the pair to a reviewer, who has no other evidence of the flows. Could a replacement send just the mean?

At first, each flow can only be 90 or 110 L/min and every pair is possible. A mean of 100 L/min tells us that one reading was 90 and one was 110. Either check could have shown 110, but those two high readings cannot belong to the same run with this mean. We know the pump fell short even though we cannot say when. Means of 90 and 110 identify both readings. We can recover the lower of the two readings in every case, so we can still check any required minimum.

Now suppose the pump can also deliver 100 L/min and all nine pairs are possible. A mean of 100 could also come from two readings of 100. The lower of the two flows could be 90 or 100 L/min. For a required minimum of 105 we can still establish a discrepancy from this mean. For 100 we have lost both kinds of finding. The old pair (90, 110) established a discrepancy and (100, 100) established conformance.

**What should the pump recorder send?** For the original requirement send one bit saying whether both readings reached 100 L/min. To let the next engineer set any minimum, send the smaller reading (§4.2).

**Back to your comparison.** Which changes of requirement must your record accommodate? When must the recipient be able to use it? Even a full report can arrive too late if a low reading at the first check calls for immediate action.

#### A.4:5.4 - What can the device do at once?

An old record leaves two possibilities for a device. Either A alone or B alone was available. A new record allows those same two possibilities and one more in which A and B were available together. Either record leaves open whether A was available. The same goes for B. The old record established that the device fell short of a requirement for both at once. The new one leaves that question open. The old maximal sets were {A} and {B}. The new list has one maximal set, {A, B}. Neither record establishes any common function ([§4.2.1](https://fpf.tools/A.4:4.2.1)).

Suppose the replacement keeps a separate indication for each function. Each indication tells us whether the function was certainly available, possibly available or certainly absent. Both say “possibly available” for either record. That suffices for a purchaser who will ask only about one function at a time. To retain the simultaneous test too, try also reporting whether A and B could have been available together. With just these two functions that covers the remaining nonempty requirement. If separate suppliers prepare the indications, who can establish that last fact by the deadline? [Check the combinations of reports they might send](https://fpf.tools/A.6.RO:4.2).

