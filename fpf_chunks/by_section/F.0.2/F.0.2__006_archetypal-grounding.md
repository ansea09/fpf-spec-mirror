---
chunk_kind: "child"
pattern_id: "F.0.2"
pattern_title: "Semantic Synthesis across Source Ontologies"
section_id: "F.0.2:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/F.0.2/F.0.2__006_archetypal-grounding.md"
commit_sha: "b3afa1ddf451abe2dcc66e17bc6af88a787ced43"
heading_path:
  - "F.0.2 — Semantic Synthesis across Source Ontologies"
  - "F.0.2:5 — Archetypal Grounding"
line_start: 143342
line_end: 143399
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
| A. Levenchuk, *Systems Modeling* (R6), ch. 2, “Concept of Use”, and *Systems Engineering* (R8), chs. 3 and 8 | First ask what the system is to do in operation for the larger whole. Express the proposed behaviour in test form. Whether this captures use is a hypothesis. | Priority for a decision that depends on use. The parties can also undertake to meet a specified condition. Their agreement does not establish the hypothesis. |
| [The system-thinking long mantra](https://fpf.tools/A.1.STM:4.1), A.14, A.6.F and C.2.1 | Identify the receiving use, the containing system if any, the contribution and the claim about it. Establish what bears the function and which relations hold. | How to tell which item each source describes and what evidence bears on the same claim. |
| SEBoK, *Applying the Systems Approach*, [Application Principles, Concurrency](https://sebokwiki.org/wiki/Applying_the_Systems_Approach) (v2.14, [revision 78074](https://sebokwiki.org/w/index.php?title=Applying_the_Systems_Approach&oldid=78074)) | Work on needs and possible solutions can overlap. Revisit both, taking account of their dependencies. | A reason to examine whether “first” imposes a schedule. It leaves open which use condition could reverse this choice. |
| [Aurora’s comparison of sensor layouts](https://aurora.tech/newsroom/product-design-from-first-principles-and-experience) | The team derived detection scenarios from road tests and tried layouts virtually before committing to a configuration. | An engineering instance of exploring construction while testing its consequences for use. It leaves open how well a simulation represents another installation. |



A lexical crosswalk that maps both *using system* and *containing system* to one *parent system* entry erases the use-versus-parthood distinction. The author can then no longer compare changing the project system's construction with changing how an external system uses it.

**Which operation comes first?** Before starting a trial, establish what it could distinguish and which alternatives it could foreclose. To choose between constructions on grounds of use, determine which difference matters in operation. If work on the alternatives would itself rule one out, that step already makes part of the decision. This is where early design work can conflict with the priority given to use.

At `SE-CS-USE-01` the author proposes a **provisional synthesis** for this choice. Establish the outside behaviour, the relevant system boundary and the operating conditions far enough to compare alternatives. Ask which still plausible use would reverse the choice. Keep the alternatives available until the team can resolve that question, if it can do so in time. Otherwise find a construction that works under all the remaining conditions or state the limit. Explore constructions in parallel where their dependencies allow it. If a trial rules out a proposed use with this construction, revisit both accounts. The priority attaches to each dependent decision, including a decision hidden in a trial.

**Replay the clock choice.** In this constructed case a team comparing gears hears that a recording system beside a running rocket engine has to put events a millisecond apart in the right order. They check this account with the users and together express the proposed behaviour as an [acceptance test](https://fpf.tools/SYSE.2:4). Under the agreed vibration and acceleration profiles up to 30 g, apply two labelled pulses a millisecond apart. Try both orders. Compare each recorded order with the one established by an independent time reference. For the clock alone check that its readings distinguish the pulses in order under the same loads. A timing check at rest and a separate vibration test can be prepared in parallel. Even if the clock keeps running under vibration, those results leave open whether its readings merge under load. Even distinct readings can be lost if the recorder rounds them. Test both scales before relying on the proposed combination.

Suppose the timing procedure permits either an automatic or a manual check. A record of a manual check can establish which permitted operation the team performed on this clock. It leaves the alternative in the procedure. To remove the alternative from the shared description we would need grounds that it was unavailable or irrelevant to the question (§4.1.1).

A key/lock case changes another premise: investigating the intended change from a locked to an unlocked door shifts the immediate engineering subject from the key to the lock arrangement, with the key treated as a subsystem in the proposed decomposition. That change of focus does not by itself change the product SoI: recover the extended enterprise, its product and agreements under A.1.STM:4.1 when that designation matters. Recover the selected boundary before comparing mechanical, electronic or biometric realizations. The retained function stays visible while the construction alternatives change.

In the worked case, the receiving author cites `SE-CS-USE-01` in this edition and records `used as proposed`. [A.1.STM §4.1](https://fpf.tools/A.1.STM:4.1) supplies the reasoning from the whole to its part. [SYSE.2 §4](https://fpf.tools/SYSE.2:4) shows how to design and use the acceptance tests. Reopen the comparison if use changes, a source revises the relation between the decisions or a construction trial defeats the proposed use, boundary or design.

#### F.0.2:5.2 - Organization change contrast

An organization asks why moving the point where a branch accepts a job changes which office can correct it. One local account follows the work that transforms the job. Another follows the agreement that transfers responsibility for it. Comparing their words for *handover* can establish what each office means. The requested explanation also needs the rule connecting acceptance to the power to order a correction.

Suppose the offices agree that the originating office can order a correction until the receiving branch accepts the job, and the branch can do so afterwards. A job can leave the originating office on Monday and be accepted on Wednesday. The work history and the transfer rule together place Tuesday’s decision with the originating office. Move acceptance to Monday while keeping every processing step and its time fixed. Tuesday’s decision now belongs to the branch. The difference explains the effect of changing the arrangement wherever that rule governs. An authoritative record identifying the office on Tuesday could settle a request for its name. A proposal for a different allocation of responsibility requires a further choice and a rule the offices can use. For a proposal to identify the two offices’ uses of *handover*, the same comparison warrants keeping dispatch and transfer of authority distinguishable. Dispatch can remain fixed while responsibility changes hands on a different day.

Who has been assigned to inspect the correction? Suppose both governing rules explicitly leave the appointment to the commissioning party. We can conclude that neither rule appoints anyone. We still need evidence of the actual appointment. If it remains to be made, the authorized party has to choose (§4.3).

#### F.0.2:5.3 - Scientific classification inquiry

A cross-disciplinary data framework proposes one shared classification relation between a laboratory ontology and an administrative classification. The available alignment suggests candidate correspondences, but the current edition of a load-bearing clinical source is unavailable. The author records an unresolved-inquiry claim about that bounded comparison, keeps the administrative-only use available, and names inspection of the missing clinical edition as the next source action.

#### F.0.2:5.4 - Cheap anti-case

An engineer consults a handbook and its later edition only to recover the current pump tolerance. The later edition gives the needed claim, and no ontological difference changes the authoring decision. The engineer uses the tolerance, cites the later edition and stops without semantic synthesis.

#### F.0.2:5.5 - Compare causal accounts on one sensor case


An author is deciding whether an explanation may treat inference about a hidden condition and changing an observed output as the same operation. Recover the source-local operations first. In the Introduction and “The Generative Model”, [Parr and Pezzulo (2021)](https://www.frontiersin.org/journals/systems-neuroscience/articles/10.3389/fnsys.2021.772641/full) describe hidden-state inference together with policy-conditioned transitions and preferred outcomes. [Pearl, Glymour and Jewell's corrected primer, p.55](https://bayes.cs.ucla.edu/PRIMER/mueller-edits-questions-pearl-etal-2016-primer-errata-pages-august2019.pdf) describes intervention as replacing a generating mechanism.

Apply the [identification argument in C.28:4.4][fpf-c28-4-4-ref] to the [binary load and alarm in C.28 §5.2](https://fpf.tools/C.28:5.2). Under exact inference from the same stipulated joint distribution, either account obtains a high-load probability of 0.9 after an alarm and 0.1 after an ordinary low alarm reading. In the separately specified intervention model, start with the same prior and no alarm observation. Forcing the output low leaves the load mechanism unchanged, so the high-load probability remains 0.5.

An active-inference action can be compared with that intervention after its state-transition and observation consequences are specified. An action that changes only the output agrees on this load prediction. An action that initiates cooling requires the later load transition and its time order in both models. Comparing which action to select also needs the objectives or preferences used in selection.

Compare the effects claimed for corresponding actions under matching conditions. Mechanisms can differ even when they predict the same outcome. Here reading the alarm and forcing its output low answer different questions. If we write only “the output is low”, the reader cannot tell whether to update the load estimate from an observation or replace the output mechanism. Naming the operation restores the distinction even though both accounts can use the same words for the output (§4.6).

The receiving explanation decision can adopt this contrast and keep the two questions explicit. Reopen the comparison when the receiving question, source account, inference approximation or action mechanism changes.

