---
chunk_kind: "child"
pattern_id: "F.1"
pattern_title: "Find and Select Sources for a Current Question"
section_id: "F.1:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/F.1/F.1__006_archetypal-grounding.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "F.1 — Find and Select Sources for a Current Question"
  - "F.1:5 — Archetypal Grounding"
line_start: 146961
line_end: 147088
dependencies:
  - "A.10"
  - "A.7"
  - "B.3"
  - "C.2.1"
  - "E.11.PUR"
  - "F.0.1"
  - "F.0.2"
  - "F.17"
  - "F.9"
keywords:
  - "SourceCutNote"
  - "answer-changing role"
  - "exact source and edition"
  - "inspectable candidate material"
  - "search and access limits"
  - "source cut"
  - "unfamiliar terminology"
---

### F.1:5 - Archetypal Grounding

#### F.1:5.1 - Three heterogeneous source cuts

##### F.1:5.1.1 - Role assignment, performed work, sensing, and execution

Suppose a reviewer asks first which task the workflow design assigns to a participant, then who performed yesterday’s task. The workflow declaration can settle the first question. For the second question, establish who performed that activity from its execution record, direct observation or another suitable source. A sensing record may identify the performer even when nobody asked for an account of the observation itself. Permission alone leaves performance open. Candidate sources include BPMN 2.0 (designed workflow structures), PROV-O (performed activities and provenance), ITIL 4 (service vocabulary), ODRL 2.2 (permissions, prohibitions, and duties), SOSA/SSN (observations and results), and IEC 61131-3 (control-program execution). Retain only those whose inspected claims can change the answer, its grounds or its limits.

The cut keeps false friends visible: a BPMN participant is not an RBAC role; a PROV activity is not a BPMN process; an SOSA observation is an act, not a status; an ITIL incident is not automatically a plant fault. F.1 exposes these source roles but does not settle their relations.

##### F.1:5.1.2 - Methods, types, and measurement

Which sources would help decide whether two reported durations can be compared? Trace each reported duration back to the events that start and stop the clock and the rule for counting pauses. Check the units. A dispatch log may stop at sending, while the user’s clock runs until receipt. Inspect the relevant measurement and quantity accounts, such as SOSA/SSN and ISO 80000-1, where they supply one of those premises. A shared unit can leave the events that start and end each interval unsettled. A different question about a Method and its description can call for SPEM 2.0 or ISO 24744, and a question about how the sources distinguish kinds can call for OWL 2 or formal concept analysis. Select each source by the distinction the receiving inference requires.

##### F.1:5.1.3 - Control, actuation, and services

A service log records an interruption. To decide whether service fell short of the promise, compare what the applicable commitment required with evidence of what the user received. To explain whether a plant fault caused the interruption, trace the relevant operating observations and control actions. An incident entry can be the same under several causes. Control-theory sources, IEC 61131-3, ISA-95, ITIL 4 and SOSA/SSN are possible sources for the design, execution, integration, commitment or observation concepts on which the selected question depends.

#### F.1:5.2 - Minimal worked source cut

The project brief already identifies this receiving question: **Can one contribution use “process” for both a workflow description and a performed occurrence?** The exact question, not the note or source list, is the `SourceCutNote`'s EntityOfConcern. The project names its effective ReferenceScheme **Workflow and occurrence source cut, August 2026**; that scheme fixes the editions and uses below and the ordinary-English role statements. The intended use stays in the ClaimGraph.

```text
Receiving use: decide which subjects the later pattern must keep distinct.

Retain:
- OMG BPMN 2.0.2 (January 2014), §10.1: its workflow-structure claim changes the design-description side.
- W3C PROV-O Recommendation (30 April 2013), §3.1: its Activity claim supplies the performed-occurrence contrast.
- Add W3C SOSA/SSN (19 October 2017), §4.3.2.2, only if the use also needs to distinguish the act of observation, its Procedure and its Result.

Exclude for now:
- thermodynamic-process literature: no inspected claim changes this stated use.

Known limit: service commitments are outside this cut.
Reopen if: the use adds physical transformation or service commitments, a relied edition changes the relevant claim, or a known counterexample no longer fits.
Search policy: none needed for this bounded question.
```

The resulting `SourceCutNote` is identified by that ClaimGraph, the stated receiving question, and the named reading scheme. Because this cut turns on the difference between a designed workflow and a performed occurrence, the project recovers any disputed *process* reading through ordinary F.0.1 while inspecting source roles, before stabilizing the cut. It adds an F.17 cell afterward only if later reuse, a claim, a named receiver, or an actual relation needs one.

#### F.1:5.3 - Portable first-hour case — function-to-module allocation

“First hour” means a compact entry slice, not a deadline or completeness claim.

**Receiving question.** Which FPF sources in the project edition would help a Systems Engineering author to prepare a first function-to-module allocation teaching slice without collapsing functions into modules? The project identifies this sentence as one exact question before treating the note as a C.2.1 episteme; that question is its EntityOfConcern.

