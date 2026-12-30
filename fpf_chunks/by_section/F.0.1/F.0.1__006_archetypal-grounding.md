---
chunk_kind: "child"
pattern_id: "F.0.1"
pattern_title: "Source-Local Meaning Recovery"
section_id: "F.0.1:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/F.0.1/F.0.1__006_archetypal-grounding.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "F.0.1 — Source-Local Meaning Recovery"
  - "F.0.1:5 — Archetypal Grounding"
line_start: 144688
line_end: 144760
dependencies:
  - "E.10"
  - "E.10.D1"
  - "F.0.2"
  - "F.1"
  - "F.17"
  - "F.18"
  - "F.9"
keywords:
  - "actual cross-local relation"
  - "exact source and edition"
  - "local expression"
  - "optional durable address"
  - "source-local meaning"
  - "troubling word use"
---

### F.0.1:5 - Archetypal Grounding

#### F.0.1:5.1 - Entry, stop, and continuation

What in the passage favours one reading? Give the answer with its source, retaining live alternatives that could change the use.

Continue only for the next result you need:

- `F.1` for a question-relative source cut;
- `F.17` for a durable local-sense address and, when current, its basis relation;
- `F.9` for an actual relation between distinct recovered cells;
- `F.0.2` for a bounded comparison or synthesis among source ontologies;
- `F.18` for naming after the subject distinction is settled; or
- the rule that defines or tests the exact entity, relation, claim, measurement, permission, or Work question, with the pattern ID as locator.

#### F.0.1:5.2 - Compact worked results and recognition cues

A **worked result** below names the exact source, edition, passage, and meaning used. A **recognition cue** only marks a likely false friend; it establishes no local meaning until those four values and their connection are established. An archivist's reading of the cited clause may supply them. Reporting that reading and independently interpreting the clause are different contributions. This distinction lets readers use examples from several fields while seeing which readings still need source work.

##### F.0.1:5.2.1 - *process* and *activity*

- **Worked result — [OMG BPMN 2.0.2, §10.1, p. 143](https://www.omg.org/spec/BPMN/2.0.2/PDF#page=173).** The note below Figure 10.1 identifies *Process* by its flow elements. Their arrangement describes the designed flow of activities. The same design can govern executions with different throughputs.
- **Worked result — W3C PROV-O Recommendation (30 April 2013), §3.1, Starting Point Terms.** *Activity* denotes something that occurs over a period of time and acts upon or with entities, including using or generating them.

A request about the two expressions may end with their local meanings. If the reader needs a reusable cross-source correspondence, recover the two F.17 cells and test the proposed F.9 relation, including what it preserves about concurrency or traces. To decide whether Tuesday’s work followed the process, use F.11 and A.15.1. Find the applicable process specification and evidence of the actions and ordering in that execution. The source terms can retain their meanings whether the work followed the plan or departed from it.

##### F.0.1:5.2.2 - *actuation* and *control output*

- **Recognition cue — control theory.** If *actuation* may mean a signal applied to plant actuators, select one exact control-theory publication, edition, and passage before using that reading.
- **Recognition cue — IEC 61131-3.** If *control output* may mean a program-produced value sent to field I/O, identify the exact edition and clause before using that reading.

For a comparison of the two expressions, recover both readings before testing a semantic correspondence under F.9. To establish that a particular program output commanded an actuator, trace the output through the I/O configuration and operating regime. To establish the actuator’s response, examine the corresponding observation. Hardware and scan-cycle limits can affect those conclusions.

##### F.0.1:5.2.3 - *observation* and *service metric*

- **Worked result — W3C SOSA/SSN Recommendation (19 October 2017), §4.3.2.2, `sosa:Observation`.** *Observation* denotes the act of carrying out a procedure to estimate or calculate a value of a property of a feature of interest.
- **Recognition cue — ITIL 4.** If *service-level metric* is used for a quantity that evaluates a service-level objective, identify the exact ITIL 4 publication, edition, and passage before using that reading.

The verified SOSA reading alone establishes no service-metric relation. Once the second reading is source-backed, a named use may ask whether the observation supplies evidence for that metric; that is a subject relation, not lexical identity or same-row membership.

##### F.0.1:5.2.4 - *subclass-of* and *is-a*

- **Worked result — W3C OWL 2 Structural Specification and Functional-Style Syntax, Second Edition (11 December 2012), §9.1.1, Subclass Axioms.** `SubClassOf(CE1 CE2)` states that the first class expression is a subclass of the second.
- **Recognition cue — engineering glossary.** If *is-a* is being used as a less formal kind-of relation, identify the exact glossary, edition, and entry before relying on that reading.

Keep the formal reading and the open question separate.

##### F.0.1:5.2.5 - *permission* and RBAC *role*

- **Worked result — W3C ODRL Information Model 2.2 Recommendation (15 February 2018), §2.6.1, Permission Class.** A Permission allows an action on an Asset when its refinements and constraints are satisfied and its duties are fulfilled.
- **Recognition cue — NIST RBAC.** If *role* is being used for an access-control grouping through which permissions are assigned, identify the exact NIST publication, edition, and passage before using that reading.



#### F.0.1:5.3 - Quick checks for later use

- **String check.** If the only evidence is the same spelling, no cross-source relation has been established.
- **Stance check.** If one source describes a design and another a performed occurrence, state that difference before any relation or row use.
- **Direction check.** Preserve the direction and limits of the actual relation; a reverse or broader reading needs its own support.
- **Chain check.** Keep intermediate meanings and accumulated loss visible; test a direct endpoint relation separately when needed.
- **Contradiction check.** Keep incompatible claims about the same cells explicit. Check the direction and conditions of each. If the dispute matters to the work, try the proposed use on each reading and identify the step that still needs grounds (§4.1).
- **Row check.** A teaching contrast in F.7 can keep the entries distinct without asserting a relation. For a claim that relies on an F.9 relation, establish it and assess the intended use separately. Neither a shared label nor a confidence score can do that work.

#### F.0.1:5.4 - Quick reference

- **Ordinary result:** a plain account of the supported reading or the alternatives still open.
- **Durable local meaning:** an optional F.17 `SchemeSenseCell`.
- **Current support:** an optional obtaining `LocalSenseBasisRelation`.
- **Different local meanings:** keep the readings distinct. Use separate cells when exact addresses are needed and F.9 to test a required correspondence.
- **Source selection:** F.1; **synthesis:** F.0.2; **naming:** F.18; **subject reasoning:** the defining or testing rule for the recovered claim.

> What does the reader need from this passage? Identify its source and edition, locate the expression, use its context to suggest possible readings and try them in the source’s own instructions, examples or claims (§4.1). Give the reading or readings the passage supports. If that settles the question, finish there. If the question concerns the subject described, use the recovered meaning to establish the relevant claim. Give the meaning a durable address when a later use needs one.

