---
chunk_kind: "child"
pattern_id: "B.5.RA"
pattern_title: "Recover an Argument for Use"
section_id: "B.5.RA:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.RA/B.5.RA__006_archetypal-grounding.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "B.5.RA — Recover an Argument for Use"
  - "B.5.RA:5 — Archetypal Grounding"
line_start: 54838
line_end: 54968
dependencies:
  - "B.5"
  - "B.5.MPC"
  - "B.5.RC"
  - "B.5.RR"
  - "C.2.8"
  - "C.37"
keywords:
  - "distinguishes ordinary access to knowledge from expertise"
---

### B.5.RA:5 - Archetypal Grounding

#### B.5.RA:5.1 - Understanding why the sum of odd numbers is a square

Consider this compressed argument: “The sum of the first n positive odd numbers is n²: the sum and the square start at zero, and both increase by 2n+1 when n increases by one.” The statement concerns every nonnegative integer n. A reader recognizes the formula but needs to explain the steps compressed in that reason.

Write S(0)=0 and S(n+1)=S(n)+(2n+1). The identity (n+1)²−n²=2n+1 explains the equal increments.

Recover the general transition. Assuming S(n)=n² for an arbitrary nonnegative integer n gives:

S(n+1)=S(n)+2n+1=n²+2n+1=(n+1)².

The temporary assumption is the induction hypothesis. It supports the successor step. Together with S(0)=0, that step establishes the statement for every nonnegative integer by induction.

For n=3, the sum is 1+3+5=9. Adding the next odd number, 7, gives 16. This instance makes the equal-increment operation visible. The argument's reach comes from the arbitrary n, the base value and the induction rule.

A square drawing gives another way to follow the increment: grow an n-by-n square with a row of n cells and a column of n+1 cells. That adds 2n+1 cells. The drawing and algebra expose the same increment under the counting interpretation.

For the sum of n odd terms beginning at 3, remove the first term from the longer sum. This gives S(n+1)−1=n²+2n. For four terms, 3+5+7+9=24. If the only question was 1+3+5, direct addition would have sufficed.

**Now ask a design question.** A procedure must add the first n positive odd numbers, each once. Did the proof force the designer to add them in increasing order? Any order gives the right final total. But suppose that after k additions the total must already equal k². The k smallest terms attain that sum. Replacing any of them by a term from outside this group strictly increases it. So those k terms must come first, in some order.

Mark zero, n and each intermediate position at which the square total is required. The sets forced at consecutive marks tell us exactly which terms go between them. Permute those terms freely. Every resulting order works and every valid order arises this way. A block of length d allows `d!` orders (d choices, then d−1, down to one), so multiply the factorials of the block lengths. For example, with n = 4, requiring 4 after two steps and 16 after four allows `2! × 2! = 4` orders, including 3, 1, 7, 5. Requiring the square at every step forces increasing order.

**Back to the argument.** It was the square total at every step that forced the order. If only the recorded totals at positions two and four survive, even perfect agreement there cannot establish which order the procedure used. Was the incoming list already sorted, did the procedure sort it, or did someone sort the record later? Compare the input and the emitted order before any editing. If the input was already sorted, matching output leaves open whether a sorting step ran. That claim needs evidence of the step itself.

#### B.5.RA:5.2 - Understanding a drawing-recovery argument

A team needs to open an archived engineering drawing for reuse. Someone argues that the drawing is recoverable because three backup copies exist.

Recover the method behind that conclusion. For the encrypted-backup route, the needed contributions are readable stored data, an available way to decrypt it and a decoder for the drawing format. Their joint use produces a readable drawing. Having more copies addresses loss of stored data, while all three may share one decryption key.

Suppose the key is unavailable. The backup count leaves the decoding route incomplete. The next useful question is whether the key can be recovered or another usable copy obtained. The recovered argument identifies that missing prerequisite.

Now suppose a separate plaintext copy in a readable format is available. That gives a different route to the drawing and permits the team to continue without recovering the encryption key for this use. The original encrypted route remains conditional.

The result is a usable recovery choice or a focused request for a missing contribution. A later claim that the opened drawing describes the present equipment requires identifying the installation and date, then comparing the features relied on in the drawing with the fitted parts and their actual connections. If these cannot be checked, keep that claim open. For now, the file-opening argument answers the immediate recovery question.

#### B.5.RA:5.3 - A projection argument with two grounds and one shared condition

A seminar organizer receives the message: ‘The slides should display correctly. Dana says the projector is compatible, and yesterday's rehearsal worked.’ The organizer needs to decide whether another display test is needed before using projector P with laptop L and adapter D. The relevant technical claim C is: **the current PDF can be displayed at 1080p by this setup**.

