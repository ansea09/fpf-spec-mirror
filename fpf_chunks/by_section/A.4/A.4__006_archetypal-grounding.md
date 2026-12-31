---
chunk_kind: "child"
pattern_id: "A.4"
pattern_title: "Compare a System's Intended Design with Its Operating Conditions"
section_id: "A.4:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.4/A.4__006_archetypal-grounding.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "A.4 — Compare a System's Intended Design with Its Operating Conditions"
  - "A.4:5 — Archetypal Grounding"
line_start: 15915
line_end: 15962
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

**What does the flow test tell us about cooling?** Under D1 the design team expects a circuit with this pump to hold a machine below its temperature limit at full load. The pump meets the flow minimum throughout the trial. The machine overheats. The load, inlet temperature and other stated conditions all match. Tracing the coolant, the team finds that some bypasses the machine. Flow at the pump did not establish delivery to the machine. The team uses the machine’s heat balance to predict its temperature from the flow through it. To test the explanation, keep load and inlet temperature fixed. Compare two predictions, one using pump flow as though it all reached the machine, the other using only the flow through the machine. Within the supported range, look for a bypass setting where the difference would exceed the uncertainty of the comparison. For an authorised trial under those conditions, measure both flows and the temperature. Compare the observed temperature with both predictions, allowing for the uncertainty. It may fit both or neither. Return to [step 1](https://fpf.tools/A.4:4).

**How much uncertainty can we accept?** Now replace the exact observation with an estimate of `105 L/min`. Its justified coverage interval is `97–113 L/min`, and the specified minimum flow remains `100 L/min`. Simple acceptance accepts the point value. A selected rule requiring the entire interval to satisfy the minimum withholds acceptance because `97 < 100`. Both use the same observation. Check what coverage the interval promises. A coverage interval can leave possible values outside it (§9), so treating it as a list of everything the flow could be would overstate the evidence. The second result does not establish that the pump delivers less than 100. This is why step 4 distinguishes an evidential limit from an established discrepancy, and step 5 leaves any response to its own authority.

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

**What should the pump recorder send?** For the original flow test send one bit saying whether both readings reached 100 L/min. To let the next engineer set any minimum, send the smaller reading (§4.2).

**Back to your comparison.** Which other limits or tests might someone have to apply to the same run? For each comparison, what must the recipient learn from the record and by when? Even a full report can arrive too late if a low reading at the first check calls for immediate action.

#### A.4:5.4 - What can the device do at once?

An old record leaves two possibilities for a device. Either A alone or B alone was available. A new record allows those same two possibilities and one more in which A and B were available together. Either record leaves open whether A was available. The same goes for B. The old record established that the two could not have been available together at the time in question. The new one leaves that question open. The old maximal sets were {A} and {B}. The new list has one maximal set, {A, B}. Neither record establishes any common function ([§4.2.1](https://fpf.tools/A.4:4.2.1)).

Suppose the replacement keeps a separate indication for each function. Each indication tells us whether the function was certainly available, possibly available or certainly absent. Both say “possibly available” for either record. That suffices for a purchaser who will ask only about one function at a time. To retain the simultaneous test too, try also reporting whether A and B could have been available together. With just these two functions that covers the remaining nonempty combination. If separate suppliers prepare the indications, who can establish that last fact by the deadline? [Check the combinations of reports they might send](https://fpf.tools/A.6.RO:4.2).

