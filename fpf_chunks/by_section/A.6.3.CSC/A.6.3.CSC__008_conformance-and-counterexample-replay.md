---
chunk_kind: "child"
pattern_id: "A.6.3.CSC"
pattern_title: "Controlled Semantic Coarsening: Shorten an Account for a Bounded Use"
section_id: "A.6.3.CSC:7"
section_title: "Conformance and counterexample replay"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.3.CSC/A.6.3.CSC__008_conformance-and-counterexample-replay.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "A.6.3.CSC — Controlled Semantic Coarsening: Shorten an Account for a Bounded Use"
  - "A.6.3.CSC:7 — Conformance and counterexample replay"
line_start: 22286
line_end: 22329
dependencies:
  - "A.15"
  - "A.20"
  - "A.21"
  - "A.6.3"
  - "A.6.3.CR"
  - "A.6.3.NAR"
  - "A.6.3.RT"
  - "A.6.4"
  - "C.2.1"
  - "E.17.EFP"
  - "E.17.ID.CR"
  - "E.24.PUB"
  - "F.9"
  - "F.9.1"
keywords:
---

### A.6.3.CSC:7 - Conformance and counterexample replay

Keep checks needed to establish a requested fact, comparison or justification, and any check required in its own right. Retain an additional check when it can change the next admissible use, block a concrete overclaim or preserve the source-return path.

#### A.6.3.CSC:7.1 - CSC-Core

| ID | Requirement | Purpose |
| --- | --- | --- |
| **CC-CSC-0 (Ordinary entry).** | The practitioner establishes the present use and its required distinctions, writes a shorter candidate or evaluates the one received, and compares it with the source. Establish material loss, detect unsupported additions or strengthening, and give the supported use and return condition. | Supports authoring and assessment of an existing account. |
| **CC-CSC-1 (Exact endpoints when material).** | When the comparison must travel independently (§1) or the receiving use depends on endpoint or construction identity, `X` and `Y` each have recoverable claim content, EntityOfConcern, and effective interpretation rules (`ReferenceScheme`). | Requires an identified claim-bearing episteme even when the source is presented as a set, model, graph or other representation. |
| **CC-CSC-2 (Exact construction when material).** | The same trigger requires `c : X -> Y` with same EntityOfConcern, claim construction, endpoint-scheme relation, preservation, controlled loss, prohibited strengthening, applicability, and return. | Makes a load-bearing coarsening claim testable without making the formal account the ordinary entrance. |
| **CC-CSC-3 (Admissible use).** | The ordinary candidate names its present use; `Y` has one stated narrower admissible use. | Keeps convenience from becoming broad authority. |
| **CC-CSC-4 (Non-admissible use).** | The use boundary is clear. Where a proposed stronger use needs lost distinctions or additional support, its limiting condition remains explicit; express the boundary under `F.19:4`. | Blocks authority laundering. |
| **CC-CSC-5 (Return).** | For ordinary use, the intended verifier can recover the source directly or through an authorized route under the applicable access and timing conditions. Where the recipient has to initiate a check, the condition is recognizable from what they can know in time to request it (§4.5.1). An exact account resolves to `X`, an established source relation, an authority source or the particular contribution needed by a stronger claim. | Preserves the means of verification for the use at issue. |
| **CC-CSC-6 (Neighbor separation).** | Work, additional source epistemes, correspondence, representation, mathematical-lens use under C.29, viewpoint/`U.View`, grounding, publication occurrence, form, carrier, audience, and bounded use remain separate and use their own definitions, tests, or methods when current. | Prevents a filled coarsening card from becoming an omnibus ontology. |
| **CC-CSC-7 (Ordinary economy).** | Ordinary cases return the shorter candidate with the source return required for the receiving use (§4.2, §4.4) after comparison; a separate six-row note is optional. Identify both accounts and the construction for independent reuse of the comparison or when their identity matters to the receiving use (§4.3). | Preserves usability without deleting the exact branch. |

#### A.6.3.CSC:7.2 - Exact reuse or reliance conditions

| ID | Requirement | Purpose |
| --- | --- | --- |
| **CC-CSC-8 (Optional branch/named-use split).** | The concrete narrower-use boundary and return are stated once; optional `coarseningBranch` appears only when it selects a branch-specific rule, and no duplicate disposition or mandatory loss tag repeats them. | Keeps compact aids action-selecting rather than authority-looking. |
| **CC-CSC-9 (Loss/recoverability).** | Exact reuse or reliance cases state every concrete decision-relevant loss. When a proposed use needs recovery, identify its recovery requirements and the selected next move. | Preserves multiple losses while making the next move unambiguous. |
| **CC-CSC-10 (Chain continuity).** | Every coarsening chain keeps original source episteme, each intermediate episteme, each construction, accumulated loss, and return; otherwise reopen `X`. | Prevents summarization from resetting source identity. |
| **CC-CSC-11 (Privacy).** | State who may see the redacted account, which conclusions it supports and which uses require withheld distinctions. Give entitled reviewers a permitted route to the details their review needs. Keep any required inventory of withheld claims within its authorised audience. | Prevents redaction-as-closure. |
| **CC-CSC-12 (Interop).** | Interop simplification names the operative relation and supports its bounded use under that relation's governing pattern. When that relation is a Bridge between local senses with different interpretation bases, name the F.9 Bridge and separate bounded-use claim; an optional F.9.1 stance note stays separate. | Prevents simplified wording or a stance word from asserting correspondence. |
| **CC-CSC-13 (No authority by repetition).** | Fluency, citation, repetition, publication visibility, or a more convenient carrier cannot widen use. | Keeps `Y` within its declared use. |

#### A.6.3.CSC:7.3 - Counterexample replay

| Case | Required result |
| --- | --- |
| Preserve vs retarget | Same EntityOfConcern permits CSC; aggregation into a new proxy subject requires A.6.4. |
| Ordinary candidate vs exact `Y` | A recipient can use the short account for the agreed decision when the comparison supports that use, the retained grounds suffice and any checks or approvals due by then are complete. Keep a way to obtain any further check in time. To pass on the comparison independently, establish `X`, `Y` and `c` under §4.3. |
| Same vs different scheme | Coarsening can occur within one scheme; material representation-semantic change additionally opens RT, but scheme difference alone establishes neither `c` nor controlled loss. |
| Candidate vs `U.View` | Coarsened `Y` can be valid under CSC and still fail E.17.0 conformance; a tile or layout is not a View. |
| Source publication/form/carrier | A publication occurrence may make `X` available; form and carrier express it. None becomes `X`, and changing one does not reidentify unchanged `X`, `Y`, or `c`. |
| Loss or unsupported addition | Omitted or weakened qualifications, uncertainty, alternatives, evidence paths or scope that affect this use are identified, and every candidate claim remains supported by the source; an added or strengthened claim such as `therefore release is approved` fails even when all required source conditions survive. The narrower use and return condition block the stronger use. |
| Source set/model/graph/evidence set | Such an object is an endpoint only when the selected claim-bearing whole passes C.2.1; otherwise `X` claims about or cites it. |
| Work or description | Coarsening Work and a coarsening-description/card episteme remain separate from `c`; editing either does not change unchanged endpoints. |
| Grounded source, ungrounded coarsening | Grounding, evidence, or authority attached to `X` does not transfer to `Y`; `Y` needs its own direct grounding/evidence/authority path for any use that requires one. |
| Selected structure overread | `X` may describe a selected architecture or other A.22 structure. Establish epistemes `X` and `Y`, construction `c`, and any viewpoint, `U.View` or publication claims independently under their subject rules. |


