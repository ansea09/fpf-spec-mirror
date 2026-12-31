---
chunk_kind: "child"
pattern_id: "A.6.3.NAR"
pattern_title: "Structure-to-Narrative Rendering"
section_id: "A.6.3.NAR:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.3.NAR/A.6.3.NAR__006_archetypal-grounding.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "A.6.3.NAR — Structure-to-Narrative Rendering"
  - "A.6.3.NAR:5 — Archetypal Grounding"
line_start: 24311
line_end: 24400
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

Suppose two candidate mechanisms gave the same prediction under a shared assumption and the measurement falls outside that prediction. Which mechanism failed? The discrepancy alone cannot choose between them. Before naming a replacement, recover what supported the assumption and check how the measurement was made. Where do the proposed mechanisms differ? Trace that difference to a possible observation. Try changing an input or a condition that could expose it. If both accounts still give the same observable consequences, leave the choice open (§4.4). If the records establish only the finished comparison, present this order as a way of examining the question. Establishing what prompted the scientists to try it requires evidence from before their choice (§4.3.1).

When a receiving use needs exact preservation of this account, identify source episteme `ChemistryMechanism-X` and narrative episteme `ChemistryDiscovery-Y` about the same reaction case. `DiscoveryNarrativization : X -> Y` states the selection, scheme relation, discovery order, preserved and lost claims, any grounded proof-use exclusion, and source return. The calculation files express source content; the paper form and carrier express the narrative. Their file labels alone identify neither episteme.

#### A.6.3.NAR:5.2 - Architecture trade-off narrative

An architecture team needs to explain a candidate selection. It can order the account by the binding constraint, compared alternatives, decision and remaining trade-off. Preserve the decision's stated basis rather than inventing the sequence by which the team discovered it.

**Source account for this example.** For project system S, data must be processed at Plant P. Under workload W, C1 processes the data at P with a measured median latency of 40 ms. C2 processes it at regional site R outside P with a measured median latency of 30 ms under that same workload. Decision D selects C1 because processing at P is mandatory. Implementation requires authority beyond decision D.

**Explanation for a colleague asking why C1 was selected.** Decision D selects C1 because it processes S’s data at Plant P as required. C2 processes them at regional site R outside P. Under the same workload W, C2’s measured median latency was 30 ms against C1’s 40 ms. That 10 ms advantage could not meet the placement requirement. Can we start implementation? D alone gives no authority to do so.

**What the order explains.** Leading with the rule explains why C2 lost. The last question changes the subject from selection to authority. How the team discovered the constraint and whether it implemented C1 require further evidence.

When the receiver needs exact claim identity, `ArchitectureTradeoff-X` and `ArchitectureRationale-Y` concern the same project system, and `ArchitectureRationaleNarrativization : X -> Y` states the construction and return. Independently identified A.22 candidate structures are designated by the source claims. The posture is prospective during choice and retrospective when recounting the decision; publication, decision, synthesis and performed Work remain separate.

##### A.6.3.NAR:5.2.1 - Architecture narrative repair after source change

**Which alternative deserves another look?** In my notes on D I can start from C2 and explain its rejection. When I receive a notice that the placement rule has changed, I have to follow the link in reverse. I can prepare for that by recording, under the rule I will consult, which alternatives it excluded and why. I look up the changed clause. Which other objections to those alternatives still hold? Which checks stopped at the first objection (C.39.MC:4.4.1)?

Suppose the display puts the new rule beside C2. I can now reassess C2 even if I would have missed the connection. Did I arrange that reminder earlier, did a service match the notice to the decision, or did I just happen to have C2 open? Look for the instruction, the service’s selection or my own earlier query and find out what prompted it. Opening C2 on other business would leave recognition of the connection unproved.

**Revising the comparison.** Keep the old rule and measurements for D. Suppose C2 has a new measurement. If today’s rule still excludes R, a faster result there cannot settle the choice in C2’s favour. If it permits R, C2 meets that condition. Compare current measurements under a common workload and check the other criteria. Either way both candidates can stay in the account. Report a new selection only on evidence of a decision. Check the current mandate separately before implementing it.

