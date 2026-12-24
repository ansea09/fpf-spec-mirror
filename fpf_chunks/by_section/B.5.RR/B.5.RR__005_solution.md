---
chunk_kind: "child"
pattern_id: "B.5.RR"
pattern_title: "Revise Reasoning After a Premise or Question Changes"
section_id: "B.5.RR:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.RR/B.5.RR__005_solution.md"
commit_sha: "891e266e252832781c8ffc078cddff0eb0a77958"
heading_path:
  - "B.5.RR — Revise Reasoning After a Premise or Question Changes"
  - "B.5.RR:4 — Solution"
line_start: 51549
line_end: 51634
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

#### B.5.RR:4.1 - Say what changed and what is needed

Put the earlier question beside the present one. What changed in the range, unknown, observation, population or operating conditions? Distinguish a physical change from a correction to your account. Yesterday’s measurement may remain sound for yesterday. If a term now denotes another quantity, translate before substituting. A spelling change alone needs no new derivation.

Which question governs? You can explore a proposed change or pursue an inquiry entrusted to you. To replace an agreed result, establish who may adopt the change and whether the terms or a decision put it into effect. If you use a different working question while the original result is still due, could two situations answer yours alike and the commissioned one differently? Recover what distinguishes them.

#### B.5.RR:4.2 - Recover the dependence that matters

Begin at the changed premise and at the desired conclusion. Find which intermediate claims or constructions connect them. At each relevant transition, ask what is needed together, what is produced and why that transition is allowed.

Keep a sufficient alternative separately. For example, recovering a file may require either a readable local copy or an available remote copy. If both are encrypted with one unavailable key, the two storage locations leave the same prerequisite unresolved.

Inspect a lemma's statement and conditions first. Open its proof if the revision calls those grounds into question. Likewise inspect the affected part of a measurement or computation.

Sketch the dependencies if useful. A reasoning dependency tells you which premise or operation supports a conclusion. Physical causation and time order require their own relations (B.1.1). If support is unclear, recover the argument (B.5.RA) or ask for it before reusing that part.

#### B.5.RR:4.3 - Derive what follows after the change

Work from available premises through the affected transitions. Reuse a contribution whose conditions and required result fit. Where they do not, derive the replacement, select an adequate alternative or identify the unresolved step.

