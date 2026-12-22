---
chunk_kind: "child"
pattern_id: "C.2.LS"
pattern_title: "Language-State Facet Profile: Publish Readings and Use Conditions Together"
section_id: "C.2.LS:13"
section_title: "Worked Examples and Composition Notes"
source_path: "FPF-Spec.md"
output_path: "by_section/C.2.LS/C.2.LS__014_worked-examples-and-composition-notes.md"
commit_sha: "50938fb9bf4983689185df854daf4c2a14510a82"
heading_path:
  - "C.2.LS — Language-State Facet Profile: Publish Readings and Use Conditions Together"
  - "C.2.LS:13 — Worked Examples and Composition Notes"
line_start: 57229
line_end: 57278
dependencies:
  - "A.16"
  - "A.16.0"
  - "A.16.1"
  - "A.16.2"
  - "A.18"
  - "A.19"
  - "B.4.1"
  - "B.5.2.0"
  - "C.2.1"
  - "C.2.2a"
  - "C.2.3"
  - "C.2.4"
  - "C.2.4-C.2.7"
  - "C.2.5"
  - "C.2.6"
  - "C.2.7"
  - "E.18"
  - "E.24.PUB"
  - "F.9"
  - "F.9.1"
keywords:
  - "articulation"
  - "closure"
  - "facet profile"
  - "local thresholds"
  - "representation factors"
  - "source and use claims"
---

### C.2.LS:13 - Worked Examples and Composition Notes

#### C.2.LS:13.1 - Operator-facing early alert
In this constructed case, the console publishes `Pump-alert-21` for an operator comparing diagnostic alternatives before selecting a check:

> At sample t21, Pump P7 indicates 70 kPa, below its alarm threshold of 90 kPa: `p_indicated(P7,t21) < 90 kPa`. Which of sensor bias, low supply, or an open bypass explains this indication? Keep these three alternatives live until an observation distinguishes them.

For this comparison, the three candidates have these stated implications:

| Candidate | What must hold if this explanation applies |
|---|---|
| Sensor bias | An accepted independent reference gauge would read at least 90 kPa despite the indicated 70 kPa. |
| Low supply | The reference gauge would read below 90 kPa and the upstream pressure below 80 kPa. |
| Open bypass | The reference gauge would read below 90 kPa and the bypass would be open. |

Initially no reference-gauge reading, upstream-pressure reading, or bypass-state observation is available. The alert makes the contrasts explicit without excluding a candidate or selecting a diagnostic route. Its receiving use is comparison within this stated candidate field. The console connects the alert to the operator's acknowledgement and selection of the next diagnostic check.

The alert's code component uses eight indicator units in this order: `NORMAL`, `LOW_PRESSURE`, `HIGH_PRESSURE`, `LOW_FLOW`, `HIGH_TEMPERATURE`, `VIBRATION`, `SENSOR_FAULT`, `LINK_LOSS`. Exactly one unit is active at a time. The fixed decoder assigns the active unit its corresponding report label; `LOW_PRESSURE` denotes the alarm predicate above. Thus `[0,1,0,0,0,0,0,0]` denotes this low-pressure alert. For this code comparison, the local criterion calls an active-unit fraction at most `1/4` sparse and a greater fraction dense.

The profile states:

- its formality assessment covers the displayed alert condition and question: the pressure variables and units are defined, the threshold predicate is explicit, and the question and diagnostic contrasts are expressed in prose;
- `AE = AE4` for the initial diagnostic question, because its subject, indicated condition, alternatives, contrasting implications, and bounded receiving use give a complete branch-appropriate expression (C.2.4:4.2);
- `CD = CD1`, because the contrasts weakly stabilize the stated candidate field while all three alternatives remain live and no route is selected (C.2.5:4.2);
- the C.2.6 account states that the console connects the alert to the operator's acknowledgement and diagnostic-check selection; this action condition is separate from the chart readings;
- `RepresentationFactorBundle = {local, sparse, symbolic}` for the indicator-code component: one unit identifies the report, the active fraction `1/8` satisfies the stated local criterion, and the named units have an explicit decoding rule (C.2.7:4.1). These readings concern the code; assess the surrounding prose separately if its representation factors matter.

**Changed condition.** Suppose an accepted reference-gauge reading for the same sample t21 becomes available: 72 kPa. Under the stated case implications it excludes sensor bias, while low supply and an open bypass remain live. The meaningful reduction from three candidates to two supports `CD2`; it selects neither remaining route. The updated diagnostic question still has its complete expression, and the pressure vocabulary, alarm predicate, indicator code, and operator-loop connection are unchanged. Apply the receiving pattern's own conditions when choosing the next question, check, or endpoint use.

**Now change the alerting method.** Suppose the alarm limit falls to 75 kPa. The original indication of 70 still triggers it. Compare another indication of 80. Both gave the old code. Only one triggers the revised alert. The reference reading of 72 helped narrow the explanations. The rule still consumes the original indication.

If the limit rises to 95 instead, every old alert qualifies. Which other samples would have triggered it? Suppose an unlogged sample could have read either 91 or 96. Even exact readings in an alerts-only log leave that difference invisible. Seek a trace before filtering. To try the new rule on future samples, arrange access there before the next run (C.40 §4.2). Read each code under the rule then in force. Recheck what it communicates after a rule change.

Back in your own work, trace the first choice that could have kept a needed case out of view. Who can change it and test the new version? Can the person or system choosing the next check also change what gets recorded?

#### C.2.LS:13.2 - Research cue before lexical repair
An observer reports a vibration just after startup. The note identifies the machine, the observer and the occasion. It leaves open what changed and which part vibrated. The next investigator can locate the observation and seek a comparison or a trace. If a later summary proposes a cause, identify which evidence supports that claim. A.16.1 can preserve the initial cue. Use A.6.P for an unclear relation or B.5.2 when the material supplies the conditions for an abductive prompt.

#### C.2.LS:13.3 - Architecture-description case
A note evaluates whether a named edition of an architecture description assigns a responder to each failure mode. For one mode the description names two possible responders and gives no rule for choosing between them. The note can express this finding precisely. The assignment remains open in the description. To determine who responded in service, inspect the record of that incident.

#### C.2.LS:13.4 - Same `F`, different profile
For the formality comparison, ask whether each note gives an explicit threshold predicate with a named quantity and unit. The operator’s note says `p_indicated(P7,t21) < 90 kPa` and leaves the cause open. A second note tests a discharge requirement: `p_out ≥ 100 kPa`. It reports an accepted lower bound of 101 kPa at the specified load. Both express the threshold in the required form. The first guides the next observation. The second settles compliance at that load.

#### C.2.LS:13.5 - Reuse the selection while readings or thresholds change

After the reference reading in §13.1 the facet selection and form still apply. Keep the alert edition and cite the new grounds for CD2 in the revised assessment.

A diagnostic meeting needs the explicit question and contrasts supplied at AE4. A dispatcher asks which check the operator chose. CD2 still allows low supply and an open bypass. A protocol prescribing an upstream measurement tells us what was required. Look for evidence of the choice. Without it the dispatcher's question remains open.

