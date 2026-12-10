---
chunk_kind: "child"
pattern_id: "E.18.1"
pattern_title: "P2W Problem-to-Work Carry-Through"
section_id: "E.18.1:7"
section_title: "Conformance Checklist"
source_path: "FPF-Spec.md"
output_path: "by_section/E.18.1/E.18.1__008_conformance-checklist.md"
commit_sha: "a1ed050288356d765c1c80dc576692cf127b65a8"
heading_path:
  - "E.18.1 — P2W Problem-to-Work Carry-Through"
  - "E.18.1:7 — Conformance Checklist"
line_start: 119774
line_end: 119800
dependencies:
  - "A.15"
  - "A.15.PROD"
  - "A.19.CPM"
  - "A.19.SelectorMechanism"
  - "A.20"
  - "A.21"
  - "A.3.1"
  - "A.3.2"
  - "A.3.4"
  - "A.6.0"
  - "A.6.1"
  - "A.6.P"
  - "A.6.P.WMR"
  - "A.6.RCD"
  - "A.6.REL"
  - "C.16"
  - "C.18"
  - "C.19"
  - "C.22.2"
  - "C.29"
  - "E.11.PUA"
  - "E.11.PUR"
  - "E.18"
  - "E.18.3"
  - "F.17"
  - "F.18"
  - "F.8"
  - "F.9"
  - "G.11"
  - "G.2"
  - "G.5"
  - "G.9"
  - "U.Mechanism"
  - "U.Method"
  - "U.MethodDescription"
  - "U.Signature"
keywords:
---

### E.18.1:7 - Conformance Checklist

