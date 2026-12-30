---
chunk_kind: "child"
pattern_id: "B.4"
pattern_title: "Coordinate Repeated Adaptation (Canonical Evolution Loop)"
section_id: "B.4:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/B.4/B.4__006_archetypal-grounding.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "B.4 — Coordinate Repeated Adaptation (Canonical Evolution Loop)"
  - "B.4:5 — Archetypal Grounding"
line_start: 51811
line_end: 51852
dependencies:
  - "A.12"
  - "A.15.1"
  - "A.4"
  - "B.3"
  - "B.4"
  - "B.4.1"
  - "B.5"
  - "B.5.1"
keywords:
---

### B.4:5 - **Archetypal Grounding**

The phase names can be shared, but each subject branch keeps its identity and return-to-use rule.

* **Cue preservation and optional B.4.1 routing:**
  * **Context:** A delivery service operates a fleet of autonomous drones. Operators begin to notice that winter deliveries feel "off" before a clean anomaly statement exists.
  * **Loop Example:**
    1. **Operate:** The drones perform deliveries.
    2. **Observe:** The operators and monitoring service can use repeated signs of battery strain as a cue to investigate what changes during these cold-weather deliveries. Its cause and its reach across the service remain open.
    3. **Optional B.4.1 route inside Observe:** A team performs stabilization Work. Under `A.16.1`, a `PreArticulationCuePack` preserves the cue nucleus, primary witness traces, and current language-state position without pretending that a final anomaly or action record exists; when the pack is made available for this use, name the separate publication occurrence under `E.24.PUB`.

       The same or another team performs routing Work. Under `B.4.1`, a `RoutedCueSet` keeps multiple continuations visible—for example, battery-chemistry investigation or route-planning adjustment; again, name its publication occurrence under `E.24.PUB` when availability matters.
    4. **Continue when needed:** When a route is selected and its entry conditions hold, it enters Refine or another subject pattern. While selection remains open, retain the live routes and any unresolved conditions relevant to their use or selection. For a change to route planning, check that the team has the means and authority to put the revised plan into service and meets any release criteria (§4.3). Putting it into service still leaves the next flight to observe.

* **Knowledge-instantiation slice (theory refinement loop):**
  * **Context:** A scientific theory of protein folding (`U.Episteme`) is used to predict structures.
  * **Loop Example:**
    1. **Operate:** Researchers perform theory-application Work using the current theory episteme.
    2. **Observe:** A lab obtains a finding, identified under `C.2.1`, about a prediction for a member of the claimed class under the stated conditions. A reliable counterexample can defeat a rule asserted for every member. How many members are affected is a further question. Identify the `E.24.PUB` occurrence if availability of this finding is at issue.
    3. **Refine:** A verified exception defeats the universal prediction. It leaves open which distinction to introduce. To justify a separate class, the team needs grounds for identifying its members and for the revised predictions. Suppose the team revises and tests the theory. Identify the later theory episteme under `C.2.1` from the changed claims. Assert an edition relation between the two theory epistemes only if that relation obtains.
    4. **Deploy:** The team performs publication Work for the later theory. The publication occurrence, journal acceptance, admission into a configured knowledge base, and later community use are separate relations.

       **Note.** If a CN-frame is used for a chart or CG-frame readings derived from this episteme, identify the chart's reference state and coordinate patch. For measured values, cite the measurement method and protocol; for evaluated or otherwise ascribed values, cite the rule and basis that establish them, as required by A.19.CN CC-A19.D1-3.

  **Adaptive-specialization note.** For a bounded task-family specialization claim, identify the bearer, declared task family or work target, prior basis and the result the refinement supports. Use `C.22` for the needed `TaskFamily` or `TaskSignature` anchor. Use `C.22.1` when the receiving question concerns specialization acquisition or its claimed transfer, retention, downside or corridor entry; preserve its acquisition fields and any additional claim-specific grounds. Ordinary task-family and threshold anchoring can finish under `C.22` without an acquisition signature.

* **Method-instantiation slice (adaptive method loop):**
  * **Context:** A field-maintenance organization uses an inspection-and-repair Method (`U.Method`) described by one current `U.MethodDescription`.
  * **Loop Example:**
    1. **Operate:** Maintenance teams perform dated maintenance Work that enacts the current Method.
    2. **Observe:** A reviewer performs review Work and records that the time from fault detection to safe restoration repeatedly exceeds the allowed window.
    3. **Refine:** Method maintainers perform revision and testing Work. A wording clarification can yield a later MethodDescription while the same Method remains current. Adding an earlier isolation action or changing a classification checkpoint can instead change identity-bearing Method semantics; decide under `A.3.1` whether the result is a refinement, substitute, or distinct successor Method, and use `B.1.5` if its composition changes. Then identify the MethodDescription episteme that describes the chosen Method.
    4. **Deploy:** A publishing team performs publication or release Work for the later MethodDescription and, where needed, configuration or training Work for renewed Method use. Decision results, authority, acceptance, admission, and later Work that enacts the Method remain separate. Completed maintenance Work is never revised.

  **Changing the maintenance question.** The service manager now asks whether to keep a promise of restoration within 30 minutes of each call. For one call, check that the record identifies that call, the time it came in and when the promised service was restored. Compare that interval with 30 minutes. A time measured from detecting the fault settles the question only if you can relate it to the call closely enough to decide. For the promise, consider who may call, when, and which calls and other work can coincide. Suppose two simultaneous calls are permitted, each requires 20 minutes of exclusive work by the same sole qualified person, and the 30-minute clocks start together. Both responses would need at least 40 minutes of that person’s work in the same 30 minutes. More precise readings on either repair cannot rescue the promise. This conclusion concerns the arrangement even if that pair of calls has never occurred.

  Under different terms, at most one call can be outstanding. The standing rule immediately dispatches the qualified person on every call. If they are always available, start at once and complete the work within 20 minutes, that rule meets the 30-minute limit. If the manager commissions a new dispatch rule, determine what a dispatcher could know before committing a response, which resources they could assign and how the assignment would meet the existing promises in each permitted situation. Whether a new dispatcher actually used the resulting rule, and whether the service improved as a result, are questions for evidence of use and effect.

  **Adaptive-specialization note.** When the method-instantiation slice carries a bounded task-family specialization claim, identify the selected specialist Method or portfolio and the grounds for its claimed fit. When the Method update is used as evidence of specialization acquisition, name the holder, dyad, team or scoped portfolio that carries that claim and explain what the Method change contributes. Use the `C.22.1` branch above for the acquisition or reuse question. Retain any budget, escalation or commit checkpoint, and fallback required by the selected plan or use.

**Can an exclusion hide the occasion to reconsider it (§4.4)?** For example, a drawing checker rejects a joint pending approval. A generator that omits exactly the drawings using that joint gives the same accepted set today if all other verdicts stay fixed. After approval, the checker receives no such drawing even if demand returns. The developers can subscribe to approval changes or arrange for a saved drawing to reach the checker before generation resumes. They need the verdict on that joint even if another fails.

