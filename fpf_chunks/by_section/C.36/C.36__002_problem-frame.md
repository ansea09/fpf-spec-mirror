---
chunk_kind: "child"
pattern_id: "C.36"
pattern_title: "Cultural Evolution and Cultural-Evolution Engineering"
section_id: "C.36:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/C.36/C.36__002_problem-frame.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.36 — Cultural Evolution and Cultural-Evolution Engineering"
  - "C.36:1 — Problem frame"
line_start: 95167
line_end: 95208
dependencies:
  - "A.1"
  - "A.10"
  - "A.15"
  - "A.15.1"
  - "A.15.6"
  - "A.15.PROD"
  - "A.2.1"
  - "A.22"
  - "A.3.1"
  - "A.3.2"
  - "A.3.3"
  - "A.3.4"
  - "A.6.1"
  - "A.6.RCD"
  - "B.3"
  - "C.11"
  - "C.11.DUA"
  - "C.16"
  - "C.18"
  - "C.19"
  - "C.20"
  - "C.23"
  - "C.27"
  - "C.29"
  - "C.30"
  - "C.30.AD"
  - "C.30.ASV"
  - "C.32"
  - "C.35"
  - "C.36.P"
  - "E.10"
  - "E.10.ARCH"
  - "E.10.DEV"
  - "E.10.MOVE"
  - "E.10.ROLE"
  - "E.18"
  - "E.18.1"
  - "F.17"
  - "F.18"
  - "F.6"
  - "F.9"
  - "G.11"
  - "G.5"
keywords:
---

### C.36:1 - Problem frame

Use this pattern to explain or influence how ways of working arise, spread, change or disappear across a population of practitioners. What do practitioners try? Which differences do they recognise? Which variants do they select, and which can others pick up? A practice can persist even when each participant takes part just once. What can the next generation still do? What has it lost or learnt to improve? Ask this about a dance tradition, a discipline or the practices through which developers shape a family of products or AI agents.

#### C.36:1.1 - What goes wrong if missed

A performance can become widely known while the technique for varying it disappears. An archive of designs can grow while fewer teams know how to produce a new one.

#### C.36:1.2 - What this buys

Trace what participants saw, what they could try, what they did and what reached the next participants. A break in that sequence can tell you where an intervention might help. To decide what to change, compare what different material, partners or support would let successors do (§4.2). When a change of participants, tools or questions puts a shared method out of reach, C.36.RP helps restore its use and renewal.

#### C.36:1.3 - First useful move

Name the practice. What have participants done, what opportunities have they had and what should successors still be able to do? Who belongs in the population for this question, where and over what period? What could each participant make, encounter, change or pass on? What did they actually do? Who produced, selected and passed on what? Who chose what others would see or try? Where a change arose, who devised it and who put it to use, if anyone? A person, a team, an organisation or a technical agent can contribute at any of these steps. Check what each could learn or change with the means available then. For a handover, follow the work to the first step or choice the successors would face. Trace what the step needs to what an available performance, description or rehearsal supplies. With the successors’ prior skills, which choices can they justify and what remains for them to work out (§4)? If you have observed a change in the practice, compare what participants could do before it with what they can do now. For continued access, trace a way to retrieve and use the variant under the conditions ahead. For transmission, trace it from source to recipient. For learning, find what the recipient acquired and can still do. To credit a source, locate what participants took from it and where they used it. For spread, recover the opportunities to use the variant across the population and how use became visible. The history may matter even when the same action would serve either way. When that is enough to act, say what to do now and what the history still leaves open.

When a card helps retain or share the result, use:

```text
CulturalEvolutionCaseCard@Context:
  CaseRef:
  CaseScopeOrModelUseBoundary:
  CollectiveHolonOrDisciplineScope?:
  VariantRefsOrDescription:
  TransmissionRecognitionSelectionOrMemoryRelations?:
  MediationOrMeasurementRefs?:
  PublicationRefs?:
  CurrentEvolutionaryQuestion:
  ApplicablePatternRefs?:
  NextActionOrStop:
```

The card can record an open question. In `CaseScopeOrModelUseBoundary` say which practice, participants, place and period the claim concerns. In `CurrentEvolutionaryQuestion` identify the relation you want to explain. Record what you can establish about it, including evidence against it. Name a collective whole or a Discipline when your conclusion depends on one (A.1, C.20). Independent practitioners can learn from each other’s published work. To say they formed a school, identify what held it together. Keep a local trend local. `@Context` helps retrieve the card. A variant may have been generated, inherited, retained or observed. Use C.18 for an archive or front and C.19 for the policy over a live pool.

`PublicationRefs` may name the E.17 source-backed face or E.24.PUB publication occurrence, publication form, presentation carrier, audience-declaration episteme, bounded-use-declaration episteme, or availability claim needed by this case. Establish actual access, reliance, use and Work separately.

#### C.36:1.4 - Working scope

A decision to adopt a Method may suffice to schedule its introduction. One performance can establish use on that occasion. Evidence of recurrence in a group can suffice without identifying individual participants.

For each occurrence claimed as `U.Work` recover each performer and their assignment through A.13. Independently admit the dated Work and enacted Method under A.15.1. Only for precise assignment-bound attribution add A.2.1 assignment references and F.6. Omitting the fields leaves the A.13 requirement intact. Failed F.6 attribution alone leaves independently grounded Work intact.

