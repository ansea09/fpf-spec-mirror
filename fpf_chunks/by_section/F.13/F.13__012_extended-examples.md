---
chunk_kind: "child"
pattern_id: "F.13"
pattern_title: "Lexical Continuity & Deprecation"
section_id: "F.13:11"
section_title: "Extended examples"
source_path: "FPF-Spec.md"
output_path: "by_section/F.13/F.13__012_extended-examples.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "F.13 — Lexical Continuity & Deprecation"
  - "F.13:11 — Extended examples"
line_start: 152383
line_end: 152418
dependencies:
  - "F.1"
  - "F.17"
  - "F.18"
  - "F.2"
  - "F.3"
  - "F.5"
  - "F.7"
  - "F.8"
  - "F.9"
keywords:
  - "deprecation"
  - "historical reading"
  - "lexical continuity"
  - "local aliases"
  - "renaming labels"
  - "retirement"
  - "splitting and merging labels"
---

### F.13:11 - Extended examples

#### F.13:11.1 - KD‑CAL × Services — *metric target* labels over time

* **Contexts.** The local service vocabulary in §9.1 and the SOSA/SSN observation vocabulary.
* **Move.** Suppose the authorized maintainer adopts the rename proposed in §9.1. From its effective date prefer **“service-level objective”** to **“SLO”**. If older manuals use **“service target”** in exactly that sense, propose retaining it as a local alias where readers need it.
* **Why.** Keep each expression’s exact cell and the later naming settlement. The change leaves the observation vocabulary alone.
* **Pay-off.** Compare the result of an Observation with the service objective after matching the measure, population and period (F.12).

#### F.13:11.2 - Sys‑CAL × LCA‑CAL — separating *execution* vs *actuation*

* **Contexts:** *IEC 61131‑3 (run)*; *state‑space control texts (design)*.
* **Temptation:** Rename **“task execution”** to **“actuation”** “to sound control‑ish”.
* **Diagnosis.** In the two passages being compared, one expression identifies a program run and the other the control output it produces. One run of the program may return the output and another may fail before doing so. A rename would erase a difference on which the reader’s report depends.
* **Move:** **No rename.** Keep the labels. Establish any actual Work-to-signal production or output relation under the pattern for that relation, following F.11. Add F.9 only when a separate semantic correspondence between the particular local senses is needed. Then keep the bounded-use claim and reliance separate.
* **Pay-off.** The reader can distinguish a running program from its control output. To claim that plant writers have changed their usage, compare what their earlier and later texts actually say.

#### F.13:11.3 - Kind-CAL × method/work stack — false merge avoided

* **Contexts:** *OWL 2 (types, design)*; *SPEM 2.0 (methods, design)*.
* **Issue:** A row labeled **“Class”** tried to absorb **“WorkProductKind”** by a `renames`.
* **Diagnosis.** Here *Class* can apply to classes of people as well as classes of things made. *WorkProductKind* groups work products. Expressing such a category as a class can be useful, but replacing either term with the other would change what the reader could include.
* **Move:** Reject the rename. If the team adopts distinct labels for the two meanings formerly sharing one, record `splits("Class" ⇒ {"type‑class","work‑product‑category"})`. Preserve the earlier reading path and any comparison that needs both.
* **Pay-off:** Later descriptions can cite the exact local meaning they use. Any SystemRoleKindDescription still describes its independently recovered system-role kind under F.4; a source-cell pointer does not establish that kind.

#### F.13:11.4 - Enactment × KD‑CAL — replacing a misleading metaphor

* **Context:** *BPMN 2.0 (design)*.
* **Legacy:** Team jargon **“heartbeat”** used for a **timer event**. A new reader could take this as an instruction to wait for a sensor report.
* **Move:** If the team adopts ‘timer event’ for the unchanged BPMN meaning, record `renames("heartbeat" → "timer event")`. Check what an old instruction tells the reader to wait for. A timer can expire even when the sensor sends no report. Keep the historical link to the timer meaning where that reading holds. A sensor-liveness report has its own meaning.
* **Pay-off.** In the revised vocabulary the reader can tell a timer event from a sensor-liveness report. Whether teams have adopted the designation is a question about their actual usage.

#### F.13:11.5 - Concept‑Set row refactor after duplicate comparison is established

For the row merge in F.13:9.4, try following a reference written before the merge. In that edition `DBaaS` named the comparison now listed as `Database-Service`. The retained alias and its epoch let the reader reach the same comparison from the old reference.