**Construct the offered argument.** Ask what ‘compatible’ and ‘worked’ mean here. Suppose Dana maintains these projectors and reports that the setup used for yesterday’s rehearsal, with P, L and D at those settings, can display the current PDF at 1080p. Separately, the organizer inspected all pages of that PDF during the rehearsal and found them displayed correctly at 1080p. To use either ground for the planned showing, establish condition S: the relevant equipment, PDF and settings from the rehearsal will apply there.

The expertise and the assertion work together in the first reason. Neither ‘Dana is an expert’ alone nor an unattributed compatibility sentence supplies that reason. As an observation of the current PDF displayed by P, L and D, the successful rehearsal gives the organizer a second basis for the next showing if S holds and the technical judgement treats this test as adequate for that use. It is not a deductive guarantee of future operation.

The following outline is an argument map. Braces group premises used together; arrows mean support for C, not physical causation or event order.

```text
R1: {Dana has relevant expertise; Dana says the rehearsal configuration can display this PDF at 1080p; S}
    --expert-opinion inference--> C
R2: {the organizer saw every page of this PDF displayed correctly at 1080p on P/L/D; the technical assessment accepts that trial as adequate for this use; S}
    --applicable rehearsal result--> C
```

R1 and R2 are separate grounds, but they share S. R2 is not merely another report of Dana's judgement.

**Question the ground.** A colleague asks, ‘Did Dana assess this adapter, or just the projector's ordinary input?’ Dana replies that her message was shorthand: she knows P and L but had assumed that D was compatible. This answer removes the claimed coverage of her assessment. Mark the objection at R1's asserted scope and its use for C. The resulting conclusion is not ‘the slides cannot display’. R2 supplies the observed result for P/L/D. If that rehearsal is an adequate technical basis for this modest use and S holds, the organizer can use C on R2 alone. The map records why losing one reason need not lose the conclusion.

**Revise after a common condition changes.** Before the seminar, D is replaced by D2. B.5.RR follows the changed configuration through both uses of S. The rehearsal remains evidence about D, and Dana's statement supplies no assessment of D2. C for the new setup is unresolved. Test the new setup or obtain an applicable technical account. If restoring D, check whether the earlier grounds still apply. Repeating the old reports cannot establish compatibility with D2.

Suppose a test with D2 then shows that the current PDF is not displayed under the intended settings, after the operator checks the connections and follows the equipment's setup instructions. This is a new opposing observation for that tested setup. The organizer can report that the attempted display failed and return to technical diagnosis; the observation alone does not identify which component caused the failure.

**Decide whether another test is needed.** If the organizer may rely on a successful rehearsal of the current PDF and unchanged setup, the observed rehearsal meets that condition. If the seminar requires a fresh test after an adapter change, replacing D made such a test due. The failed trial with D2 supplies its outcome. To display the slides, the organizer can now restore the earlier configuration if still available and permitted, or arrange a working alternative. A return to D also changes the adapter and triggers the same test requirement where it applies.

Choosing between venues is a further decision. Even a working projector could be needed for another booked session. If the organizer must also choose the venue, compare the available arrangements, their consequences and costs through PSDA.5/.6/.8. The decision about needing another test can stand on its own.

#### B.5.RA:5.4 - From an ambiguous message to a conditional venue argument

An amateur theatre group is choosing a room for a complete three-hour rehearsal on Friday evening. It receives this message:

> Use the school hall on Friday. If it is free, we can rehearse there together. Noor says it is; she manages the bookings. We missed last week because the band had the hall. Paying for the studio would be a waste.

**Begin with possible readings.** “Free” could mean unbooked or without a hire charge. “It is” could refer to either meaning, and “we can rehearse” might concern some rehearsal rather than the complete three-hour session. The opening recommends a venue; it does not itself justify that choice. The conditional in the second sentence supplies a proposed relation between availability and rehearsal feasibility. It does not establish availability.

A first sketch that puts “the hall is free” and “we can rehearse” into two boxes as asserted facts has strengthened the text. A sketch that puts every remaining sentence directly under “use the hall” hides how the recommendation is supposed to follow. Two more faithful readings remain: the message could argue from available space or from avoiding a hire charge. The booking role makes the first reading plausible, but does not prove which meaning the speaker intended.

Ask the organizer what was meant. Suppose the reply is: “I meant unbooked for our Friday rehearsal. Noor told me there was a free slot. I was explaining last week's cancellation, which we all already know about.” This supports the availability reading and identifies the “because” sentence as an explanation of the accepted cancellation. Keep that explanation as context; it supplies no evidence that the hall is available this Friday. The reply does not establish the slot's duration or the relative cost.

