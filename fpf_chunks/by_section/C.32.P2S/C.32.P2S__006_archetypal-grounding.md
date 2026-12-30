---
chunk_kind: "child"
pattern_id: "C.32.P2S"
pattern_title: "Problem-to-Structure Architecturing Unfolding"
section_id: "C.32.P2S:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.32.P2S/C.32.P2S__006_archetypal-grounding.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "C.32.P2S — Problem-to-Structure Architecturing Unfolding"
  - "C.32.P2S:5 — Archetypal Grounding"
line_start: 88895
line_end: 88942
dependencies:
  - "A.1"
  - "A.1.SCR"
  - "A.1.STM"
  - "A.15.6"
  - "A.22"
  - "C.22.2"
  - "C.25"
  - "C.29"
  - "C.30"
  - "C.31"
  - "C.32"
  - "C.33"
  - "C.35"
  - "E.17"
  - "E.24.PUB"
keywords:
---

### C.32.P2S:5 - Archetypal Grounding

In the layout case, distinguish the grounds for correcting an installation from the grounds for predicting an improvement.

**A throughput shortfall after a layout change.** A plant architect finds that a production cell delivered fewer accepted units per shift than the layout design predicted. The count establishes the shortfall for the observed shifts. It leaves open whether a buffer was installed on a different route, the input mix changed or the cell spent longer waiting for release. Identify which of those differences would change the proposed action.

The approved layout requires output from station B to bypass the shared fixture. Inspection shows that B's conveyor actually feeds the fixture. This establishes a discrepancy in the installed connection. The architect can call for conformity to the approved layout where that decision is binding. To claim that rerouting will restore the missing output, trace which operations waited for the fixture and what would still limit accepted output after the change. If inspection instead confirms the bypass, keep the throughput shortfall and investigate the constraint that remains.

A short P2S account can therefore record a production-cell performance question first. Record `actualStructureDivergesFromExpectedStructure` for the inspected conveyor once its actual connection has been compared with the binding layout. Keep the shift data and any still unidentified bottleneck separately recoverable. Use C.32 to develop changes to the connections implicated in the shortfall. The output record alone supplies no particular buffer design.

