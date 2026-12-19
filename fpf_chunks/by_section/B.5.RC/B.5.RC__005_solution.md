---
chunk_kind: "child"
pattern_id: "B.5.RC"
pattern_title: "Recover a Construction from Its Description"
section_id: "B.5.RC:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.RC/B.5.RC__005_solution.md"
commit_sha: "4d7650afcd350a22dce87d42393b9429ebf96001"
heading_path:
  - "B.5.RC — Recover a Construction from Its Description"
  - "B.5.RC:4 — Solution"
line_start: 51624
line_end: 51697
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

Recover the construction in two connected directions: from the required result toward its prerequisites, then from the available inputs toward a result. Keep the needed property in view throughout. The following actions form an order; return to an earlier action when a missing condition changes the construction.

#### B.5.RC:4.1 - Fix the result and starting situation

Say what the next user needs to obtain and what they will do with it. Recover the conditions that distinguish a usable result: for example, a triangle on a supplied side, a display design that uses the supplied fittings, or data in the format required by a calculation.

Identify what the task supplies and what it leaves you to construct. For an exact reproduction, recover which objects, operations or resulting features must be the same. When an equivalent result is allowed, work back from the property its recipient needs. For a display stand, two panels that fit the same upright may put different loads on its base. Follow that difference as far as it affects the requested design. If proving existence settles the question, the proof can finish the work. If a particular object is due, locate the operation that can produce it.

Use the actual input when it exposes the missing operation. A smaller case is useful when it retains the troublesome dependency and makes the operation easier to recover.

#### B.5.RC:4.2 - Recover the operations

Read the description for ways of forming, transforming or combining the objects. For each operation needed by the case, recover:

- what it takes as input;
- the conditions under which it can be used;
- what it produces.

This information can appear in a definition, diagram, earlier construction or convention used by the source. A verb such as “combine” is enough only when its operation is recoverable. Otherwise ask which parts are combined and how.

In a mathematical account, include the formation and equality rules that the construction uses. A rule for forming an object and a claim about its properties do different work: the first supplies an object for a later operation, while the second may justify applying that operation. Both can be needed.

Use the rules of the account being recovered. For a physical assembly, a joining operation may require compatible fittings and available components. For a mathematical expression, using one value at two places depends on the rules of that expression. Recover the relevant condition where the construction relies on it.

#### B.5.RC:4.3 - Follow prerequisites backward

Start with an operation that produces the required result. Ask what must be available just before it can be applied. Repeat for any prerequisite not supplied.

Keep **joint prerequisites** together: drawing a segment between two points requires both points. Keep **alternative constructions** separate: either one complete construction or another may produce an acceptable result. Where several later steps use an intermediate object, retain that shared dependency instead of creating several unrelated objects.

Stop tracing a branch when it reaches an available input or an understood subconstruction whose starting inputs are available. The resulting dependency structure may have shared parts and alternatives. Draw it when that helps retain them; the structure does not have to be expressed as a graph.

If tracing returns to a result that it requires, examine the source. It may describe an iterative construction with a starting value and stopping rule, a simultaneous problem with a separate solving method, or an omitted prerequisite. Recover that method or prerequisite before treating the circular description as executable steps.

A missing operation gives a focused question: “How is this intermediate object obtained under these conditions?” Return to the relevant source passage or specialist with that question. When you propose an operation yourself, treat it as a contribution to the construction and establish the conditions for using it.

#### B.5.RC:4.4 - Carry the construction forward from its inputs

Begin with the available inputs. Apply an operation when its prerequisites and conditions hold, retaining the output needed by later operations. At an unfamiliar transition, write, draw or perform enough of it to see what changes.

If the construction uses a notation you can read but cannot operate with, use A.6.3.RT to prepare a usable expression under its rules. If interpreting the notation remains the difficulty, obtain that missing preparation. A more legible expression helps only when it preserves the relation required by the operation.

If the source guarantees that a suitable object exists, does it also give you a way to obtain one? If you already have a result that meets the present need, use it. When you must be able to repeat the construction, look for a choice hidden in the example. Could the operation have produced something else?

Retain the difference between the construction being described and the trial. One successful trial can reveal the method and expose a gap. A claim about a whole class of inputs additionally needs the argument or other subject support appropriate to that claim.

##### B.5.RC:4.4.1 - Who gets to choose the result of an operation?

Try replacing the result in the example with another one the operation allows on the same input. Where would your construction first fail? If the performer can select the result, recover how to make that selection. If a service can return either result, the performer may be able to reject the unsuitable one and still have no way to get the other. Could every retry return the same answer?

**When you need a guarantee**, start with a request you can actually make. Establish that the service will answer in time or show how to finish even if it does not. Can you use every answer it may give to that request (C.39.SA §4.3)? If one would defeat the construction, work back from that answer in two directions.

* **Before asking**, what makes that answer permissible? Find the part of your request that lets the supplier offer it. How would you have to change that part to rule out this answer and others that fail for the same reason? Check that you may make the new request, that it still has a solution and that every remaining answer works for the original task.
* **After receiving the answer**, what property does it still have? What operation could use that property to produce what you need? Try the operation on the other answers too. If you would act differently, how would you tell when to do so? Try using just what reaches the performer. To find what to keep from the original input, imagine you have finished. What could you recover from the required result that the performer could have lost along the way? Can you put that information back, and would it suffice together with the reply?

You can change both the request and how you use the reply. To find a gap, look for different jobs that could reach the performer with the same information. A procedure using only that information must work for the whole group. If it cannot, ask where someone can still distinguish the jobs and use that distinction in time (C.39 §4.3.4). If you devised the request or conversion yourself, distinguish it from what the source supplied. Establish why it works under the allowed operations. If the job permits occasional failure, assess the proposed procedure against that allowance.

#### B.5.RC:4.5 - Establish the property and continue

Recover why the constructed object has the property the next use requires. An auxiliary construction can make the argument possible; an established property can permit the next construction step. Use B.5.RA when the argument is present but its reasoning remains unclear.

The stopping point can be:

- the required object and a sufficient account of the property being used;
- an answer about existence or impossibility, with the grounds that establish it, when that was the question;
- a conditional construction whose unresolved condition matters to the next decision;
- an identified missing input or operation, with enough context to obtain it.

Select the support needed for that next use under C.11.DUA and the relevant subject method. A design calculation, mathematical proof and trial assembly answer different questions. If an existing result supplies the needed support, use it.

An explanation to a collaborator should let them continue from the recovered result or address the localized gap. Use the drawing, expression or conversation when it carries that information.

