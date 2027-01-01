---
chunk_kind: "child"
pattern_id: "G.6"
pattern_title: "Evidence Graph and Provenance Ledger: Citable Evidence-Provenance Paths"
section_id: "G.6:4"
section_title: "Solution — cite independently governed objects and relations"
source_path: "FPF-Spec.md"
output_path: "by_section/G.6/G.6__005_solution-cite-independently-governed-objects-and-relations.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "G.6 — Evidence Graph and Provenance Ledger: Citable Evidence-Provenance Paths"
  - "G.6:4 — Solution — cite independently governed objects and relations"
line_start: 160176
line_end: 160343
dependencies:
  - "A.10"
  - "A.10.1"
  - "A.13"
  - "A.15.1"
  - "A.15.PROD"
  - "A.2.1"
  - "A.2.4"
  - "A.6.1"
  - "B.1.6"
  - "B.3"
  - "B.3.4"
  - "C.16"
  - "C.2.1"
  - "C.28"
  - "C.29"
  - "C.3.3"
  - "E.17"
  - "E.18"
  - "E.18.2"
  - "E.24.PUB"
  - "F.10"
  - "F.6"
  - "F.9"
  - "G.11"
  - "G.4"
  - "G.5"
  - "G.7"
  - "G.9"
keywords:
  - "EvidenceGraph"
  - "NotCarried"
  - "PathCitationRecord"
  - "PathId"
  - "PathSliceId"
  - "actual-use relation"
  - "direct governors"
  - "downstream work"
  - "exact direct relations"
  - "exact represented objects"
  - "local refresh"
  - "obtaining claims"
  - "provenance ledger"
  - "representation correspondence"
  - "source/currentness"
  - "unresolved gaps"
---

### G.6:4 - Solution — cite independently governed objects and relations

Create an `EvidenceGraph` only after the relied-on claim or bounded use and its supporting objects have been recovered. In this declarative, addressable representation, each node record cites one independently governed object. Each asserted edge record cites one independently established direct relation. `PathId`, `PathSliceId`, and the provenance ledger add citation and refresh locality, not world-side facts.

#### G.6:4.1 - Subject-pattern map

| Represented claim or object | Subject pattern before G.6 represents it |
| --- | --- |
| Reusable method, generic participants, parameters, effects, and conditions | `A.3.1` for the exact `U.Method`; `A.3.2` for its `U.MethodDescription` |
| Dated Work, contributions attributed to particular Systems, enactment, resources and participation | `A.15.1` for independent Work admission. Use `A.13` for each System credited at the scale of the performance claim. Use `F.6` and `A.2.1` when the path attributes a contribution under a stated assignment. Cite the direct participation or resource relation and `A.6.1` for operation-application bindings as applicable. |
| Production or inception of an entity or episteme | one exact local A.15.PROD claim when its entry condition is met, or a direct subject predicate under its own pattern |
| Measurement result and its measurement-specific basis | `C.16` |
| Acceptance-clause application or other runtime evaluation result | `G.4` or the exact formal, conformance, diagnostic, causal, comparison, selection, gate, or decision governor |
| Work-resource aggregation result | `B.1.6` |
| Durable episteme that states a local result | `C.2.1`; it remains distinct from the domain result |
| Outcome, later action, acceptance, gate passage, permission, or decision | its exact work and domain governor, including `C.11` or `A.21` when applicable |
| Source publication, carrier, copy, extraction, or publication occurrence | `E.17` for a source-backed face and source return; `E.24.PUB` for an obtaining publication occurrence; the direct rule for each copy, extraction or source relation |
| Representation correspondence | `C.29` for a mathematical representation. To check what a reformulation lets a reader recover, compare the two accounts under `A.6.3.RT.OE.LR` §4.4.1. |
| Correspondence, loss or transfer | `F.9` for source-local meanings, `C.3.3` for kinds, `G.7` for calibration. Check the inference under the rule for the receiving use. |
| Transformation-flow structure distinct from performed work | `E.18` and `E.18.2` |
| First evidence/status use, provenance and bounded reliance, currentness, or assurance | `A.2.4`, `A.10`, `B.3.4` or `B.3` respectively. Use `G.11` for refresh. |

