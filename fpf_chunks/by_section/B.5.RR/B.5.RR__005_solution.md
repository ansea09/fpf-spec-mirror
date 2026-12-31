---
chunk_kind: "child"
pattern_id: "B.5.RR"
pattern_title: "Revise Reasoning After a Premise or Question Changes"
section_id: "B.5.RR:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.RR/B.5.RR__005_solution.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "B.5.RR — Revise Reasoning After a Premise or Question Changes"
  - "B.5.RR:4 — Solution"
line_start: 55043
line_end: 55144
dependencies:
  - "B.5"
  - "B.5.MPC.R"
  - "B.5.RA"
  - "B.5.RC"
  - "C.11.DUA"
keywords:
---

### B.5.RR:4 - Solution

Start with the receiving question, follow the affected reasoning and derive the result that can be used. A reminder is:

**Changed question or condition → affected reasoning → retained or replacement contribution → revised conclusion → receiving use.**

*What do we need to establish now? Which steps depended on what changed? What else could support the result? What could we still conclude either way? Who needs to know while they can still act?*

#### B.5.RR:4.1 - Say what changed and what is needed

Put the earlier question beside the present one. What changed in the range, unknown, observation, population or operating conditions? Distinguish a change in the subject from a correction to your account. A sound observation under the earlier conditions can still support a claim about them. If a term now denotes another quantity, translate before substituting. A change in spelling alone leaves the derivation intact (§5.1).

Which question governs? You can explore a proposed change or pursue an inquiry entrusted to you. To replace an agreed result, establish who may adopt the change and whether the terms or a decision put it into effect. If you use a different working question while the original result is still due, could two situations answer yours alike and the commissioned one differently? Recover what distinguishes them.

#### B.5.RR:4.2 - Recover the dependence that matters

Begin at the changed premise and at the desired conclusion. Find which intermediate claims or constructions connect them. At each relevant transition, ask what is needed together, what is produced and why that transition is allowed.

Recover each sufficient alternative separately. Which steps would fail together on losing a shared premise? Find out whether any complete argument would still have all its grounds (§§4.3.1, 5.2).

Inspect a lemma's statement and conditions first. Open its proof if the revision calls those grounds into question. Likewise inspect the affected part of a measurement or computation.

Sketch the dependencies if useful. A reasoning dependency tells you which premise or operation supports a conclusion. Physical causation and time order require their own relations (B.1.1). If support is unclear, recover the argument (B.5.RA) or ask for it before reusing that part.

#### B.5.RR:4.3 - Derive what follows after the change

Work from available premises through the affected transitions. Reuse a contribution whose conditions and required result fit. Where they do not, derive the replacement, select an adequate alternative or identify the unresolved step.