**Receiving use.** Prepare a slice that helps a practitioner generate and compare candidate bearers, modules, allocations, interfaces, and trade-offs instead of copying functions into a component list or selecting familiar bearers first. This use stays in the note's ClaimGraph.

**Effective ReferenceScheme.** Suppose the project uses `FPFCoreReferenceScheme`. Its archive resolves “FPF August 2026” to one fixed copy and the following references to sections of that copy.

**Retained sources and answer-changing roles.** All five are exact passages in that edition.

1. **A.6.F §§4.2 and 4.5.** Separates the possible subjects hidden by function-like wording and requires function, bearer, flow, module allocation, and interface claims to remain distinct. This blocks the one-function-one-component shortcut.
2. **A.6.M §§4 and 4.3.** Treats module use as claim content over exact holons, allows many-to-many or still-unallocated functional claims, and requires an actual interface specification when compatibility or substitution is claimed. This changes what an allocation row must show.
3. **C.30.TFS-REL §4.2.** Relates functional structure to selected transformation-flow structure without identifying them. This exposes candidate flow topology, crossings, and correspondence limits that can change bearer placement.
4. **C.31 §4.5.** Makes function-module alignment, interface burden, and flow-boundary alignment separate characteristics rather than one modularity score. This changes the trade-offs the comparison must expose.
5. **C.32 §§4–5.** Starts candidate synthesis from functional demand and candidate bearers, keeps materially different configurations visible, and records expected gain, known loss, constraints, and source-return conditions. This prevents the source cut from pretending to choose the architecture.

**Deliberate limits.** The cut claims neither an exhaustive survey of allocation algorithms nor one module taxonomy or cross-sector optimum. It does not decide the final DPF pattern identity.

**First result.** One `SourceCutNote` whose ClaimGraph contains the five roles, use, limits, and reopen conditions; whose EntityOfConcern is the stated question; and whose effective scheme is `FPFCoreReferenceScheme` for FPF August 2026. The later comparison must expose unsupported capabilities, unallocated functions, unresolved interfaces, alternatives, trade-offs, and accepted losses.

**Reopen when.** A relied FPF passage changes, the question expands to external allocation algorithms or another domain, or the intended DPF use changes the required answer or boundary.

#### F.1:5.4 - Readable reasoning moves

- **Retain:** “This exact source stays because this inspected claim changes the answer in this way.”
- **Exclude:** “Here is why the remaining sources suffice for this question and use, and what would reopen the choice.”
- **Return a gap:** “This unavailable or uninspectable source may be load-bearing; the cut remains limited here.”
- **Keep meanings local:** “Selection puts both sources in view; it does not say their terms are identical or related.”
- **Use search assistance.** “The ranking led us to the drawing. The archive service retained it because it checked the relevant clause and its exception against our question.”
- **Reopen:** “This question, use, relied claim, rival, counterexample, or transfer boundary changed, so revisit the affected choices.”



#### F.1:5.5 - Didactic distillation of source selection

> State and independently identify the question; keep the later use in the claims. Keep a source because an inspected claim can change the answer or its grounds, expose a rival or counterexample, or mark a transfer limit. Return one finite `SourceCutNote` whose ClaimGraph carries those roles, exclusions, limits, and reopen conditions, whose EntityOfConcern is the exact question, and whose named effective scheme resolves the question and exact editions. Search scores may guide inspection; they do not admit or exclude a source. Finish selection when the sources together cover the grounds the question needs, or return the specific gap that limits the answer.

#### F.1:5.6 - Manual archive: a rule under an unfamiliar name

A workshop reader asks, “May a shared bench be used while an acceptance run is cooling?” The available fictional archive has three paper binders labelled *Setup*, *Drawings* and *Bookings*. Its card catalogue lists current equipment names. The reader has no searchable index or retrieval service.

The reader preserves the whole question, including the cooling interval, and bounds the search to those binders. The catalogue has no “cooling” entry. That is a limitation of this route. Browsing *Setup* produces a reference to an older equipment name and a drawing whose legend says “reserved interval”. The reader tries that term in the drawing register and obtains drawing D-14, edition 2, note 6. The note reserves the bench through the cooling interval; its exception allows sharing only before the run begins.

The result is that inspected note, its drawing and edition address, why the interval and exception matter, and the scope of the archive searched. It supplies a rule for the subject practitioner to use with the actual run conditions. It does not establish the present bench state or permission by itself. The reader can return this sufficient source without producing a SourceCutNote.

Change the question to “Which condition for sharing the bench changed between editions?” The reader obtains the available D-14 edition 1 note and compares it with edition 2 around the exception. Both passages become candidates. If the later comparison needs a justified two-edition basis, :4.2 selects their roles and returns a SourceCutNote. Change the question instead to “What word do these drawings use for the cooling interval?” The inspected wording can answer directly; further source selection adds nothing to that use.

