---
chunk_kind: "child"
pattern_id: "C.30.P"
pattern_title: "Clarify Architecture and Structure Wording (Precision Restoration)"
section_id: "C.30.P:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.30.P/C.30.P__006_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.30.P — Clarify Architecture and Structure Wording (Precision Restoration)"
  - "C.30.P:4 — Solution"
line_start: 84483
line_end: 84531
dependencies:
  - "A.10"
  - "A.15"
  - "A.19.CPM"
  - "A.19.SelectorMechanism"
  - "A.20"
  - "A.21"
  - "A.22"
  - "A.6.F"
  - "A.6.P"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.16.P"
  - "C.18"
  - "C.19"
  - "C.2.P"
  - "C.25"
  - "C.28"
  - "C.29"
  - "C.30"
  - "C.30.AD"
  - "C.30.ASV"
  - "C.30.ILC"
  - "C.30.LCA"
  - "C.30.TFS-REL"
  - "C.32"
  - "C.32.CONWAY"
  - "C.32.FAIL"
  - "C.32.MLAO"
  - "E.10"
  - "E.10.ARCH"
  - "E.11"
  - "E.17"
  - "E.8"
  - "G.5"
keywords:
  - "architecture description"
  - "architecture wording"
  - "diagram"
  - "model"
  - "precision restoration"
  - "structural view"
  - "structure wording"
---

### C.30.P:4 - Solution

Read the passage for the work it supports (§4.1). When the wording leaves a choice open that the work requires you to settle, repair it in place or use an `architecture-structure repair note`.

An optional note can organize the following information; include only what the repair needs:

```text
ArchitectureOrStructureRepairNote:
  triggerSpan:
  boundedTextSpanOrPublicationUnit:
  encounteredFPFKindOrReference:
  candidateClaimUses:
  selectedClaimUse:
  sourcePublicationRelationSet?:
  relationClaimSlice?:
  functionOrFunctionalityClaim?:
  structureKindOrArchitectureQuestion?:
  characteristicOrQualityClaimSlice?:
  mathLensClaimSlice?:
  projectSideClaim?:
  relationFunctionClaimRef:
  repairedWordingOrDemotion:
  admissibleUse:
  nonAdmissibleUse?:
  remainingReaderUse:
  disposition:
```

Use the note only when the repair must remain inspectable. A local rewrite is enough when one sentence clearly names the selected-structure claim being made, architecture relation, architecture-description use, structural-view use, source-return relation, or subject pattern.

#### C.30.P:4.1 - Recovery sequence

1. **Read the span.** Read the architecture or structure wording in its sentence and the nearby context needed to recover its meaning. Keep a copy only when the repair needs an inspectable record.
2. **Recover the object and claim.** Try carrying out the instruction or checking the statement. Follow a verb back to who or what could do that job and what they would use or change. For a property, locate what has it and how you could tell. Try the sentence again with those names. If several readings fit, look for a nearby instruction that would work on one reading and fail on another. Check the source before attributing a meaning to its author. This gives you the subject, predicate, participants and intended use or shows which are still uncertain. Distinguish, for example, a selected structure from its description, or an architecture claim from a score or decision. Use the assignment table below for the unresolved kind; keep ordinary prose when no formal distinction changes the claim.
3. **Recover source-publication relations before architecture assignment.** If the wording relies on a source, publication, view, face, `PublicationUnit`, dashboard, ADR, file, carrier, or source-return relation and a source-use, source-currentness, or publication distinction remains hidden, apply `C.2.P` before assigning the architecture or structure claim. If that distinction and its subject pattern are already recoverable, use the subject pattern directly.
4. **Choose the subject pattern for the architecture or structure use.**
   - selected structure -> `A.22`;
   - `ArchitectureRelation`, bounded `ArchitectureClaim`, or its initial description question -> `C.30`;
   - architecture-description identity, correspondence or use -> `C.30.AD`;
   - architecture structural view -> `C.30.ASV`;
   - architecture transformation-flow relation -> `C.30.TFS-REL`;
   - control-structure view -> `C.30.LCA`;
   - cross-scope conflict or frustration triage -> `C.30.ILC`;
   - stratification wording or source-label wording such as `layer`, `level`, `tier`, `stack`, `ladder`, `rung`, `block`, `expert`, `cache`, `router`, or `gate` -> `C.30.STRAT` while the label's technical meaning remains unclear, before choosing the final subject pattern;
   - named C.30 subcase -> that subpattern.
5. **Assign non-architecture claims to their subject patterns.** If the sentence uses architecture wording to carry relation, function or functionality, mathematical-lens, characteristic and scale, quality, evidence, assurance, gate, work, decision, causal-use, release, or method claim, apply the subject pattern for that claim and keep this pattern only for the architecture or structure wording repair.
6. **Return to the reader's job.** Read the revision through to the point where the recipient must use it. From the connected account, the available sources and the knowledge assumed for this job, derive each conclusion the earlier account warranted. Can the recipient still find how to make the choices left to them, including after a change the account is meant to cover? Trace any newly permitted inference or action to its grounds in the work or the sources. State what the reader can now do and on what grounds. Warn against a reading only if you can identify what here would suggest it to someone with that preparation and how it would change the conclusion or action (F.19 §4.4).
7. **Stop when those grounds supply the conclusion or action the job needs.** If plausible readings still change the conclusion, its grounds or what to do, state what would distinguish them and what remains supported meanwhile. Direct an open question to the method for resolving it.

