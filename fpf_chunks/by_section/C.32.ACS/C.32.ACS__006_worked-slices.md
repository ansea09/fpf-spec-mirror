---
chunk_kind: "child"
pattern_id: "C.32.ACS"
pattern_title: "Architecture Characteristic Criteria Set"
section_id: "C.32.ACS:5"
section_title: "Worked slices"
source_path: "FPF-Spec.md"
output_path: "by_section/C.32.ACS/C.32.ACS__006_worked-slices.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.32.ACS — Architecture Characteristic Criteria Set"
  - "C.32.ACS:5 — Worked slices"
line_start: 90802
line_end: 90817
dependencies:
  - "A.1.1"
  - "A.10"
  - "A.17"
  - "A.18"
  - "A.19"
  - "A.19.CPM"
  - "A.2.6"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.16.P"
  - "C.25"
  - "C.30"
  - "C.30.P"
  - "C.31"
  - "C.31.ASAP"
  - "C.32"
  - "C.32.ACE"
  - "C.32.HCS"
  - "C.32.PAD"
  - "E.13"
  - "E.22"
  - "E.23"
  - "G.5"
keywords:
  - "Q-Bundle"
  - "architecture criteria"
  - "attainable observation"
  - "protected qualities"
  - "proxy risk"
  - "required result"
  - "structural alternatives"
---

### C.32.ACS:5 - Worked slices

**Service during replacement.** Either of two units can carry the full load. Service stops if both stop. A replacement takes one hour in both designs. In one design we can replace the units in turn and keep the other unit running throughout each replacement. In the other, opening the shared enclosure for either unit requires both to stop. If the service must continue, reject the second design even if replacement takes less work. Compare labour among the designs that qualify. For a question about one unit’s replacement time alone, that hour gives the answer ([§4.2](https://fpf.tools/C.32.ACS:4.2)).

**Manufacturing cell.** If the operator must keep the cell available during setup changes and wants to reduce work per change, evaluate continuity under the permitted change and compare setup work among the designs that qualify. A further criterion belongs in the set when its outcome could change the commissioned finding or choice. C.32 can use the resulting criteria to develop fixture candidates.

**Both designs draw the same current.** The cell has 10 A available. Either fixture would draw 12 A, ruling both out. What limit should a redesign meet? A second load draws 2 A. If the two draws add and can coincide at their peaks, at most 8 A remains for the fixture. If an interlock excludes any overlap, the full 10 A is available to it. Could waiting for the other load to stop interrupt the service we meant to preserve? Return to [§4.2](https://fpf.tools/C.32.ACS:4.2).

**Two uses of response time.** On the specified workload the longest response time must be at most 100 ms. Among eligible designs prefer a smaller maximum. A lower price cannot compensate for a single late reply. Reuse the same maximum for two different rules ([§4.3](https://fpf.tools/C.32.ACS:4.3)). [Would every late reply rule out the design under a different promise?](https://fpf.tools/C.32.ACE:5)

**Method-family architecture.** A review lead needs a method that detects affected dependent claims without repeating unrelated reading. HCS supplies evidence reuse, change reach and exception growth as possible heads. ACS prepares criteria for comparing a fixed local search with a method that follows the changed claim into its direct uses. To build a reference independently of either search, work back from each conclusion in scope through the premises it uses, including indirect ones. If a separate assessment is needed, give another reviewer the source and scope and have them trace those dependencies before seeing either search result. Establish where a change affects the conclusion or its justification. Compare both searches with the findings. Where coverage is uncertain, report which dependencies you could check. Without independent evidence both methods can miss the same dependency and still appear complete. The bearer is the Method; the relevant structure is the connection between source recovery and dependent-use comparison. Candidate rows concern missed dependent claims under the declared task family and effort to obtain a useful review, subject to keeping the correct content usable. Check that the revision still supports the conclusions and uses that remain warranted, including any that now require different grounds. Known defective and difficult admissible cases can support a bounded comparison; a claim about actual release effort requires observations from performed Work. Teachability remains a C.25 question when learner preparation and support matter.

**AI-agent architecture.** Suppose a service helps archivists answer from the applicable edition of a rule before their decision deadline. Freshness and timely retrieval can then affect the same answer. If the commissioner also wants local policy owners to correct an obsolete routing rule, evaluate that ability in the configurations proposed for use. Keep observability or rollback as design options until a required use or constraint gives them a role in comparison. For a reading from a single benchmark run, state what was evaluated, the scale, the workload and what the reading can establish. A comparison across designs also depends on the operating conditions that must correspond for that comparison.

**Team and assignment architecture.** Suppose a hospital commissions a comparison of arrangements for escalation. It wants timely decisions, a clear account of who is responsible and traceable custody of the supporting evidence, subject to its safety and coverage requirements. Would allowing a different role kind affect coverage, or would replacing a particular holder affect continuity of an existing assignment? Those questions concern different objects and can have different answers. ACS creates separate criteria because A.2.7 can compare or relate local kinds but does not substitute holders. The kind-substitutability row binds the exact local kind-relation structure and predicate; the assignment-continuity row binds the exact assignment occurrences, holder Systems, and continuity predicate. Keep safety and the required coverage as guardrails while improving decision time, accountability clarity and evidence custody. Check coverage across required shifts. A holder can keep the same assignment and still leave a night shift uncovered. Protect assignment continuity too if the hospital requires it. Apply the resulting criteria to staffing alternatives when that choice is commissioned.

