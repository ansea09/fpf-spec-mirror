---
chunk_kind: "child"
pattern_id: "A.2.2"
pattern_title: "System Capability: Conditions, Measures and Fit"
section_id: "A.2.2:2"
section_title: "Qualified Ability and Its Use Basis"
source_path: "FPF-Spec.md"
output_path: "by_section/A.2.2/A.2.2__003_qualified-ability-and-its-use-basis.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "A.2.2 — System Capability: Conditions, Measures and Fit"
  - "A.2.2:2 — Qualified Ability and Its Use Basis"
line_start: 6534
line_end: 6582
dependencies:
  - "A.1"
  - "A.15"
  - "A.2.3"
  - "A.2.6"
  - "C.2.1"
  - "C.32.MWA.PP"
  - "E.23.CDI"
keywords:
  - "Method-relative capability"
  - "attained bounds"
  - "capability fit"
  - "currentness"
  - "holder ability"
  - "qualification"
  - "support"
  - "usable Method structure"
  - "work conditions"
---

### A.2.2:2 - Qualified Ability and Its Use Basis

The positive claim is that a named holder can perform the named work or produce the named result under the stated conditions and declared criterion of performance. If its truth depends on time, include that time in the claim. A reference to the holder identifies its subject; the other values qualify the proposition rather than identify another individual.

Use these values when the receiving comparison needs them:

| Value | Contribution |
|---|---|
| `capabilityHolderRef` | The independently admitted `U.System` whose ability is claimed. |
| `WorkFamilyOrResultClassRef` | What the holder can do or produce. A particular Method or independently admitted MethodDescription may constrain this claim when the use requires it. |
| `CapabilityEnvelope` | The inputs, environment, resources, configuration, version, calibration state, staffing and other conditions under which the ability is claimed. Its set-valued work-condition basis is `U.WorkScope` under A.2.6. |
| `CapabilityMeasureSet` | The claimed attainment on the criteria used for the holder. Give the success predicate or grade and, for a quantitative criterion, the bounds, units, scale and tolerances. Compare this with the performance the recipient requires. A Characteristic, Q-Bundle slot or architecture criterion can supply a measure. |
| Capability statement | An assertion of that proposition; use a C.2.1 episteme when the account itself needs identity. Recording it does not make it true. |
| Evidence and source-use relations | The tests, prior work, simulations, standards or other sources that warrant the assertion or constrain its use under their direct governors. |
| Qualification policy and currentness assessment | The rule for relying on that support now, and its dated assessment. A qualification window may expire while actual ability remains unchanged. |
| Capability-fit predicate | The comparison of the required conditions and performance criterion with the qualified claim about this holder. This is distinct from the ability proposition and its support. |

WorkScope describes work conditions, even when an episteme states them. That episteme's ClaimScope concerns its claims; the two scopes do not become interchangeable. Quantitative bounds and qualification policy remain separate from WorkScope membership. A time condition belongs in WorkScope only when it changes which work slices are covered; an evidence-age rule belongs in qualification.

These distinctions permit ordinary capability use without `U.Capability` as an additional kind. A separate kind question arises only if a concrete receiving use needs another individual's continuity or a useful stable classification beyond the holder and these claims; E.24.UK then requires that question's identity and membership facts.

#### A.2.2:2.1 - Method-relative capability: the structure the holder can use

Use this more detailed comparison when a person, machine or composite can produce part of a result, yet it is unclear which operation, distinction or connection of the Method it can use. A correct explanation, a supplied decision and successful execution with help can support different claims. Keep the ordinary ability-and-fit answer in :3 when it already settles the receiving question.

Work back from the result the recipient needs and any contribution specifically promised. At each choice, check whether a helper could have made it for the holder or the task itself could have removed the need to choose. Compare what the holder would have to do with and without that help. Select the Method organization that can change the decision: its consequential operations, distinctions, conditions and joins. Include recognizing when to select the Method, adapting it or composing it with another Method only when the contribution under assessment depends on it. Choose a grain at which a missing relation changes the next action. Separate success at individual operations from success at their coordination.

**Usable Method structure** is the aspect of which selected operations and relations a specified System can bring to bear in named work under stated conditions. As an A.17 relational characteristic it has the ordered bearers `(holder System, Method)`, arity two. The selected structure and granularity, work family, success criteria, relevant time/configuration, ordinary tools, supplied help, execution budget and observation horizon qualify that comparison. A MethodDescription can supply the account or evidence; it does not replace the Method in this pair.

