---
chunk_kind: "child"
pattern_id: "F.3"
pattern_title: "Source-Local Sense Clustering"
section_id: "F.3:12"
section_title: "Worked example and recognition cues"
source_path: "FPF-Spec.md"
output_path: "by_section/F.3/F.3__013_worked-example-and-recognition-cues.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "F.3 — Source-Local Sense Clustering"
  - "F.3:12 — Worked example and recognition cues"
line_start: 147581
line_end: 147622
dependencies:
  - "A.11"
  - "A.7"
  - "E.10.D1"
  - "F.1"
  - "F.17"
  - "F.2"
  - "F.4"
  - "F.7"
  - "F.8"
  - "F.9"
keywords:
  - "LocalSenseClaim"
  - "alias consolidation"
  - "counterexample"
  - "effective ReferenceScheme"
  - "optional SchemeSenseCell"
  - "source expression"
---

### F.3:12 - Worked example and recognition cues

Section 12.2 supplies one source-grounded clustering case. The other entries are recognition cues for possible clusters and boundaries; recover their exact editions, passages and interpretation bases before treating them as completed LocalSenseClaims.

#### F.3:12.1 - BPMN 2.0

**Process.** In [BPMN 2.0 ch. 10, p. 145](https://www.omg.org/spec/BPMN/2.0/PDF#page=175), a Process consists of flow elements. Together they describe how activities proceed in an organization. A graph depicts those elements. Moving a symbol on the page can leave the sequence of activities unchanged. Changing a sequence flow can alter which activity may follow another. To say what actually took five minutes, identify an occasion when the work was done. Group *process*, *process model* and *business process* only where the passages use them interchangeably.

**Event (node).** If the passage uses *event* for a typed node marking a start, end or intermediate occurrence in a diagram, keep that meaning separate from a statement about what happened. “The outage event happened at 13:05” tells the reader when an occurrence took place. The two uses call for different answers even if the diagram depicts that outage.

#### F.3:12.2 - PROV-O

**Receiving question.** Which of `prov:Activity`, `http://www.w3.org/ns/prov#Activity` and `prov:Agent` can share one local meaning?

**Source basis.** [W3C PROV-O Recommendation, 30 April 2013](https://www.w3.org/TR/2013/REC-prov-o-20130430/), §1.3 fixes the `prov` namespace; §3.1 states the class meanings; §4.1 gives the class IRIs. The effective scheme is that edition's PROV-O vocabulary.

**Activity.** Consolidate the prefixed name and its full IRI: both address the class whose Tech label is **activity (PROV-O)** and Plain label is **occurrence over time that acts on or with entities**. LocalSenseClaim: an occurrence over an interval that acts on or with entities. A sorting algorithm as a reusable way of doing is not thereby such an occurrence.

**Agent.** Keep a separate local meaning. Tech **agent (PROV-O)**; LocalSenseClaim in plain language: who or what bears responsibility for an activity, an entity’s existence or another agent’s activity. An RBAC permission role is not thereby a PROV agent.

The namespace expansion supports the alias consolidation; the temporal-occurrence and responsibility meanings remain separate. These two local claims answer the receiving question; add an F.17 address only when a later use needs that stable address.

#### F.3:12.3 - ITIL 4

**Service-level objective and SLO.** One claim may consolidate the full form and abbreviation when the cited edition uses them interchangeably: a target value or range for a service characteristic. An observed availability value may meet the target today. It could fall tomorrow while the same target remains in force. The observation supplies evidence for the comparison.

**Incident.** Claim: an unplanned interruption or reduction in service quality. Counterexample: a plant sensor fault that causes no service interruption or reduction in service quality.

#### F.3:12.4 - SOSA/SSN

**Observation.** Claim: an act applying a procedure to a feature of interest to obtain a result. Counterexample: “20 °C” is a result value, not the observation act.

#### F.3:12.5 - OWL 2

**SubClassOf.** Claim: every instance of the first class expression is an instance of the second under the same interpretation. Counterexample: `rdf:type` relates an individual to a class.

**EquivalentClasses.** Claim: two class expressions have the same instances under the OWL semantics. Counterexample: `owl:sameAs` is individual identity.

#### F.3:12.6 - IEC 61131-3

**Task.** Check the applicable IEC 61131-3 edition and clause for the relation between the configured task and the programs it invokes. A cyclic task’s configured period can answer a scheduling question; an event-driven task has a trigger to identify. To report a particular execution, identify the activation and the program run it invoked. The same task can invoke a program many times.

