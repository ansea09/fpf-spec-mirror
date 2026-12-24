---
chunk_kind: "child"
pattern_id: "C.43"
pattern_title: "Connect Observation, Choice and Action in Control"
section_id: "C.43:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.43/C.43__005_solution.md"
commit_sha: "23799eb0e8ff25ae71cddc2e0b5101f2f05235d8"
heading_path:
  - "C.43 — Connect Observation, Choice and Action in Control"
  - "C.43:4 — Solution"
line_start: 100533
line_end: 100887
dependencies:
  - "A.12"
  - "C.11"
  - "C.11.CRC"
  - "C.11.DBR"
  - "C.30.LCA"
  - "C.32.LCA"
  - "C.40.OD"
keywords:
---

### C.43:4 - Solution

Connect the current situation, available information, the rule or choice that produces an intervention, its realization and its consequences. For an existing arrangement, recover the relations that obtain and derive what they do under the relevant conditions; compare alternative explanations where the evidence leaves them open. For a practical continuation, construct and compare what could be done through that arrangement or a changed one, and establish how the selected action can take effect. An explanatory result can supply a premise for the practical choice without selecting that choice.

Use the following operations where their results are missing. Return from a consequence to the observation, rule, execution condition or purpose on which it depends. Preserve a sufficient contribution when the returned question leaves its grounds intact. The order below is a logical unfolding for learning and attention, not a required temporal sequence.

#### C.43:4.1 - Establish what is being controlled and what continuation is needed

Begin with the subject of the intended change and the systems that can realize it. A controlled system can be a machine, a person, an organization or another physically realized system. A controller can be embodied in one participant or distributed across several. These descriptions designate what the systems do in this relationship; they do not introduce essential kinds of system.

The change being organized can also concern work, capability, an applied Method or the model used in decisions. Establish separately what content is revised and which systems interpret it, act and produce the intended consequences. A model, goal, command and report are content used in that work, not additional physical plants.

Recover the present conditions from which action must continue. Include completed work, unfolding effects, resources already occupied, and commitments that constrain what can happen next. Maintaining the current practice continues its effects; it does not freeze the system.

State the result being sought, the conditions to preserve, the affected participants and the span over which the choice matters. These can be qualitative. An emergency response may need only a justified action until assistance arrives; an investment can require consequences over years. Establish whose decision can change a goal or commitment. Conflicting interests may require agreement, a legitimate governing decision or separate comparisons rather than one invented common preference.

A useful continuation is not always movement toward a fixed target. It can preserve an acceptable range, avoid a loss, keep several futures open, or investigate which outcome is attainable. When the goal is unresolved, obtain the missing purpose decision through the governing practice while identifying any bounded action that remains appropriate across the alternatives.

##### C.43:4.1.1 - Recover control relations before judging their quality

Relate the change being considered to the means of influencing it. Recover both why an input or rule is set in relation to the relevant outcome and how its execution can affect that outcome. The rule can be embodied in a mechanical arrangement, physiological mechanism, program or agreement. It need not represent alternatives explicitly or employ a conscious chooser.

In an explanatory inquiry, the proposed regulated characteristic and its relation to the mechanism are claims to investigate. Compare what would happen under a changed reference, observation, available intervention or disturbance. This gives the account explanatory content beyond describing a trajectory after it happened.

**Does the system actually divide the work this way?** An analyst can split a rule into two functions and describe the result of one as the input of the other. If you infer the intermediate result from the response, check what else could establish its value. Otherwise the proposed mechanism may fit every response by construction. Try deriving the same response without producing that intermediate result separately. If the two accounts agree on every observed response, ask where and when the proposed result would have to be available, what would use it and what would change if it arrived late or differed. Seek evidence at that connection. An explanation of the overall response can be adequate while the internal organization remains open (§5.3).

Keep three questions available. **Description** recovers the relations that obtain, their participants and the consequential gaps. **Explanation** derives what those relations do under the stated conditions, including an unwanted result. **Design** compares changes that could make the continuation more suitable. A descriptive or explanatory inquiry can finish without prescribing a new arrangement. In design, an intelligible description of the incumbent supplies a comparison basis, not a reason to retain it.

Control can be open over the interval being examined. A controller may follow a fixed schedule or adjust its input to a measured incoming disturbance before the disturbance affects the process. Trace how it sets the input and how the input reaches the controlled system. If the controller also uses an observation of the resulting state to select a later intervention, that return supplies a feedback path. Both paths can operate in one arrangement.

Feedback operates when an observation returned from the controlled system can affect a subsequent intervention on that system. Identify the decision and the interval. Which different reading could change the action, its timing or the decision to continue it? Several readings can call for the same action. To establish what happened on a particular occasion, recover the rule or judgement actually used and the information that reached it. A fixed schedule and an observation-dependent rule can produce the same recorded command. Evidence of how the decision was made can distinguish them even when the command stayed the same.

For a claim about the whole arrangement, state the property at issue and how it follows from what the parts do. Work back from the property to the contributing parts and the connections it depends on. A rule may operate within every unit while their joint response depends on how their actions affect one another. For example, if two loads account for the entire circuit load, their instantaneous powers at one instant add to the total at that instant. Mean powers measured over the same interval add to its mean total. Two displays read at the same time may report different averaging intervals. Limits that apply to both loads in the same operating mode give an upper bound on the total. Whether both loads can reach their limits together is a further question. Where regulators share capacity or change one another’s inputs, follow the connections that affect the claimed response. A unit can correct its own backlog while its allocation follows a fixed schedule. Several units can also produce a common response through their interactions. To extend a conclusion to other operating conditions, establish which limits, decision rules and connections still apply. Use **C.30.LCA** to describe the control relations and **C.32.LCA** when their organization needs to change.

The subject of the decision, the information and interventions available to each participant, and the physical realization can have different boundaries. One device can estimate, choose, act and modify its means. Several participants can jointly supply one influence, and each can be influenced by the others. Recover the contributions and how they are connected before allocating them to parts.

