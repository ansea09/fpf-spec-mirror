---
chunk_kind: "child"
pattern_id: "B.5.MPC"
pattern_title: "Connect Physical, Mathematical and Computational Reasoning"
section_id: "B.5.MPC:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.MPC/B.5.MPC__005_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "B.5.MPC — Connect Physical, Mathematical and Computational Reasoning"
  - "B.5.MPC:4 — Solution"
line_start: 53720
line_end: 53877
dependencies:
  - "A.15.9"
  - "A.3.3"
  - "A.6.1"
  - "A.6.3.RT"
  - "B.3"
  - "B.3.3"
  - "B.5"
  - "B.5.4"
  - "B.5.MPC.IC"
  - "C.11.DUA"
  - "C.16"
  - "C.29"
  - "C.29.1"
  - "C.29.2"
  - "C.29.3"
  - "C.39"
  - "C.39.INV"
  - "C.40"
  - "U.Dynamics"
keywords:
---

### B.5.MPC:4 - Solution

Start with the physical difference the answer must resolve. At each step ask what result the next operation needs and under what conditions it can use it. Work back to what the arrangement can produce. Then follow the proposed result forward through those operations. Where a connection is in doubt, look for a change the receiving operation would have to detect. Could it leave the supplied result unchanged?

The long mantra keeps the whole question available while attention moves between contributions:

**Which physical difference matters? → What could cause it, and how could we observe it? → Which mathematical relations express that account? → What must we still be able to tell apart? → What can we derive, and what must we compute? → How will the device or operator carry out the steps? → What physical effect or observation follows? → What can we now conclude or do, and what would we still need to find out?**

The arrows recall result dependencies. They do not prescribe the order in which contributors must discover, receive or develop every contribution. A theorem, algorithm, measurement or physical mechanism can be the first available input.

#### B.5.MPC:4.1 - Recover the physical difference the answer should resolve

Identify what the recipient needs to understand or change. Trace the effect into its intended use. Vary where or when it reaches the recipient, how long it lasts or the load under which the equipment works. Look for a change that could alter what the recipient can do or establish. If the effect is itself specified, recover the values and operating range the specification covers. For a limit, identify the instants or intervals it covers. Trace when the receiving operation uses the effect and check any timing set by rule or agreement.

Recover what is already available. Start with a physical account, a mathematical result or an executable procedure. Work forward to the decision it could support. At the first step that cannot use the result as it stands, compare what the result establishes with what the step needs. Look for a law, observation or operation that could supply the difference in this arrangement. Keep the conclusions that do not depend on it.

Use B.5:4.1 when the question needs formation or revision. B.5.4 helps recognize the participants and relations of an explained concept in a concrete situation. If the receiving use is unclear, work one small consequence of the available result and ask what it would let someone decide or do. Retain a theoretical question when its answer could enable a worthwhile construction, explanation or later inquiry.

#### B.5.MPC:4.2 - Propose the physical account and the observations it needs

Start where and when the effect is needed or observed. Trace what could produce, transmit or divert it. Use the arrangement to find which parts can interact under those conditions. For each quantity locate its bearer, time and reference. Trace any reading back to what the instrument responds to. Use the governing relation to infer or bound the quantity, marking assumptions. Hold the subject fixed and vary the reference, then allow for what observing could change.

Obtain the physical or operating rule for each interaction you rely on. What maintains its conditions? Distinguish a relation you have established from one you assume. Use A.3.3 to construct the configurations, retained state and allowed continuations. Obtain the governing laws and mechanisms from the subject practice.

**How much of the arrangement do we need?** Hold the proposed description fixed. Vary an omitted interaction or a condition outside the boundary. Could that change the answer? If so, include the difference, justify a restriction or derive a conclusion that survives the variation. For a guarantee consider every permitted continuation. For a claim about what happened, determine which continuations remain possible on the evidence. A bound can settle one question without determining the whole course of events.

When observations supply an input or test a consequence, construct the relation between the sought quantity and the indication. What does the instrument respond to directly? Work back through each intervening interaction. Use C.16.MR §4 for the measurement relation and C.16.IR §4 for what the indications can settle (C.16 §§5.3–5.4). Carry the compatible values into the decision (§4.3). Obtain a tighter bound or a further observation where the uncertainty matters. If a weaker question is useful, explain what answering it contributes and what remains open for the original use.