**What could the plant learn from a model?** Suppose the team marks a design structure matrix (DSM) with each station, including the one at the shared fixture, in a row as receiver and a column as supplier. Mark a cell when a direct transfer route connects the two. Follow the row for the shared fixture to the stations that feed it. If the marks record only who supplies whom, the same marks allow arrivals together or hours apart. Consult the routing records and times before relying on a claim about the wait. Even the exact epiplexity of the record source gives the length of a program selected under a time bound. It tells us neither which stations the marks denote nor how they are connected. For the selection criterion and what a comparison of a few programs establishes, see [C.2.8 §4.6](https://fpf.tools/C.2.8:4.6) and Finzi et al., §3, Definitions 7–8, cited in §11. For discrete records, a model that gives zero probability to a record of positive source probability incurs infinite expected data length. That record has [infinite surprisal](https://fpf.tools/E.10.INT:4.2) and contributes with positive weight. To tell whether B feeds the fixture, check the connection itself. State which proposed change the model helps assess, what can be inferred and which omitted differences still matter. Use C.29 for unresolved questions of choosing, transferring or relying on the representation. An adequate domain treatment can suffice. Establish architecture adequacy, evaluation results and decisions separately.

**Built asset and technical system.** A clinic needs shorter instrument turnaround while preserving separation of sterile and contaminated flows. Trace a tray from release to reuse. Where do the flows meet? Where does a tray wait? Which connections in the room layout, equipment, tray interfaces or maintenance arrangements could explain the delay? Check these across ordinary and peak demand.

If trays wait on transport, compare a centralized autoclave bay with distributed units. If changeovers cause the wait, consider a shared tray interface. For each design check the required separation and maintenance access. Compare turnaround and throughput under ordinary and peak demand. Use `C.32.PAD` for the decision selecting one configuration, `C.30.AD` and `C.32.ADR` for its descriptions and publication, and A.15-family patterns for construction and operating work.

If responsible for operation, monitor turnaround, contamination events and maintenance burden. For a shortfall, compare operating conditions and the actual connections with the design before choosing a repair (step 11).

**Method, organization and Work.** Reviewers notice only at release that an instruction treats a supplier’s offer as a delivery. This is an ontological error even if everything offered does arrive. To find how early they could have caught this kind of error, look back through the drafts for the first inference that an offer establishes delivery. Find when the reviewer could read that inference and test it. Could a supplier have made the offer without delivering? For the argument in the draft itself, inspect the step from offer to delivery. Does the justification use an independent observation of receipt or rely on the offer alone? To settle what happened on this occasion, check the offer and delivery records. Recover what the source's "review practice" names before choosing the described holon. When the question concerns how source recovery, judgement and repair connect, the bearer can be the Method itself under A.3.1; candidate alternatives can change that sequence or its feedback.

When staffing or coordination among performers is the problem, recover the review organization-as-system and its relevant structures.

If a performed review is the subject, recover each performer through A.13 and identify the `U.Work` occurrence independently through A.15.1.

Use `C.32.HCS` and `C.32.ACS` to bind characteristics to the bearer recovered for the question and the required result. Use `E.10.ROLE` to separate any local checker kind, classification, current assignment, direct review-relation position, function claim, organization position, and ordinary audience label. Candidate synthesis develops modal alternatives. Establish any claimed actual subject relations independently. For later actual inspection Work, add F.6 only when the flow or receiving use expressly represents precise assignment-bound attribution. Compare the phase at which the same kinds of errors become detectable under each arrangement. Records of detection can establish when particular errors were found. A rise in recorded early findings may also reflect more errors in the incoming material or a change in recording.

**Can we change an invoice layout without replacing the program?** A publisher wants to move existing fields between columns after installation. Today the build tools compile the layout editor’s output into the program that prints the invoices. The only way to change columns is to replace that executable. [Where could we break the dependency](https://fpf.tools/C.32.P2S:4)?

The designers of the two programs discuss build failures daily. Their interface agreement requires the editor to supply the layout at build time and the printing program to use only the layout compiled into it. Reviewers must reject any departure. Neither team has a way to reopen the agreement. They might think of reading a layout file at run time, yet they cannot get the change approved. Let the two teams decide together whether to revise the agreement. They can now consider a change that previously had to be rejected, even if they keep building both programs together.

Suppose they implement that design but the installer still replaces the program with every layout update. Shipping a layout file alone to the old program would also fail because it cannot load the file. Let the new program load files and let the publisher install them separately. Once the new program is in place, try installing a second layout without replacing it. If each layout still needs a test with that version of the program, keep the test. Are the fields in the requested columns and the printed amounts still correct? Which rearrangements does the editor allow, and can the installed version handle every one the publisher needs?

Under a different agreement the editor might already produce a layout file the program can load. Then try changing delivery alone. If the publisher needs only a choice among known layouts, a selector in the product could suffice under the old release process. Keeping the original arrangement would require the publisher to accept a replacement with every layout change. State which changes the decision covers. Reopen it if a requested layout needs data the printing program cannot supply. Check what was actually built, delivered and used before attributing a result to the work.

**PumpSkid 7 realization and return.** Architecture pressure calls for a modular pump-skid with selected module and placement structures; use `C.32.PAD` for the project architecture decision.

Assembly work `W-PS7-ASSEMBLY` and later commissioning work `W-PS7-COMMISSION` are separate Work occurrences admitted under `U.Work` by `A.15.1`. Mounting change `T-PS7-MOUNT`, wiring change `T-PS7-WIRE`, fluid-connection change `T-PS7-CONNECT`, and commissioning-related change `T-PS7-COMMISSION` are each independently identified under `A.3.4`. Where the assembly or commissioning work is asserted to cause a change, cite the work-to-change relation and its declared predicate. Shared work, temporal adjacency, and one selected pump-skid configuration do not establish one composite transformation.

The local `A.15.PROD` entity-identity-inception claim uses the applicable PumpSkid 7 identity-specification edition, its applicability basis, work-to-change and change-to-identity facts, and `inceptionBoundary`; it need not assert a composite transformation. Later commissioning can remain production work until subject-state facts at `completionBoundary` satisfy the applicable production-completion-criterion edition; only then can a separate historically indexed completion claim be written.

A later `C.30.AD` or `C.30.ASV` record describes the actual structure. Suppose service access was promised for two lengths of filter. The fitted short filter comes out. Will the longer one clear the frame along the [required withdrawal path](https://fpf.tools/C.32.ACE:5)? Compare the installation with the specified placement. If restoring the specified placement still leaves the path obstructed, revisit the layout. Where the path is clear but servicing fails, check the operating conditions and whether a qualified operator can reach the skid. Correct a placement error or staffing gap where that suffices. Neither the description, evaluation, identity-inception claim, completion claim nor shared assembly work proves conformance to the selected architecture or transformation composition.

**Workshop capability with finite acceptance.** A workshop-development project must enable the delivery of machined components with an agreed surface finish under the expected order flow. The workshop and receiving organizations have agreed supply and acceptance obligations for those components. The components are the SoIs of their extended enterprise; the workshop is the architectural subject. One candidate adds a machine, another combines that machine with a revised production Method, qualified operators, suitable measurement and secured material access, and a third obtains suitable external machining. The architect compares their actual capacity, handovers, cost and provision conditions.

A machine-only candidate cannot establish the workshop capability while the measurement Method or skilled operator is absent. A bounded acquisition project may still deliver and accept the machine. For the capability project, choose a supported combination or a bounded investigation of the unresolved fit; carry that distinction to PAD.

Acceptance can demonstrate the agreed production capability under representative conditions without waiting for every future component to operate. Later use can reopen the product or capability hypothesis without erasing completed acquisition Work.