At the **pump scale**, a controller uses pump P’s discharge pressure to select its speed. At the **station scale**, it uses the combined outlet flow to decide whether to start the standby pump. Both pumps are parts of this pumping station. The first control objective concerns a property of P. The second concerns the station’s delivery as a whole. A single controller can compute both commands directly. To decide which properties it can control at each scale, relate the available measurements and interventions to the plant response, operating limits and time allowed. A speed command that raises the pump pressure can leave station delivery unchanged when the extra flow returns through a bypass.

A design for a single pump can have several **functional layers**. It assigns pressure estimation to an observation layer, target selection to a planning layer and speed adjustment to a regulation layer. To establish these layers in the installation as operated, trace which participant supplied the estimate, set the target or adjusted the drive, and which exchanges actually connected them. The estimate may inform both planning and regulation. The planner governs a regulator setting when the regulator uses its target. The sensor, controller and drive are all Systems serving different roles. An analyst may group all observations in one layer of a model to study signal loss, even when the running equipment exchanges those signals directly. Changing a caption on the operator’s display can affect a choice made from that display. To explain a change in an automatic command, trace the value and rule the controller actually used.

For the station’s delivery *method*, adjusting a pump target is a *submethod* if the delivery method includes that way of working and specifies when to use it. This grounds a claim about **scales of method composition**. Grouping functions by contribution or passing a target between them leaves that composition question open. Suppose the duty operator used the submethod at 08:03 on Tuesday to set P’s target. That particular performance is **Work**. A procedure prescribes the operation, and a control drawing can depict the intended signal path. If the drive controller executes a diagram, establish which revision it loaded and how that execution produced the command received on the shift (C.30.LCA:4.1).

A combined mathematical description can retain joint dynamics when a clean separation of states is unsuitable. Its coordinates do not themselves establish physical parthood.

For distributed control, preserve what each participant can know and do. Writing local rules as `u_i(t) = pi_i(I_i(t))` makes their information dependence explicit; collecting those rules into one notation creates no shared observation, communication channel or authority. Compare their joint effects with shared resources, timing and constraints. The constructive work is obtaining the required cooperation.

##### C.43:4.1.2 - Explain controlled self-change through its acting and changed sides

A continuation can change the means of later control: a model used for interpretation, a policy, a performer's capability, an allocation of work or the controlled system. Identify what is changed, what makes the change, why this intervention is selected or triggered, and how it alters later action. Then connect the resulting observations to the decision to retain, revise or undo that change where those alternatives are available. This extends the same account to changing control arrangements without assuming that their mechanism remains fixed.

Use **A.12** to recover the acting participant and changed subject. Its Reflexive Split applies when both are distinct entity parts or subsystems of one containing holon, with established parthood. Shared hardware does not require that their functional contributions collapse, while different roles or successive versions alone do not establish different entity parts. An ordinary account can retain the demonstrated action and change when that stronger internal-parts claim is not available.

Reflexive Split answers who acts on what inside the whole. The control explanation additionally connects the change to its regulating rule or intended result and to the consequences for subsequent work. An identifiable updater can install an unsuitable setting. Temperature drift can alter the same device without being the intervention selected to obtain that result. Random generation of candidates can be part of controlled search when the generation, examination and retention of variants form the arrangement; determinism alone does not establish such an arrangement.

For adaptation, distinguish updating the estimate of the current situation, changing an estimated model, adjusting the controller and changing the subject dynamics. Direct adaptation can adjust controller parameters without first constructing a new plant model.

When a property depends on those parameters, examine the combined operation of acting and updating under the conditions of the claimed property. A result for a fixed setting answers that fixed-setting question; the technical Method must establish which updates preserve it. Development adds the further question of changed attainable problems and means, developed in §4.8.

##### C.43:4.1.3 - Describe incomplete and unsuitable arrangements without inventing missing parts

Start from the incumbent's relations. An unexecuted command, a delayed observation, a response based on a stale assumption and competing local allocations can each explain a different failure. Retain the working contributions and recover the connection whose change could improve the receiving result. A globally unsuitable arrangement can contain useful local control.

| Existing arrangement | What the common account retains | What the next judgement needs |
| --- | --- | --- |
| A fixed input over the present interval | The way the input was set, its execution and the expected response; later feedback can lie outside this interval | Whether disturbances and uncertainty permit this continuation until another decision |
| Feedback that amplifies an unwanted deviation | The obtaining observation-to-action relation and its dynamics | A change of rule, sign, gain, delay or means whose consequences improve the relevant behavior |
| Several local controllers with conflicting demands | Each local rule, available information and influence | A feasible joint allocation, agreement or changed demand, rather than an assumed central chooser |
| A proposed action with no available means or authority | A recommendation or selected proposal and the missing realization relation | How to obtain the means or agreement, change the proposal, or state the remaining inability to act |
| An unexplained gap in the observed arrangement | The supported relation and the uncertainty about another contribution | An observation or source that can distinguish absence from an omitted description |

A mathematically degenerate case is useful when the mapping is justified: a constant policy removes dependence on new observations; a zero coupling removes a specified influence. A missing observation in the evidence is not such a zero.

Likewise, a coupled nonlinear arrangement need not be a limiting case of one linear model to be describable here. Choose or reuse an adequate subject model and establish its relevant behavior.

Apply **C.29** when a mathematical representation's choice, transfer or supported use remains unresolved. This preserves both a description of imperfect control and the stronger question of what should replace it.

##### C.43:4.1.4 - Recover the control claim behind the field wording

Read *control*, *management*, *regulation*, *governance* or *steering* in the claim where it is used. First identify what is being discussed: a field of practice, its methods, the participants doing the work, an arrangement, an intervention, a power to decide, or information about the result.

Then recover the subject being influenced, the condition or change at issue, the available information and means, and how they determine what happens. Preserve the established field name while making this relationship explicit.

In operations management, practitioners control how an undertaking produces and delivers its results: they connect demand, capacity, work, commitments and observed performance to changes in what is done. The word *management* does not exclude this practice from the common control construction. The discipline also studies and designs those operations. A calculation, forecast or inspection is a contribution to control when its result is used in that connection. The same distinction applies to strategic direction and to control at other horizons.