Use C.33 to identify which relation the new narrative captures and what its representation leaves out. An earlier measurement can remain relevant to the history of D even when it no longer supports a comparison under the current workload. Use C.34 where a correspondence matters across the two accounts. Update the affected claims and links to their sources. In an exact case, reidentify only source epistemes whose C.2.1 identity changed and restate the affected construction `n` under A.6.3.

#### A.6.3.NAR:5.2.2 - Live unfolding event narrative

A commentator narrates a football match while it unfolds. The ordinary narrative selects score state, possession changes, tactical shape, player roles and positions, momentum, and uncertainty, then uses event and tension order for live orientation. Here *player roles* is ordinary football language for tactical contribution and behaviour—such as pressing, covering, marking, playmaking, or providing width—not an asserted FPF system-role kind or assignment. The narrative does not turn provisional interpretation into settled event evidence.

Later analysis, statistics, rule disputes, injuries or official-result use returns to the event record and official sources. When replay or dispute depends on exact claim identity, identify event-record episteme `MatchState-X`, commentary episteme `LiveNarrative-Y` and their construction `LiveNarrativization`. The match is the concern, source claims describe its events, and audio expresses the narrative through its form and carrier.

#### A.6.3.NAR:5.3 - FPF seminar-route boundary

A seminar team starts with decision D from §5.2 and adds a method description and records of actual work. Which system does D concern? Which candidate did it select and why? Learners can compare the two sites under the rule. Now ask, “Which candidate, if any, went into service?” Have learners report what the records establish and what remains open. D alone leaves that open. An installation record may do so too.

To find out whether learners make the distinction themselves, give them the records and ask about service before pointing them to D. Note what they consult and why. The seminar plan can identify prerequisites, choices and sources. The plan alone leaves the learners’ use open. The questions learners leave open may call for further practice or a change to the framework.

A separate E.24.PUB occurrence may make a selected narrative episteme available through a teaching form and carrier; publication neither constitutes the narrative episteme nor establishes the NAR construction.

#### A.6.3.NAR:5.4 - Franchise-continuation storycraft boundary

A storycraft team develops a proposed continuation using canon constraints, premise, theme, character agency, causal plot structure, viewpoint and stakes. The new events come from that story construction. NAR then orders the proposed events and relevant canon claims into a readable account, making selection, foregrounding, loss and source return explicit.

For an exact same-entity continuity account, identify the source episteme describing the proposed continuation and any additional canon-source epistemes, then identify `ContinuationNarrative-Y` about that same continuation. The construction states how its assertions follow from those sources. Canon alone does not supply newly invented events. Canon classification, story generation, rights, publication and narrative-quality evaluation remain separately governed. G.2 applies to SoTA source-pack synthesis and C.35 to generated results intended to inform architecturing, only when those uses are current.

#### A.6.3.NAR:5.5 - Homotopy-theory explanation boundary

A lecturer wants students to move a loop from one base point to another in the same path component. Give them a loop at x and the new base point y in that component. If they must devise the connection, let them try before asking how to reach x and get back. To explain the construction, point out that the given loop starts and ends at x. A journey from y that uses this loop still needs a way there and back. The shared path component ensures that a path from y to x exists. For the general construction take any such path p. To draw a specific loop, supply a path or show how to find one in the space given. Follow p, traverse the loop and return along p in reverse. They can now locate the beginning and end of the new loop at y. This order gives them a reason for introducing a connecting path before the formal statement about changing base points. One such path suffices to construct an isomorphism between the fundamental groups. When students calculate the image of a particular loop class, specify which path defines the isomorphism. Ask them to carry out the construction if their performance is the question.

When a mathematical use needs exact preservation, identify `HomotopySource-X` and `HomotopyNarrative-Y` about the same mathematical EntityOfConcern and state the construction, ordering and loss. Mathematical-lens, proof, source-use, publication and teaching-evaluation claims retain their applicable tests.

