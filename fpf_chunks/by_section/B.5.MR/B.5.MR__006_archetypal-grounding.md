---
chunk_kind: "child"
pattern_id: "B.5.MR"
pattern_title: "Compare Models by Refinement and Abstraction"
section_id: "B.5.MR:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.MR/B.5.MR__006_archetypal-grounding.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "B.5.MR — Compare Models by Refinement and Abstraction"
  - "B.5.MR:5 — Archetypal Grounding"
line_start: 55376
line_end: 55419
dependencies:
  - "B.1"
  - "B.5.FM"
  - "B.5.TC"
  - "C.2.1"
  - "C.37.MM"
keywords:
---

### B.5.MR:5 - Archetypal Grounding

**What can a stricter recorder specification still guarantee?** A temperature recorder specification requires regular readings at a fixed interval of either one or two minutes. Requiring one minute preserves the units, clock and operating conditions. It retains the one-minute design and excludes two minutes. This is strict refinement for the question about permitted intervals. Conversely the earlier specification is an abstraction that still guarantees a reading in every hour of continuous operation. A program that accepts exactly one minute or two minutes as fixed settings can test a setting while leaving both choices open. A spoken instruction requiring one minute can rule out the second choice. Did the recorder comply last night? Match the times at which the device took readings to the required intervals on its clock. Could a missing entry be a failure to record or transmit a reading that was taken? Seek evidence at the device if the received report leaves this open.