The organizational account must retain the conditions through which a decision can influence action: commitments, participation, rights, incentives and available resources. A right to issue an instruction and the means to have it carried out are different relations that can both be necessary.

*Governance* may concern how such rights, obligations and accountability are constituted or exercised; recover those acts and their effects rather than translating the word into a physical feedback mechanism. *Management* may also designate the people exercising a responsibility. Name those people when they are the claim's subject.

Likewise, an inspection called a *control* can establish a test result without selecting or realizing a corrective action. Identify the response that receives the result when the claim concerns continuing control. In translation, English *control* and Russian *контроль* are not interchangeable by default: the latter can mean checking or monitoring, while *управление* can name the wider arrangement. Preserve a source's intended meaning through the recovered relationship; do not replace every occurrence with one preferred English word.

The result is an ordinary, usable account such as: “The operating team changes job release using queue information, due dates, capacity and existing commitments.” Use C.30.LCA when the resulting observation, command or supervision relations need structural qualification; use the pattern that governs the remaining authority, commitment, measurement or evidence question. If the text already makes its intended meaning clear, retain it.

#### C.43:4.2 - Build the account of the situation needed for the choice

Separate the situation from what the decision maker can know about it. Identify observations, their times, relevant past actions and the assumptions used to interpret them. An observation of an earlier state becomes useful for a present choice through an account of what could have changed since then.

Choose the representation by the decisions it must support. A point estimate can suffice when its remaining uncertainty cannot change the response. A set of compatible situations is useful when one action must remain acceptable across them. Probabilities are useful when the evidence and decision justify comparisons of expected consequences. A causal explanation, a production schedule and a physiological model retain different distinctions because different actions depend on them.

**What must the decision maker be able to tell apart?** Start with the result the next action has to secure. Use the records of observations and past actions to work out which situations the decision maker still has to allow for. If none fits, check the records and the assumptions used to interpret them. To see whether the decision maker can guarantee the result, first suppose the actual situation were known. Which actions could secure the result in time in that situation? Ask this for each situation still possible.

* If any situation leaves no such action, identifying it would still leave the result out of reach. Change the means, prevent that situation earlier or reconsider the intended result.
* If the decision maker can select and carry out one action that works throughout, the guarantee is within reach without further observation. It can still pay to find out which action would give a better result (§4.4).
* If each situation allows a successful action and none works throughout, check whether the original records already distinguish situations that the working model groups together. Recover a useful distinction if it is available in time. Otherwise, consider a new observation or a change of plan that makes a common action possible.

A common action can exist and still take too long to find. Try preparing a rule in advance or moving the choice to a participant who can make it in time. If only exceptions go to that participant, who can recognise them and call for help soon enough? Check that the rule covers the situations at hand and that the needed information, authority and means reach everyone who has to act. If a search simply ran out of time, the existence of a common action can still be an open question (C.32.LCA:4.2).

**Would the proposed observation suffice?** For each possible report, ask which situations the decision maker would still have to allow for when the action falls due. Include the possibility of receiving no report by then if that can happen. Check that the decision maker can find and carry out one action in time for the entire group of situations left by each report. An action shared by each pair may differ from pair to pair (C.39.SMS:5.2). Include the time and resources spent obtaining the report. When participants decide separately, a choice made from their combined information may be impossible for them to carry out locally. Use C.32.LCA:4.4 to check whether each can select its own part and the parts will work together.

**Will the controller in service use that observation successfully?** A design may allow a good choice while the existing rule makes a poor one. Which combinations of timing and content can now reach the controller that never did before? If its past actions fit several rules, try a new combination on which the rules predict different outcomes for the controlled system. When replacing the way an observation is obtained, B.1.5.RS §4.3 shows how to check whether changing the input alone could suffice.