- `CC-E18.1-1` The P2W use starts from an accepted `ProblemCard@Context` or stops before P2W begins.
- `CC-E18.1-1a` The accepted ProblemCard as the note's EntityOfConcern, the note's ClaimGraph and effective ReferenceScheme, any separately identified `U.Viewpoint` or `BoundedModelUseStructure` designated by that ClaimGraph, each cited pattern's subject EntityOfConcern, and every supporting compact note, diagram, plan, trace, or publication remain distinct. Note completeness does not prove a P2W relation occurrence, subject change, performed work, evidence, acceptance, or result.
- `CC-E18.1-1b` Every materialized carry-through episteme identifies one accepted ProblemCard as EntityOfConcern, carries one ClaimContent for the receiving use, names its effective ReferenceScheme, and designates a separately identified `U.Viewpoint` episteme or `BoundedModelUseStructure` only when the claim uses that object and its organization changes how the receiving claim is interpreted. It cites the carried ProblemCard slice, `applicablePatternRef`, returned value kind and ref or a justified stop, and rationale. It introduces no reusable P2W predicate, `RelationSignature`, relation kind, local note kind or occurrence.
- `CC-E18.1-1c` When external naming or publication is current, F.8/F.18/F.17 apply only to the already identified value and receiving use. The pattern label and local positive/stop/replay phrases create no NameCard, U-kind, relation, Method or MethodDescription. Any MethodDescription claim separately passes the A.3.2 EntityOfConcern and substantive-claim threshold.
- `CC-E18.1-2` A positive carry-through ClaimContent identifies the returned result and what it settles. Describe further continuations when distinct questions remain or the receiving use requires an account of how the result was obtained. A stopped ClaimContent instead states the reduced-use cue or blocker and stop without fabricating a relation. Local non-overread and return conditions appear when relied on; absent fields are not filled by generic unions.
- `CC-E18.1-3` The stable core works without a separate carry-through episteme or explicit structure: accepted claim, receiving use, concrete question, applicable pattern contribution, returned result or a justified stop, split, and smallest local return. When explicit structure is needed, A.22.CGUS and E.18.3 select the exact structure; E.18 keeps several valuations or one internal `SubflowRef` on one TFS; E.18.NET keeps independently selected flows or nested networks and exact cross-member occurrences. E.18.1 adds no hybrid schema.
- `CC-E18.1-4` One wording span from an admitted source may split into several FPF applications; the record does not compress them into one generic token.
- `CC-E18.1-5` Result wording is unpacked into concrete result-related relations; a generic `WorkResult` kind is not admitted.
- `CC-E18.1-6` `PrincipleFrame` references keep postulates and CHR observability distinct from units, planes, comparators, thresholds, ontology editions, CHR editions, plans, work, evidence, and gates.
- `CC-E18.1-7` Measurement, `G.11` source-currentness relation, reference-plane, method-set, comparator, or problem-side changes return to every application, branch and join that depends on the change.
- `CC-E18.1-8` The stable P2W core contains only accepted claim, receiving use and concrete question, applicable pattern contribution, returned result or a justified stop, split, use of the supported answers for the receiving decision, and local return. Reliance notes, explicit E.18.3 structure, development examples, and naming or publication are optional extensions. No extension may add a core input or change a returned result. Relation obtaining and identity, occurrence declarations, admission, production, evidence, gates, decisions, and other neighbouring algorithms remain in the patterns whose Solutions answer those questions.
- `CC-E18.1-9` Local boundary wording remains only where it names a near-miss that changes the next P2W application.
- `CC-E18.1-10` The pattern leaves one usable next move: apply the pattern that answers the question and use its result, write a compact note when the reasoning must be recoverable for a recipient or for later use, split independent claims or establish how several answers support the same use, keep a cue and stop, or reopen only the continuation affected by a changed relation.
- `CC-E18.1-11` For a structure-bearing use, identify what the receiving question needs from the structure. Resolve its values as valuations of one TFS, a parent-relative internal `SubflowRef`, or an E.18.NET network of independently selected members and cross-boundary occurrences, as applicable. Preserve each member’s boundary. Keep Work, actual transformations, valuations, position bindings and `DesignRunTag` values at their respective leaf TFSs. Section `5.3` illustrates the distinction. A request to replay one of those pilots can close on that pilot. The self-evolving-spec case keeps use-found evidence outside practitioner-facing prose.
- `CC-E18.1-12` Every carried claim family can be lowered, stopped, split, or reopened through `E.18.1:4.7`; a cue from a wording span in an admitted source or from a source-pack cue that cannot name the recovered FPF kind or relation remains a reduced-use cue.
- `CC-E18.1-13` Every materialized replay identifies the changed value, occurrence, assertion, or description; its kind and `changedValuePatternRef`; what still carries and what no longer carries; the smallest reopened continuation; any current `G.11` currentness line; and `nextApplicablePatternRef`. If the changed object is relation-bearing, the cited result—not a P2W copy—retains its kind, participants, obtaining or claim basis, occurrence-identity rule, and any receiver-conditioned `RelationSignature` or typed SlotSpecs.
- `CC-E18.1-14` When a generated DPF seed or cheap framework seed enters P2W, the record names the `G.2` source-use record, selected source `U.Episteme` reference, exact `EpistemePublicationRelation` occurrence reference when availability is material, source-pack cue, or source-pack return when that source use is current; the problem-side cue when that is current; the next concrete claim or relation-specific question, including its participants when a relation is asserted; the next applicable pattern selected from the canonical Relations map; and the stop condition that prevents the seed from becoming public authority by generation alone.
- `CC-E18.1-15` An actual-transformation continuation carries only a current value or blocker returned by `A.3.4`; E.18.1 does not reconstruct the occurrence basis or infer actuality or composition from a method, plan, model, description, flow position, adjacency, shared work, or common referent.
- `CC-E18.1-16` A work-to-change continuation cites the positive or negative claim or blocker already returned by the named subject predicate's defining pattern or the applicable `A.6.RCD` route. It keeps the actual `U.Work` and `U.Transformation` references when they are part of that result, but does not reconstruct occurrence proof, predicate tests, failure classification, or negative-claim closure. The BuildOps and Pump 14 slices show positive carry-through; Pump 14 also preserves the earlier `missing-governor` stop. A production continuation likewise carries only the result or blocker returned by `A.15.PROD`.
- `CC-E18.1-17` A PatternID reference, selected or recommended continuation, imperative wording, intended realization, plan seed, graph or filled table admits no `U.MethodDescription`. Membership exists only for an independently identified C.2.1 episteme whose EntityOfConcern is one admitted `U.Method` and whose ClaimContent contains at least one substantive way-of-doing claim.
- `CC-E18.1-18` *Move* remains Plain wording for the exact current object or use action. Proposed or chosen work remains distinct from dated performed Work; no universal Move kind, record or relation is introduced.
- `CC-E18.1-19` The wording of the local mantra in §4 recalls one decision. Each phrase refers to an independently identified value, as illustrated in the cooling case. The practitioner returns that answer or missing basis to the decision that motivated the question. A bounded stop on one branch leaves independently answerable branches available. The five-row table displays the possible continuations.



