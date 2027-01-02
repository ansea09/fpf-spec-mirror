---
chunk_kind: "child"
pattern_id: "F.2"
pattern_title: "Source-Local Term Harvesting & Normalisation"
section_id: "F.2:11"
section_title: "Further recognition cues"
source_path: "FPF-Spec.md"
output_path: "by_section/F.2/F.2__012_further-recognition-cues.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "F.2 — Source-Local Term Harvesting & Normalisation"
  - "F.2:11 — Further recognition cues"
line_start: 149562
line_end: 149586
dependencies:
  - "A.11"
  - "A.7"
  - "E.10.D1"
  - "F.0.1"
  - "F.1"
  - "F.17"
  - "F.3"
  - "F.4"
  - "F.9"
keywords:
  - "LNF"
  - "LocalExpression"
  - "LocalSenseClaim"
  - "effective ReferenceScheme"
  - "exact source and edition"
  - "optional SchemeSenseCell"
---

### F.2:11 - Further recognition cues

These cues suggest readings to investigate. First recover the source passage and its interpretation. Use a completed note where available.

#### F.2:11.1 - Enactment and sensing

Use the completed PROV-O note as one source-backed input. The BPMN, SOSA/SSN and ITIL cues still need their exact source bases before they can be used as lexical notes. After that recovery, a writer can ask how an SOSA observation result relates to an ITIL service target; listing the expressions together does not establish sameness between BPMN *process* and PROV *activity*.

#### F.2:11.2 - Control and services

* **State-space control.** Does `actuation` mean a signal applied to influence plant state or output? Locate the source’s distinction between command and response.
* **IEC 61131-3.** For `task` check which invocations the applicable runtime clause covers (§8).
* **ITIL Foundation: ITIL 4 Edition (AXELOS, 2019), §5.2.5, Incident management** — `incident`. The source defines it as “An unplanned interruption to a service or reduction in the quality of a service.” A qualifying interruption may be unreported. If a contract starts its response clock at notification, establish that event separately.

For the reported fault, establish whether the service suffered the interruption or reduction in quality described by the source. A record of an outage alone can fit both a planned stop and an unplanned interruption. If that difference decides the classification, compare the authorised maintenance window and equipment with the operator’s actions and the events that interrupted the service. An unrelated failure can coincide with a scheduled stop. For a contractual question about the response clock, apply its agreed start condition.

#### F.2:11.3 - Kind, method, and knowledge sources

* **OWL 2 profile source** — `subClassOf`; Plain **class inclusion**; claim: “Every instance of the first class is an instance of the second.”
* **Formal concept analysis.** Under the incidence relation, a `formal concept` pairs a set of objects with all their shared attributes and includes all objects with those attributes.
* **SPEM 2.0 and ISO 24744.** Recover what each source means by `method` separately. Try ‘way of doing’ in the rules or examples that rely on each meaning. Check which operations, conditions and distinctions a user could still recover. If the source distinguishes a reusable description from the way it describes, does the gloss still tell the reader which one is at issue?
* [SOSA/SSN (2017), §4.8.2.1](https://www.w3.org/TR/2017/REC-vocab-ssn-20171019/#SOSAProcedure). The label “observation recipe” narrows `sosa:Procedure`. The reusable instructions can also specify how to take a sample or operate an actuator.

Classifying an FCA concept as a root kind or identifying a Method from a procedure description requires a separate claim under the relevant pattern. Once recovered, the source meanings can inform those judgements.

