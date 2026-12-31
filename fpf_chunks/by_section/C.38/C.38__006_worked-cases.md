---
chunk_kind: "child"
pattern_id: "C.38"
pattern_title: "Construct Comparable Ways to Obtain One Result"
section_id: "C.38:5"
section_title: "Worked cases"
source_path: "FPF-Spec.md"
output_path: "by_section/C.38/C.38__006_worked-cases.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.38 — Construct Comparable Ways to Obtain One Result"
  - "C.38:5 — Worked cases"
line_start: 96469
line_end: 96494
dependencies:
  - "A.10"
  - "A.15.9"
  - "A.19.CPM"
  - "A.19.SelectorMechanism"
  - "A.22"
  - "C.11"
  - "C.18"
  - "C.19"
  - "C.2.1"
  - "C.30"
  - "C.32"
  - "C.39"
  - "C.40"
keywords:
---

### C.38:5 - Worked cases

#### C.38:5.1 - Greenhouse climate-control result

A project needs one accepted result: a named greenhouse configuration maintains the required temperature and humidity envelope through the next operating horizon. Its first list says *build*, *buy*, *provider*, and *AI*.

Work back from a change in humidity. Who could detect it, decide when to intervene and operate the equipment? Move the handover (§4.1). The greenhouse team could integrate its own equipment and run the control process. A vendor could deliver a configurable control system for local integration and operation. Or the provider could operate it and take responsibility for the agreed climate, subject to continuing provisions for sensing, access, support and exit. An AI agent might forecast conditions or tune a controller in any of these arrangements. The label alone leaves open who would do the rest.

The same parity questions expose plant interfaces, commissioning evidence, response to sensor loss, maintenance, operating capability, data access, affected crops, support, and exit. For sensor loss, trace who would detect it and switch to a qualified fallback. Allow for provider delay and the plant’s response time. Check that temperature and humidity stay in range through the transition and subsequent operation. Use the engineering methods for the actual bounds and the assurance claim. `C.38` supplies only the same-result formation and comparison, then hands the finite set to `C.11`. After a choice, the first unsupported realization branch returns to the direct Systems Engineering Method.

#### C.38:5.2 - A performance recording needs one usable artifact

A music project commissions a particular performance and a recording from which a later learner can recover the order and interval between two groups’ entries and where they stood relative to one another. Before the performance it compares local capture, a specialist mobile team and the venue’s service for that same use. An earlier rehearsal can help test a proposed recording method. The commissioned performance still lies ahead.

For each way the team follows both the sound and the placement information from the performers to the material the learner would be allowed to inspect. Using only cues the learner will have and know how to read, show how to locate both entries on a common time scale or say what prevents it. Allow for any difference in recording delays. Try exchanging the groups’ positions in thought. If the received material could be identical, seek a record of placement for that performance. Check what could be tried at rehearsal and what still needs testing at the performance. The team can send the alternatives to `C.11` before the performance.

After the performance the learner can retrieve two time-aligned tracks identified with that run and labelled by group. Both start before either group enters, and the first musical entry of each group can be identified on its track. Call the groups A and B. Subtract A’s recorded entry time from B’s. Do the same for their channel delays, again taking B minus A. Subtract the delay difference from the recorded time difference. A negative result means B entered earlier. Equal delays cancel here. To date each entry on an external clock, also establish its clock and delay corrections or sufficiently tight bounds. If the delay difference is uncertain, check whether the resulting interval bounds still settle the required order and timing. The recorder took the two groups’ feeds directly and saved no positions. The same pair of tracks is compatible with either group on the left. A cue sheet recording the actual placements for that performance may settle the remaining question if the learner can match it to the tracks and access it on the agreed terms. If a single annotated recording was ordered, use the sheet to complete that recording. If the existing material already meets the agreed terms, the order needs no further production. If placement cannot be recovered, record that limit.

The production Method governs capture, use rights and acceptance of the recording. If the commission also calls for a learner who can interpret a later recording independently, examine that learner’s work. When a tutor identifies both entries, the learner may still measure the interval. The measurement leaves open whether the learner could identify the entries unaided. If the learner must also be able to devise a rule for future recordings, look for a rule they proposed and justified on their own. Ask for such a proposal if that ability still needs to be established. If the task includes noticing what could be mistaken for an entry, wait for that attempt before asking how the rule handles a tuning sound. To teach this after their attempt, compare passages whose roles are known from the performance plan and confirmation by the performers. Look for a cue also available on future recordings. Where the same audible cue can mark either event, try a cue from the conductor’s record or state where the evidence runs out.

#### C.38:5.3 - Direct Method-base stop

A Method Engineering team needs an enactment-support configuration for one bounded task set. Its direct Method already constructs candidate configurations on one basis, preserves evidence status and incomparability, tests retained routes, and returns a supported configuration, retained set, split, or gap.

Use that direct Method. Adding a `C.38` account for the same decision would duplicate its action and result. Open `C.38` only if a wider question appears—for example, several complete ways to make an independently named support result available to another receiver.

