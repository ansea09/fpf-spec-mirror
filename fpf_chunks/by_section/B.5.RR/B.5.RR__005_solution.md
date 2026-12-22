---
chunk_kind: "child"
pattern_id: "B.5.RR"
pattern_title: "Revise Reasoning After a Premise or Question Changes"
section_id: "B.5.RR:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.RR/B.5.RR__005_solution.md"
commit_sha: "5da65e6986f79fc64e5fa4a797f26996c0a24ac1"
heading_path:
  - "B.5.RR — Revise Reasoning After a Premise or Question Changes"
  - "B.5.RR:4 — Solution"
line_start: 51548
line_end: 51619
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

Withdrawing a premise removes that premise as a basis for asserting the conclusion. Another sufficient argument may support it. To assert the opposite conclusion, obtain a reason for that assertion. The conditional argument can remain available for situations in which its premises hold.

Follow the change through each needed use of a shared prerequisite. Keep the premises of an alternative argument together: pieces from two incompatible situations do not form a supported argument for either situation. If conclusions refer back to one another, recover the grounding of that reasoning, such as an initial case and induction step. Mutual repetition alone cannot replace the starting support.

Work backward from a changed result too. A quantity held fixed in the old derivation may be the new unknown. A fresh calculation can be cheaper than maintaining all the dependencies.

**A check disappeared because the old method made failure impossible.** Does the requirement still apply? Which operation used to secure it? If you relax that operation, try constructing an output the revised method could produce that violates this requirement but passes every check still in force. Allow other unchecked requirements to fail too. If you find such an output, restore checks or change the generator to exclude the failure throughout its range. Otherwise seek a proof that the remaining conditions imply the requirement. An unsuccessful search leaves that question open.

Which checks must be made separately, and what must the next developer learn from them? To show that a particular observation is indispensable, start with a passing case. Construct a case that must fail but leaves all other evidence unchanged, including the answer to every other permitted query. If you can do this for several observations from the **same** passing case, even a procedure choosing what to inspect as it goes must obtain all of them on that case to guarantee the verdict. Reconsider this bound when the instrument can combine observations (§5.1).

##### B.5.RR:4.3.1 - Which losses would remove every ground for a conclusion?

**Which grounds do I need now?** For a decision on today's premises, derive the conclusion from the facts that still hold. Keep one supporting argument. On withdrawal of a premise, reuse independent results and derive the affected part afresh, including alternative rules. A cycle among affected conclusions needs surviving grounds. For a finite set of positive rules on a fixed finite stock of facts, mark each newly supported fact once and update the counts of missing premises (C.39.SMS:4.4).

If the recipient actually needs **all minimal sets of sufficient premises**, check the output size first. With one independent choice between two sources at each of `n` required steps there are `2ⁿ` minimal sets. Keeping the rules can let the recipient reconsider a case without receiving all these lists. Which changes must they handle after losing access to you?

Fix the question, the rules and the facts that will hold throughout the comparison. List the premises that could vary, including ones you might acquire later. Work with a finite collection of claims and rules. Each rule gives a sufficient inference when all its premises hold together. Adding a premise must leave earlier inferences valid. Where a rule may cease to apply, include its applicability as a premise if you can establish that separately in each case.

1. Give each variable premise one set containing just itself. A fixed fact needs no variable premise, so give it one empty set. For any other claim, start with **no sets**.
2. For a rule, choose one set for each of its premises. Combine their members into one set for the conclusion, counting a shared premise once. Try every combination. A premise with no sets gives you no combination for that rule.
3. Keep the alternatives from all rules for the same claim. Discard duplicate sets and any set that contains a smaller sufficient set. Whenever the list changes, use it again where the claim supplies a premise. Stop when no list changes.

Each new set comes from a grounded argument. A cycle alone contributes nothing. Replacing a set with a smaller one preserves every use that could supply the larger set. Each change therefore lets some new combination of available premises support a claim, and there are only finitely many combinations. Take any finite argument for the conclusion. Starting at its premises, each step supplies a set or one already covered by a smaller set. The final list therefore covers every such argument. The empty set means the fixed grounds suffice. No sets means the given arguments fail to establish the claim.

**To reconsider the conclusion**, try a set whose premises all hold. What else can you acquire in time and at acceptable cost? Subtract only premises that will remain available. Then discard duplicates and strict supersets. If acquisition can displace a premise, test the original alternatives against what can hold together afterwards. Recompute the sets when rules or routes change. The shortest list need not be cheapest.

**Which losses defeat every argument?** Take the sufficient sets valid now. A loss defeats them exactly when it hits every set. For [minimal cuts in a fault tree](https://s3vi.ndc.nasa.gov/ssri-kb/static/resources/Fault%20Tree%20Handbook_NASA.pdf#page=174) use working paths as sufficient sets. Start with the empty loss. Take one set at a time. Keep losses that hit it. Extend each other loss by each possible single hit, discarding duplicates and strict supersets. A smaller loss can take the same later hits. An empty sufficient set survives every loss. The list can grow exponentially. For one proposed loss try finding a surviving path directly. If new premises can arrive, include the ways they enable.

A fault tree can miss a failure of choice. If the fault indicator fails, [can the operator still select a working repair in time?](https://fpf.tools/C.40.OP:4.4.1) Decide [which tests can replace a record](https://fpf.tools/Library.Reference:1.1.7) from the use of the evidence. Check shared resources. For actual reliance trace the argument used at the time. If new facts can defeat an inference, resolve the conflict under the applicable rule (§4.3).

Listing sets can cost more than repeating the inference. For example, if each of ten requirements has its own two independent alternatives, there are 1,024 minimal sets. Keeping the ten pairs and the rule that requires all ten lets you check a new case directly. Use the list when comparing the alternatives themselves earns that effort.

#### B.5.RR:4.4 - Choose the result the present reasoning supports

Give the answer, condition, bound or obstruction in the terms of §4.1. Carry the mathematical domain and assumptions into the conclusion. For empirical use, establish how the revised model applies to the physical situation.

Impossibility can settle feasibility. If an object is still needed, say what the obstruction excludes under the original terms. Direct a proposed change to whoever can authorize it through the agreed channel. Obtain further evidence when its possible outcomes could change the decision enough to warrant the cost (C.11.DUA).

#### B.5.RR:4.5 - Apply the result and carry the change to its users

Give the commissioning party the conclusion and the conditions needed to use it. Delivery can complete the inquiry. Apply the result when implementation is yours. If the commission or a standing duty calls for further notice, establish who must give it and what each recipient may receive. A designated intermediary can convey an authorized conclusion or a change of status while protected premises stay with their custodian. If a required notice cannot reach its recipient on those terms, report that gap through the authorized channel. Unaffected uses can retain their earlier grounds.

Check the changed transition by the method appropriate to its claim. A small instance can reveal a substitution error; a proof establishes its stated general conclusion; an observation can test a physical consequence. Choose the check for the result being relied on.

Locating a missing contribution can finish the diagnosis. Obtain it and complete the revision when that work is yours. A useful new question can begin another inquiry under B.5.

