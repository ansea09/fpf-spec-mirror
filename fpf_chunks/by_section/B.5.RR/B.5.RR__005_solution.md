---
chunk_kind: "child"
pattern_id: "B.5.RR"
pattern_title: "Revise Reasoning After a Premise or Question Changes"
section_id: "B.5.RR:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.RR/B.5.RR__005_solution.md"
commit_sha: "67309ac30d90ed0d9e525a61580df609ea57032f"
heading_path:
  - "B.5.RR — Revise Reasoning After a Premise or Question Changes"
  - "B.5.RR:4 — Solution"
line_start: 52007
line_end: 52084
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

Compare the earlier question with the present one. State the result needed and the changed condition in terms that can be used in the reasoning. For a calculation, that may be a new range or an input that is now an unknown. For an empirical conclusion, it may be an observation, a changed population or an operating condition.

Use the current commission to establish which question governs the work. A recipient or investigator can suggest a new question. To replace the agreed result, establish who may adopt the change and whether the governing terms or a decision give it effect. Within a direction entrusted to you, you can pursue a new question on its merits. You can also try a different working question while the original result is still due. Could two situations give the same answer to yours and different answers to the one assigned? If so, recover what distinguishes them.

Distinguish a change in the situation from a correction to your account of it. A measurement taken yesterday can remain a sound report of yesterday while being insufficient for today's operation. A proposed condition can be explored without replacing the account of what has happened.

Keep the meanings of the quantities and claims visible. If the same term denotes a different quantity, translate the question before substituting its value. If only the spelling or presentation changed and the established application fits, no reasoning revision is needed.

#### B.5.RR:4.2 - Recover the dependence that matters

Begin at the changed premise and at the desired conclusion. Find which intermediate claims or constructions connect them. At each relevant transition, ask what is needed together, what is produced and why that transition is allowed.

Keep a sufficient alternative separately. For example, recovering a file may require either a readable local copy or an available remote copy. If both are encrypted with one unavailable key, the two storage locations leave the same prerequisite unresolved.

Use an established lemma at the level its receiving use needs. Inspect its statement and application conditions first; open its proof when the revision requires changing or checking the reasoning that establishes it. Do the same for an established measurement or computation: inspect the part whose application the change calls into question.

A sketch or a few statements can hold these dependencies. Use B.1.1 when a dependency representation needs its relation clarified. A reasoning dependency says which premise or operation supports a conclusion; physical causation and temporal order require their own relations.

If the needed dependence is missing from the account, recover it through B.5.RA or ask for that contribution. Treat a supposedly unaffected part as reusable only when its independence from the change is adequately understood for this use.

#### B.5.RR:4.3 - Derive what follows after the change

Work from available premises through the affected transitions. Reuse a contribution whose conditions and required result fit. Where they do not, derive the replacement, select an adequate alternative or identify the unresolved step.

Withdrawing a premise removes that premise as a basis for asserting the conclusion. Another sufficient argument may support it. To assert the opposite conclusion, obtain a reason for that assertion. The conditional argument can remain available for situations in which its premises hold.

Follow the change through each needed use of a shared prerequisite. Keep the premises of an alternative argument together: pieces from two incompatible situations do not form a supported argument for either situation. If conclusions refer back to one another, recover the grounding of that reasoning, such as an initial case and induction step. Mutual repetition alone cannot replace the starting support.

A changed requested result can require working backward as well. Identify what the new conclusion would need, reuse the earlier contributions that supply it, and produce the remaining contribution. Release a former fixed value when the question asks you to determine it.

Compare the work of recovering and repairing the affected reasoning with the work of obtaining a fresh sufficient answer. A short new calculation can be cheaper and clearer. A maintained dependency account is useful when repeated revisions repay its cost; it is optional for an ordinary one-off question.

##### B.5.RR:4.3.1 - Which losses would remove every ground for a conclusion?

If you often have to reconsider the same conclusion, find the **minimal sets of premises that suffice**. This also works when you return to your own reasoning. One proof tells you what you can safely keep if its premises survive. To find out when you must reopen the question, you may need alternatives that proof never used.

