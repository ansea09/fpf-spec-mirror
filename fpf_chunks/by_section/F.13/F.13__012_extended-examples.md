---
chunk_kind: "child"
pattern_id: "F.13"
pattern_title: "Lexical Continuity & Deprecation"
section_id: "F.13:11"
section_title: "Extended examples"
source_path: "FPF-Spec.md"
output_path: "by_section/F.13/F.13__012_extended-examples.md"
commit_sha: "23799eb0e8ff25ae71cddc2e0b5101f2f05235d8"
heading_path:
  - "F.13 — Lexical Continuity & Deprecation"
  - "F.13:11 — Extended examples"
line_start: 138117
line_end: 138153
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

* **Contexts:** *ITIL 4 (services, design)*; *SOSA/SSN (sensing, run)*.
* **Before:** An illustrative local service-objective description used **“SLO”** (plain “target”), and older texts also used **“service target”** for the same locally recovered meaning.
* **Move:** `renames("SLO" → "service‑level objective")` (Context: ITIL). Keep `aliases("service target" ↔ "service‑level objective")`.
* **Why:** The example assumes the same scheme, local-sense claim and use. Retain each expression's exact cell and the later naming settlement; SOSA/SSN labels are unchanged.
* **Pay‑off:** Runtime **Observations** (SOSA) are later compared to **service‑level objective** clauses (ITIL) without Cross‑context aliasing.

#### F.13:11.2 - Sys‑CAL × LCA‑CAL — separating *execution* vs *actuation*

* **Contexts:** *IEC 61131‑3 (run)*; *state‑space control texts (design)*.
* **Temptation:** Rename **“task execution”** to **“actuation”** “to sound control‑ish”.
* **Diagnosis.** In the two passages being compared, one expression identifies a program run and the other the control output it produces. The same run can return the output or fail before returning it. A rename would erase a difference on which the reader’s report depends.
* **Move:** **No rename.** Keep the labels. Establish any actual Work-to-signal production or output relation under the pattern for that relation, following F.11. Add F.9 only when a separate semantic correspondence between the particular local senses is needed. Then keep the bounded-use claim and reliance separate.
* **Pay-off.** The reader can distinguish a running program from its control output. To claim that plant writers have changed their usage, compare what their earlier and later texts actually say.

#### F.13:11.3 - Kind-CAL × method/work stack — false merge avoided

* **Contexts:** *OWL 2 (types, design)*; *SPEM 2.0 (methods, design)*.
* **Issue:** A row labeled **“Class”** tried to absorb **“WorkProductKind”** by a `renames`.
* **Diagnosis.** Here *Class* can apply to classes of people as well as classes of things made. *WorkProductKind* groups work products. Expressing such a category as a class can be useful, but replacing either term with the other would change what the reader could include.
* **Move:** Reject the rename. If the team adopts distinct labels for the two meanings formerly sharing one, record `splits("class" ⇒ {"type‑class","work‑product‑category"})`. Preserve the earlier reading path and any comparison that needs both.
* **Pay-off:** Later descriptions can cite the exact local meaning they use. Any SystemRoleKindDescription still describes its independently recovered system-role kind under F.4; a source-cell pointer does not establish that kind.

#### F.13:11.4 - Enactment × KD‑CAL — replacing a misleading metaphor

* **Context:** *BPMN 2.0 (design)*.
* **Legacy:** Team jargon **“heartbeat”** used for a **timer event**. Newcomers confuse it with **sensor heartbeats** (KD‑CAL).
* **Move:** `renames("heartbeat" → "timer event")` for the team’s unchanged BPMN timer-event meaning. Keep a local historical read-path; the sensor-liveness use remains a different local meaning.
* **Pay-off.** In the revised vocabulary the reader can tell a timer event from a sensor-liveness report. Whether teams have adopted the designation is a question about their actual usage.

#### F.13:11.5 - Concept‑Set row refactor after duplicate comparison is established

For the row merge in F.13:9.4, try following a reference written before the merge. In that edition `DBaaS` named the comparison now listed as `Database-Service`. The retained alias and its epoch let the reader reach the same comparison from the old reference.

