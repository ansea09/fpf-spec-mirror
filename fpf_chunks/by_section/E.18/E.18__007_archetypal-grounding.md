---
chunk_kind: "child"
pattern_id: "E.18"
pattern_title: "Transformation Flow Structure"
section_id: "E.18:6"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/E.18/E.18__007_archetypal-grounding.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "E.18 — Transformation Flow Structure"
  - "E.18:6 — Archetypal Grounding"
line_start: 139765
line_end: 139854
dependencies:
  - "A.15.1"
  - "A.15.PROD"
  - "A.2.6"
  - "A.20"
  - "A.21"
  - "A.3.4"
  - "A.6.RCD"
  - "A.7"
  - "C.29"
  - "C.30.TFS-REL"
  - "E.10"
  - "E.17"
  - "E.18.1"
  - "E.18.2"
  - "E.18.NET"
  - "E.8"
  - "F.17"
  - "F.9"
  - "G.11"
  - "G.5"
  - "G.9"
keywords:
---

### E.18:6 - Archetypal Grounding

**Worked case: one measured result, two checks and their joint decision.** A practitioner is considering a welding job. Its separately identified WorkScope admits humidity below 60%, current from 35 to 45 A, ER70S-6 wire, and an FW-2.1 controller. The job has the stated wire/controller and humidity 55%; current must be obtained from the measurement. Qualification is checked separately. This is a constructed case.

The sensor-read declaration identifies an application by its actual acquisition cycle on sensor S7. Each calculation declaration identifies an application by the controller invocation from accepted arguments to return. The A.6.1 binding rules apply within those extents. Equal argument values in another invocation do not make it the same application.

The argument sourceResult has a **declaration-local range of result-binding occurrences**: a member must be an actual binding under the sensor-read result declaration, resolve to its independently identified application on S7 in the applicable sample window, and bind a value in that declaration's raw-count range. The range is the ValueKind. Below, rM17 is one argument value.

A/B result arguments used by the join have their own local range: actual result bindings under the respective check declarations, with the declared current-assessment and recognition-result meanings. No universal result-binding kind or common input/output range is introduced.

| Application | Actual arguments and operation | Return |
| --- | --- | --- |
| M17 | Acquire sensor S7's raw indication in its independently identified sample cycle 17 | 40 counts, through result binding rM17 |
| A17 | Bind sourceResult to rM17, calibration to C3 and criterion to RA. Read rM17's returned count, apply C3, then test corrected current in [35,45] A | (40 A, true), through rA17 |
| B17 | Bind sourceResult to the same rM17, calibration to C3 and criterion to RB. Apply C3, then test corrected current <= 43 A | (40 A, true), through rB17 |
| J17 | Bind leftResult to rA17, rightResult to rB17 and joinRule to JP1. Require both recognition results true and one applicable calibration edition for both | true, through rJ17 |

C3's independently established calibration rule supplies 1 A/count for S7 and this window. Its applicability and calibration facts are part of the case, not consequences of citing C3.

The numeric current channel contains numeric quantities. A declaration may return a recognition judgement unknown when an identified, admissible input lacks a deciding value; that does not insert unknown into the numeric range. An unresolved argument, a notRun application and an evaluation error remain different cases.

bA-source(A17,rM17) and bB-source(B17,rM17) obtain because the result-binding occurrence participates under the declared argument meaning. A stored “40” or an unused reference fails that test. bA-cal(A17,C3) and bB-cal(B17,C3) separately establish both calibration uses. The claim that A17 used M17's result follows from those actual bindings and the operation semantics; it does not require another transfer occurrence.

J17's declaration-local ApplicationPredicate has the complete participants <controller, leftResult, rightResult, joinRule, returnedValue>. It obtains when one completed invocation consumes those two result bindings, applies JP1 and returns that value. Its occurrence identity follows the invocation and its call/return extent. j17 denotes that same application occurrence; rJ17 is its distinct result binding. Two incoming lines in a drawing do not replace the five participants.

OperationalGate G17 separately applies GP1 to J17's check result and the independently identified qualification result Q17. GP1 maps true and qualification pass to pass; it maps false or qualification failure to block. Its explicit rule also maps a required unknown, error, missing or notRun result to block while retaining that source outcome and the condition for reconsideration. Here the check and qualification pass. The resulting GateDecisionResult does not establish later Work or an actual change to a weld; those use A.15.1 and A.3.4.

