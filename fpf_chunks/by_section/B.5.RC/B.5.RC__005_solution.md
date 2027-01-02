---
chunk_kind: "child"
pattern_id: "B.5.RC"
pattern_title: "Recover a Construction from Its Description"
section_id: "B.5.RC:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.RC/B.5.RC__005_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "B.5.RC — Recover a Construction from Its Description"
  - "B.5.RC:4 — Solution"
line_start: 54906
line_end: 55001
dependencies:
  - "A.6.3.RT"
  - "B.5"
  - "B.5.RA"
  - "C.29.1"
  - "C.29.2"
  - "C.39"
keywords:
---

### B.5.RC:4 - Solution

Work backward from the required result to its prerequisites, then forward from the available inputs. Keep the needed property in view. Return to an earlier operation when a missing condition changes the construction.

*What do we need to make? What do we already have? What has to be available together? What does each step leave for the next? Who can choose which result we get? Can we finish with any result they can give us?*

#### B.5.RC:4.1 - Fix the result and starting situation

State what you need to obtain. Where a further use matters, say what the recipient must be able to do with it. Vary the starting material, the way of making the object and the form of the result in turn. Which changes would defeat the construction, violate the commission or prevent an intended use? Keep the corresponding conditions (§§5.1–2).

Identify what the task supplies and what it leaves you to construct. For an exact reproduction, recover which objects, operations or resulting features must be the same. When an equivalent result is allowed, work back from the property its recipient needs. Follow a proposed substitution through every operation that uses the changed object. A substitute can fit one operation and defeat another. If proving existence settles the question, the proof can finish the work. If a particular object is due, locate the operation that can produce it.

Use the actual input when it exposes the missing operation. A smaller case is useful when it retains the troublesome dependency and makes the operation easier to recover.

#### B.5.RC:4.2 - Recover the operations

Read the description for ways of forming, transforming or combining the objects. For each operation needed by the case, recover:

- what it takes as input;
- the conditions under which it can be used;
- what it produces.

This information can appear in a definition, diagram, earlier construction or convention used by the source. A verb such as “combine” is enough only when its operation is recoverable. Otherwise ask which parts are combined and how. In a drawing, follow a mark back to the convention that put it there. Does a crossing mean contact? To build or examine the device, check what actually links the parts, using the design or the assembly as the question requires.

In a mathematical account, include the formation and equality rules that the construction uses. A rule for forming an object and a claim about its properties do different work: the first supplies an object for a later operation, while the second may justify applying that operation. Both can be needed.