If the subject pattern or relation cannot be recovered, record an unresolved gap in the path and leave the edge unasserted.

Do not add a local `U.EvidenceRole` or turn proof, measurement, benchmark, source, or status labels into system-role kinds. For any claim that a producer, verifier, laboratory, issuer, or maintainer participates, recover the exact direct relation, the participants it declares, and the place each actual participant fills. Other nearby facts—for example, a local system-role kind, assignment, Work occurrence, responsibility, authority, or permission—are separate and may be cited only when they independently obtain; none establishes participation. Do not infer that a passive laboratory or produced entity performs Work merely because the path cites it.

**Work recovery and compact citation.** Cite dated `U.Work` on its independent A.15.1 admission. Identify under A.13 the System or Systems credited at the scale of each performance claim carried by the path. A dated record can establish a shift’s inspection while the identity of the member who inspected a page remains unknown. If a required attribution is unresolved, record that gap and retain the independently established Work node and the uses it supports. If the occurrence itself lacks sufficient grounds, record the Work gap. Include an assignment occurrence and obtaining F.6 relation when the path attributes a contribution under that assignment. G.6 uses these subject results without re-admitting the Work or retesting the assignment’s identity, holder, classification and interval coverage. Co-listing an assignment and a Work occurrence supplies no ground for attributing one to the other.

#### G.6:4.2 - EvidenceGraph as a representation

An `EvidenceGraph` is a typed directed graph used for provenance citation and replay. It can show just the part needed for a claim, including everything on which that part relies (§4.3). Check how each relation is represented. If a judgement uses a measurement of a particular batch under a particular revision of a procedure, keep those participants together in the same assertion. Separate lists of batches and revisions can suggest combinations nobody used.

Minimal graph fields:

```text
EvidenceGraph:
  EvidenceGraphId
  ReliedOnClaimOrBoundedUseRef
  BoundedContext
  ReferencePlane
  RepresentedNodeRecords
  RepresentedRelationEdgeRecords
  TimeWindowOrPolicy
  SourceCurrentnessRefs
  BridgeOrLossRefs
  EditionOrPolicyRefs
  GraphPathAddressingRule
  C29RepresentationRefs
```

A node record is a projection:

```text
RepresentedNodeRecord:
  GraphNodeId
  RepresentedObjectRef
  ObjectKindAsGoverned
  SubjectPatternLocator
  ContextEditionOrTimeQualification?
  RepresentationRef
```

Node records use the object kinds and subject patterns in §4.1. Each cited Work occurrence uses its independently established A.15.1 reference. Include the A.13 references for the contributions credited on this path and F.6 references for any claimed performance under a particular assignment. Co-listing creates no relation among the cited objects.

An asserted edge is also a projection:

```text
RepresentedRelationEdgeRecord:
  GraphEdgeId
  DirectRelationRef
  DirectRelationKindRef
  ActualParticipantRefs
  SubjectPatternLocator
  ObtainingClaimRef
  ContextEditionOrTimeQualification?
  RepresentationRef
```

Before the edge enters a relied-on path, the exact direct relation must already be established under its governor. The edge must reference each participant in the position it fills in that relation; adjacency, direction, shared identifiers, timestamps, source order, or visual layout cannot supply them. `RepresentationRef` points outward to the applicable C.29 correspondence when that correspondence is current.

G.6 defines no fallback core edge vocabulary. Legacy or display labels such as `verifiedBy`, `validatedBy`, `measuredBy`, `producedByWork`, `derivedFrom`, `usesMethodDescription`, `citesSource` or `evidences` are navigation prompts. Recover the exact direct relation and its governor before asserting an edge as obtaining.

#### G.6:4.3 - PathId and PathSliceId

Bind the citation to the exact graph edition, represented relations and qualifications used. A `PathId` identifies one claim-local path inside an `EvidenceGraph`. A `PathSliceId` identifies the same path under a declared time window, reference plane, bounded context, edition, bridge, policy, or selected object/relation subset.

