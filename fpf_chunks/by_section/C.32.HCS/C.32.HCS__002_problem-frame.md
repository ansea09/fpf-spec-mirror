---
chunk_kind: "child"
pattern_id: "C.32.HCS"
pattern_title: "Architecture-Bearing Family Characteristic Starter Packs"
section_id: "C.32.HCS:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/C.32.HCS/C.32.HCS__002_problem-frame.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "C.32.HCS — Architecture-Bearing Family Characteristic Starter Packs"
  - "C.32.HCS:1 — Problem frame"
line_start: 89086
line_end: 89145
dependencies:
  - "A.19"
  - "C.11"
  - "C.16"
  - "C.25"
  - "C.30"
  - "C.30.ASV"
  - "C.31"
  - "C.32"
  - "C.32.ACE"
  - "C.32.ACS"
  - "C.32.PAD"
  - "E.10.ROLE"
  - "E.13"
  - "G.5"
keywords:
  - "Method"
  - "System"
  - "Work"
  - "architecture-bearing family"
  - "domain transfer"
  - "starter characteristics"
---

### C.32.HCS:1 - Problem frame

Use this pattern when a catalogue offers many possible qualities and you need to choose the first questions to ask about a particular architecture. Begin with what is being organized and for whose use. Changing the structure of a review method, changing the people available for reviews and investigating one completed review can each call for different characteristics.

Primary working reader: an architect or architecture-responsible practitioner choosing a small first set of architecture-characteristic heads for an admitted holon family or another recovered architecture-bearing family, after naming the described holon or source-bearing episteme or publication context and any recovery patterns used.

Typical entry phrases:

```text
"The source catalogue has hundreds of quality names; which few heads should we inspect first?"
"The source calls this a review practice or method; what described holon, method-side structure, work family, and system-role side are under pressure?"
"A system-role assignment, organization, built asset, or evidence workflow has reliability-like pressure, but the bearer and scale are unclear."
```

**First question.** If a source calls the subject a “review practice”, follow the change in question. Could the order of operations change with the same staff, or staffing change while the Method stays the same? For a completed job, establish what was done on that occasion. Use §4.1 to propose a characteristic for each subject that matters. See §5 for the review.

The primary `EntityOfConcern` is one architecture-bearing family starter pack for beginning to turn broad architecture-characteristic names into project criteria rows. A starter head is only a possible characteristic head before project bearer, scale, use class, proxy risk, and protected counter-characteristics are bound. Carry admitted starter heads to ACS. Keep Q-Bundles, measurements, eval programs, candidate palettes, comparison rules, G.5 result declarations, actual publications, and architecture decisions as separate objects handled by their applicable patterns.

For a first choice, take one job and trace what in the arrangement lets the user do it. Look for characteristics of those parts or connections in the starter pack for that family, or propose a missing one (§4.1). Take each plausible characteristic and its first project question to `C.32.ACS` to establish what it describes, on what scale and for what use.

The first useful result is a small set of plausible characteristic heads and the questions needed to bind them to the project. An ordinary account can suffice. Use the following optional `ArchitectureBearingFamilyCharacteristicStarterPack@FPF` record when a reusable family guide helps. Its suggestions remain candidate heads; project criteria and stronger uses need their own grounds:

```text
ArchitectureBearingFamilyCharacteristicStarterPack@FPF:
  architectureBearingFamilyRef:
  describedHolonRef?:
  presentationCarrierRef?:
  starterPackUse:
  recoveryPatternRefs?:
  typicalSelectedStructureRefs:
  starterCharacteristicHeads:
    - architectureCharacteristicHead:
      usualBearerOrSelectedStructureRefs:
      likelyQBundleBoundary?:
      firstProjectQuestion:
      usualNextQuestionPatternRef:
  nonUniversalCaution?: include only when a plausible generalization would change use
  criteriaRowPatternRef: C.32.ACS
```

Use `describedHolonRef` when the starter heads concern a particular holon. Use `presentationCarrierRef` only when the carrier itself changes how the starter pack is presented or used; do not fill it as a substitute for the described holon.

A copied quality catalogue can hide what bears the characteristic, especially when software-module names are applied to a Method, organization, built asset or evidence workflow. Recover that object before narrowing the heads.

The practitioner gains a small starting set for C.32.ACS to bind to project use. The later choice of optimization indicators and guardrails depends on that use; mandatory constraints remain binding.

The result is a short starter set with first project questions. Likely bearers and scales remain proposals until their project binding is established.

Reuse criteria already covering the question. Return here if another concern calls for a characteristic the current set lacks. Use the subject method for composite-quality modeling, measurement, eval design, candidate synthesis, comparison, selected-set result declaration, actual publication, local choice, or project architecture decision.

Common exits by claim kind:

- `C.32.ACS` for project criteria rows.
- `C.25` for Q-Bundles and composite quality families.
- `C.16` for measurement and `C.32.ACE` for eval programs or eval results.
- `E.13` when a source-looking cue, score, benchmark, or dashboard starts replacing the architecture concern.
- `C.32` for candidate synthesis when the relevant characteristic pressure is recoverable; use existing criteria or develop missing ones through ACS.
- `A.19.CPM` for explicit comparison and `A.19.SelectorMechanism` for set-returning selection.
- `G.5` for selected-set result declaration, `C.11` for local choice, and `C.32.PAD` for a project decision. For publication, use `E.24.PUB` for the publication occurrence and audience availability, and `E.17` when a source-backed face and source return are needed.