**Extract the claims without filling the gaps.** To justify the full rehearsal we need a stronger conditional than the message clearly supplies. If the hall is unbooked for the required Friday session, can the group complete all three hours there? Noor is reported to have said there is a free slot. Managing the bookings gives a reason to treat her as able to know the booking entries, not as an expert on every condition of a rehearsal. Recovering her statement's scope is necessary before using it for the three-hour claim.

The sentence about waste suggests a practical choice: avoid paying for an alternative when an adequate option exists and the payment buys no relevant advantage. It does not mention past investment or abandoning an earlier undertaking. A sunk-costs scheme therefore adds the wrong premise. The question is which present and future differences make the studio expense unnecessary.

A provisional structure makes the missing intermediate result and grounds visible. Braces below group co-premises. “Reported” retains attribution; “proposed implicit” identifies a reading supported by the waste remark but not confirmed. Arrows mean the indicated support.

```text
{Noor manages the bookings; Noor is reported to say a slot is free}
    --ordinary knowledgeable-source inference-->
    A: a Friday slot is available (its hours remain unconfirmed)

{A with the hours required by the group;
 the stronger conditional about completing the rehearsal, if supported}
    --conditional application-->
    F: the group can complete the required rehearsal in the hall

{F;
 D: using the hall has lower relevant burden and the studio adds
    no compensating benefit [needed comparison, not supplied];
 V: choose the adequate option without that unnecessary burden
    [proposed implicit choice rationale]}
    --practical inference--> C: use the hall for this rehearsal
```

A is not the premise about the required hours, and F is not another independent reason alongside Noor's report. F depends on the availability claim and the stronger conditional. D is an exposed need for evidence, not a fact extracted from “waste”. To justify the recommendation, the group would need grounds for the comparison D, for the feasibility of the full rehearsal F and for using the suggested preference V in this choice. The map therefore recovers both the plausible offered reasoning and what it has not supplied.

**Use the structure to ask the next question.** The availability claim affects every later step, so ask Noor for the interval before making a booking. She replies: “The hall is unbooked from 18:00 to 20:00; another group has it after that.” The actors need 18:00 to 21:00 for the complete run. Preserve Noor's narrower claim; do not revise it into a false claim that the hall is occupied all evening. Replace A's uncertain scope with the two-hour interval. That interval does not supply the required three-hour premise, so the route to F and C fails for the intended session. It is unnecessary to settle the cost comparison to reach this result.

B.5.RR follows that affected route while retaining the usable booking information and last week's explanation. Moving the rehearsal changes the time. Hiring the studio calls for evidence of its availability, suitability and cost. If the group agrees to rehearse a scene for two hours instead, the slot Noor reported is long enough. Check whether the group could actually use the hall for that scene and whether the studio would offer anything worth paying for. The loss of the first recommendation alone settles none of these choices.

**Separate reconstruction from a repair.** Suppose the reader checks room capacity, access for every actor and both venues' charges. Those findings may help construct a better choice argument. They are new grounds obtained by the reader. They do not make the original message complete or turn its ambiguous “free” into a statement about price.

#### B.5.RA:5.5 - An expert's title cannot turn a clue into an observation

A workshop colleague writes: “The parcel has arrived. Noah, our electronics expert, says so: the goods trolley is back by the door.” The recipient wants to tell an assembler that the replacement parts are ready to collect.

Trying expert opinion first exposes a mismatch: electronics expertise does not establish knowledge of this delivery. Ordinary access could matter instead. A person who checked the parcel could report its arrival without being an expert. Before replacing the first scheme with knowledgeable testimony, recover what Noah knows.

Ask, “Did Noah receive or see this parcel, or infer its arrival from the trolley?” Suppose Noah replies, “I saw the trolley. I haven't looked for the parcel; deliveries usually bring it back.” Now the distinction changes the structure:

```text
{Noah saw the trolley by the door; his report is usable for that observation}
    --ordinary observation report--> T: the trolley is by the door

{T; a proposed connection between this trolley's return and this parcel}
    --inference from a clue--> P: this parcel has arrived
```

Noah can be a credible witness to the trolley while the inference about the parcel lacks support. Ask what else moves the trolley and whether this delivery was due to use it. Suppose today's dispatch record explains the trolley’s return after an outgoing delivery. If a witness had seen the parcel and we doubted the report, we would have to examine the testimony. Here the observation stands. The disputed step is from trolley position to arrival.

If the report is credible for that observation, it can settle what Noah saw. It can establish what he reported even if you still doubt the observation. For arrival, seek a receiving record or inspect the parcel. Receipt can settle readiness for collection if it makes the parts available immediately and they stay available. If the parts may have been issued, held or moved, check current availability, for example in the collection record.