Use the rules of the account being recovered. Can you put the inputs together in the form required? If two operations need the same object, what permits the second use? In a mathematical expression, check the rules for using a value in more than one place ([B.5 §5.5](https://fpf.tools/B.5:5.5)). For a physical operation, check compatibility and what will remain available (§5.2).

#### B.5.RC:4.3 - Follow prerequisites backward

At the step where the result is needed, recover what is already available. Compare it with the inputs to that step. For each missing object look among the source’s operations for one whose output can fill that role. Match its output to the required object and read the conditions this imposes on its inputs. Repeat for the inputs you still have to produce. Which operation turns a solution of the earlier problem into what we need here? Try going the other way if you need the earlier result back. A construction can establish existence even when the statement of existence gives no way to construct an instance.

Keep **joint prerequisites** together. Supply every input of the same operation under conditions that can hold together. Keep **alternative constructions** separate. One complete construction may suffice even if the others fail. Where several later steps use an intermediate object, retain that shared dependency and check what remains after each use (§5.1). If the object is consumed, can you supply enough for the steps together or change the construction?

Stop tracing a branch when it reaches an available input or an understood subconstruction whose starting inputs are available. The resulting dependency structure may have shared parts and alternatives. Draw it when that helps retain them; the structure does not have to be expressed as a graph.

If tracing returns to a result that it requires, examine the source. It may describe an iterative construction with a starting value and stopping rule, a simultaneous problem with a separate solving method, or an omitted prerequisite. Recover that method or prerequisite before treating the circular description as executable steps.

If the description leaves a gap, ask the source or a specialist how to obtain that intermediate object from the inputs at hand. If you can propose a step, identify it as your contribution and establish its conditions. To develop one, start forward from the available material. Which permitted operation supplies even part of the needed effect? At the point where its output falls short, work back from the receiving operation to what could make the two fit ([C.39.INV §4.3](https://fpf.tools/C.39.INV:4.3)).

**Which inputs could we add to finish with nothing to spare?** First try the construction with what you have ([B.5 §4.2](https://fpf.tools/B.5:4.2)). Suppose that the possible results, operations and additional inputs are finite. Each operation is available whenever its inputs are present. It gives definite outputs and leaves all earlier results available for reuse. Extra inputs can be ignored. Use [the calculation for sufficient premises](https://fpf.tools/B.5.RR:4.3.1) with “we can supply this result” as the claim. An operation gives the rule from all its inputs to its output. Include a final step requiring everything to be delivered together.

For each result keep the alternative sets of additions that would supply it. Begin with the empty set for what you have and the corresponding single addition for each input you could obtain. Give everything else no sets yet. At a step take one set per input and form their union. Try all combinations and all ways to supply the same result. Drop duplicates and strict supersets. Repeat until no list changes. Each change makes at least one more selection of inputs sufficient for some result. There are only finitely many such selections and results. Keep the steps that justify each retained set so you can carry out the construction. Conversely, every finite construction starts from these inputs and at each step uses at least the additions in one retained set. A cycle without a starting contribution supplies none.

One empty set at the finish means you need nothing extra. No sets means even all the listed additions would fail. Otherwise each set tells you what would suffice with nothing to spare. If only certain offers are available, find those that include at least one such set. For the fewest additions, count the items in each sufficient offer. For the least expense, compare their full costs. A larger offer can cost less. For help that might take a choice away from the learner, [check the opportunity to make the choice](https://fpf.tools/C.40.JD:4.2) as well as the delivery. If the supplier makes a choice, return to §4.4.1.

#### B.5.RC:4.4 - Carry the construction forward from its inputs

Begin with the available inputs. Apply an operation when its prerequisites and conditions hold, retaining the output needed by later operations. At an unfamiliar transition, write, draw or perform enough of it to see what changes.

If the construction uses a notation you can read but cannot operate with, use A.6.3.RT to prepare a usable expression under its rules. If interpreting the notation remains the difficulty, obtain that missing preparation. A more legible expression helps only when it preserves the relation required by the operation.

If the source guarantees existence, can you obtain a suitable object? For one use an object already at hand may suffice. To recover a repeatable procedure from a worked construction, start with its first choice or, if the steps are fixed, the first step you cannot perform. If only the required property is given, try it as a constraint on the output of a permitted operation. Work back to inputs that could meet it (§4.3), then try the operation and check the result. This gives a choice to examine. Which features of the input direct that choice? Can the performer obtain them before choosing? Follow the proposed rule for an arbitrary permitted input. Establish that each step is available, that it preserves the conditions needed later and that the procedure reaches the promised result. A successful trial can suggest a rule while leaving its generality and the author's actual choice open.

##### B.5.RC:4.4.1 - Who gets to choose the result of an operation?

Substitute another result allowed on the **same input**. Where would the construction first fail? If you can select the result, recover how. If a service can return either, you may be able to reject one without ever getting the other. Every retry could return the same answer.

For a guarantee, start with a request you may make. Establish timely delivery or show how to finish without it. Can you use every permitted answer (C.39.SA §4.3)?

If you can choose how to ask, fix one way to form the request from what the sender will know. For each reply as the recipient will see it, collect the original tasks that could have produced it. Split this group only by other information the recipient will still have. Can you give the recipient a procedure that works for every task left in each group? Test every permitted form of the reply. A failed group rules out that way of asking with those resources. Another way of asking can change which tasks are grouped together (§5.1).

* **Before asking**, what permits an unsuitable answer? Change the request to exclude the whole family that fails for that reason. Check authority, feasibility and every remaining answer against the original task. If the same visible reply can come from tasks that require incompatible continuations and the recipient cannot tell them apart otherwise, look for a feature of the query the sender can vary and whose effect the recipient can recognise in every permitted reply. For two tasks with no common continuation, try making their sets of visible replies disjoint. For a larger group it can suffice to split it into groups that each admit a common continuation. Check that the recipient can still construct the required result from each reply with the information they will have (§5.1).
* **After receiving**, what does even an unsuitable answer give you? Look for an operation that preserves the required properties while changing the choice the service made. Can you reach a suitable result from **each** possible starting point? You can change both the request and the conversion.

**Can we recover all the results from one?** Look for a change that preserves the defining conditions and takes one permitted result to another. Can the recipient perform it with what remains? For two results, retaining the reply and applying a known operation that exchanges them gives both from either. For a finite family of reusable results with decidable equality and a finite list of single-input transformations with decidable applicability and definite outputs, start with the reply. Apply each transformation to each newly obtained result where it applies, retaining only new results. This stops because each result needs processing once. A first missing result along any sequence would have been obtained when we processed its predecessor. The collection therefore contains everything reachable by these transformations. Does it exhaust the required family from every permitted start? Where operations consume their inputs, check that one execution can supply the required collection (§4.3).

**When may we discard a duplicate?** Before discarding one result as a duplicate, check what the recipient must still be able to tell apart, including which objects they must receive. For the finite construction above, if the job requires exact answers and availability after every step, group results by those answers and available operations. For each available operation, separate members that lead to different groups. Repeat until no split is needed. The groups then agree on answers and available steps after any sequence, one step at a time (MATH.2 §4.3.1). Where the objects themselves are due, preserve their identities. Two reports can agree even when only one of the underlying objects allows the next step. In that case keep the objects distinct.

**What must we prepare before the reply?** Suppose one choice of extra inputs has to serve a finite list of possible replies, all distinguishable in time to choose how to finish. The preparation leaves the possible replies unchanged. Under the conditions in §4.3, find the alternative sets of additions for each reply. If one reply has no sets, that reply defeats the guarantee. Otherwise take one set for each reply and form the union, trying every combination. Again drop duplicates and strict supersets. Any preparation that works must contain one sufficient set for each reply, hence one of these unions. Covering a union suffices because the recipient can choose the corresponding construction on receiving the reply (§5.2).

When the recipient must choose a step before distinguishing the replies, group the possible replies by what the recipient will know at that step. For each group find a single action that leaves a way to finish throughout the group. Check the choices together. If later the same agent or a successor cannot tell which earlier path was taken, use one instruction wherever their information is the same. The availability of a different construction for each reply alone leaves this open ([C.39.SA §4.3](https://fpf.tools/C.39.SA:4.3)).

**Can we count on finishing if we try again?** Suppose the list of situations is finite, the performer knows which situation holds at each step and each situation records everything that affects success, available steps and possible outcomes. Each offered step finishes and has at least one possible outcome. Mark the situations in which the required result is already in hand. In each round add those in which the performer can choose a step whose every allowed outcome was marked before this round. Keep such a step. Where the method dictates the step, test that step with all its possible outcomes.

Following the recorded steps decreases the round number until the job is complete. Count finished situations as round zero. The first round in which we can mark a situation gives the fewest steps we can promise in the worst case. A shorter guarantee would have to start with a step that already qualified in an earlier round. When no new mark is possible, every step from an unmarked situation can leave us in one. We can get stuck or keep missing the result indefinitely if those choices remain possible. Include any limit on repetition or remaining time in the situation before drawing that conclusion (§5.1).

**What do we have to keep before we ask?** Hold the reply and everything else the recipient can use fixed. Which original inputs could have led here? If no single continuation works throughout that group, some earlier distinction must survive or the request must change. To find a useful distinction, try recovering from a completed solution a quantity that would let you perform the missing operation. If the recipient can extract it from any solution, a way to construct a solution would also give a way to obtain that quantity. Now try the converse. Can you obtain that quantity before asking and use it with any reply to finish? For a choice that reverses when the input is reversed, look for a property observable in advance that singles out the required result among the alternatives. To check what to retain when other information will arrive later, [work out the rule each message must convey](https://fpf.tools/C.39:4.3.4.13).

Separate any operation you devised from what the description supplied. Did the request prescribe this reply or did the supplier select it? Recover the actual request, available alternatives, selection rule and evidence of the choice (A.3.1.MR §4.2.1). Then follow the reply into the operation that used it. If the job permits occasional failure, assess the proposed procedure against that allowance.

#### B.5.RC:4.5 - Establish the property and continue

Recover why the constructed object has the property specified in the task or needed for the next use. If both matter, establish both. An auxiliary construction can make the argument possible; an established property can permit the next construction step. Use B.5.RA when the argument is present but its reasoning remains unclear.

The stopping point can be:

- the required object and a sufficient account of the property being used;
- an answer about existence or impossibility, with the grounds that establish it, when that was the question;
- a conditional construction whose unresolved condition matters to the next decision;
- an identified missing input or operation, with enough context to obtain it.

Select the support needed for that next use under C.11.DUA and the relevant subject method. A design calculation, mathematical proof and trial assembly answer different questions. Use an existing result where it supplies the needed support. Carry out any demonstration or delivery still owed.

An explanation to a collaborator should let them continue from the recovered result or address the localized gap. Use the drawing, expression or conversation when it carries that information.

