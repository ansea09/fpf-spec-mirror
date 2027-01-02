---
chunk_kind: "child"
pattern_id: "F.15"
pattern_title: "Static and Regression Conformance Harness for Naming and Semantic Unification"
section_id: "F.15:7"
section_title: "Finite scope and conformance record"
source_path: "FPF-Spec.md"
output_path: "by_section/F.15/F.15__009_finite-scope-and-conformance-record.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "F.15 — Static and Regression Conformance Harness for Naming and Semantic Unification"
  - "F.15:7 — Finite scope and conformance record"
line_start: 154256
line_end: 154306
dependencies:
  - "A.1.1"
  - "A.10"
  - "A.13"
  - "A.15.1"
  - "A.2"
  - "A.2.1"
  - "A.2.5"
  - "A.2.6"
  - "A.2.7"
  - "A.22"
  - "A.6.1"
  - "A.6.5"
  - "B.3"
  - "B.3.4"
  - "C.2.1"
  - "E.10.D2"
  - "E.17"
  - "E.24.PUB"
  - "F.10"
  - "F.13"
  - "F.14"
  - "F.17"
  - "F.18"
  - "F.19"
  - "F.4"
  - "F.6"
  - "F.8"
  - "F.9"
  - "G.11"
keywords:
  - "Bridge"
  - "NameCard"
  - "RSCR"
  - "SCR"
  - "SchemeSenseCell"
  - "UnifiedTermRow"
  - "exact versions"
  - "finite naming slice"
  - "regression"
  - "result reuse"
  - "static conformance"
---

### F.15:7 - Finite scope and conformance record

A check of supplied entries may finish with their individual results. For a claim that they can be used together, start with what someone would do with the combined result. Could all the proposed local checks pass while that action was still unwarranted? Vary the connections the current selection leaves open, including a shared condition or a difference lost in translation. Include the relation or a direct result that resolves the consequential difference. Stop extending the slice when the remaining variation cannot change the commissioned conclusion or the grounds the reader needs. Declare the resulting finite scope before applying its rules.

```text
FiniteHarnessScope:
  ScopeDesignator:
  ReceivingUse:
  EffectiveReferenceSchemeValues[]:
  ExactCurrentObjectOrOccurrenceRefs[]:
  ExactDescriptionOrRecordRefs[]:
  ExactVersionRefs[]:
  PriorLaterPairs[]?:
  SelectedStructureRefs[]?:
  SelectedStructureDescriptionRefs[]?:
  TriggeredRuleRefs[]:
  ExcludedClaimsAndNearestNonUses[]?: # state required scope limits and apply F.19 to any extra warning

```

`SelectedStructureRefs` is empty unless an independently selected A.1.1/A.22 structure changes interpretation for the receiving use. A Structure description never replaces the Structure, its obtaining membership relations, or another scope member.

Use an optional record only to package already identified neighbors:

```text
UnificationConformanceRecord:
  EntityOfConcern: exact checked slice/version selected by FiniteHarnessScope
  EffectiveReferenceScheme: scheme interpreting this record's ClaimGraph
  ClaimGraph: exact claims designated by the fields below
  FiniteHarnessScopeRef:
  CheckApplicationRefs[]?:
  AssessmentWorkRefs[]?:
  ResultClaimRefs[]:
  WitnessRefs[]?:
  EvidenceProvenancePathRefs[]?:
  BridgeOccurrenceRefs[]?:
  BridgeDescriptionOrCardRefs[]?:
  PublicationOccurrenceRefs[]?:
  PublicationFormRefs[]?:
  PresentationCarrierRefs[]?:
  CurrentnessRelationRefs[]?:
  NonAdmittedUses[]?: # include required negative findings and apply F.19 to any extra warning
  ReopenTrigger:
```

The checked scope, rule declaration, ordinary checking action or admitted dated assessment Work, exact application, result claim, witness, A.10 evidence-provenance path, conformance-record episteme, E.24.PUB occurrence, publication form, carrier, and B.3.4 judgement about continued use remain distinct.

A result ref is included only after its C.2.1 claim exists.

The optional record may cite an already admitted Work ref; it does not restate the Work's performer, Method, assignment, time, or containing System. Publication and currentness refs are neighbouring claims, not record identity shortcuts.

