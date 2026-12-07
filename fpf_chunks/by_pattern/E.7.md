---
chunk_kind: "parent"
pattern_id: "E.7"
pattern_title: "Archetypal Grounding: Show How a Practitioner Can Apply an Architectural Rule"
section_id: null
section_title: null
source_path: "FPF-Spec.md"
output_path: "by_pattern/E.7.md"
commit_sha: "67094a75d46fb290a7b23d79f1748c6966346309"
heading_path:
  - "E.7 — Archetypal Grounding: Show How a Practitioner Can Apply an Architectural Rule"
line_start: 103381
line_end: 103471
dependencies:
  - "E.6"
keywords:
---

## E.7 - Archetypal Grounding: Show How a Practitioner Can Apply an Architectural Rule


> **Status:** Stable

### E.7:1 - Problem frame

Use this pattern when writing or reviewing an architectural rule that somebody must apply. Recover the question that brings the practitioner to the rule. What do they need to explain, construct, decide or do? Choose material that shows how the rule supports that work. A reader who came for a fact about one occurrence can use the fact directly.

### E.7:2 - Problem

An author can explain a related subject accurately while leaving the reader's question unanswered. The mistake can run either way. “Identify the objects and relations” omits which participants and relations matter to this decision. A fully worked instance can prescribe a particular kind of participant, arrangement or model where the reader was meant to choose one. More detail about that instance can leave the original choice just as obscure.

### E.7:3 - Forces

| Force | Question for the author |
|---|---|
| Generality and grounding | Which relation warrants the conclusion throughout its stated application, and where can the reader see it at work? |
| Scope and attention | Which wholes, constituents or interactions must the reader consider? At each relevant scale, which alternatives must the model distinguish? |
| Brevity and explanation | Does the reader already have the grounds for the answer? What would a further illustration let them decide? |

### E.7:4 - Solution — mandatory *Archetypal Grounding* subsection

Every architectural pattern **SHALL** include a section headed **Archetypal Grounding**. Derive its content from the practitioner’s question and the work they must be able to do. Compare that work with what the Solution actually supplies. Establish who must choose, perform or explain what, which kinds of thing the question concerns and which relations support the answer. A method can organize several constituent methods. A system can perform work by a method, and an episteme can report what happened. A fact about one of these can help answer a question about another when the connection is established.

Choose a fitting passage, case, comparison, or usable boundary of the rule. Show what the practitioner starts with, what the rule enables them to explain or obtain and how. If they must devise the way of working, show how to make and justify the choices that a finished example would supply for them. When a passage changes the kind of holon, its scale of composition, or the level of abstraction of its model, identify the correspondence at the point the reader needs it. On returning to the commissioned question, use the part of the argument that survives this move. A demonstration can contain the entire general argument when its reasoning covers the permitted variations. A finding confined to one case carries that reach.

When the rule teaches a way of thinking, let the reader hear its types doing work in a professional judgement. Give the object its familiar name and assign the general type or role to that very object in the inference. Use the local fact that warrants the conclusion. What would the practitioner look for, ask or decide differently if that fact changed? A heading can introduce a category. Its worked example must show where the practitioner used it. In an instruction to a colleague who already knows what matters, the shorter professional wording may suffice.

When `U.System` and `U.Episteme` disclose different conditions of the rule, show the difference. Rules about methods, work, disciplines or relationships across kinds need grounding in those subjects. For a range, explain what holds at each relevant scale or level, what transfers between them, or what they support only together, according to the claim. C.39.SA helps to select the range. C.37.MM connects findings from several models. F.19 returns to C.39.QR when a clear passage answers a different question, and to C.39.GA when the reader needs the omitted general argument.

#### E.7:4.1 - Show which things and relations instantiate the rule

Start with a question the intended practitioner would still have to work out. What can this reader already do? Which part of the reasoning would let them proceed? When the lesson is to use a type, a single well-chosen utterance can show how to assign it. When the lesson is to reason with the type, try doing the work first. If an engineer can read the entire answer straight from the setup, cut the standalone example. State what each example you keep teaches and in which field it does so. “In this archival example we distinguish evidence from the claim it supports by tracing where two transcriptions got a disputed reading.” A project note can start from the other end, with what a colleague needs to know about this building, document or process. An informative heading can supply that introduction.

