---
chunk_kind: "child"
pattern_id: "F.5"
pattern_title: "Name U-kinds, Local System-Role Kinds and SystemRoleKindDescriptions"
section_id: "F.5:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/F.5/F.5__007_archetypal-grounding.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "F.5 — Name U-kinds, Local System-Role Kinds and SystemRoleKindDescriptions"
  - "F.5:5 — Archetypal Grounding"
line_start: 148202
line_end: 148235
dependencies:
  - "A.10"
  - "A.15"
  - "A.2"
  - "A.2.1"
  - "A.2.2"
  - "A.2.5"
  - "A.2.7"
  - "A.6.5"
  - "A.6.RSIR"
  - "B.3"
  - "C.16"
  - "C.2.1"
  - "C.3"
  - "C.3.3"
  - "E.10"
  - "E.10.ARCH"
  - "E.10.ROLE"
  - "E.24.UK"
  - "F.10"
  - "F.13"
  - "F.14"
  - "F.15"
  - "F.17"
  - "F.18"
  - "F.4"
  - "F.7"
  - "F.8"
  - "F.9"
  - "G.6"
keywords:
  - "Plain and Tech designations"
  - "SystemRoleKindDescription label"
  - "U-kind name"
  - "local meaning"
  - "naming after ontology recovery"
  - "system-role-kind name"
---

### F.5:5 - Archetypal Grounding

#### F.5:5.1 - Public or Cross-Local Kind Name

What could readers safely call a “reading” across several practices? First identify what each proposed name would designate and which of its properties the next user relies on. Compare SOSA `Observation`, metrology *measurement result*, ML practice *metric reading* and an exported dashboard value before adopting a Concept-Set entry. To choose a common name the editor still needs an established common subject and the conditions under which it can be used.

Keep the objects with the rules that establish them. Pump 14 was measured before the reading was recorded, but this naming example does not identify a dated Work occurrence. If a use needs that occurrence, recover its exact actual performer through A.13 and admit it independently under A.15.1. Attribute it under F.6 only when that use also consumes precise assignment-bound attribution.

C.16 constitutes the measurement result: a value attributed to the measurand together with the Characteristic, Scale, applicable unit, uncertainty, method, model, calibration basis, time stance, and measurement Work needed to interpret it. The dated locator `Pump14PressureReading_2026-07-14T10-42Z` points to one C.2.1 episteme that states that result; F.5 does not repeat either pattern's schema.

The result and its episteme are distinct from raw output, indication, Pump 14's actual state, a later diagnosis, a criterion verdict, evidence, or a dashboard display. `Pump14CalibrationTrace_2026-07-14` is a provenance record. G.6 and A.10 make its calibration and source path recoverable by representing independently established direct relations. A dashboard publication may cite the reading, and the Concept-Set row may cite the reading and trace; neither is the result, its episteme, provenance, or a generic relation that establishes them.

To name a value attributed to the pump, keep the Characteristic, Scale, applicable unit, uncertainty and time available for comparison. Try ‘Compare the reading with the limit.’ Reformat the display without changing the result. Then change the uncertainty while keeping the displayed number fixed. If the comparison needs the uncertainty, a name that sends the reader to the displayed number alone will not do. Distinguish the result from the act of measuring it. Choose a head such as `Reading` or `Result` for the shared subject only where the governing rule warrants it. A broader public U-kind needs its own accepted E.24.UK result.

#### F.5:5.2 - Local System-Role Kind and Its Description

Under `Plant-A-Maintenance-Scheme`, `PumpInspectorSystemRole` designates one exact local kind; it is not that kind. `PumpInspectorSystemRoleKindDescription-v3` is a separate C.2.1 episteme whose EntityOfConcern is the kind. Its ClaimGraph states which systems are candidates, the reading-and-judgment condition that distinguishes members, useful member and non-member probes, the continuity rule, current `KindSignature`, and effective scheme. Plant-A maintenance provenance locates that definition; it does not identify the kind. Introduce the name as “**Pump inspector (system role)** \[`PumpInspectorSystemRole`] — a system that obtains the required readings for the pump and uses them to return the plant’s pre-maintenance judgement in that inspection (F.4 §7.1).”

The foreman also asks which appointment the July work list means by “Robot-7 as pump inspector”. The two names above already answer the naming question. Use the appointment rule to match the holder, kind and any further participant it uses to distinguish appointments, such as a commission. Check the interval covering the listed inspection, allowing for interruptions (A.2.1). If the entry still fails to identify one appointment, leave that reference open. Naming the kind and its description requires no dated inspection or provenance record.

The kind label helps readers recover the kind; the description episteme describes it. Neither says Robot-7 satisfies the kind, has an assignment, performed the inspection, produced the finding, or supplied its provenance. A NameCard, row, pattern section or citation can identify a separately established object or relation. Its mention, or the suffix on its name, does not establish that the relation holds or that the Work occurred.

#### F.5:5.3 - Evidence Use Is Not a System-Role Name

Suppose a report says `ModelFitEvidenceRole`. What needs a name here: the result, the claim it bears on, the evidence use linking them, or the history of that result? Follow the report from the result it cites to the conclusion the reader must assess. The result, target claim and provenance record can each have a name. To name the use of the result as evidence we still need the relation between that result and that claim. For its source and provenance see G.6 and A.10.

Keep any operation-result binding, result-episteme inception claim, evidence use, provenance, and current assurance claim separate, and apply the rule that defines or tests each relation.

A durable name, if needed, names one recovered evidence-use relation, status value, Work occurrence, result episteme, or provenance value. `ModelFitEvidenceRole`, a NameCard, row, or citation creates none of them and supplies no generic evidence-result relation. It is neither a local system-role kind nor a `SystemRoleKindDescription` label.

#### F.5:5.4 - Relation Position Is Not a System-Role Name

In a relation signature, “provider role” may mean the provider argument position. Use E.10.ROLE and A.6.RSIR to recover the participant meaning; use A.6.5 to declare `ProviderSlot`, its `ValueKind`, and its reference mode. A provider system's classification under a local `ProviderSystemRole` kind is a separate C.3 claim. When assignment identity is irrelevant to naming that relation position, say only that any provider assignment remains independently governed by A.2.1; do not invent an occurrence. When it is relevant, recover the assignment occurrence and its declared species rather than asserting that the provider simply “has an assignment”.