Fix the question, the rules and the facts that will hold throughout the comparison. List the premises that could vary, including ones you might acquire later. Work with a finite collection of claims and rules. Each rule gives a sufficient inference when all its premises hold together. Adding a premise must leave earlier inferences valid. Where a rule may cease to apply, include its applicability as a premise if you can establish that separately in each case.

1. Give each variable premise one set containing just itself. A fixed fact needs no variable premise, so give it one empty set. For any other claim, start with **no sets**.
2. For a rule, choose one set for each of its premises. Combine their members into one set for the conclusion, counting a shared premise once. Try every combination. A premise with no sets gives you no combination for that rule.
3. Keep the alternatives from all rules for the same claim. Discard duplicate sets and any set that contains a smaller sufficient set. Whenever the list changes, use it again where the claim supplies a premise. Stop when no list changes.

Each new set comes from a grounded argument. A cycle alone contributes nothing. Replacing a set with a smaller one preserves every use that could supply the larger set. Each change therefore lets some new combination of available premises support a claim, and there are only finitely many combinations. Take any finite argument for the conclusion. Starting at its premises, each step supplies a set or one already covered by a smaller set. The final list therefore covers every such argument. The empty set means the fixed grounds suffice. No sets means the given arguments fail to establish the claim.

**To reconsider the conclusion**, look for a set whose members all hold in the case at hand. To see what you still need, remove the premises you have from each alternative and again discard duplicates and strict supersets. Which remaining requirements can you meet together, in time and at acceptable cost? The shortest list need not be the cheapest to satisfy.

**To anticipate loss**, take the sets that suffice now. Losing grounds for at least one member of each set leaves no intact argument among them. To find the minimal such losses, choose one member from each set, combine the choices and discard duplicates and strict supersets. An empty sufficient set survives any loss of variable premises. If you can gain new grounds at the same time, evaluate the resulting case against the full list.

Use these sets to recover what follows from the premises. To find out which argument someone actually used, recover their reasoning at the time. To assess a possible change, check which combinations can really occur. Establish separately whether two contributions can share a performer or a resource. If adding a fact can defeat a conclusion, resolve the conflict under the governing rule in each case and reconsider the affected reasoning (§4.3).

Listing sets can cost more than repeating the inference. For example, if each of ten requirements has its own two independent alternatives, there are 1,024 minimal sets. Keeping the ten pairs and the rule that requires all ten lets you check a new case directly. Use the list when comparing the alternatives themselves earns that effort.

#### B.5.RR:4.4 - Choose the result the present reasoning supports

Relate the revised conclusion to the result requested in §4.1. It may supply the requested answer, a conditional answer, a bound or an obstruction. Say what the receiver can do with that result.

For a mathematical argument, carry the domain and assumptions into its conclusion. For an empirical application, examine the changed observation or applicability premise using the relevant subject method. Recomputing a model can establish its new consequence while leaving its correspondence with the physical situation unresolved.

If the question asks whether a result is attainable under fixed conditions, a proof of impossibility answers it. If the recipient still needs a usable object or arrangement, explain what the obstruction rules out. You can propose a change to the obstructing condition. Give the recipient the answer under the original terms. If the proposal needs a decision, direct it through the agreed channel to whoever can change the condition.

Obtain further evidence or checking when its possible outcomes can change this use. C.11.DUA helps compare that contribution with its cost. The method can finish with a conditional result when conditional use is sufficient.

#### B.5.RR:4.5 - Apply the result and carry the change to its users

Give the commissioning party the conclusion and the conditions needed to use it. Delivery can complete the inquiry. Apply the result when implementation is yours. If the commission or a standing duty calls for further notice, establish who must give it and what each recipient may receive. A designated intermediary can convey an authorized conclusion or a change of status while protected premises stay with their custodian. If a required notice cannot reach its recipient on those terms, report that gap through the authorized channel. Unaffected uses can retain their earlier grounds.

Check the changed transition by the method appropriate to its claim. A small instance can reveal a substitution error; a proof establishes its stated general conclusion; an observation can test a physical consequence. Choose the check for the result being relied on.

Stop when the receiving question is answered at the required level, or when the remaining contribution has been located well enough to obtain it. A useful new question can begin another inquiry under B.5.