Let the reader think with the practitioner while the answer is open. A modeller building a first account can start with what its recipient wants to do, try doing it, and follow the first question the present account leaves open. In the archive, the intended catalogue entry determines whether the editor needs to inspect a copy, reconstruct how the copy was made, or read the original. When borrowing a case, recover the question that led to it and the conclusion the author drew. Identify a new purpose explicitly if you use that case to teach something else.

Attach each type or role to the professional object it helps the reader reason about. Name the participants in the relation and use what is known about them to make the inference. A disciplinary law or a local arrangement can supply a premise. The reader should be able to take the reasoning to another project and tell which of those premises to establish there.

An archivist preparing a catalogue entry has two transcriptions, both giving the same surname. Can she cite them as independent witnesses to its spelling in the letter? Trace the **source of evidence for that particular reading**. The second transcriber copied the surname from the first transcription. The two readings therefore lead back to one reading of the handwriting. The archivist can report the surname as transcribed, identifying that source. When a legible photograph of the disputed line is identified as belonging to the original, she can read the spelling on the letter itself. If the commission asks only what a copy says, she can answer from that copy.

Sometimes the working noun leaves the very object in doubt. To measure the length of a museum route between two doors, select the spatial course and measure along it. For a visitor using a wheelchair, the architect examines the built passage along that course. The automatic door, as a **subsystem of the entrance system**, moves its leaf to let the visitor through. The opening width, threshold and time available affect whether the visitor can pass. To reach the gallery the visitor must also traverse the physical stairs or an accessible alternative. The museum map can identify that alternative for visitors. Here the door is equipment, the stairs form part of the built passage, and the marked line depicts the course. For a claim about a holon, apply A.1:4.2 to the particular whole and its constituents. For a claim about what acts, use A.1:4.4. [A.1.STM:5.6](https://fpf.tools/A.1.STM:5.6) follows the architect’s decision.

For instance, a report says that 18 of 30 excavated pottery fragments carry a maker’s stamp. Can the editor write that 60 percent of the vessels were stamped? The fragments are the **units counted** in the study. The proposed claim counts **distinct vessels**. Several stamped fragments can belong to one vessel, and an unstamped fragment can come from a stamped vessel. The calculation supports 60 percent of these fragments. To estimate the proportion for vessels we would need to know which pieces belong to which vessel and what the surviving pieces establish about its stamp. An editor reporting the count as a result can publish “18 of the 30 excavated fragments carried a stamp.”

When a general claim is the lesson, say what makes it true here. Take the architectural claim that the controls determine which combinations of component actions the operator can choose. The greenhouse operator needs to energize the first heater while keeping the second off. Yesterday both heaters came on together. That can happen with either common or independent control. Trace the two heater branches to the switches and find which commands the control logic permits. One common contactor serving both fixed-output heaters with no local switching gives the operator just two combinations, both on or both off. Separate switches with a permitted first-on, second-off command can also supply the requested combination if the power feed can carry it. Here the physical connections and the available commands answer the question together.

Suppose the general rule is “To infer a property of the whole from properties of its parts, establish their law of composition.” A worked explanation for a scheduling colleague might read: “The whole whose duration we need is today's two-stage inspection. Its constituent pieces of work are the dimensional check and the leak check. Our **law of composition for elapsed time** on this job is addition: the procedure requires the second check to start when the first finishes, and there is no intervening wait. Twenty minutes for the first and thirty for the second give fifty minutes from start to finish. If both may start together with separate equipment and operators, the law for the same two durations, **when both actually start together**, is to take the longer one. The whole then takes thirty minutes.” The names of the checks identify the parts. The start and finish conditions establish which composition law applies. For an actual inspection use its start and finish times.

**Try the judgement in the author’s words.** Where did the general idea help the practitioner ask a question or choose a course of action? Which field facts supplied the answer? A reviewer can test the inference by varying one of those facts. Include that variation in the published explanation when comparing the cases teaches the distinction, or when the reader faces that choice. Keep warnings for mistakes with grounds in the intended practice. Use F.19:4.3 to remove an invented objection. When uncertainty matters, use C.11.DUA:4 to give the judgement already warranted and decide whether further inquiry is worth the effort. A sound conditional answer can finish the job.

In a demonstration, supply the type assignment or subject-matter link the learner came to see. In a practice exercise they may have to choose it. For a lesson about typing, `aircraft :: transport system` makes the assignment visible. The engineer’s judgement can use it in ordinary speech: “We are testing this aircraft **as a transport system**. Carrying our required payload over the specified distance is the service we must test.” A short operational instruction can use the customary names. A.6.P:4.1–4.4 helps when the predicate or its participants remain in doubt.

### E.7:5 - Archetypal Grounding for E.7

An author explaining B.1 wants a practitioner to decide whether several constituents make the claimed whole. The author first identifies what would warrant that decision for the kind of whole in question. In B.1:5.1 the arrangement of physical components supports a claim about an assembly. In B.1:5.2 a collection of sources can exist while their claims still lack the integration required of the proposed episteme. The author chooses the contrast because it exposes a consequential assumption: the way constituents make a whole must be established for its kind. Merely naming a system and an episteme would leave that decision to the reader.

Now change the commission: the reader of A.15.1:5.1 must establish which executions constituted a particular completed work. The same team and plan are compatible with an operation performed during that work and with an operation performed earlier whose result the team used. The author therefore grounds the rule in what was actually performed and how that execution belonged to the work. The plan and prior result have a supporting role. This choice follows from the question about performed work and can be used in another organization with other performers and records.

“We are testing this aircraft as a transport system, so we will test flight as its required function with the payload and over the range specified for this route.” The type tells the engineer to seek the intended service and its conditions. The operator specifies the required route and payload. To establish the conditions of the present test the engineer can ask the pilot, “What load are we carrying and how far?” Compare the actual flight with the requirement: an empty ferry flight over the required distance leaves the loaded service untested. The explanation lets another engineer reconstruct why those are the questions to ask in a new project.

A different question brings two system scales into the same inference. “This fuel pump, as a subsystem of the engine, has to supply fuel at the required take-off rate. The engine, as a subsystem of this aircraft, has to deliver the thrust we need at take-off. The pump’s bench test establishes its measured outlet delivery at the tested duty. For an engine-inlet requirement I must account for the installed supply path and operating conditions. To claim take-off thrust I also need the engine’s response under those conditions. To claim the aircraft meets its take-off requirement I need the corresponding aircraft-performance grounds.” The two uses of *subsystem* assign the professional objects their roles relative to named wholes. For one pump’s serial number, a question about the aircraft would add no useful distinction.

Before rating a worked example, set the rubric aside and try to make the judgement in the reader’s place. If a practitioner can act on an assumption the author overlooked, follow its consequences for the explanation and the rule that admitted it. A repeated example earns its place when the change in the work brings out a new use of the reasoning.

### E.7:6 - Conformance Checklist

| ID | Requirement | Purpose |
|----|-------------|---------|
| **CC‑AG.1** | Every architectural pattern **SHALL** contain an *Archetypal Grounding* section under E.8's heading rules. | Readers can find the application beside its rule. |
| **CC‑AG.2** | The grounding **MUST** show what allows the reader to answer the commissioned question for the kinds and relations it concerns. Use a contrast when it reveals an otherwise unresolved choice or limit. | For a rule that teaches reasoning, use §4.1. A reader can point to the author’s words assigning each consequential object its role and each relation or law its local meaning, and can follow their use in the inference. |
| **CC‑AG.3** | For a claim confined to particular conditions, identify what the operation requires. For a wider claim, give grounds that reach its stated uses. E.5.4's lenses can expose an assumption worth testing. | Readers can distinguish a boundary of the rule from the reach of evidence shown. |
| **CC‑AG.4** | Admission of an architectural pattern requires a grounding section satisfying CC‑AG.1–3. | Keeps grounding a condition of acceptance. |

### E.7:7 - Consequences

A practitioner can see which choices the rule supplies and which they must make for their own work. The author can keep a short direct demonstration, or add a contrast where the first application leaves a consequential alternative unresolved.

### E.7:8 - Rationale

**P‑2 Didactic Primacy** requires the explanation to support the practitioner's work. **P‑1 Cognitive Elegance** favours the smallest demonstration that carries the needed reasoning. Change an assumption of the example while keeping the commission fixed. If the reader's justified answer changes, make the dependency visible. If a claim is universal over a stated domain, a counterexample inside that domain can settle the question against it. A successful instance supports the general claim only to the extent that its argument applies throughout that domain.

### E.7:9 - Relations

* **Implements macro flow:** `pat:authoring/didactic‑architecture` (E.6).
* **Selects relevant kinds and relations:** `pat:kernel/holon` (A.1), C.39.SA and C.37.MM.
* **Exposes assumptions:** `pat:guard/bias‑audit` (E.5.4) via CC‑AG.3.
* **Governs the grounding section:** `pat:authoring/pattern‑template` (E.8).

### E.7:End