**Select and use the organization.** S17's constituents are the named applications, sensor/controller, calibration and rule values, their actual arguments and returns, the result bindings used as arguments, and the gate/check-result participants. R contains the four operations' declared actual argument/result bindings, j17 and the independently established GP1 check-consumption relations. Selecting every mandatory binding of those declarations fixes the participant closure; Q17's internal performance need not be selected.

C requires exact source-result identity, complete arity, both calibration-dependent branches, their joint basis and separation of check results from gate decision. F asks which results of episode 17 support current launch reliance and which uses must reopen when that basis changes; it stops a stronger continuation at unresolved participants, relations or incomplete join input.

beta(pA)=A17 and beta(pJ)=J17. rho(qA-source)=bA-source and rho(qA-result)=rA17. rA17 is also an argument of J17, so its participant node and result-binding relation node are identified as specified in 5.1. The complete source-use walk is pM17 → qM-result=p-rM17 → qA-source → pA17 → qA-result=p-rA17 → qJ=pJ. Each step follows the corresponding application, sourceResult or leftResult incidence. At qJ retain rB17, JP1, the controller and returnedValue as well. The path shows actual source use; it imposes no order between A17 and B17. Concurrent execution also requires compatible timing and available resources.

For a concrete cut at J, choose the entry boundary `{p-rA17, p-rB17, p-JP1, p-controller}` and exit boundary `{qJ=pJ}`. The path family contains exactly the four one-incidence paths from those entries to qJ under j17's argument/application meanings. The cut kJ consists of its leftResult, rightResult, joinRule and controller incidences. It intersects each named path. Preserve the full qJ, including its returnedValue incidence, even though that incidence is not in this cut. A cut valuation may return the role-indexed tuple <left:rA17, right:rB17, rule:JP1, controller:the identified controller>; it is not a count of independent measurements.

nu0 reports the historical returns on their connection positions and has a separate channel for present reliance suitability. It retains that A and B used the same sample and calibration. sigma3 uses L with current 40 A, one ReferencePlane P with declared raw-count and corrected-current channels, historicalCalibration:C3 and currentCalibration:C3 in Evec, and the design tag consumed by this work-entry use. A/B perform their declared calibration arithmetic; a raw connection carries rM17 under the unchanged channel declaration. PublicationScope constrains use of L and supplies none of these bindings.

ConstrainTo at qA-result applies the named current-region rule. CalibrateTo cites C3 for the identified measurement claim. CiteEvidence retains the measurement evidence and the claim it supports. AttributeTo cites the actual result/argument chain supporting the provenance claim. The four annotations preserve sigma3 and the historical occurrences; an ordinary sentence can carry them when no durable replay record is needed.

**Change the shared basis and complete the join.** Suppose independently grounded C4 applies to the same raw sample and window with 1.1 A/count, and the currentness rule now requires C4 for continued use. First nu1 can reassess reliance on the unchanged S17: its historical return is still (40 A,true), while both dependent uses and their joint result require reconsideration. Preserve historicalCalibration:C3; change currentCalibration to C4 with its from/to account and, here, a GateCrossing under the stipulated calibration-change profile. Establish a changed L when the corrected current is obtained. These use changes do not rewrite bA-cal or bB-cal.

The actual dependence closure contains A, B, J, the consuming gate use and dependent publication faces. It excludes new acquisition of the unchanged raw sample and rerunning independently supported Q17.

If recalculation is chosen, new A18/B18 use rM17 and C4. Their returns are (44 A,true) and (44 A,false). J18 consumes those result bindings and returns false; the new GP1 application returns block. Selecting the new occurrences yields another S18 under A.22, not a rewritten episode 17.

Mixed rA18/rB17 with known different calibration editions yields false under JP1 even if both individual recognition values are true. With admissible identified arguments but an unavailable deciding value, JP1 returns unknown; with an unresolved required argument, the application is not yet established. GP1 retains that distinction while blocking continuation. The mismatch alone settles failure of the same-edition test. Neither this inference nor a mixed-edition run supplies a joint application to two refreshed inputs. When such an application is due, follow both branches (§5.13).

A useful short note is enough for immediate coordination:

> C4 now governs current reliance on sample M17. Reconsider both current checks and their JP1/GP1 decision; retain the raw sample and independent qualification. The corrected current is 44 A: the work region admits it, but the 43 A limit does not. Retain the old episode's results and if recalculation is performed, cite its new application and result bindings.