Two recorders must use the same interval. Specifying their ranges independently retains (1,1) and (2,2) and adds (1,2) and (2,1). This strict abstraction preserves hourly coverage but loses agreement. To guarantee agreement, retain the shared setting and leave its value open. What if two designers separately fix the first interval at one minute and the second at two? Each restriction refines a separate specification, but together they leave no design satisfying the agreement clause. Return to [§4.2](https://fpf.tools/B.5.MR:4.2) for the comparison and [§4.2.2](https://fpf.tools/B.5.MR:4.2.2) for what to retain.

**Now design a reporting method.** A supplier offers periodic recorders with intervals `p ∈ {2,3,4}` minutes. Specify which to accept and set one fixed report interval q of one to six whole minutes. Readings and reports start together at time zero. Each report must coincide with a reading. We can skip readings.

The first report after time zero requires q to be a multiple of p. This also suffices for every repeat. The shortest common interval for all three would be 12. How much choice can we leave the supplier? With q = 4 we retain {2,4}, and with q = 6 we retain {2,3}. These are all the maximal ranges. No permitted q is divisible by both 3 and 4. Any range missing either fits inside one of the two.

Suppose the scheduling tool offers only multiples of three minutes. It can still produce the second design. To keep both 2 and 4, only q = 4 would work. To recover that option, find where the three-minute rule entered generation and who can change it. Selecting again from the same output cannot give you q = 4.

Instead suppose the tool offers only 3 and 4. Now {3}, previously contained in {2,3}, is maximal alongside {2,4}. Retaining only the old maximal ranges and dropping the one we lost would hide this way to accept a three-minute recorder. Return to [§4.2.1](https://fpf.tools/B.5.MR:4.2.1) whenever the available methods change.

**Has the site narrowed the choice or abandoned a duty?** A work method screens requests under a criterion and then refers unresolved ones for a second judgement. A local revision adds a deadline to the referral while preserving the screening rule. A referral after the deadline was admissible under the earlier timing rule and now falls outside the local prescription. A second revision silently accepts some requests previously requiring referral. Compare that changed decision with the original rule before relying on it. An excellent record of one compliant case cannot settle the claim for the newly admitted cases.

To compare the local method with methods at other sites for their screening and referral duties, return to the prescription without the local deadline. It is an abstraction if every performance permitted by the local prescription satisfies it and at least one such performance is possible. The referral duty remains; the local deadline no longer follows. Removing that deadline from the model does not withdraw an actual site's deadline or establish that its workers performed the referral. Those are different assertions needing their own grounds. Use [§4.3](https://fpf.tools/B.5.MR:4.3) again if the question changes from a prescription to a performance.

#### B.5.MR:5.1 - Does the stock total settle the issue?

A certified stock total determines how much is owned at close of business. Two distributions compatible with that total can allow different quantities to be issued at a branch. For issue, the crate must be there and available at collection time. This tells us what to check. Finding out where the crates actually went takes evidence about their movements (C.39.SA:4). Return to [§4.2.1](https://fpf.tools/B.5.MR:4.2.1) for the assertion the branch needs before accepting a collection order.

#### B.5.MR:5.2 - Which timing requirements could we drop together?

Return to the two recorders in §5. Each can take readings at one- or two-minute intervals. The specification requires both to run at one minute and also states that they must run at the same interval. We want the recorders to keep taking readings at equal intervals. With any two of the three requirements in force, their intervals still have to agree. Dropping the agreement clause together with the first recorder’s one-minute requirement lets the first run at two minutes while the second runs at one.

Apply [§4.2.2](https://fpf.tools/B.5.MR:4.2.2). The pair (2,1) violates the first recorder’s requirement and the agreement clause. The pair (1,2) violates the second recorder’s requirement and the agreement clause. These are the only ways to disagree. Keep either the agreement clause alone or both one-minute requirements. Both choices are minimal by inclusion. The first also admits (2,2), so it leaves more freedom. Writing the two one-minute requirements as one sentence would not change the comparison.

Can we switch from (1,1) to (2,2) under the agreement clause? If we may alter only one interval at a time and they must always agree, either first move breaks the rule. A single control that changes both together lets us switch. The same two designs are admissible in both cases. To decide whether the recorders themselves can [change over together](https://fpf.tools/C.31.IA:4.2), check what must work during the transition.

#### B.5.MR:5.3 - Which transfer does the total determine?

“I am using the two buffers’ **combined stock as an abstraction of their separate stocks** to find how much room a receiver needs for both.” Assume nonnegative stocks in the same additive units as the receiver’s usable capacity. Both transfers are lossless and finish before anything leaves. Nothing else enters or uses that capacity. Adding the two amounts identifies all distributions with the same sum. Every split of 6.4 units then requires the same 6.4 units of free capacity. Leaving the split open admits no new answer to this capacity question. For a transfer from the first buffer alone, that total supplies only an upper bound when any split is possible. Adding the quantities in the model leaves the material where it is. See MMP.Reference:4.1 for the transfer conditions. To apply [§4.3](https://fpf.tools/B.5.MR:4.3), identify why equal sums call for the same amount of free capacity in the receiver. A common additive measure, full delivery and absence of intervening outflow are what make the sum answer the first capacity question.

#### B.5.MR:5.4 - Which claim does a delivery record settle?

An L0 model that identifies a delivery can contain its planned arrival. To decide whether that delivery met its deadline, use evidence that relates its arrival to the deadline in force. An authenticated indication that it arrived before the cutoff can settle the decision even when its exact arrival time remains unknown. To decide whether a scheduling rule at L2 guarantees all its deadlines, examine why the rule covers every permitted schedule. One admissible schedule that misses a deadline defeats the claim that every permitted schedule meets its deadline. For a target of at least 95 percent on time, establish which deliveries count in the specified population and period. With a positive known count, the target is met if the number on time reaches or exceeds 0.95 times that count. If only some statuses are known, try counting the unresolved deliveries first as late, then as on time. When both bounds settle the same verdict you can give it. Otherwise find the deliveries with unknown status. Look for time records or restrictions on how many could have arrived late. Check what remains possible. With no eligible deliveries the fraction is undefined. A calculation using the rule can check its consequences while leaving open who designed it. Carry the result to the decision through the grounds for that particular inference in C.39.QR:4.2–4.3. Return to [§4.3](https://fpf.tools/B.5.MR:4.3) when the claim changes.

#### B.5.MR:5.5 - How much has the choice narrowed?

Suppose a pump design permits either of two speeds with either of two impeller materials. For the inquiry “Which speed and material combinations may we supply?”, one model fixes the speed alone and another fixes the material alone. Each strictly refines the original. A permitted design on either branch can violate the other branch’s restriction. Both branches leave two combinations open, and their refinements are incomparable. Apply [§4.2](https://fpf.tools/B.5.MR:4.2) at the same physical scale.

Two workshops adopt an L2 rule for inspecting impellers. Consider the first workshop. If it adds no restriction, the L1 model records the adoption but the workshop uses the L2 rule unchanged. If the rule permits a check at either site, specifying the first site excludes the second answer to “Where may this check take place?” If the rule instead requires inspecting the impeller at both sites, dropping one inspection abandons an obligation. Return to [§4.3](https://fpf.tools/B.5.MR:4.3) to locate the choice.