Withdrawing a premise removes that premise as a basis for asserting the conclusion. Another sufficient argument may support it. To assert the opposite conclusion, obtain a reason for that assertion. The conditional argument can remain available for situations in which its premises hold. When you need a different answer, [find what would allow one](https://fpf.tools/B.5.RR:4.3.2).

Follow the change through each needed use of a shared prerequisite. Keep the premises of an alternative argument together: pieces from two incompatible situations do not form a supported argument for either situation. If conclusions refer back to one another, recover the grounding of that reasoning, such as an initial case and induction step. Mutual repetition alone cannot replace the starting support.

Work backward from a changed result too. A quantity held fixed in the old derivation may be the new unknown. A fresh calculation can be cheaper than maintaining all the dependencies.

**Did the old method make failure impossible?** If the requirement still holds, find the operation that secured it. After relaxing it, [derive what the remaining tests specify](https://fpf.tools/C.39.RQ:4.1.1). Use the revised method to construct a failure of that requirement that still passes every test. Other unchecked requirements may fail too. If you find one, restore checks or restrict generation to exclude the failure throughout the range. Otherwise seek a proof that the remaining conditions suffice. An unsuccessful search leaves this open.

**Which observations are indispensable?** Start with one result the examiner must accept. Change one observation at a time to produce a result that requires rejection. Preserve all other evidence, including answers to all other permitted queries. To guarantee the verdict, obtain all such observations on the original result. Why would an adaptive examiner need them too? Skip one and the other answers lead through the same queries to acceptance of a result that requires rejection. Redo the argument if the instrument can combine observations (§5.1).

##### B.5.RR:4.3.1 - Which losses would remove every ground for a conclusion?

**Which grounds do I need now?** For a decision on today's premises, derive the conclusion from the facts that still hold. Keep one supporting argument. On withdrawal of a premise, reuse independent results and derive the affected part afresh, including alternative rules. A cycle among affected conclusions needs surviving grounds. For a finite set of positive rules on a fixed finite stock of facts, mark each newly supported fact once and update the counts of missing premises (C.39.SMS:4.4).

**Do we need every minimal set of sufficient premises?** With a fresh pair of interchangeable sources at each of `n` independent required steps there are `2ⁿ` sets (1,024 for ten steps). Keeping the pairs and the rule can cost less than listing the sets. What must the recipient reconsider without you?

Fix the question, the rules and the facts that will hold throughout the comparison. List the premises that could vary, including ones you might acquire later. Work with a finite collection of claims and rules. Each rule gives a sufficient inference when all its premises hold together. Adding a premise must leave earlier inferences valid. Where a rule may cease to apply, include its applicability as a premise if you can establish that separately in each case.

1. Give each variable premise one set containing just itself. A fixed fact needs no variable premise, so give it one empty set. For any other claim, start with **no sets**.
2. For a rule, choose one set for each of its premises. Combine their members into one set for the conclusion, counting a shared premise once. Try every combination. A premise with no sets gives you no combination for that rule.
3. Keep the alternatives from all rules for the same claim. Discard duplicate sets and any set that contains a smaller sufficient set. Whenever the list changes, use it again where the claim supplies a premise. Stop when no list changes.

Each new set comes from a grounded argument. A cycle alone contributes nothing. Replacing a set with a smaller one preserves every use that could supply the larger set. Each change therefore lets some new combination of available premises support a claim, and there are only finitely many combinations. Take any finite argument for the conclusion. Starting at its premises, each step supplies a set or one already covered by a smaller set. The final list therefore covers every such argument. The empty set means the fixed grounds suffice. No sets means the given arguments fail to establish the claim.

**To reconsider the conclusion**, try a set whose premises all hold. What else can you acquire in time and at acceptable cost? Subtract only premises that will remain available. Then discard duplicates and strict supersets. If acquisition can displace a premise, test the original alternatives against what can hold together afterwards. Recompute the sets when rules or routes change. The shortest list need not be cheapest.

**Which losses defeat every argument?** Take the sufficient sets valid now. A loss defeats them exactly when it hits every set. For [minimal cuts in a fault tree](https://s3vi.ndc.nasa.gov/ssri-kb/static/resources/Fault%20Tree%20Handbook_NASA.pdf#page=174) use working paths as sufficient sets. Start with the empty loss. Take one set at a time. Keep losses that hit it. Extend each other loss by each possible single hit, discarding duplicates and strict supersets. A smaller loss can take the same later hits. An empty sufficient set survives every loss. The list can grow exponentially. For one proposed loss try finding a surviving path directly. If new premises can arrive, include the ways they enable.

A fault tree can miss a failure of choice. If the fault indicator fails, [can the operator still select a working repair in time?](https://fpf.tools/C.40.OP:4.4.1) Decide [which tests can replace a record](https://fpf.tools/Library.Reference:1.1.7) from the use of the evidence. Check shared resources. For actual reliance trace the argument used at the time. If new facts can defeat an inference, resolve the conflict under the applicable rule (§4.3).

**Which premises could matter together?** Suppose we can retain any selection. When would we need two particular premises? Retain just a minimal sufficient set containing both. Withhold either and the argument fails. Could either replace the other? Take a minimal loss containing both and keep everything outside it. Restoring either now suffices. The same pair can play both roles on different grounds.

Why does this find every such pair? Where both are needed, trim the sufficient grounds until nothing else can go. Both stay. A guarantee may need both in reserve even if we use just one after learning more. Where either alone restores support, return as much as possible while support still fails. The loss left is minimal and still includes both. **After dropping one premise, what became indispensable?** Take one surviving argument. A newly indispensable premise must occur in it. For each premise we could previously spare, can we still conclude without it by any route? If not, losing both defeats the conclusion. This is exactly a minimal loss of two. After several withdrawals look for larger losses too. [How can I make the difference matter?](https://fpf.tools/C.40:4.6.1)

##### B.5.RR:4.3.2 - Could another answer fit the same evidence?

Start with one account that fits. Fix the question, the evidence and what counts as an admissible account. Decide what would count as a different answer. If I need the opposite conclusion, I must show why it follows. Separate what the sources establish from choices I made to interpret them. Losing the arguments I know may still leave the original answer as the only possibility.

* **Find what would have to change.** Take one reason why my answer must stand. Which assumptions together exclude the rival, however I settle the rest? Reopen at least one from each such group I know. Keep the others fixed.
* **Build the rival.** Take an observation my explanation accounts for. How else could it arise if the rival were right? Follow the consequences of that proposal to the other observations. Where it fails, what did that failure depend on? Try another way to account for the observation. One rival has to explain them all together.
* **Learn from the obstacle.** Can I show that **every** such attempt fails while certain choices stand? I have found another group. Identify the choices the argument actually needs. Reopen one of those too or [try another combination](https://fpf.tools/C.39:4.3.4.14). If the evidence and rules alone rule it out, stop. Failing to invent a rival leaves the question open.

Here is why this works. A rival must depart from every group that rules it out. If I have reopened at least one choice from **every** such group, a rival exists. Otherwise the choices left fixed would themselves form a group I missed. This argument works even when some choices make others impossible. It concerns what we **allow to vary**. A reopened choice may keep its old value. Requiring each reopened choice to change could eliminate the very account we seek.

**Which changes does a rival really need?** Starting with one that works, try fixing each reopened choice back to its old value. Allow the other open choices to be made afresh. Keep the restriction if any rival remains. A proved impossibility persists as you add restrictions. With finitely many choices and each question settled, one pass leaves a set from which you cannot spare a single change. Another set may cost less. Whether the rival describes what happened or [can be reached by the permitted moves](https://fpf.tools/C.40:4.11) needs its own grounds.

#### B.5.RR:4.4 - Choose the result the present reasoning supports

Give the answer, condition, bound or obstruction in the terms of §4.1. Carry the mathematical domain and assumptions into the conclusion. For empirical use, establish how the revised model applies to the physical situation.

Impossibility can settle feasibility. If an object is still needed, say what the obstruction excludes under the original terms. Direct a proposed change to whoever can authorize it through the agreed channel. Obtain further evidence when its possible outcomes could change the decision enough to warrant the cost (C.11.DUA).

#### B.5.RR:4.5 - Apply the result and carry the change to its users

Give the commissioning party the conclusion and the conditions needed to use it. Delivery can complete the inquiry. Apply the result when implementation is yours. If the commission or a standing duty calls for further notice, establish who must give it and what each recipient may receive. A designated intermediary can convey an authorized conclusion or a change of status while protected premises stay with their custodian. If a required notice cannot reach its recipient on those terms, report that gap through the authorized channel. Unaffected uses can retain their earlier grounds.

Check the changed transition by the method appropriate to its claim. A small instance can reveal a substitution error; a proof establishes its stated general conclusion; an observation can test a physical consequence. Choose the check for the result being relied on.

Locating a missing contribution can finish the diagnosis. Obtain it and complete the revision when that work is yours. A useful new question can begin another inquiry under B.5.