For replay, retain the exact source/result bindings, C3/C4, rules, application extents, both refreshed results, joint decision and affected faces. The note and record report the grounds; they do not create the occurrences.

A second acquisition M18 may return the same 40 counts with another rM18; equality does not change which result A17 used. In a continuing stream application, two equal-value episodes are distinct only when its declaration and facts establish separate maximal binding extents; two log rows during one continuous binding do not.

A new uncertainty or suitability valuation may preserve S; substituting a selected occurrence reopens it. Corrected 42 A remains inside the original WorkScope, while 46 A falls outside it without changing that scope's extension. A publication scope containing two admissible slices still selects no unique L or P/Evec/D. These variations apply the same identity, valuation and dependency rules.


*One first-principles P2W specialization.* One possible path through a selected transformation-flow structure uses [Principles-to-Work](https://fpf.tools/C.39.PTW:4) within P2W. On that path the `U.Signature(profile=FormalSubstrate)` declaration, principle frame, mechanism, normalization, selection, planning, pre-run work-entry claim, later Work occurrence when one exists, and current evaluation or currentness relations occupy identified positions. `E.18.1` separately carries the accepted problem-side claim through whichever of those relations becomes current.

*Cooling-loop first use.* Did the loop stabilize under the emergency load, or is the reviewer asking how the team plans to test it? For the planned test, follow the WorkPlan to the specified load, measurements and setting changes. For the outcome of an actual run, find which load the loop experienced, how stabilization was defined and which observations establish whether it occurred. If the question is what brought about stabilization, trace the control-law mechanism through the commands actually applied and the response. Establish the work-to-change relation under its direct predicate or the local claim route stated in the Intent. A response also compatible with a fall in load leaves the cause open. Use the relations supported for the question to select the structure under §5.1. Locate the needed path or slice. Stop at that first useful selection when no crossing, launch, publication, comparison, cycle, refresh or assurance claim is current. An emergency-load model valuation can reuse S only while its selected constituents and obtaining relations remain unchanged.

*Supply chain.* To decide whether a delivered lot can enter stock, follow that lot from receipt to its applicable incoming-inspection condition. Identify what arrived, what was checked and which result the receiving decision uses. Receipt is dated `U.Work`; the receipt record can help identify the lot. An inspection made after delivery can inform a later supplier choice if its findings apply to the supplies then being compared. To explain the choice for the order already placed, check what the buyer could know at the time and which grounds they actually used. Compare the order with the offers, correspondence or reasons recorded then. If revised quality data change a comparison or plan, follow their actual uses and update the affected publication faces.

Suppose the receipt profile requires a gate for transfer to internal QC. When an incoming lot moves from the supplier-receipt position to the internal-QC position and its locality binding changes, record the crossing with `CrossingRef`, the A.2.6 locality fact, the rule that permits the change, and the A.21 gate. If the two labels also use different local senses, identify their F.17 cells and test the F.9 Bridge, the C.2.1 bounded-use claim, and current reliance separately.

A penalty appears only when a current policy is cited through `PolicyIdRef`, the policy applies, its rule supports the penalty, and any separately needed authority relation and participants are established. Comparators remain pinned to the named `CG-Spec` value and edition.

*Neural-net functional structure.* Loci: `U.Signature(profile=FormalSubstrate)` declaration (typed tensor-operation declaration) -> mechanism (combinator algebra) -> UNM (dataset normalization; **TransportRegistry^Phi**) -> selection (architecture and hyperparameter set; Pareto set over accuracy@ratio and FLOPs@ratio) <-> planning (compute budget horizon) -> Work (training-run occurrences admitted under `U.Work`; any Delta is stated in a separate record) -> refresh (parity inserts; covering the actual dependency closure in 5.13). Faces pin **DescriptorMapRef.edition** and **DistanceDefRef.edition** when QD telemetry values are shown; illumination remains **report-only telemetry** by default. Changing the normalization of test data reopens the dependent scores and Pareto comparison. Retraining need not follow if training was independent of those data and scores.

*Developed product, then application - network case.* Development, later application, and further use keep separately identified TFS values when they have their own identified objects, Work occurrences, local position bindings, `DesignRunTag` boundaries, and change boundaries. A tool may be made, then used to make a chair, then the chair may be used while a person writes a text. Apply `E.18.NET` to select those TFS members and cite each exact production, use, participation, or other cross-member relation with its defining predicate and occurrence rule. The cross-member claim uses that direct occurrence, not an internal connection position from one member. If its required predicate or occurrence rule is absent, return `missing-governor`.

*FPF pattern development and use - network case.* Pattern development, application to an `EntityOfConcern`, and use-found evaluation keep separately identified TFS values when each has its own identified object, Work, positions, and local state. Apply `E.18.NET` and cite the exact use, evaluation, evidence-return, or repair-trigger relation that connects their positions, together with the pattern or declaration that defines its predicate and occurrence identity; if no such rule is available, return `missing-governor`.

E.18 defines each member's internal structure; its 5.13 refresh rule covers every dependent use through the needed PathSlices. A reader-facing *role* label remains ordinary wording until E.10.ROLE recovers its meaning; neither that label nor a feedback arrow makes the members one TFS or supplies the cross-member relation.

**Cross-pattern boundary slice (QD archive).** A QD selector returns an archive. Under `E.18`, the selector occurrence and returned archive may occupy positions on one `PathSlice`; the archive is returned by the selector relation, not by the slice, and remains a set or archive rather than a hidden scalar. Under `A.20`, an archive insertion or update step may have exact constraint-validity results and a complete required-set summary; no acceptance is inferred. Under `A.21`, a comparability gate or `LaunchGate` uses the profile to account for the declared checks, including missing results, and gives a decision and consequences only as far as warranted. Under `E.20`, a newly introduced selector-mechanism definition remains the meaning locus. These are four identified loci, not one prescribed work order.

**What entered this batch (§5.1)?** The plant’s blend-preparation method includes a mass-dosing submethod for adding syrup to the mixing vessel. That is a relation between two methods and can be specified before a batch is run. In the creation flow, the record for Tuesday’s batch identifies the dosing unit that applied the submethod and delivered the measured syrup into the vessel. The mixer combined it with the other ingredient. The filler then used the resulting blend to fill bottles. The constituent relation tells the designer where to look for dosing instructions. Read the target mass and stop rule in the recipe and dosing procedure. Delivery, mixing and filling explain what the participating systems actually did to the material and where the result went. The dosing unit can remain the same unit and retain its dosing capability after the transfer. To rely on it for a later lot, establish its condition, available time and supply for that lot.

In a filling plant, metering, blending and filling can be grouped by what they contribute to the batch. To establish that one group supplied the next, trace which material or result passed between them. Two dosing pumps can supply the same blend without either waiting for the other. Where liquid recirculates, trace the return in the operating mode of interest. For the batch under investigation, follow the material through the connections actually used.

The same plant can transform representations. A flowmeter produces pulse readings, a counter converts them to a volume, and a display presents that volume. If this value is used to dose by mass, check the volume calibration and the conversion to mass at the syrup density applicable to this batch. If the unit weighs the syrup directly, establish how the volume display relates to its control, if at all. To investigate an early valve closure, find which value the controller actually used, which rule selected the close command and whether the valve responded (C.43:4.1.1). Changing a display caption can correct the operator’s reading. If a process controller interprets a function-block diagram, the conversion factor in the loaded revision can change when the valve closes and how much syrup enters the vessel. To attribute a change to that setting, compare command selection at the two settings for the same input, holding other relevant conditions fixed. Link the actual command to the running revision and the batch observations. To attribute a difference in amount, follow both settings through valve response and feedback under comparable external conditions. A separate cutoff could end both deliveries at the same point. E.18.2 describes a selected flow mathematically when that is the result needed.

**Which change requires approval (§5.1)?** An analytical use can change its unit binding from metres to centimetres using the applicable conversion and the actual source values. Retain those from/to values and the conversion basis. A gate is needed only if a current profile governs that change. A regulated calibration change before launch retains its applicable gate, required checks and any separate authorization. An unavailable case value remains missing information. If no governing rule states the conversion, return missing-governor.

**Positions in a search (§5.2a).** For evolutionary-engineering work, the same selected structure may contain loci for variant generation, retention, archive or front treatment, comparison, selected-set result declaration, actual publication, architecture-candidate movement, planning, performed work, effect measurement, residual triage, and refresh.

**One structure or two (§5.2b)?** Grinding, dosing, and wetting may be shown as a coffee-preparation subflow while their positions, internal relation occurrences, entry, and exit all remain in one coffee-brewing TFS. If heating instead has its own TFS identity and boundary and an identified relation connects it to preparation, use `E.18.NET` for that connection. The network members are heating and brewing. Locate preparation within brewing by `SubflowRef`.

