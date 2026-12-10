---
chunk_kind: "child"
pattern_id: "A.6.3.NAR"
pattern_title: "Structure-to-Narrative Rendering"
section_id: "A.6.3.NAR:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.3.NAR/A.6.3.NAR__006_archetypal-grounding.md"
commit_sha: "a1ed050288356d765c1c80dc576692cf127b65a8"
heading_path:
  - "A.6.3.NAR — Structure-to-Narrative Rendering"
  - "A.6.3.NAR:5 — Archetypal Grounding"
line_start: 20547
line_end: 20606
dependencies:
  - "A.10"
  - "A.22.CGUS"
  - "A.6.3"
  - "A.6.3.CR"
  - "A.6.3.CSC"
  - "A.6.3.RT"
  - "A.6.4"
  - "B.3"
  - "C.2.8"
  - "C.29"
  - "C.33"
  - "C.34"
  - "C.35"
  - "D.1"
  - "D.5"
  - "E.11"
  - "E.17"
  - "E.17.0"
  - "E.17.AUD"
  - "E.17.EFP"
  - "E.24.PUB"
  - "E.6"
  - "F.19"
  - "G.11"
  - "G.2"
keywords:
---

### A.6.3.NAR:5 - Archetypal Grounding

These examples show how to choose an order for a particular reader. Follow what each source establishes, how the sequence lets the reader use it, and which further questions would take the reader back to that source.

#### A.6.3.NAR:5.1 - Scientific mechanism narrative

A chemistry paper has calculations, candidate mechanisms, failed synthesis attempts and unresolved tension between theory and experiment. If the sources establish the discovery history, an internal explanation can follow it: failed attempts, structural clue, revised mechanism, new experiment, remaining uncertainty. Its note identifies the preserved claims and deferred calculations; any connective added to explain the sequence is distinguished from a source assertion. A mechanism-proof question returns to the calculations and experiment record.

When a receiving use needs exact preservation of this account, identify source episteme `ChemistryMechanism-X` and narrative episteme `ChemistryDiscovery-Y` about the same reaction case. `DiscoveryNarrativization : X -> Y` states the selection, scheme relation, discovery order, preserved and lost claims, any grounded proof-use exclusion, and source return. The calculation files express source content; the paper form and carrier express the narrative. Their file labels alone identify neither episteme.

#### A.6.3.NAR:5.2 - Architecture trade-off narrative

An architecture team needs to explain a candidate selection. It can order the account by the binding constraint, compared alternatives, decision and remaining trade-off. Preserve the decision's stated basis rather than inventing the sequence by which the team discovered it.

**Source account for this example.** For project system S, data must be processed at Plant P. Under workload W, C1 processes the data at P with a measured median latency of 40 ms. C2 processes it at regional site R outside P with a measured median latency of 30 ms under that same workload. Decision D selects C1 because processing at P is mandatory. Implementation requires authority beyond decision D.

**Explanation for a colleague asking why C1 was selected.** Decision D selects C1 because it processes S’s data at Plant P as required. C2 processes the data at regional site R outside P. Under the same workload W, its measured median latency of 30 ms was 10 ms lower than C1’s 40 ms. That advantage could not satisfy the placement requirement. Implementation requires authority beyond D.

**What the order explains.** Giving the placement requirement first lets the colleague understand why the faster candidate lost. The account retains both candidates and sites, the shared workload, the measured medians, the basis of D and the limits of its authority. Subtracting the two comparable medians gives the 10 ms difference. The order explains the decision. Establishing how the team discovered the constraint or whether it implemented C1 would require further sources. For a changed workload or placement rule, return to the measurement and decision basis before carrying the selection forward.

When the receiver needs exact claim identity, `ArchitectureTradeoff-X` and `ArchitectureRationale-Y` concern the same project system, and `ArchitectureRationaleNarrativization : X -> Y` states the construction and return. Independently identified A.22 candidate structures are designated by the source claims. The posture is prospective during choice and retrospective when recounting the decision; publication, decision, synthesis and performed Work remain separate.

##### A.6.3.NAR:5.2.1 - Architecture narrative repair after source change

Later, C2 has a new measurement and the placement rule changes. For an account of decision D, keep the rule and measurements on which D was made. For a choice today, read the new rule first. If it still excludes R for system S, a faster result at R gives no ground for selecting C2. If it permits R, C2 now meets that placement condition. Compare its new measurement with C1’s under a common workload and check the other selection criteria before reporting a preference. Both candidates can remain in the comparison throughout. To report a new selection, identify the decision actually made. For implementation, identify the decision or other current mandate that authorizes that work.

