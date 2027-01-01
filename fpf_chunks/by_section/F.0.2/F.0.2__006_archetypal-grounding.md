---
chunk_kind: "child"
pattern_id: "F.0.2"
pattern_title: "Semantic Synthesis across Source Ontologies"
section_id: "F.0.2:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/F.0.2/F.0.2__006_archetypal-grounding.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "F.0.2 — Semantic Synthesis across Source Ontologies"
  - "F.0.2:5 — Archetypal Grounding"
line_start: 147003
line_end: 147060
dependencies:
  - "A.2.4"
  - "C.2.1"
  - "C.39"
  - "E.10.ARCH"
  - "E.4.CM"
  - "E.4.DPF"
  - "F.0.1"
  - "F.1"
  - "F.14"
  - "F.17"
  - "F.18"
  - "F.2"
  - "F.8"
  - "F.9"
  - "G.11"
  - "G.2"
keywords:
---

### F.0.2:5 - Archetypal Grounding

#### F.0.2:5.1 - Systems Engineering use and system concept

**Can we start on a construction while we are still learning about use?** A Systems Engineering author finds a team comparing alternatives on internal merits. The team can start building now. What would it lose by settling on one arrangement today?

| Input to the comparison | Claim used in this comparison | Role and limit |
| --- | --- | --- |
| A. Levenchuk, *Systems Modeling* (R6), ch. 2, “Concept of Use”, and *Systems Engineering* (R8), chs. 3, 6 and 8 | Find who uses the larger system or experiences the effects of its operation. Follow the operation to a point where the system being designed might help. Compare what each user or affected party could do or experience with and without that help. Use what is known of their purposes and priorities. Where an open preference matters, ask those affected which outcomes matter to them and why, if possible. Express the proposed behaviour in test form ([SYSE.2 §4.0](https://fpf.tools/SYSE.2:4.0)). Could the system pass while a user still could not finish the work or someone else suffered a loss the design was meant to prevent? Treat the fit to use as a hypothesis. Revisit it when interests or circumstances change, even without a new request. | Priority for a decision that depends on use. The parties may also agree on what to supply and how to decide acceptance. Their agreement does not establish the hypothesis. |
| [The system-thinking long mantra](https://fpf.tools/A.1.STM:4.1), A.14, A.6.F and C.2.1 | Identify the receiving use, the containing system if any, the contribution and the claim about it. Establish what bears the function and which relations hold. | How to tell which item each source describes and what evidence bears on the same claim. |
| SEBoK, *Applying the Systems Approach*, [Application Principles, Concurrency](https://sebokwiki.org/wiki/Applying_the_Systems_Approach) (v2.14, [revision 78074](https://sebokwiki.org/w/index.php?title=Applying_the_Systems_Approach&oldid=78074)) | Work on needs and possible solutions can overlap. Revisit both, taking account of their dependencies. | A reason to examine whether “first” imposes a schedule. It leaves open which use condition could reverse this choice. |
| [Aurora’s comparison of sensor layouts](https://aurora.tech/newsroom/product-design-from-first-principles-and-experience) | The team derived detection scenarios from road tests and tried layouts virtually before committing to a configuration. | An engineering instance of exploring construction while testing its consequences for use. It leaves open how well a simulation represents another installation. |



A lexical crosswalk that maps both *using system* and *containing system* to one *parent system* entry erases the use-versus-parthood distinction. The author can then no longer compare changing the project system's construction with changing how an external system uses it.

**Which operation comes first?** Before starting a trial, establish what it could distinguish and which alternatives it could foreclose. To choose between constructions on grounds of use, determine which difference matters in operation. If work on the alternatives would itself rule one out, that step already makes part of the decision. This is where early design work can conflict with the priority given to use.

At `SE-CS-USE-01` the author proposes a **provisional synthesis** for this choice. Establish the outside behaviour, the relevant system boundary and the operating conditions far enough to compare alternatives. Start with a difference between the proposed constructions. Trace its consequences for those who rely on the operation and for others it affects. With the same performance, try a different priority for each party whose interests could change the choice. Distinguish priorities they expressed from any you infer provisionally. Then hold the priority fixed and vary a circumstance such as when the work arrives. Check whether either change, or the two together, reverses the preference. If the team can keep the alternatives open until it learns which use applies, compare that course with committing now. If it must commit sooner, what would work across the remaining uses? State the limits of any recommendation. Explore constructions in parallel where their dependencies allow it. If a trial rules out a proposed use with this construction, revisit both accounts. When a service the user relies on changes, compare what it now supplies with what the user needs at the affected step. Follow the consequences through to completion, including any alternative the user can still take. Even a design that passes the old test can now leave the user unable to finish. Revise the scenario and compare the alternatives again where that difference matters. The priority attaches to each dependent decision, including a decision hidden in a trial.

**Replay the clock choice.** Suppose a recorder must preserve the order of events a millisecond apart under specified operating loads. The team agrees with the users how to test that claim in an [acceptance test](https://fpf.tools/SYSE.2:4). Under the agreed vibration and acceleration profiles, apply two labelled pulses a millisecond apart. Try both orders. Compare each recorded order with the one established by an independent time reference. For the clock alone check that its readings distinguish the pulses in order under the same loads. A timing check at rest and a separate vibration test can be prepared in parallel. Even if the clock keeps running under vibration, those results leave open whether its readings merge under load. Even distinct readings can be lost if the recorder rounds them. Check both scales if you need both claims. A test of the whole recorder can settle its output order under the tested conditions while leaving the clock’s own readings unknown.

Suppose the timing procedure permits either an automatic or a manual check. A record of a manual check can establish which permitted operation the team performed on this clock. It leaves the alternative in the procedure. To remove the alternative from the shared description we would need grounds that it was unavailable or irrelevant to the question (§4.1.1).

A key/lock case changes another premise: investigating the intended change from a locked to an unlocked door shifts the immediate engineering subject from the key to the lock arrangement, with the key treated as a subsystem in the proposed decomposition. That change of focus does not by itself change the product SoI: recover the extended enterprise, its product and agreements under A.1.STM:4.1 when that designation matters. Recover the selected boundary before comparing mechanical, electronic or biometric realizations. The retained function stays visible while the construction alternatives change.

In the worked case, the receiving author cites `SE-CS-USE-01` in this edition and records `used as proposed`. [A.1.STM §4.1](https://fpf.tools/A.1.STM:4.1) supplies the reasoning from the whole to its part. [SYSE.2 §4](https://fpf.tools/SYSE.2:4) shows how to design and use the acceptance tests. Reopen the comparison if the use, the participants’ priorities or the circumstances of use change, a source revises the relation between the decisions or a construction trial defeats the proposed use, boundary or design.

#### F.0.2:5.2 - Organization change contrast

An organization asks why moving the point where a branch accepts a job changes which office may order a correction. One local account follows the work that transforms the job. Another follows the agreement that transfers responsibility for it. Comparing their words for *handover* can establish what each office means. The requested explanation also needs the rule connecting acceptance to the power to order a correction.

Suppose acceptance transfers responsibility for the job. The offices also agree that only the originating office may order a correction before acceptance and only the receiving branch may do so afterwards. A job leaves on Monday and is accepted on Wednesday. Under these rules the originating office holds that power on Tuesday. Move acceptance to Monday while keeping dispatch and the processing of the job fixed. Tuesday’s power now belongs to the branch. If the originating office retained that power throughout, transferring responsibility alone would no longer explain such a change. An authoritative record naming the office empowered on Tuesday could settle a request for its name. To allocate responsibility differently, the offices would need a further decision and a rule they could use. Keep the two senses of *handover* distinct. Dispatch can stay fixed while responsibility changes hands on a different day.

Who has been assigned to inspect the correction? Suppose both governing rules explicitly leave the appointment to the commissioning party. We can conclude that neither rule appoints anyone. We still need evidence of the actual appointment. If it remains to be made, the authorized party has to choose (§4.3).

#### F.0.2:5.3 - Scientific classification inquiry

A cross-disciplinary data framework proposes one shared classification relation between a laboratory ontology and an administrative classification. The available alignment suggests candidate correspondences, but the current edition of a load-bearing clinical source is unavailable. The author records an unresolved-inquiry claim about that bounded comparison, keeps the administrative-only use available, and names inspection of the missing clinical edition as the next source action.

#### F.0.2:5.4 - Cheap anti-case

An engineer consults a handbook and its later edition only to recover the current pump tolerance. The later edition gives the needed claim, and no ontological difference changes the authoring decision. The engineer uses the tolerance, cites the later edition and stops without semantic synthesis.

#### F.0.2:5.5 - Compare causal accounts on one sensor case


An author is deciding whether an explanation may treat inference about a hidden condition and changing an observed output as the same operation. Recover the source-local operations first. In the Introduction and “The Generative Model”, [Parr and Pezzulo (2021)](https://www.frontiersin.org/journals/systems-neuroscience/articles/10.3389/fnsys.2021.772641/full) describe hidden-state inference together with policy-conditioned transitions and preferred outcomes. [Pearl, Glymour and Jewell's corrected primer, p.55](https://bayes.cs.ucla.edu/PRIMER/mueller-edits-questions-pearl-etal-2016-primer-errata-pages-august2019.pdf) describes intervention as replacing a generating mechanism.

Apply the [identification argument in C.28:4.4][fpf-c28-4-4-ref] to the [binary load and alarm in C.28 §5.2](https://fpf.tools/C.28:5.2). Under exact inference from the same stipulated joint distribution, either account obtains a high-load probability of 0.9 after an alarm and 0.1 after an ordinary low alarm reading. In the separately specified intervention model, start with the same prior and no alarm observation. Forcing the output low leaves the load mechanism unchanged, so the high-load probability remains 0.5.

An active-inference action can be compared with that intervention after its state-transition and observation consequences are specified. An action that changes only the output agrees on this load prediction. An action that initiates cooling requires the later load transition and its time order in both models. Comparing which action to select also needs the objectives or preferences used in selection.

Compare the effects claimed for corresponding actions under matching conditions. Mechanisms can differ even when they predict the same outcome. Here reading the alarm and forcing its output low answer different questions. If we write only “the output is low”, the reader cannot tell whether to update the load estimate from an observation or replace the output mechanism. For a recorded low output, check the sensor mode and any override at the time of the reading. Find out how that mode was selected and what else was observed. If an alarm triggered the override, the earlier alarm still bears on the load estimate for that episode (C.28 §5.2). The low value alone warrants neither calculation for this case. Naming the operation restores the distinction even though both accounts can use the same words for the output (§4.6).

The receiving explanation decision can adopt this contrast and keep the two questions explicit. Reopen the comparison when the receiving question, source account, inference approximation or action mechanism changes.