#### A.6.3.NAR:5.6 - Automated event-graph narrative

An editor receives a scene generated by a language model based on an event graph, participant goals, constraints and a domain schema. At this point the scene is a candidate for review. Compare its sequence with the source claims. Identify preserved constraints, omissions and invented links.

Suppose the scene opens with the outcome. Who chose to open with the outcome? The editor might have supplied that order. Inspect the input and what the service did with it. If the service applied a supplied ordering rule, replacing its prose generator can preserve that rule. If it selected the route too, find out how the replacement will select one. To establish use, check what the editor took from the draft into the delivered scene.

If the result may inform architecturing, use C.35 to establish which use it supports next. If exact identity matters, identify `EventPlan-X` and `StoryScene-Y` independently. State `EventNarrativization : EventPlan-X -> StoryScene-Y`, additional sources, loss, prohibited strengthening and return. The graph and schema are distinct from `X`. Generation Work, evidence, assurance and publication need their own grounds.

#### A.6.3.NAR:5.7 - Does the order of telling bind the people doing the work?

An analyst checks survey estimates against the data. A custodian checks permission to release those data. Compare two accounts of the same prerequisite for publishing estimates with data.

> Before publication with the data, obtain both approvals. Have the analyst check the estimates. Then have the custodian check permission.

A reader can take “then” to mean the custodian has to wait. Suppose the publication agreement leaves the order open. The report identifies the data for both checks. Each reviewer has access from the outset and neither needs a result from the other. Both have enough time for either order. To decide about overlap, find what each needs while working. Suppose both reviewers are available together and can use separate authorized copies with all other means available. Now the account can offer all three choices.

> Before publication with the data, obtain both approvals. The analyst checks the estimates and the custodian checks permission. The checks can overlap or run in either order. We explain the estimate check first.

Change just the access arrangement. Suppose one terminal must be occupied throughout either check and admits only one user at a time. Either order still works. Now write “Use the terminal for one check at a time, in either order.” The precedence question and the joint use of a resource call for different operations.

Return to separate access. This time the report omits the file list. Only the analyst can identify the files used. The analyst can send the list before checking the arithmetic. Which part of the permission check has to wait? If the check begins by opening the listed files, write “The custodian needs the list to start checking permissions. The checks can overlap if the list reaches the custodian while the analyst still has arithmetic to check and the custodian can act then.”

Suppose instead that the custodian can already check the terms of the survey agreement. The list first matters when the custodian matches the files to the agreement. Now write “The custodian can check the agreement right away. To approve release, the custodian also needs to confirm that the agreement covers every file on the analyst’s list.” Requiring the list at the start would exclude work the custodian could do while the analyst prepares it.

Now change the data for one estimate. Which calculations used the changed values? Which approvals cover the corrected release? The first question concerns dependence, the second the scope of an approval. Trace each calculation to the version of its inputs and each approval to the combination of report and data it covers. If each reviewer knows only their own decision, how can the publisher get both in time and match them to that combination?

Have each send the publisher a decision bearing the identifiers of both the report revision and the data it covers. For each approval of an earlier combination, check whether it also covers the revised report and data. Obtain any missing approval before publishing. This can work when both decisions can be delivered and checked in time (§4.3.1).

**Can we change the order after a clause is withdrawn?** Set aside the original publication agreement. Compare two new agreements governing three distinct milestones. Both require the analyst’s approval before the custodian’s and the custodian’s before publication. Only the second has an additional clause requiring the analyst’s approval before publication. Treat the listed clauses as the only restrictions on order. The sole order under either is analyst, custodian, publication. Now withdraw just the rule that the analyst must approve before the custodian. Would the agreement now permit publication to follow the custodian’s approval while the analyst is still working? Under the first, yes. Under the second, the separate clause still applies. The first diagram loses the only path from the analyst’s approval to publication. The second retains a direct arrow. Keep both reasons for an order even when they give the same schedule today (§4.3.1).