To choose the contents of a slice, work back from the inference its recipient must replay. At each step, [compare the claim supplied with the premise needed](https://fpf.tools/A.10.1:4.2). Compare the subjects, conditions and editions. Where they differ, follow the copy, translation or change in the work. Check on both sides the particular fact the inference needs. Give the correspondence or transformation and the grounds for using the earlier result here. For several sources, recover the rule that combined them. Set one contribution aside and try establishing the conclusion from the others. Check combinations of omissions too. You may be able to dispense with either source but still need at least one. Trace shared inputs back to the same observation or assumption. Check the conditions for using the contributions together at each point where their paths meet. For a claimed guarantee, could everything cited still hold while the conclusion fails? For a statistical claim, recover the assumptions and uncertainty needed for the stated inference. Supply the missing support or narrow the conclusion.

**What follows from a path?** Suppose two records point to the same conclusion. If both are required, withdrawing either defeats this argument. If either suffices, withdrawing one leaves another way to the conclusion. An unlabelled drawing can look identical in the two cases. Recover the connections from the calculation, instructions or reasoning that governed the work. For a historical question also establish which evidence the performer actually used.

**How to check many such dependencies.** Consider a finite calculation with no circular steps, where extra support cannot defeat an inference. First check that each step depends only on which of its premises are available. Can each premise serve all the places you intend to use it, with the same meaning and under compatible conditions? If two individually justified steps can require different values of the same unknown, fix one admissible combination throughout the calculation and repeat across the remaining possibilities. You can represent alternative and joint derivations as a Boolean circuit, as in [ProvSQL’s Boolean interpretation of query provenance](https://provsql.org/docs/user/semirings.html). Mark each premise available or unavailable for the argument under examination. Use AND where all inputs are needed and OR where any one suffices. For other such rules with finitely many premises, list all sufficient combinations or just the minimal ones. For a short list of premises, try subsets in order of increasing size, starting with the empty set. Apply the inference rule to each. Once a subset suffices, skip all its supersets if you need only the minimal combinations. Each sufficient combination includes a minimal one, and adding premises to a sufficient combination keeps it sufficient. Require all members of a minimal set together (AND) and accept any such set (OR). Work forward from the premises. Each step then tells you whether the cited derivation is available, within the alternatives represented. Reuse the same mark at every occurrence of a shared premise. If support is uncertain, compare the combinations consistent with the evidence. Failure to derive the claim this way does not by itself refute it. If new material can overturn a conclusion, apply the rule for that evidence as well (§4.5).

Use this compact record:

```text
PathCitationRecord:
  ReliedOnClaimOrBoundedUseRef
  EvidenceGraphRef
  PathId
  PathSliceId?   // when citing a slice or when required by the receiving use
  BoundedContext
  ReferencePlane
  RepresentedObjectRefs
  RepresentedDirectRelationRefs
  SubjectPatternLocators
  SourcePublicationAndCarrierRefs
  C29RepresentationRefs
  TimeWindowOrFreshnessPolicy
  SourceCurrentnessRefs
  BridgeOrLossRefs
  EditionOrPolicyRefs
  DownstreamWorkRef?
  ExactDownstreamUseRelationRef?
  A10RelianceDispositionRef?
  NotCarried
  UnresolvedRelationGaps
  ReopenTrigger
```

`NotCarried` names the stronger claim or use at issue that the path does not establish. Recover the exact premise, reference, operation-argument, decision-use, or other direct relation for actual downstream use. If the use asserts dated `U.Work`, cite its independently admitted A.15.1 Work ref and A.13-qualified performer refs. Add attribution refs only when the use expressly relies on the claim that the Work was performed under a stated assignment. Path availability or citation alone does not establish that use.

#### G.6:4.4 - Provenance ledger

A `ProvenanceLedger` indexes `PathCitationRecord` entries for citation and replay. Its object and relation indexes let a user find paths that cite the same basis.

```text
ProvenanceLedger:
  LedgerId
  EvidenceGraphRef
  PathCitationRecords
  RepresentedObjectIndex
  RepresentedDirectRelationIndex
  SourceOrderPolicy
  CurrentnessPolicy
  PrivacyOrDisclosureBoundary
  RefreshScopeRule
```

Use a ledger when even one recipient needs to find these paths again by object or relation. A direct citation may suffice for a known path.

#### G.6:4.5 - Refresh and source return

When a cited object, direct relation, governor, source, bridge, representation correspondence, edition, policy, time window, currentness result or reliance boundary changes, start at its node or relation-edge projection if known. If the index omits it or the change affects what entered the record, use A.10.1 §4.4 to check other uses and the selection that led to the retained evidence. Identify the exact changed claim or condition and the receiving use it may alter. Use the represented-object and direct-relation indexes to locate other `PathId` or `PathSliceId` values that consume the same basis. Treat the first slice as a starting point. Check for other uses of the changed basis before concluding how far the change reaches.

For each candidate path, recover the actual premise, evidence-use, operation-argument or other direct use under its governor. Follow that dependence while a receiving claim, its grounds, an action or a required check can change. A shared calibration, causal assumption or source conclusion can affect several otherwise separate paths; include each affected use. Common storage, a citation or graph reachability alone establishes no such dependence. When a changed source requires discovery beyond an adequate existing index, use A.10.1 for its bounded search, direct-use test and coverage limits. An unsearched or unresolved branch is a limit on the conclusion, not an unaffected branch.

Retain independent results and their qualified paths. For an affected branch, return to the subject pattern to determine whether the available basis supports the same result, a narrower use, a changed result or a scoped gap. If a represented relation no longer obtains or its required support is unavailable, remove it from the relied-on path or mark that gap; keep earlier citations resolvable to their original basis. G.11 uses the resulting dependency scope to decide which refresh actions, if any, are needed. Updating a projection does not establish a replacement relation or perform that Work.

#### G.6:4.6 - Declarative representation discipline

`EvidenceGraph`, `PathId`, `PathSliceId` and `ProvenanceLedger` identify the governed accounts a reader can inspect. When a needed account is missing, return to its subject pattern.

| Current phrase or artifact | Required recovery before G.6 representation |
| --- | --- |
| method, protocol, algorithm, clause, or policy | exact reusable declaration; when the path cites dated Work, recover it separately under §4.1; when it cites actual operation bindings, recover them under A.6.1 |
| work trace, run, test, audit, measurement, or evaluation | independently admitted dated Work ref and A.13 refs for the contributions the path attributes at the indicated scale (§4.1). Enacted Method, resources, exact direct participation facts, and A.6.1 binding facts remain separate; expose an assignment occurrence and obtaining F.6 relation only when the path expressly relies on the claim that the Work was performed under a stated assignment |
| produced carrier, model, report, or episteme | exact produced entity and either its subject-specific direct production relation, when the subject pattern declares one, or the one local A.15.PROD production-work or inception claim that the current use needs |
| reading, score, verdict, estimate, aggregate, diagnosis, or outcome | exact domain result and direct governor; distinct C.2.1 episteme when durably stated |
| publication, view, export, or graph rendering | exact source relation, E.17 source-backed face, E.24.PUB publication occurrence, and C.29 representation correspondence when each is current |
| evidence, provenance, currentness, reliance, or assurance | A.2.4 for evidence use, A.10 for provenance and reliance, B.3.4 for currentness, G.11 for refresh and B.3 for assurance |
| later acceptance, gate, release, or decision | its local result and exact later-use relation under their direct rules; dated Work admitted under §4.1 when that occurrence is asserted |

#### G.6:4.7 - Extension wiring without core drift

Selector, benchmark, assurance, refresh or telemetry patterns may require additional pins in `PathCitationRecord` and cite `PathId` or `PathSliceId`. Each added record names its represented object or direct relation and governor.

`G.5` may cite a path for selector explanation, `G.9` for benchmark replication, `G.11` for local refresh, and B.3 for an assurance input. Their selection, benchmark, currentness, and assurance results remain their own.