**Are we in a position to judge agreement?** Use the model of the process to predict the quantity and the model of the measurement to interpret the reading. Compare them at the same event, allowing for any interaction with the instrument. Alternatively, use both models to predict the indication. Apply the criterion for this inquiry, allowing for uncertainty in both the prediction and the measurement. In each possible account use one value for a shared input and work out its effect on each side. Include errors peculiar to either side. If acceptable and unacceptable discrepancies remain possible, trace the difference back to the uncertain inputs. Try an observation whose possible readings separate the two accounts and check it against the other possibilities (§4.3).

Return a proposed physical account and its consequences under stated conditions. An unknown interaction or calibration is a useful missing contribution when it determines which mathematical question can be constructed.

#### B.5.MPC:4.3 - Construct an interpretable mathematical question and expression

Choose mathematical objects for the participants, quantities and relations the physical account distinguishes. Specify what an admissible input represents, what each operation does to that interpretation and how to read the result. Could the same mathematical object represent several physical situations? What conclusion, if any, holds for all of them?

Derive the mathematical constraints from the physical rules. For each step identify what it assumes about preparation, permitted changes and observation. A necessary condition can rule out a proposal. To obtain an executable construction from a mathematical solution, show how to realise it under those same conditions. Use C.29:4.1 for correspondence and return. When an operation or a compressed representation must preserve a result, use C.29.1 to compare performing the source operation and then transferring its result with transferring the inputs and then performing the receiving operation.

**Will a sequence still work?** Match the inputs and outputs at each join. For an exact result, use the comparison above at each step. Can we perform the translated step on each transferred input where it is due? Does it give the transfer of the required output, including what the next step needs? Start with the transferred input. After each step this gives the transferred result so far, hence the result of the whole finite sequence. Can we read the required answer back from it? To preserve the rule for putting operations together, check also that the operation leaving every input unchanged translates to the identity and that translating any permitted pair of successive operations gives the same operation as composing their translations. Apply this to each prefix and its next operation. Establish the equalities on the inputs the claim covers. Translating every operation to the identity could preserve both laws of composition while losing a change that the calculation must represent. Check that any other decomposition of the same operation gives the same result. For an approximation, take the full range of error at a join through the next operation. Separate tolerances for individual steps need not secure the final tolerance (§4.4).