Use C.33 to identify which relation the new narrative captures and what its representation leaves out. An earlier measurement can remain relevant to the history of D even when it no longer supports a comparison under the current workload. Use C.34 where a correspondence matters across the two accounts. Update the affected claims and links to their sources. In an exact case, reidentify only source epistemes whose C.2.1 identity changed and restate the affected construction `n` under A.6.3.

#### A.6.3.NAR:5.2.2 - Live unfolding event narrative

A commentator narrates a football match while it unfolds. The ordinary narrative selects score state, possession changes, tactical shape, player roles and positions, momentum, and uncertainty, then uses event and tension order for live orientation. Here *player roles* is ordinary football language for tactical contribution and behaviour—such as pressing, covering, marking, playmaking, or providing width—not an asserted FPF system-role kind or assignment. The narrative does not turn provisional interpretation into settled event evidence.

Later analysis, statistics, rule disputes, injuries or official-result use returns to the event record and official sources. When replay or dispute depends on exact claim identity, identify event-record episteme `MatchState-X`, commentary episteme `LiveNarrative-Y` and their construction `LiveNarrativization`. The match is the concern, source claims describe its events, and audio expresses the narrative through its form and carrier.

#### A.6.3.NAR:5.3 - FPF seminar-route boundary

A seminar team selects a decision record, a method account and the records of performed work. It orders the material by what the learners will need next. In the decision from §5.2, ask first which system the decision concerns and which candidate D selected. A learner can now use the mandatory placement rule and the two sites to explain that choice. Give the class a different question about the same project: “Which candidate did the team actually put into service?” The earlier answer identifies what to look for and in which system. D leaves the outcome open. To answer, the learner needs evidence showing which candidate, if any, actually entered service. An installation record alone can leave entry into service open. Report what the available evidence establishes. The connection matters even if the installation later turns out to be C1. The selection recorded in D and evidence of entry into service answer different questions.

This route connects the entity of concern, the question, the relevant relation and the return to its source. The seminar note names what learners must already know, where they will make these distinctions and where the source can be checked. Framework authoring or an improvement loop can follow when the seminar calls for that work. The design supplies a route a learner can try. An observation of the learner's own response would support a further conclusion about its use.

A separate E.24.PUB occurrence may make a selected narrative episteme available through a teaching form and carrier; publication neither constitutes the narrative episteme nor establishes the NAR construction.

#### A.6.3.NAR:5.4 - Franchise-continuation storycraft boundary

A storycraft team develops a proposed continuation using canon constraints, premise, theme, character agency, causal plot structure, viewpoint and stakes. The new events come from that story construction. NAR then orders the proposed events and relevant canon claims into a readable account, making selection, foregrounding, loss and source return explicit.

For an exact same-entity continuity account, identify the source episteme describing the proposed continuation and any additional canon-source epistemes, then identify `ContinuationNarrative-Y` about that same continuation. The construction states how its assertions follow from those sources. Canon alone does not supply newly invented events. Canon classification, story generation, rights, publication and narrative-quality evaluation remain separately governed. G.2 applies to SoTA source-pack synthesis and C.35 to generated results intended to inform architecturing, only when those uses are current.

#### A.6.3.NAR:5.5 - Homotopy-theory explanation boundary

A lecturer wants students to move a loop from one base point to another in the same path component. Start with a loop at x and a path p from y to x. Let the students follow p, traverse the loop and return along p in reverse. They can now locate the beginning and end of the new loop at y. This order gives them a reason for introducing a connecting path before the formal statement about changing base points. One such path suffices to construct an isomorphism between the fundamental groups. When students calculate the image of a particular loop class, specify which path defines the isomorphism. Ask them to carry out the construction if their performance is the question.

When a mathematical use needs exact preservation, identify `HomotopySource-X` and `HomotopyNarrative-Y` about the same mathematical EntityOfConcern and state the construction, ordering and loss. Mathematical-lens, proof, source-use, publication and teaching-evaluation claims retain their applicable tests.

#### A.6.3.NAR:5.6 - Automated event-graph narrative

An LLM or NLG system uses source claims designating an event graph, agent goals, constraints, and a domain schema, then performs generation Work and proposes the resulting story-scene carrier. The first inspection compares the proposed sequence with the selected event relations, marks preserved constraints, omissions, and hallucinated connective claims, and limits use to candidate review.

Use C.35 when the generated result is intended to inform architecturing; it tests that result's next architecture use. If reliance-facing use later opens exact NAR, independently identify `EventPlan-X` and `StoryScene-Y`, then state `EventNarrativization : EventPlan-X -> StoryScene-Y`, the additional source dependencies, loss, prohibited strengthening, and return. The graph and schema are not `X`; the system's generation Work, evidence, assurance, and publication remain separate.