Check the information needed at the moment of action. Prediction can permit a justified action before a delayed measurement arrives, or compensate for some consequences of that delay. Retain the delay and the model assumptions that make this response possible. Preserve the effects of actual inputs and relevant history when they affect what the current observation means. Use **C.30.LCA** to recover an unclear control structure and **C.29** to choose a suitable mathematical representation. Neither a mathematical vocabulary nor a detailed model supplies missing observations. To find the last useful opportunity for an observation, [work back from the effect and check forward through the participants who can act on it](https://fpf.tools/C.27.RTA:4.4).

#### C.43:4.3 - Construct possible continuations, including conditional future actions

If you already have a course of action in mind, what could tell you whether it will work? Sometimes you still lack a useful alternative or a way to tell the alternatives apart. Use B.5:4.1.2 to find a relation in the available material, follow it to a consequence and devise a comparison or trial that could change your proposal.

Work back from the intended result. What would have to happen to bring it about? Then work forward from the means at hand. How much of that result could you obtain? Where the two accounts fail to meet, use **C.39** to obtain the missing contribution, revise the proposal or state which part remains out of reach.

A request for evidence can itself leave you with a choice. For example, a colleague asks you to validate a model. A full study would finish after the last opportunity to intervene. Which uncertainty could still change the action? A narrower check might settle it in time.

For a request or recommendation, identify who could do the work, what difference it could make to the decision and what it would cost (**C.11.DUA:4.1–4.4**). Bring the supported advice back to the choice of action. You may already know enough to act, have a reason to seek more evidence or be able to show where the proposal fails.

**When action depends on authority**, find the rule or agreement that applies to this participant and action. Who undertook to deliver which result (A.2.8:4.2)? What may the performer decide and do (A.2.8.PER:4.1)? If permission depends on a separate grant, establish who could grant it and whether it took effect (A.2.8.PER:4.4). A single agreement may settle both questions for different periods. Which event determines whether each provision still applies? If the plan depends on a change of terms, establish who can make it effective and whether the performer can learn of it in time ([C.32.LCA:4.6](https://fpf.tools/C.32.LCA:4.6)–4.8). Compare what the participants can do under the terms in force with what the change would allow.

**What can you decide now?** A continuation can contain an immediate action, a planned sequence, a rule that selects later actions from later information, or a change that makes new actions available.

A fixed sequence can work if no relevant change calls for a different action. Otherwise plan how to respond to what you will learn. You could choose again after each observation. When comparing alternatives now, account for what each would let you do then.

**How will acting now affect the next choice?** Include actions worth taking for what they could reveal. For each candidate, ask what can happen to the system and what the next decision maker could learn about it in time. For a guarantee over several decisions, repeat the test in §4.2 with the time and means left after acting. Group the possible outcomes by what the participants could tell apart at the next choice. Within each group, can they choose a common next action and still secure the promised result by its deadline? They may switch to another permitted plan as information becomes available. Rule out the first action if it can leave them unable to meet the commitment. A bound can settle the question if it covers both the promised result and its timing. Being able to take another step indefinitely can still leave the goal unreached (C.32.LCA:4.8).

For example, a trial can produce an item, expose a failure mode and consume the capacity needed to correct it. Trace which later choice the trial could improve and whether that option would still be available. Use §4.4 to compare the plans with and without the trial.

**When one participant acts on what another has done, who can tell which action was taken?** Try a rule for each earlier choice. Follow those rules from every possible starting situation through the outcomes they can still produce. At the next decision, bring together all the histories that look alike to the participant who has to act, including histories in which someone else acted differently. That participant needs one response for the whole group. If several participants decide separately, check their rules together ([C.32.LCA:4.4](https://fpf.tools/C.32.LCA:4.4)). Changing an earlier rule can change both the histories that can occur and what each participant can learn from them. Rebuild the affected groups.

For example, one operator must route a load to one of two lines according to a local reading. Another must start just the receiving line. A “ready” signal arrives in both cases. In a diagram the two routes lead to different start commands. With only that signal the second operator cannot choose between them. Identifying the line in the signal could suffice if the signal still refers to the right load and arrives before the start decision.

To decide what to communicate, find which responses the recipient could use across the situations that remain possible. What could the sender distinguish and convey in time? Try the proposed messages as actions in the same comparison. Include any effect of sending them on the rest of the work. A different division of work can also remove the need to communicate.

**Who keeps the choice?** One response may always work. To leave the second participant every suitable response, find what the first participant’s preparation permits. If every pairing works, no message is needed for compatibility. If the lists differ, the second participant needs to know which list applies in time to exercise that full choice. Use [C.32.LCA:4.4](https://fpf.tools/C.32.LCA:4.4) to derive what to communicate from what each already knows.

**Will new instruments preserve what the team can do?** Start with the last choice each participant can still change. What combinations of readings could reach them in time, with the delays, shared sources and possible outages of this installation? For example, two stations may report more often yet drop the time stamps you used to associate their reports with the same event.

**Compare arrangements.** If the participants each choose once without further exchange, use [C.32.LCA:4.4.1](https://fpf.tools/C.32.LCA:4.4.1) to find out which guarantees they could lose. When decisions recur, can each participant use the proposed conversion at the time of each choice? A later report can make every completed record look adequate while arriving too late for an earlier commitment. Apply C.32.LCA §4.4.2 for a sequence of observations independent of the actions. If you restore coordination by sending another signal, include the work and delay of sending it. Follow any change in later observations through the subsequent choices.

Avoid demanding a complete tree of all futures. Begin with contingencies capable of changing the decision, the constraints that protect continuation, and an adequate response to a remaining range of uncertainty. A bounded robust action can be preferable to a costly attempt to identify the exact situation. Conversely, an inexpensive discriminating observation can avoid an unnecessarily restrictive response. The comparison in **C.11.DUA** determines whether further inquiry can earn its burden for this receiving decision.

#### C.43:4.4 - Compare whole continuations from the starting conditions

Make alternatives answer the same question. Align the starting conditions, time horizon, outcome descriptions and resource assumptions. Retain differences that matter to affected participants. Apply **C.11.CRC** to construct what a finite change adds relative to the current configuration, and **C.11** to select among the warranted options.

A positive contribution relative to the present configuration is not yet a choice among available continuations. Another attainable use of the same means may be better. Conversely, a locally attractive component can fail when it requires unavailable complements, conflicts with another action or removes a later correction. Compare the connected consequences, including transition work, interactions and remaining choices.

The work of steering also changes this continuation. Further reasoning can change what an adviser can infer; presenting advice uses the recipient's attention; deciding to change can reserve means or establish a commitment; performing the change affects the subject.

Recover the contribution and burden of the move being considered. **C.11.DUA:4.2.1** explains this comparison when optional advice to change a way of working leaves it unresolved. The same participant can perform several of these actions, and an existing sufficient answer can make further reasoning unnecessary.

This distinction changes which interventions are worthwhile and when. Cheap computation can justify frequent consideration while interruption and transition costs favor less frequent advice or change. A warranted continuation may retain an idea for a later useful occasion, make a smaller change, obtain a discriminating observation or keep the current practice. Compare these possibilities against what they enable for the recipient over the relevant horizon. Section 4.5.1 constructs their timing and shared-resource relations. Reuse an adequate comparison or established response where it already supplies this answer.

Value information through the decisions it can improve, together with any separately justified use of the knowledge. For one decision maker with a specified probability model, a fixed finite set of available actions A, integrable utility u, and current information I, the gross instrumental value of a signal Y can be written as:

$$
\mathbb E_{Y\mid I}\negthinspace\left[\max_{a\in A}\mathbb E[u(a,\theta)\mid I,Y]\right]
-\max_{a\in A}\mathbb E[u(a,\theta)\mid I].
$$

The signal can be ignored and the former actions retained here. Include acquisition, interpretation, delay and displaced work in the net comparison. When testing changes the system or the available actions, [rebuild the comparison for what each test leaves possible](https://fpf.tools/C.11:4.2.2). Then try withholding a distinction from the report alone. The two changes can have different remedies.

The existing information matters. Two signals that are useful separately can repeat one another; a weaker isolated signal can be more useful alongside what is already known. Brooks, Frankel and Kamenica's comparison of signals provides the source basis for this dependence. Entropy reduction is not by itself a substitute for the receiving decision's gain.

Keep feasibility, outcome preference and assurance distinct in the comparison. An option can be preferred but unavailable; an admissible option can be inferior; a feasible finite plan can leave no acceptable continuation. Use the strength of calculation or evidence needed for the conclusion. A local estimate supports a local choice under its assumptions; a safety guarantee or optimality claim requires the relevant stronger construction.

#### C.43:4.5 - Connect choice to an effect that can occur in time

Follow the chosen continuation through the participants and means that must realize it. Establish what action is needed, who or what can perform it, what resources and permissions it uses, and when the effect is needed. The calculation, communication, agreement and execution consume time and capacity. Include them when they can change the option's availability or result.

Check what each action needs from a shared machine, specialist, reserve or decision maker. When one performance serves both commitments, count the time it occupies each required resource once. Work that must be done separately consumes time for each performance. Allow for the reserve needed for later action. A lower bound that exceeds capacity can rule out a deadline. A feasible schedule establishes possibility under its stated durations and access conditions. To justify a promise now, establish a feasible course of action throughout the promised range. It can include choices made after the promise. Situations still indistinguishable when an action is due need a common feasible action up to that point. Later actions can differ if the participants who make those choices can obtain and interpret the distinguishing information in time to act. A bound can establish this without fixing the eventual schedule.

Choose the organization of decisions where it is unresolved. One rapid feedback response may protect the system while a slower plan is revised. Alternatively, the relevant decisions may need to be made together. Two frequencies in operating records can come from one controller making both decisions. To establish a division of decisions in operation, recover who or what made each decision and the information and interventions it used. In a design, a deadline warrants a proposed split only when the resulting arrangement can meet the requirement and the comparison supports that choice. An analyst may group the fast and slow variables into two layers of a model to investigate their interaction. Establish actual update rates from the implementation and its conditions of use. Use **C.32.LCA** to construct or change the observation, decision and intervention arrangement when those relations are the limiting condition.

For example, to see how the timing of observations and commands limits response speed, consider the pumping station. Its pressure gauge has a **sampling interval** of 100 ms (10 Hz). The regulator’s **command-update period** is 200 ms (5 Hz). The station requires the drive to start slowing within 250 ms **from the pressure crossing the limit to the start of deceleration**. Assume immediate processing and actuation and that the pressure stays above the limit until detected. The regulator retains the request to slow until the drive acts. With samples at 0, 100, 200, … ms and command slots at 0, 200, 400, … ms, a sample usable in the coincident slot gives a wait of at most 200 ms. Move the slots to 80, 280, … ms. A crossing at 1 ms is now sampled at 100 ms and acted on at 280 ms, 279 ms after the crossing. The same two rates support different answers. For the actual installation include transmission, computation and drive response in the bound. An event-triggered trip can act on detection and have a maximum response delay without a fixed command period.

A two-second pressure time constant, if supported by a first-order model in this operating mode, describes how the pressure responds to a change in input. To specify settling time, say when the change starts and how close to the final pressure the response must come and stay.

The effects of control can also change its future means. A command can reserve a resource, teach another participant a response, alter an incentive or expose a vulnerable interface. Include a strategic response by another participant when it can alter the assumed action-to-result relation. For a participant that can decide whether to accept a proposal, establish both its agreement and its subsequent performance. A command issued to that participant establishes neither.

When unauthorized intervention is a credible influence, identify which observations, selection rules, commands, resources or recovery mechanisms it could change. Compare protection by its effect on useful control as well as on the unwanted influence. Restricting access can also remove a necessary observation or delay an authorized response.

Specialized security and institutional methods supply the threat model and protective construction; the common question is whether control obtains the intended consequence under those changed conditions.

##### C.43:4.5.1 - Coordinate recurring work and separately timed actions

Determine which temporal relations make the continuation work. A contribution may continue through an interval, recur at selected times, respond to an observed condition, or calculate its next useful moment. Identify the receiving action and the reference it needs: an order, a permitted interval, a deadline, a phase relative to another event or a recurring cadence. Use C.27.TA when the bearer, reference or temporal claim is unclear. A common repeating grid is useful only where the work needs one; distributed control can rely on bounded delays and local timing without synchronized clocks.

Choose how observations and responses are initiated from their useful effect and burden. A periodic review sets the next planned opportunity to examine a condition; whether it will detect that condition depends on the available observations and the review. The complete response also includes obtaining information, interpreting it, deciding, communicating and acting.

A condition-triggered response depends on a functioning detector and enough capacity to handle its notifications. Computing the next useful observation time is another option when a suitable prediction is available.

Combine these arrangements where their contributions justify the cost. Specify what continues between updates, which events take precedence when they coincide, and when an update changes the reference used by later work. Neither the word feedback nor the control mantra selects one universal schedule.

Construct the coupling that is required. Keep each contribution's needed timing while relating its preparation, execution and recovery to the other contributions and their shared means.

When the agent who needs to notice a change is also keeping another activity going, [derive what to bring to their attention and when](https://fpf.tools/C.44:4). Check which observation can guide the decision to switch while both results remain attainable.

For periodic work, the period says how often an event recurs; its phase says where it occurs relative to a reference. An action at another phase need not wait for the next regular event. Conversely, adding that action must leave the resources and time required for the regular continuation.

Work backward from the required effect to its preparation and forward through recovery to the next required contribution. Change the means, allocation or commitment when those demands do not fit; changing the event's required time merely to fit an available routine changes the task.

When the combination fails, locate the lost relation. An individual action can be late while the recurring cadence remains correct; the extra action can instead delay the next regular contribution; or a late observation can make both appear jointly on time against an obsolete reference.

Correct the affected preparation, execution, information delivery or update rule. Preserve the intended reference while it remains appropriate, rather than treating an accidental late event as a new starting point.

When the reference or desired cadence changes, revise the dependent timing together. A reset is an explicit change to those dependencies, not an assumed consequence of every event.

Test the variation the intended use needs. If an extra action must be possible at several phases or under different arrival conditions, examine those required alternatives and the continuation after each. Repeating one successful combination establishes less. The common result is an arrangement that preserves its required temporal relations while allowing the warranted variation. Its realization can use learned bodily coordination, software scheduling, machines or organizational agreements; each needs a constructive account and qualification.

#### C.43:4.6 - Use subsequent evidence to revise the relevant dependency

Observe what happened at the connection that matters to the next decision. Sometimes the result alone is enough. When it is not, distinguish the issued instruction, performed action and resulting change so that the next move addresses the relevant cause.

Compare the observation with what the continuation relied on. A mismatch can arise from changed conditions, an inadequate account of the state, a false causal expectation, unavailable execution or interference. Investigate the alternatives that lead to different responses. A bounded safe continuation may be available before the full diagnosis; complete explanation is not a universal prerequisite for action.

Use **C.11.DBR** to reconsider a decision whose relied-on basis has changed. The return depends on the failed dependency:

- When the purpose and causal account remain suitable but the situation has changed, update the estimate and reconsider the current action or plan. Keep it if the revised comparison still supports it.
- When performed action has different consequences from those expected, examine the observations and causal account; revise the model or Method where that difference warrants it.
- When execution is unavailable, change the allocation, provision, timing or commitment, or obtain the missing means.
- When required timing is lost, use §4.5.1 to distinguish action placement, recurring interval, information delay, shared-resource interference and a changed reference; repair the relation on which the continuation depends.
- When the result is no longer wanted or an accepted constraint has changed, return to the participant or practice that can revise the purpose.
- When the existing arrangement cannot obtain or use the required information and action in time, reconsider its architecture through **C.32.LCA**.

These are alternatives to distinguish in the explanation, not obligatory layers of escalation. A goal can change without prediction error; a better controller can be needed for an unchanged goal. Revise dependent conclusions and preserve those whose grounds remain valid.

These returns can also change the means of further action. When the receiving work develops knowledge, Methods or capability and chooses subsequent attainable problems, connect this control account to **C.40.OD** through §4.8. A bounded control result can close while that development continues; a completed result can provide the new possibility, without an execution failure to trigger it.

#### C.43:4.7 - Recover specialized theories without flattening their differences

**Which consequences can we still change from here?** Compare continuations from the state we have reached, given what we can tell about it. What would we give up? What could we learn or revise by acting? To recover each theory, follow what it holds fixed in this comparison, what it lets vary and what warrants carrying the result into the next choice.

**Compact improvement, decision and learning cycles.** First establish whether the source prescribes a way, offers an explanatory heuristic or reminds a prepared practitioner of a known way. Relate a prescription to its operations, actual or proposed performance, provision and authority. Use a heuristic to investigate the relationships it explains before selecting an intervention. One performer may supply several control contributions, and several performers may share one. For a functional layer in a control arrangement, identify what its members contribute. An observation layer can supply estimates without setting another controller’s rule. For a claim of supervisory control, identify the reference, limit or rule the supervisor sets and how this can affect the other controller’s action. For a feedback claim, also identify the returned observation and how it can change that setting. B.5.MR compares what models of those decisions specify or leave open.

**What can we settle in advance, and what must we decide on the spot?** Work back from the last moment an intervention can still have its effect. Which observations could change the choice by then? Compare making the decisions together with setting a goal, limit or rule in advance and deciding how to meet it locally. For each arrangement, allow time for observation, choice, communication and execution. A joint decision can use information from several sources but may arrive too late. A prior agreement can save that delay. What would the local controller have to know and be able to do for the agreement to work?

Test that division before relying on it. Suppose the same setting reaches the local controller in two situations. With what it can observe locally, can it choose an action that secures the result? Where it cannot tell the situations apart and the actions they need conflict, find out who could tell them apart soon enough to change the setting. Try a different setting or allocation if necessary. For a guarantee, check all the situations still indistinguishable at each choice (§4.2) and the combined effects of the local choices (C.32.LCA:4.4).

**When is new information needed?** While a setting is being revised, compare what the controller could do under each possible update, including a missed update. Look for work that can start now and still leave a way to deliver in every case. For each choice that depends on the update, work back from the time its effect is due, allowing for communication and execution. Which choice needs the information first? If the information might arrive too late, compare making a prior allocation with keeping an alternative available. If a case leaves the full result out of reach, establish what can still proceed and which commitment or goal to reconsider.

If both joint and local decisions work, compare response times, the cost of keeping local rules current and the scope they leave for action. Group functions into layers by what they contribute and identify what each layer supplies to the others (C.30.STRAT:4.2). To explain an existing system, trace which of those connections it actually uses (§4.1.1).

[What could the feedback revise?](https://fpf.tools/Library.Reference:6.5.3) In [Boyd’s OODA](https://fpf.tools/Library.Reference:6.5.3.3), orientation shapes what participants notice and how they can act without asking. Try removing a wait for approval in the proposed plan. What observation would go with it? Recover that observation locally or arrange earlier guidance if it matters. Can the resulting initiatives still work together? Keep a division that works. [Redesign the arrangement](https://fpf.tools/C.32.LCA:4.4) when the division of decisions prevents timely control. Check the changed continuation again.

**Control engineering.** In a state-space model, state evolves with input and disturbance. Observations depend on state. A controller selects inputs subject to constraints and requirements on the continuation. When an estimator predicts the next state, what input should it use? If a drive limited the request, predicting from the request can make an external disturbance seem responsible for the discrepancy. Recover the applied input or allow for the remaining possibilities. Linear dynamics, bounded disturbances and a specified observation model can support set estimates and robust feasibility calculations. The model leaves goal legitimacy, unknown mechanisms and unmodelled interference open.

Ask how observations could change the continuation. Several answers can apply at once.

* If the observation changes where we can go, **reconsider the plan**. It may still be the best available. In model predictive control we solve a finite-horizon problem, implement a current part of the solution and solve again. The representation of future inputs, feedback and terminal conditions determines what responsiveness and continued feasibility the calculation covers.
* If it calls for a different rule of response, **adapt**. Adaptive control adjusts parameters directly from observed behaviour or through revised estimates or a model.
* If what we learn depends on what we do, **compare the later choices too**. In dual control an informative intervention can be worth choosing for the improvement it makes possible later. Learning incidentally from an intervention leaves that comparison open.

**Economic reasoning.** The same initial situation can admit competing uses of limited means. Fix whose consequences matter, their preferences and opportunities for exchange. The current configuration determines where we start. The best available use displaced by a choice determines its opportunity cost. Continuing as before may itself be inferior or infeasible.

**Why does the distinction matter for marginal reasoning?** Suppose we can value the continuations on one additive scale. If A and B give gains `a − r` and `b − r` relative to one reference, the difference is `a − b`. If each comparison used its own reference, add `r_A − r_B` to the difference of reported gains. We may know enough to rank the options without knowing either reference value separately. If the starting situation itself changed, first establish which options and consequences are still possible. An arithmetic correction cannot restore a lost option.

A nonrefundable payment already made cancels in this comparison while the acquired asset still changes our options. A future unavoidable payment can cancel and still matter for solvency. For an indivisible machine compare finite changes. A derivative helps when local change is a good approximation at the scale of interest. Where the optimal value is differentiable in a constraint bound, a shadow price can express its sensitivity to that bound. A purchase price gives terms of exchange.

One participant's payment can be another's income. A firm's gain alone leaves aggregate welfare open. Ordinal preferences allow ranking without measurable or interpersonally comparable differences. Economic MPC can optimize an operating cost. It still needs defensible constraints, consequences and weights. Economic comparison alone supplies neither feedback nor authority nor the means to act.

**Active inference.** A generative model relates hidden states, observations and actions or policies. Inference updates beliefs. In choosing a policy, distinguish the outcomes the model predicts from those the agent prefers. A probability representing preference has a different job from a probability predicting the actual process.

**When would we prefer a more informative policy despite a higher expected cost?** Take the extrinsic and epistemic value formulation (Friston and colleagues, 2017, equation 2.5, cited in §11). For one future observation on a finite domain let preferred probabilities be `P*(o) = exp(−αc(o))/Z`, with finite costs, common scale `α > 0` and common normalizer `Z`. Under each policy's own predictions take expected negative log preference less expected information gain `I` about the hidden state in nats. This gives `α E[c] + log Z − I`. Lower is better.

Compare two admissible policies. The common term cancels. An increase `ΔE[c] > 0` improves this score exactly when `ΔI > α ΔE[c]`. Equality gives a tie. To claim a gain in control, show what the information lets the controller do.

In equation 2.5 this score **approximates** a term of expected free energy. The error can vary by policy. A strict ordering carries over to that term if the absolute difference between errors is smaller than the score gap. Otherwise establish the ordering separately. For a longer horizon include the remaining terms.

Interpret risk and ambiguity within the chosen decomposition. Monetary risk needs its own grounds. Sophisticated inference considers how future observations change future choices (§4.3). Other calculations can commit to a sequence in advance.

**Organizations and biological inquiry.** Organizational control adds commitments, participation, authority and strategic responses. A promised resource can become unavailable to others before it is physically consumed. A production forecast, permission to make a promise and the promise itself support different conclusions. Connect them through the actions and obligations they establish.

For a natural organism, an engineer's constructive prescription becomes a research question about a mechanism. A model may explain behavior through feedback or inference without establishing that the organism computes the modeler's objective. Compare competing models by observations and interventions that distinguish their predictions. Useful relations can transfer between engineered and biological accounts while their implementation and evidence remain different.

#### C.43:4.8 - Direct development through related methods and capabilities

The controlled continuation can change what an agent will be able to do, including how it obtains further development. The agent may be a person, an AI system, a team or an organization. Begin with the wanted change in possibilities: which work or problem is beyond the attained repertoire, why it matters, and what would make it attainable. **C.40.OD** supplies the full construction of open-ended development. The present operation connects its changing possibilities to observation, recommendation, choice and intervention.

**Recover the achieved configuration.** Include the agent's available Methods and capabilities, retained assistance, instruments, authority, obligations and conditions of use. Use actual work to establish what the agent can obtain under those conditions.

A record of training or a recommender's estimate can inform this inquiry; the resulting estimate must say what performance and assistance it represents. This starting account makes a useful existing capability available as a means of developing another, through **C.40.JD:4.2**, without presuming the capability still to be acquired.

**Find what must change in the connection to the wanted result.** Reason backward from that result to the required contributions and forward from the achieved configuration to what it already makes possible. The unmet connection can concern a constituent Method, the way adequate Methods are combined, an unavailable capability, access to help, or the allocation of work and authority. This identifies where an intervention could change the continuation; construct and compare the resulting alternatives before selecting one.

For instance, additional practice can develop an absent judgement; a changed division of work can instead obtain that judgement from someone already capable. The two interventions can deliver the same immediate answer while leaving different capabilities and dependencies.

To decide how to develop a Method or capability, identify the relation through which the proposed change could affect the agent’s subsequent work.

| Related structure | Connection to recover | How it guides an intervention |
| --- | --- | --- |
| Constituent and encompassing Methods | What contribution a constituent Method supplies to the performance and result of an encompassing Method | Replace or reconstruct the constituent, then derive the consequences for the encompassing uses through **B.1.5.RS**. |
| Work and its performers | Which occurrences realize the Methods, with what order, overlap, resources and authority | Change allocation, timing or cooperation and compare the whole performance arrangement through **C.32.MWA.PP**. |
| A Method and the Method used to develop it | How development work constructs, qualifies or changes the former Method | Improve that development work when its result or burden limits the receiving Method; this relation need not be parthood. |
| Capability and its provision | What the agent can perform or organize with the retained external contributions | Develop the holder, obtain a contribution, change the instrument or combine these through **C.40.JD**. |
| Observation and decision at different scopes | Which local differences matter to an encompassing choice, and which aggregate hides them | Change the observation or its use; apply **C.30.ILC** and **C.32.MLAO** when the conflict crosses the identified scopes. |
| Changes on different timescales | How long an effect takes to become observable, usable and retained | Coordinate practice, feedback, deployment and reconsideration by those delays rather than by organizational rank. |

One organization can remain the developing subject while it changes a working Method, the preparation of its performers and its way of choosing further development. These changes do not require one universal hierarchy. A service provider can affect an encompassing result without becoming part of its recipient. A Method that improves another can have that Method as its subject rather than its constituent. Before claiming an improvement in the receiving Method, explain what the development work changes in that Method and how this affects its use.

**Construct a complete intervention.** Explain the causal and constructive connections: the proposed work changes a named subject; that change makes a contribution obtainable; the contribution enables receiving work; the receiving result changes further possibilities. Include the preparation, assistance and transition that make those connections feasible.

Retain sufficient parts. If a better instrument removes a difficult operation, reconsider whether acquiring that operation serves the development aim. If the aim is independent judgement, having an external expert supply every judgement may meet today's delivery need while leaving that aim untouched.

**Recommend and choose from the attained position.** A development recommender performs the work of forming grounded advice about these alternatives. Its useful result can be a preferred direction, several incomparable directions, a discriminating trial, a request for a missing contribution, or an explained reason to retain the current practice. Use **C.40.DC** to construct the directions and **C.11.CRC** to compare their finite contributions; the chooser uses **C.11** with the affected interests and authority.

The comparison is marginal in the sense of starting from what is already attained. It includes the best obtainable competing use of scarce means, the transition burden, complementary resources, retained assistance and future options. Buying a result, acquiring a capability and changing the need for that capability can all be alternatives.

At a later stage, compare from the then-current configuration: capability already acquired and help already secured change what the next intervention can obtain. Do not repeatedly credit the whole programme's gain to each later step. The economic specialization in §4.7 explains the relation to opportunity cost, finite changes and local marginal measures.

Apply the distinction in §4.4 to the development advice. Identify which later work could use the proposed capability or Method and when that contribution becomes valuable. Examining an improvement can be worthwhile while the agent continues successful work; presenting it now additionally requires a worthwhile continuation through the recipient's interpretation, choice and development effort.

Use **C.11.DUA** when that demand remains unclear. An explanatory advance or a newly attainable problem can warrant development before an operational intervention is selected. Its contribution is judged at that research or development horizon.

**Observe the performed development and its receiving use.** A recommendation passes through a choice, available means and work. Recover what was done and under which conditions, then establish what the receiving work obtained, what the agent can now do with the retained help, and what the attempt revealed about the Method and provision.

These are the connected results of **C.40.JD:4.3**. The mechanism of acquisition remains specific to the agent and subject: human practice, machine training, software modification and organizational learning can share this signature while requiring different bodies and evidence.

Use the resulting evidence at the relevant return. Revised evidence can change the recommender's estimate while leaving capability unchanged. Changed practice or assistance can change capability; a redesigned working Method can change what capability is needed. A changed purpose can change the preferred continuation. Selecting among those returns is the same dependency-based operation as §4.6, now applied to development.

Reconsider the recommender or the development Method when repeated misdiagnosis, ineffective interventions or excessive burden make it the consequential object of change. A new observation or a cheaper way to form sound advice can also make a better arrangement attainable while the current one succeeds. Explain how the proposed change would affect subsequent development, compare the transition from the existing arrangement, and test the improvement through the development it helps obtain.

When a useful Method repeatedly fails to enter consideration, **A.15.11** can connect it with an occasion in the work, make its relevance recognizable and provide access to its operation.

Establish what happens after that encounter. Recognition followed by an unavailable instruction, missing capability or an unsuccessful application calls for a different repair. Count the preparation and interruptions of a proposed cue in its comparison with the present arrangement. Its uptake and its benefit to the receiving work require different evidence.

**Continue from the new possibility.** A completed project can supply both its promised result and the means to formulate a previously unattainable problem. Use **C.40.NP** to construct that next worthwhile question, including the knowledge, Methods and assistance it needs.

It need not be another rung of a fixed ladder. Consolidation, use of the acquired result and ending one local programme can be appropriate. Open-ended development continues the construction of further attainable problems and means of addressing them; an indefinitely repeated operation or a fixed curriculum does not supply that continuation by duration alone.

Multilevel-learning research contributes a useful question: which changes are fast relative to the present decision, which are retained long enough to shape subsequent work, and how does information pass between them?

Evolutionary search adds a different construction: create variants, examine their consequences, and preserve or reproduce selected variants. Use it when such variation and retention are parts of the Method.

Those temporal and selection relations can be connected to the table above, but the connection must be constructed for the work. A richer trajectory or a larger diversity score is useful only through the development result it helps obtain.

#### C.43:4.9 - Use the control mantra to hold the reasoning together

To explain how an existing control arrangement can behave, recover the installed rules, available signals and applicable dynamics. Follow their connections to the response or stability property in question. To explain a particular episode, establish what information reached which participant or rule, what it did and what followed. Keep the alternatives the evidence leaves open. For a commission to choose or change a continuation, use the questions below. Use §4.5.1 to construct the timing that the work requires.

**Assess the situation → construct possible continuations → compare and choose → realize the action → examine what happened → revise the continuation.**

Each phrase recalls a relation developed above. Assessment is sufficient relative to the choice. Alternatives include future conditional actions. Comparison includes the consequences and means of the whole continuation. Realization connects a decision to a change in the subject. Examination supplies evidence for the next use. Revision follows the dependency whose basis changed.

If the plan works while a particular team is in place, what enables its members to act together? Which options can each still choose? What makes their choices fit? When someone else takes over, follow that dependence through what the successors learn, change and pass on ([C.36:4](https://fpf.tools/C.36:4)). Bring the actual possibilities for cooperation back to the assessment of the situation. Reconsider the plan if a contribution can no longer be obtained in time.

When offering advice is one possible intervention, ask what following it would make possible, whose work it would require or displace, and when the recipient could use it. If you still need to decide whether that work is worthwhile or when to suggest it, use **C.11.DUA** with §4.3–4.4.

Use the mantra to locate the unresolved connection, then work there. A new observation can send reasoning to the model, a resource constraint to the alternatives, or a changed purpose to the comparison basis. Several answers can be refined together. The arrows give a teaching order, not a one-pass workflow or a required first step. Use the fuller explanation and subject Methods when a remembered phrase no longer supplies the needed operation.