A **Method-relative capability profile** expresses the qualified ability claims at that grain. It can be ordinary prose: identify the supported contribution, the help that supplied another contribution, and the unresolved or contradicted claim. It is an account about the holder, not another capability individual. Lack of an observation alone settles neither ability nor inability. Check the other grounds in §3, step 3. A successful trial grounds only the capability inference warranted by its conditions and evidence.

Compare profiles only on a compatible selection and conditions. If one covers another's supported organization and adds a consequential relation, it has greater supported structural coverage. Different strengths can remain incomparable. A count or fraction needs a fixed structural unit, denominator and inference rule; separately acquired actions do not add up to an acquired join. Use A.17/A.18 and C.16 for a declared scale or measurement. The resulting coverage is distinct from task value, a universal mastery rank or a bit estimate.

Make assistance part of the claim. If a specialist selects the right variant and the holder executes it, the occurrence does not yet support the holder's selection capability. Removing that specialist changes the tested conditions. Keep tools and references that the receiving work ordinarily provides. If the capable whole is an equipped System or ensemble, state the claim about that whole rather than distributing it to every participant.

**What else disappears when you remove the help?** A helper can both obtain the evidence and make the choice. First work out what the evidence available in time would allow without the helper’s conclusion (§3, step 3 and the comparison below). To assess the holder’s own choice, look for work with that evidence and without the conclusion. Use the same separation in any trial still needed. Check whether the way the evidence is selected or presented still gives away the choice. To find out whether the holder can also obtain the evidence, start earlier, when someone can still arrange to get it. If withdrawing help leaves the holder with identical observations in cases that demand different choices, no rule based on those observations can guarantee success. What the holder could do with adequate evidence remains open (A.15 §4, E.23.CAE §4.2).

**Would success require combining the inputs?** Try to find a way to choose correctly in every case without consulting one of the inputs. Consider one decision. Keep the work and available actions fixed. Group the allowed cases by everything the holder could tell in time from the remaining sources. Include clues from the selection and order of cases. If the holder can use earlier attempts, what can still happen next after the *same* history? In each group look for a response that would serve throughout. If every group has one and the choices can be made independently, choosing it on that evidence would suffice in principle. If one rule must link several choices, check that it can make all of them together. Check separately who can carry out that rule.

If a single group has no common response, the guarantee fails without the input. If an actual performance still needs testing, use that group to [design a trial](https://fpf.tools/A.3.1.WT:4.1.2). Any fixed rule ignoring the input must give the same response throughout that group and so fails somewhere. If each case has one right answer, two cases in the group with different answers suffice. With several acceptable responses, [a larger group may be necessary](https://fpf.tools/C.43:4.2). If several groups conflict only because the choices are linked, check the linked choices together and retain those links in any trial. For a small list, try each permitted combination of responses across the groups. To establish that the input is necessary, show why every rule ignoring it fails somewhere. Keep the conflicting cases possible until the input arrives. Group them again with the input restored. Try to assign a suitable response to each new group and check whether the choices fit together. If no permitted rule using those inputs can succeed throughout, the inputs still do not suffice for that guarantee. If a rule exists, the holder’s ability to follow it is a separate question. Repeat for each input whose use matters. A correct answer on one continuation can still be a guess. To establish how an actual performer succeeded, trace the work (A.15 §4).

**What has the trial covered?** Separate the cases needed to rule out a shortcut from those the job requires us to try. Keep a conflicting alternative possible whenever the performer could infer the answer from earlier trials. Repeating cases can preserve that uncertainty. To check coverage, compare the required combinations with those that actually reached the performer and received a check.

For a fixed deterministic response under unchanged conditions, an unchecked input can still conceal a mistake if the rule is free to differ there. A complete comparison must cover it or justify the answer from other grounds. If the response can depend on history, include the history that matters.

If stopping after a fixed number of trials would make the last case predictable, keep the stopping rule from giving that answer away, or run independent trials without access to earlier cases. State separately which cases were covered and what remained open to choice. See [the dispatch trial](https://fpf.tools/A.2.2:6.2).

Current usable structure says what the holder can do now. **Acquired structure** adds a history claim, requiring comparable before/after capability accounts; attribution to a particular intervention needs its own grounds. **Obtainable through learning** concerns a starting holder and a specified acquisition arrangement, including how later learning actions are chosen. Use E.23.CDI for that construction and E.23.CAE when access, expression or changed conditions remain plausible explanations of the observed difference. Those questions do not add an acquisition arrangement as a third bearer of the current characteristic.