The catalogue lists current equipment names. The reader searched for an interval. The drawing legend supplied a term the register could use. This construction works with paper and ordinary reading; it requires no index engineering or automated ranking.

#### F.1:5.7 - An uncertain method-library vocabulary

A project reader asks, “Two proposed pattern uses each fit our concern, but both need the same exclusive instrument. What helps us say which use should precede the other?” They can search the available full FPF publication but know no PatternID for that concern.

The first lookup, “suitable methods”, yields only general fit cues. The reader preserves the shared-instrument condition and tries variants such as “coordination”, “shared constraint” and “precedence”. A contents row points to E.11.PUR. The reader opens the complete pattern, including :4.3–:4.4 and :5.5, rather than treating the row as an applicable Method.

The returned material explains why exclusion alone establishes conflict without selecting A-before-B. In this example the only conflict is the shared instrument. An applicable schedule or priority rule can supply a direction. If it is unknown, that conflict alone leaves the order open. Check separately whether one use needs a result of the other or would remove a condition the other needs. Where order matters, check whether the proposed sequence preserves both uses (§§4.4 and 5.4 of E.11.PUR). The reader returns that passage and the missing-rule question. The later judgement uses E.11.PUR; a work schedule or performed work claim belongs to A.15. Finding the passage creates neither kind of judgement.

A title-only service that cannot search or return those body conditions would require another accessible route or return its limit. If the reader already has a current adequate coordination judgement, finding can stop there. The example's useful search terms are variants for this concern, not fixed names every corpus must use.

#### F.1:5.8 - A changed edition with a known source

An engineer already has the needed fictional WS-4 procedure, edition 2, clause 7. An edition-3 notice names a changed inspection exception. The question remains whether the same inspection condition applies. The engineer opens edition 3 at that clause and reads the exception with its surrounding applicability conditions.

If the relied condition is unchanged, the passage remains usable for its earlier contribution, with the updated edition address. If the exception changed, the engineer returns the changed passage and the earlier passage when the comparison needs it, then reopens the affected subject judgement or source-cut claim. A changed cover gives no reason to search unchanged chapters again.

Now change the question to whether a particular attachment can be accepted. The retrieved clause does not settle an unknown material or operating condition. The subject engineer receives the passage and that missing premise. A found rule and a justified source cut supply different contributions from engineering applicability.

#### F.1:5.9 - The original cannot be inspected

A review cites a 2025 original, but the reader can obtain only the review's excerpt and the original's catalogue record. The catalogue establishes a lead. The excerpt is inspectable at its own review address; the original's body and omitted conditions remain inaccessible.

Return those distinctions and identify the needed original or authorized access. Continue a use the excerpt can support; keep a dependent judgement open when its missing context can change the answer. Another search over the same catalogue cannot turn the original into inspected material. A later copy of the original reopens that gap; it does not require discarding other unchanged findings.


#### F.1:5.10 - A changed question with two needed contributions

A workshop reader asks, “Which training material will reduce mistakes at handover?” The available fictional archive contains a course catalogue, an incident note, the current equipment register R-4, a handover procedure H-2 and several equipment-identification guides. The immediate concern is a receiver being sent to the wrong pump or being unable to tell whether its preparation is complete.

The catalogue points to a note about equipment labels. Reading it reveals that an old label is used for two different pumps. This gives the reader a more useful local inquiry: what must the handover distinguish so its receiver can identify the equipment and its preparation state? B.5.PI:4.4 permits this revision while retaining the original concern. Searching for another synonym of “course” would keep the earlier hypothesis in control.

The equipment register explains how current identifiers distinguish the pumps. Further guides found through different terms give more identification examples, but leave the preparation-state question unanswered. A reference in the register gives a route to H-2. The next search opens its completion condition in section 5, with the definition of the reported state and interval. The new contribution is that condition, not merely a new document.

R-4:2 gives the equipment identification rule and H-2:5 the condition for reporting completed preparation. Follow a handover from what the receiver gets on shift. Can they use it to identify just one pump from a mark, location or available record? Check whether the state report covers that pump and interval. Apply H-2:5 to the evidence available to the receiver. If identification or evidence is missing, look for what the incoming shift can check directly and when. Distinguish evidence of incomplete preparation from an unresolved state. Repeating a shared label leaves that question open. A guide can connect a visible difference or a fixed location to the right pump. Unique labels or a usable register might already supply that distinction. Where staff must learn to use them, use R-4 and H-2 to decide what the materials should teach about identifying the pump and establishing its preparation state for the interval in question. Now recover the materials and evidence about errors with and without their use under comparable working conditions. Without that evidence keep the original question open. Use C.39 if the work itself still lacks a way to produce the required handover.

If the procedure is inaccessible, return the inspected identification passage and the missing preparation-condition source. More identification guides do not close that gap. If both passages were already known and sufficient, open them directly. No additional route or SourceCutNote is needed for that use.