Try to defeat the interpretation. Find two permitted histories that yield the same representation but require different answers. If you find them, no calculation on that representation alone can distinguish the answers. If you can choose the measurement, [work out when and where the histories are still distinguishable](https://fpf.tools/B.5.MPC.R:4.3). A reading sufficient for the old purpose can [come too late for the new one](https://fpf.tools/C.40.CD:5.3). Retain the missing difference, restrict the cases or derive a weaker consequence. For a choice among several acceptable actions, test the whole group below.

**How much must the instrument distinguish?** Start at the point of choice. What can we send or set there? For a guarantee, derive for each command which physical situations permit its execution and ensure that every allowed execution produces the intended effect within the stated limits. For each reading recover the situations that could have produced it ([C.16.IR §4.3](https://fpf.tools/C.16.IR:4.3)). Include what the target itself tells the operator, everything else the operator can use in time and any changes before the command takes effect. If no situation in the model fits an actual reading, check the report and the assumptions before choosing. For each nonempty group keep the commands that work throughout it. One suffices if we can prescribe the command. If the operator may choose its form, [preserve that choice](https://fpf.tools/B.5.MPC.IC:4.2). When choices are divided, group the situations separately for each participant by what that participant can tell in time. Try one setting per group for each participant. Check the combined command in every possible situation. If one participant is free to choose among settings, include every choice left open and what the others will know when they choose. If it fails, reconsider those choices together (C.32.LCA §4.4). To rule out a common command for a single chooser, account for every setting available in time. Show for each that in some case in the group it is unavailable or forbidden, or that an allowed execution could miss the intended effect or violate a limit. If none works throughout, each choice on that information can fail in some compatible situation. Checking pairs alone can miss this obstruction when different pairs rely on different commands.

**Where did we lose the choice?** Establish the range of physical situations the conclusion must cover. Check that the model includes them and represents the available controls and initial states. For each situation consider what the apparatus could do from that start. If no command could secure the effect even with that situation fully known, try changing the means of acting or preventing the equipment from reaching that state. If you would have to change the target or a limit, establish what sets it and who could revise it. When each possible situation admits a command, group the situations successively by what the instrument reports, what the computation retains and what the operator can use by the deadline. Include any other information actually available at each choice. For any group with no common command at the point of choice, work back to what distinguished those situations. Did the instrument ever register that difference? If it did, trace where the distinction disappeared. Otherwise look for a measurement that could reveal it in time. A new display of the same insufficient reading cannot restore the missing fact. If the computation merged distinguishable inputs, change its state or update rule (CMP.16 §4.2). If it kept the distinction, follow the operator’s reading and access to it (NOT.1 §4.3, NOT.7 §4.2). If an early signal can guide another measurement but will disappear, [design the question and the later reading together](https://fpf.tools/A.6.3.RT.OE:4.5).

**Must we choose the form of command before the reading?** One form can work for some readings and another for the rest, yet neither may work throughout. [Work out what to report](https://fpf.tools/B.5.MPC.IC:4.3) from the decisions still open. If the sender must report before learning the target, each signal has to support a [rule for acting on the later information](https://fpf.tools/C.39:4.3.4.13). Which moves must it serve? Use the [interval construction and display test](https://fpf.tools/B.5.MPC.IC:4.5) when each command for a target works on one closed interval of a measured parameter. Check the targets, readings and other conditions there (§5.1).

**Can we turn the question round?** Keep the interpreted relations. Identify what the new question supplies and what it asks for. Release a former given only if it can now vary. Substitute what is now given, apply the limits of the new task and retain all simultaneous solutions within the physical and computational limits. Read off the possible values of the new unknown. Substituting them back checks a proposed solution. To exclude other values, show why every admissible solution must obey the restrictions you used.

If none works, check whether a target value or limit is open to revision. If it is, let it vary while holding the other commitments fixed. Find the values for which a complete solution exists. For one choice among finitely many settings, take each through the physical relation. Collect the revisions it would satisfy in every physical situation the chooser still has to allow for. Take the union across settings we are free to prescribe. For successive decisions use a whole rule that acts on the information available at each decision in place of a setting. If a revision changes that information, work out the rules afresh. To derive the set without listing it, eliminate the other unknowns from the constraints. Establish necessity from those constraints and sufficiency by constructing an admissible setting for each retained value. Keep gaps and open ends. A bound on the set can rule out a request. Before offering the bound itself, find a solution attaining it. If the bound cannot be attained, check which attainable values, if any, would still serve the recipient. Return those options to whoever can change the target or limit. If no value works, identify what still prevents the effect. With uncertainty, respect the order of decisions above. Can the participants secure the result together using only the information and authority each will have when choosing? See [§5.1 of B.5.MPC.R](https://fpf.tools/B.5.MPC.R:5.1).

An equality constrains quantities. A program assignment changes a stored value. Check the dimensions, scale, sign and range of each expression, then choose how to compute the required result (C.29.2).

**Let the notation reveal a missing operation.** Which distinctions must we see together? Which relation must we follow through the calculation? Try the operation on a compound expression. Read the result back in terms of the physical participants. If the notation hides a difference, can we give another value to a feature that already carries meaning? Check whether old expressions would acquire a second reading. If the feature is already in use for another distinction, try one the notation leaves free. After combining, transforming and transmitting the expressions, recover each participant and event needed for the calculation under the user’s conventions. Could two assignments give that same expression and require different operations or answers? See §5.1 for a change of notation that preserves an earlier convention.

Choose a different representation or develop one if the operation remains hard to express. To follow a chain of interactions back to its starting point, represent the participants and their connections (§5.2). To check that every change takes an item from one state to another, lay out the mutually exclusive possibilities side by side (§5.3).

When a quantity recurs, give its occurrences separate indices (A.6.3.RT §4.1). Which participant, event and reference does each concern? What would make the values equal? Derive the result before imposing equality. Which differences have to be measured, bounded or prevented, and which disappear from the answer?

For readings relative to an origin, express the positions `nᵢ` and the origins `bᵢ` along one fixed axis at the same scale, without wraparound. If `rᵢ = nᵢ − bᵢ`, subtraction gives

`n₁ − n₀ = r₁ − r₀ + (b₁ − b₀)`.

A common origin cancels. If it could change, find the shift, retain its possible values or establish why it does not matter for the intended decision. For a prescribed displacement solve the same relation for the target reading `r₁`. Who can relate the observation and the command to their respective origins before the command takes effect?

**Do we need to know the shift?** Suppose we ask for a displacement from `L` through `U` on one axis, with a constant scale and no wraparound. Express the original start as `x` counts from the zero used for execution. With `h > 0` units of travel per count, reaching the integer target `q` exactly gives `(q − x)h`. At the end of the command we need

`x + L/h ≤ q ≤ x + U/h`.

For each possible combination of starting count and scale, keep the integers in that interval that the device accepts. Respect any relation between the two quantities. A target common to all the sets does the job even if it produces a different displacement in each case. If each set has a target but none is common to all, what observation would restore a choice?

If the device can instead add a given number of counts, ask how far it will already have moved when it starts adding. A changed zero alone need not change this command. For either form [work out how much uncertainty the reading can leave](https://fpf.tools/B.5.MPC.IC:4.4). If an earlier instruction can still move the device **after** the new command finishes, find when the displacement has to be within tolerance (§4.1). For each form of command, include all movement up to each such instant. For a whole interval, bound the excursion between observations too. With a new zero or a change of controller, [check the order of the effects](https://fpf.tools/C.43.CT:4.4) before asking for a more accurate reading ([B.5.MPC.R §5.4](https://fpf.tools/B.5.MPC.R:5.4)).

#### B.5.MPC:4.4 - Obtain a sufficient consequence or construct its computation

Choose the result the use needs: a value, distribution, statistic, bound or property of ongoing behavior. A witness can establish one feasible arrangement; a counterexample can refute a general claim; a proof can establish an obstruction; a bound can settle a threshold decision. Compute an exact numerical answer only when that answer contributes to the use.

When a procedure is needed, construct its inputs, retained state, elementary operations and output interpretation. Explain how it obtains the mathematical result and why it terminates, or which property it preserves during continued interaction. C.29.2 supplies this formulation work; the relevant algorithmic or mathematical Method supplies the construction and its argument. B.5:4.2 and B.5:4.3 help recover a construction or a decisive proof step that the available explanation leaves inaccessible.

Read the computation back through its interpretation. Which state records work still to do? Which distinctions must survive the next operation? Can the procedure return the evidence needed to interpret a failure as well as the result of a success? If a state transition could represent several physical events, establish which conclusions hold for all of them. Compare recovering a witness of failure (§5.2) with recovering the state of a physical process (§5.3).

**How accurately must we compute?** Carry the possible inputs, numerical errors and execution outcomes into the physical quantity the user cares about. Keep shared conditions together. For an inclusive upper limit, an upper bound within it settles compliance. An upper bound above the limit can be loose. To establish a breach of the guarantee, show that a violation is attainable. For a rounded command, compare the attainable values before rounding with the boundaries between commands. If they straddle a boundary, identify which commands could actually be issued, including the rule at a tie. Trace each through the physical conditions that could cause that choice. For nearest-step rounding on a uniform grid within range, the distance to a nearest point is at most half a step. Convert it to the quantity of interest using the physical relation. If every possible effect is within the allowed limits, deciding the exact rounding may add nothing. Otherwise follow the failing combination back to the assumption, calculation or execution that permits it. Section 5.1 follows the rounding error back to the physical quantity.

For a resource claim include obtaining the input, representing it and interpreting the output. Determine which costs recur as the arrangement changes and which results can still be used. A bound on the work after input preparation leaves the preparation cost open.

Use a supplied proof or computation when its premises, meaning and relevant resource conditions fit. If an operation is missing, suppose its result were available. Which effect of having it would let the next operation proceed? Look for that effect in what the arrangement can already do, including the part of a failed attempt that worked ([C.39.INV §4.2](https://fpf.tools/C.39.INV:4.2)). A conditional answer or a bound can settle the use while the larger construction remains open.

#### B.5.MPC:4.5 - Connect the computation to preparation, execution and observation

Begin with the abstract input and explain how the proposed arrangement represents it. Then identify the system actions that perform the operations and the observation or final state from which the result is read. Use C.29.3 for this realization comparison.

Compare two routes for the input:

~~~text
abstract input → stated computation → abstract result
abstract input → prepared system → system operation → interpreted result
~~~

Does the second route preserve the equality, bound, statistical agreement or behavioural property the receiving use needs? Establish preparation and interpretation separately. The relation that lets us read a quantity from a physical state need not give us a way to prepare that state.

Check the representable range, units, origin, initial state and permitted order. **What can the program prevent?** Try exchanging two quantities at an operation that uses them. If the exchange could change the physical instruction, follow each quantity from its source into that operation. If the inputs play different roles, try giving those roles distinct types in the interface. Specify the operations each admits. On the same axis with one origin and scale, subtract the current position from the target position to find the displacement. Add that displacement to the current position to get the target. Both kinds of quantity can be in metres. A check for two positions still accepts the subtraction in reverse. To catch that reversal, distinguish the target from the current reading at the point of use. When a message supplies the origin or the command mode at run time, check it against the device settings before interpreting the number. If the message and the other available information leave several interpretations open, use §4.3 to find what, if anything, we can still send. Derive how the executing system updates its state from the input. Does that operation replace a value, modify it or require a resource to be available exclusively? What further state must be supplied or held fixed for the correspondence to survive? Section 5.3 shows how exclusive possession can enforce a limit.

**Could the calculation still change the action?** At planning time, project each proposed command through to its physical consequences. When could the effect still serve its purpose and meet any deadline? Work back to when we can start, allowing for preparation, computation, transmission and the response of the system. If the effect must occur strictly before a limit, allow for that in the start time too. If an early bound already rules out the proposal, return it in time to revise the plan ([C.43 §4.5.1](https://fpf.tools/C.43:4.5.1)). If the state can change while we calculate, follow it forward from the time of observation with the actions actually in force. Establish what continues to act even if computation stops. Interpret an observed run with the timing it actually had.

Establish the event that completes the requested physical action. Distinguish termination of computation, acceptance of an instruction and completion of its effect. What evidence connects their times? Include any settling interval or other preparation the measurement relation requires.

For a design question return what the proposed realisation can achieve under the stated conditions. For a claim about what happened obtain and interpret the corresponding observations. Follow each observation only as far as the event it establishes.

Use an existing adequate implementation when this comparison is settled for the receiving use. A manual procedure, analog apparatus or controlled material transfer can supply an execution. Its adequacy follows from its permitted operations and interpretation, not from whether it contains digital software.

#### B.5.MPC:4.6 - Which contributions do we need together and which can replace one another?

Take each result where it is used. Trace the operation that supplies it back to the inputs it uses, what it consumes and what must hold while it runs. On paper, omit the operation and see what you could still establish or do. Keep any separately prescribed operation or test (§4.7). Look for another way to supply what is missing. If you find one, check which inputs and assumptions the two ways share. Keep the answer with the derivation, diagram or explanation. A short case may need only a sentence. For a shared design it can help to draw the dependencies.

An **AND dependency** means that the contributions are needed together for the stated inference. Establish that their premises hold for the **same** arrangement and use. With several available configurations, retain the ones meeting each condition and intersect the sets. An empty intersection rules out that route even when each condition is attainable on its own. Check that a surviving configuration also permits the operations together.

An **OR alternative** is a different sufficient way to obtain the result needed by the receiving use. A proved upper bound at or below the limit can establish that the limit cannot be exceeded. If the bound extends above the limit, a tighter bound or an attainable violation can settle what that bound leaves open. Computing the maximum when it exists is another route. Each route retains its own assumptions. Two different approximations do not become sufficient alternatives merely because both return a number.

For a conditional physical consequence, one useful small rendering is:

~~~text
applicable physical account
AND mathematical interpretation
AND (sufficient direct consequence OR sufficient interpreted computation)
→ consequence for the physical question
~~~

A computation needs a procedure, an execution needs an adequate realization, and a claim about observed behavior needs observations and a measurement relation. Stop where the question is answered. An adequate upper bound can save the cost of finding an exact optimizer.

Enter a result where it is used. Recover its inputs and conditions backward, then continue forward with its consequence. If an input is missing, try another sufficient route. Does that route still rely on the missing premise? Agreement between routes that share an assumption cannot establish the assumption.

A failed connection can send the inquiry back to its physical account, mathematical construction, notation, procedure, realization or question. Use B.5.MPC.R to locate the incompatibility, construct a sufficient repair and carry it through the affected contributions. If several causes remain compatible with the observations, obtain a discriminating contribution or use a sufficient conditional result.

For a discrepancy in §4.2, what if the physical system or the measuring device did not operate as specified? What if both did, but either model misrepresents the operation? Derive what each explanation predicts under a change we can make or a condition we can check. Changing either apparatus can restore agreement without explaining the earlier result. See [B.5.MPC.R §§4.3–4.4](https://fpf.tools/B.5.MPC.R:4.3) and its [meter that changes the circuit](https://fpf.tools/B.5.MPC.R:5.3).

B.5.RA supplies argument recovery and B.5.RR supplies general reasoning revision; C.29.1, C.29.2 and C.29.3 supply the transfer, formulation and realization methods respectively. Retain unaffected contributions whose conditions and meanings hold.

#### B.5.MPC:4.7 - Return the consequence and choose what to do with it

Explain the result in the original physical terms. Which change is possible, which is ruled out and under what conditions? Identify the physical operations or observations that give a mathematical witness its force. Where the result is conditional, state which untested condition could change the decision.

For a remaining uncertainty, vary what is still open while keeping the observations fixed. Check whether a required answer or its grounds would change. For a command, group the situations the operator still cannot distinguish in time and check whether any one command works throughout each group (§4.3). If a distinction still matters, trace it to an observable effect and compare the predicted readings or other evidence (§4.2). If the physical alternatives are already distinguishable, at which step does the distinction disappear? Ask for a representation that preserves it or a way of acting that works without it. Locating the gap can prevent further work on the wrong question.

Distinguish the consequence of an obstruction. A mathematical contradiction blocks a construction under its stated premises. A physical restriction blocks an intervention under the applicable laws. An expensive computation can remain mathematically possible while unavailable within the resources of this use. Their repairs can require different questions, arrangements or Methods.

Stop the inquiry when the supported result answers the intended question. Carry out any demonstration, test or execution still required. When development is the purpose, work one consequential variation far enough to reveal a new construction, obstruction or missing operation. Explain which additional action or longer inquiry it could enable. Can the result [suggest another problem worth solving](https://fpf.tools/C.40.CD:4.2)? Use B.5 §4.4, C.39 and C.40 to develop the question and the means of answering it. Weigh the gain against the cost of continuing.

#### B.5.MPC:4.8 - Divide work by the result each contributor must supply

Allocate work around the dependencies above. Ask for the formulation when the equation itself is missing. State the question, available inputs, needed contribution and intended use (A.15.9). One agent can supply the physical model, proof and computation. Several can share the work if each can get the explanations needed at the point of use.

Follow one result into action. Who proposed the rule, who chose it and on what grounds? Who checked that it applied, computed the consequence and interpreted it? Which choices did the result lead someone to reconsider? What did they change or decide to keep? Distinguish authority to act, execution and use of the answer (§§5.2–3).

**What could the developer still change without the supplier?** Try changing the effect the recipient needs, the operating conditions or what the recipient needs to establish about the effect. Trace which result would have to be obtained anew. Start from the relations and means that would remain. Can the developer recognise when to redo the operation, supply its inputs and obtain the new result in time? Where the supplier made a choice, recover what distinguished the alternatives. This can expose a need for an observation, a skill or the right to change a procedure while it is still possible to arrange it ([HCE.Reference §4.3](https://fpf.tools/HCE.Reference:4.3)).

Derive the preparation needed by tracing the revised calculation back to its inputs and the operations the remaining help leaves to the agent. For the agent’s actual ability, use evidence from comparable work. If doubt still affects the assignment, try such a changed job with the assistance the agent will have. If recognizing the need to reformulate is part of the task, examine the first attempt before suggesting a new unknown or supplying an equation. Whose capability did we undertake to change? It can be a [third party’s](https://fpf.tools/C.40.PC:4.1), even when the supplier and recipient already know how to do the work. Trace an instruction from the helper back to [who chose its content](https://fpf.tools/C.40.DC:4.2). The helper may be returning a choice the performer made earlier. Following that advice shows neither that the helper made the choice nor that the performer can make a new one (§5.1).