Withdrawing a premise removes that premise as a basis for asserting the conclusion. Another sufficient argument may support it. To assert the opposite conclusion, obtain a reason for that assertion. The conditional argument can remain available for situations in which its premises hold. When you need a different answer, [find what would allow one](https://fpf.tools/B.5.RR:4.3.2).

Follow the change through each needed use of a shared prerequisite. Keep the premises of an alternative argument together: pieces from two incompatible situations do not form a supported argument for either situation. If conclusions refer back to one another, recover the grounding of that reasoning, such as an initial case and induction step. Mutual repetition alone cannot replace the starting support.

Work backward from a changed result too. A quantity held fixed in the old derivation may be the new unknown. A fresh calculation can be cheaper than maintaining all the dependencies.

**Did the old method make failure impossible?** Start with a property the recipient still relies on or a rule that still binds the performer. Imagine losing the property or breaking the rule. Find what, if anything, in the old method would have prevented that outcome. Where a restriction on the old operation did so, try relaxing it in the model while keeping the property or rule at issue fixed. Now [derive what the remaining tests specify](https://fpf.tools/C.39.RQ:4.1.1). Try following the revised method in a way that passes every test but breaks that rule or loses that property. If you find such a case, restore checks or restrict generation to exclude the failure throughout the range. Otherwise seek a proof that passing the remaining tests under the revised method still secures what the recipient relies on and fulfils the rules in force. An unsuccessful search leaves this open. Repeat for anything else that the old restriction protected.

**Which observations are indispensable?** Take a result the examiner must accept. For each admissible result that must be rejected, find which permitted observations would give different answers. For an exact verdict based only on reliable answers about an unchanged result, we must obtain at least one difference for each possible rejection. Otherwise the very same replies would lead us to accept it too. This holds even if we select each question from earlier replies. Before accepting, establish that at least one admissible result could have given all the replies. If none could, revisit the observations and assumptions. If the verdict must be acceptance or rejection and every compatible result would pass, the evidence suffices for acceptance.

To show that a particular observation is necessary on the accepted result, find an admissible failure that changes only that answer. To require several observations on one occasion, keep the same accepted result throughout the argument. The failures can differ. A minimum sufficient set for a known result need not be a way of selecting the right observations before we know it. Use the [possible observations at each decision](https://fpf.tools/C.39.RQ:4.1.1) to select a first test (§5.1).

**What must survive in a report?** If the sender can establish a single fixed yes or no verdict and the recipient needs just that verdict, one bit suffices. Suppose the report will be the only clue and any of the same questions can be asked later about every result. Group the possible results by their answers to all those questions. Two groups must have different reports. Otherwise the question on which they differ would receive the same answer. Conversely, with an agreed interpretation, naming the group suffices.

For a finite number `N ≥ 1` of attainable groups, a fixed length of `b` bits gives `2ᵇ` messages. Take the least `b` with `2ᵇ ≥ N` if the report is the only clue, communication is reliable, and the sender can determine the group and use any message. For `m ≥ 1` yes or no questions, more than `2ᵐ⁻¹` attainable answer combinations rule out every shorter fixed-length report. One way to establish all `2ᵐ` is to take any proposed answer combination and construct a result that gives it (§5.1). Count only attainable combinations. A shorter report can cost the same observations. If a question or message itself changes the work, [reconstruct the histories](https://fpf.tools/B.5.MPC.R:4.3) before combining any answers.

##### B.5.RR:4.3.1 - Which losses would remove every ground for a conclusion?

**Which grounds do I need now?** For a decision on today's premises, derive the conclusion from the facts that still hold. Keep one supporting argument. On withdrawal of a premise, reuse independent results and derive the affected part afresh, including alternative rules. A cycle among affected conclusions needs surviving grounds (§5.3). For a finite set of positive rules on a fixed finite stock of facts, mark each newly supported fact once and update the counts of missing premises (C.39.SMS:4.4).

**Do we need every minimal set of sufficient premises?** What must the recipient reconsider without you? With a fresh pair of interchangeable sources at each of `n` independent required steps, a minimal set chooses one source per step. If these are all the routes, the two independent choices per step give `2ⁿ` sets. Keeping the pairs and the rule can cost less than listing the sets (§5.2).

Fix the question, the rules and the facts that will hold throughout the comparison. List the premises that could vary, including ones you might acquire later. Work with a finite collection of claims and rules. Each rule gives a sufficient inference when all its premises hold together. Adding a premise must leave earlier inferences valid. Where a rule may cease to apply, include its applicability as a premise if you can establish that separately in each case.

1. Give each variable premise one set containing just itself. A fixed fact needs no variable premise, so give it one empty set. For any other claim, start with **no sets**.
2. For a rule, choose one set for each of its premises. Combine their members into one set for the conclusion, counting a shared premise once. Try every combination. A premise with no sets gives you no combination for that rule.
3. Keep the alternatives from all rules for the same claim. Discard duplicate sets and any set that contains a smaller sufficient set. Whenever the list changes, use it again where the claim supplies a premise. Stop when no list changes.

Each new set comes from a grounded argument. A cycle alone contributes nothing. Replacing a set with a smaller one preserves every use that could supply the larger set. Each change therefore lets some new combination of available premises support a claim, and there are only finitely many combinations. Take any finite argument for the conclusion. Starting at its premises, each step supplies a set or one already covered by a smaller set. The final list therefore covers every such argument. The empty set means the fixed grounds suffice. No sets means the given arguments fail to establish the claim.

**To reconsider the conclusion**, try a set whose premises all hold. What else can you acquire in time and at acceptable cost? Subtract only premises that will remain available. Then discard duplicates and strict supersets. If acquisition can displace a premise, test the original alternatives against what can hold together afterwards. Recompute the sets when rules or routes change. The shortest list need not be cheapest.

**Which losses defeat every argument?** Take the sufficient sets valid now. A loss defeats them exactly when it hits every set. For [minimal cuts in a fault tree](https://s3vi.ndc.nasa.gov/ssri-kb/static/resources/Fault%20Tree%20Handbook_NASA.pdf#page=174) use working paths as sufficient sets. Start with the empty loss. Take one set at a time. Keep losses that hit it. Extend each other loss by each possible single hit, discarding duplicates and strict supersets. A smaller loss can take the same later hits. Every loss that defeats all arguments contains a choice of at least one hit per set, so this finds all minimal losses. An empty sufficient set survives every loss. If there are no sufficient sets, the empty loss already leaves the claim unsupported. The list can grow exponentially. For one proposed loss try finding a surviving path directly. If new premises can arrive, include the ways they enable.

Even if a way to recover remains, what would let a participant choose it? Can the same loss leave the operation available yet [prevent a timely choice](https://fpf.tools/C.40.OP:4.4.1)? Decide [which tests can replace a record](https://fpf.tools/Library.Reference:1.1.7) from the use of the evidence. Check shared resources. For actual reliance trace the argument used at the time. If new facts can defeat an inference, resolve the conflict under the applicable rule (§4.3).

**Which premises could matter together?** Suppose we can retain any selection. When would we need two particular premises? Retain just a minimal sufficient set containing both. Withhold either and the argument fails. Could either replace the other? Take a minimal loss containing both and keep everything outside it. Restoring either now suffices. The same pair can play both roles on different grounds.

Why does this find every such pair? Where both are needed, trim the sufficient grounds until nothing else can go. Both stay. A guarantee may need both in reserve even if we use just one after learning more. Where either alone restores support, return as much as possible while support still fails. The loss left is minimal and still includes both. **After dropping one premise, what became indispensable?** Take one surviving argument. A newly indispensable premise must occur in it. For each premise we could previously spare, can we still conclude without it by any route? If not, losing both defeats the conclusion. This is exactly a minimal loss of two. After several withdrawals look for larger losses too. [How can I make the difference matter?](https://fpf.tools/C.40:4.6.1)

**Will a shorter argument still serve if the sources change together?** Compare two accounts of the same claim on the same finite list of possible inputs. Require that adding inputs preserves established conclusions in each account. Keep any restrictions on which inputs can actually be available together. We want to preserve every occasion to establish the claim, including after a change.

Take a minimal set that supports the old argument and a minimal loss that defeats the new one. Calculate these over the full list, with the rules of each account. Can the permitted changes leave **all** inputs of that supporting set present and **all** inputs in that loss absent at once? An input required both ways rules out the pair. Even without such an overlap, check whether the other conditions allow that combination (§5.2).

One attainable combination of this kind demonstrates a loss. Conversely, wherever the old account succeeds and the new one fails, the inputs present contain an old minimal support and those absent contain a new minimal loss. So try every such pair or rule them all out together. Compare both ways for equivalence. If only a few changes are possible, try them directly. Check separately whether the successor can recognise the change, produce the argument in time and revise it ([C.39.SMS §4.4](https://fpf.tools/C.39.SMS:4.4)).

##### B.5.RR:4.3.2 - Could another answer fit the same evidence?

Fix the question, the evidence and what counts as an admissible account. Try carrying the earlier account through the correction, changing the steps that depended on it (§4.2). Can one account fit all the evidence together? If you cannot yet give one, return to the first unsupported step. If the evidence, the assumptions or the rules for admitting an account cannot all hold together, examine their grounds ([B.5.QD.CF §4.2](https://fpf.tools/B.5.QD.CF:4.2)). Start the comparison with an account that fits. Decide what would count as a different answer. If I need the opposite conclusion, I must show why it follows. Separate what the sources establish from choices I made to interpret them. Losing the arguments I know may still leave the original answer as the only possibility.

* **Find what would have to change.** Trace the answer back to the choices that led to it. Even if the earlier account made no choices explicit, look for values it assigns that the evidence or rules may leave open. To find them, start with the requested difference and work back to what would have to differ for that answer to hold. Try changing one choice and then several together. If the argument already leaves room for a rival, try using that freedom first. Which assumptions together exclude the rival, however I settle the rest? Reopen at least one from each such group I know. Keep the others fixed.
* **Build the rival.** For a question about consequences of rules alone, try the rival answer and derive what else the rules would require. Check the proposed values together against every rule (§5.3). Where observations have to be explained, take one my explanation accounts for. Trace how my account produces that observation. At a step that depends on a choice I reopened, keep the observed result and work back to another input or operation that could have produced it. Would the alternative answer then hold? Follow the consequences of that proposal to the other observations. Where it fails, what did that failure depend on? Try another way to account for the observation. One rival has to explain them all together.
* **Learn from the obstacle.** Can I show that **every** such attempt fails while certain choices stand? I have found another group. Identify the choices the argument actually needs. Reopen one of those too or [try another combination](https://fpf.tools/C.39:4.3.4.14). If the evidence and rules alone rule it out, stop. Failing to invent a rival leaves the question open.

Here is why this works. A rival must depart from every group that rules it out. If I have reopened at least one choice from **every** such group, a rival exists. Otherwise the choices left fixed would themselves form a group I missed. This argument works even when some choices make others impossible. It concerns what we **allow to vary**. A reopened choice may keep its old value. Requiring each reopened choice to change could eliminate the very account we seek.

**Which changes does a rival really need?** Starting with one that works, try fixing each reopened choice back to its old value. Allow the other open choices to be made afresh. Keep the restriction if any rival remains. A proved impossibility persists as you add restrictions. With finitely many choices and each question settled, one pass leaves a set from which you cannot spare a single change. Another set may cost less. Whether the rival describes what happened or [can be reached by the permitted moves](https://fpf.tools/C.40:4.11) needs its own grounds.

#### B.5.RR:4.4 - Choose the result the present reasoning supports

Give the answer, condition, bound or obstruction in the terms of §4.1. Carry the mathematical domain and assumptions into the conclusion. For empirical use, establish how the revised model applies to the physical situation.

Impossibility can settle feasibility. If an object is still needed, say what the obstruction excludes under the original terms. Direct a proposed change to whoever can authorize it through the agreed channel. Obtain the evidence required. Weigh any additional inquiry against what it could change in the warranted conclusion, its grounds or the decision (C.11.DUA).

#### B.5.RR:4.5 - Apply the result and carry the change to its users

**Which decision could this change, and until when?** Start from the proposed change or from the correction you have received. Follow each affected conclusion to the choices that relied on it. Trace changes in what the plan would supply or consume to the commitments that need it. Can you still meet them together? Which choices have lost their grounds, and which previously excluded options might now work? Return that consequence and its conditions in time to change the plan ([C.43 §4.1.1](https://fpf.tools/C.43:4.1.1)). If warning changes the plan, preserve the earlier grounds. A subsequent observation concerns the plan actually followed. Establish separately whether it bears on the earlier conditional claim.

Give the commissioning party the conclusion and the conditions needed to use it. Delivery can complete the inquiry. Apply the result when implementation is yours. If further notice is due, establish who must give it and what each recipient may receive. A designated intermediary can convey an authorized conclusion or a change of status while protected premises stay with their custodian. If a required notice cannot reach its recipient on those terms, report that gap through the authorized channel. Unaffected uses can retain their earlier grounds.

For a revised general claim, derive it under the new premises. Which cases and combinations now become possible? Recover why the argument covers them or exhibit an admitted exception. Check implementation against the derived operation and actual performance against observations made under the relevant conditions.

Locating a missing contribution can finish the diagnosis. Obtain it and complete the revision when that work is yours. A useful new question can begin another inquiry under B.5.

