---
chunk_kind: "child"
pattern_id: "F.2"
pattern_title: "Source-Local Term Harvesting & Normalisation"
section_id: "F.2:8"
section_title: "Micro-examples"
source_path: "FPF-Spec.md"
output_path: "by_section/F.2/F.2__009_micro-examples.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "F.2 — Source-Local Term Harvesting & Normalisation"
  - "F.2:8 — Micro-examples"
line_start: 147304
line_end: 147314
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

### F.2:8 - Micro-examples

> One worked note below supplies the exact source basis. The other items are recognition cues for candidate expressions; complete their source, edition, passage, effective scheme and attested use before relying on them as lexical notes. Their proximity asserts no relation.

* **BPMN 2.0 (2011), effective BPMN scheme** — expression and LNF `process`; Tech **process**; Plain **description of how activities proceed**. In [Chapter 10, p. 145](https://www.omg.org/spec/BPMN/2.0/PDF#page=175), find which flow elements constitute the Process, what work it describes and how the graph depicts it.
* **Worked note — [W3C PROV-O Recommendation, 30 April 2013, §3.1, Starting Point Terms](https://www.w3.org/TR/2013/REC-prov-o-20130430/#description-starting-point-terms).** Receiving question: what does `prov:Activity` mean in this source? Effective scheme: the PROV-O vocabulary of that edition, with `prov` denoting `http://www.w3.org/ns/prov#`. Expression and LNF `prov:Activity`; Tech **activity (PROV-O)**; Plain **occurrence over time that acts on or with entities**; LocalSenseClaim: “Something that happens over a time interval and involves acting on or with entities.” Attested cue: “occurs over a period of time”. The note answers this local question; no durable cell or cross-source relation is needed.
* **ITIL 4 (2020), selected service-management use** — expression and LNF `service-level objective`; Tech **SLO**; Plain **service target**; claim: “A target value or range for a service characteristic.”
* **NIST RBAC.** For the permission-grouping sense use [NISTIR 7316, glossary](https://nvlpubs.nist.gov/nistpubs/legacy/ir/nistir7316.pdf#page=54). Check the 2004 standard separately if that edition governs. **RBAC in NISTIR 7316** uses the expression `role` (LNF `role`). Here the technical label **access role** refers to a **group of permissions**. Check the permissions grouped under that name before relying on a claim about access.
* **SOSA/SSN (2017), SOSA scheme** — expression and LNF `observation`; Tech **observation**; Plain **act of observing**; claim: “An act applying a procedure to a feature of interest to obtain a result.”
* **IEC 61131-3, candidate expression `task`.** A possible plain reading is “unit that invokes programs on a cycle or in response to an event”. Find the applicable edition and runtime clause and check which invocations it covers before using that reading in a lexical note.

