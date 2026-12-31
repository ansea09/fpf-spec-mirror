---
chunk_kind: "child"
pattern_id: "E.4.FPF"
pattern_title: "FPF Edition Assembly: Publication Forms, Carriers and Access Routes"
section_id: "E.4.FPF:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/E.4.FPF/E.4.FPF__005_solution.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "E.4.FPF — FPF Edition Assembly: Publication Forms, Carriers and Access Routes"
  - "E.4.FPF:4 — Solution"
line_start: 118066
line_end: 118249
dependencies:
  - "C.33"
  - "C.34"
  - "C.35"
  - "E.11"
  - "E.11.PFP"
  - "E.17"
  - "E.2"
  - "E.2.DA"
  - "E.21"
  - "E.22"
  - "E.23"
  - "E.24.PUB"
  - "E.4"
  - "E.4.DPF"
  - "E.4.DPF.DA"
  - "E.4.PFAD"
  - "E.4.PFR"
  - "E.9.DA"
  - "F.18"
  - "F.19"
  - "G.11"
  - "G.2"
keywords:
---

### E.4.FPF:4 - Solution

Treat FPF as a `FirstPrinciplesFrameworkEdition`: one transdisciplinary edition with a selected Core pattern set and a stated first-principles scope. Record its recurring cross-domain problems, reusable solution moves, edition relations, publication units and forms, exact presentation carriers, and access routes under their direct subjects and relations. Coordinate them within that edition.

Units and forms expose selected content; presentation carriers bear the selected forms; access routes help an audience or system reach them.

Use these local names:

| Local name | Kind and use |
|---|---|
| `FirstPrinciplesFrameworkEdition` | One scoped FPF edition carrying transdisciplinary first-principles distinctions and the Core pattern set that downstream frameworks depend on. |
| `FPFCorePatternSet` | The selected subject pattern set for the edition. Readme, Architectural Reference, ToC, publication form, presentation carrier, skill-pack bundle, and access route use the corresponding local names below. |
| `FPFPublicationUnit` | Local reference for one selected content unit of the FPF edition, such as its public opening, Readme, Architectural Reference, ToC, first-entry view, card set, or pattern-body collection. The unit keeps the kind and identity supplied by the source that defines it. An independently identified carrier that bears its particular expression is named separately as an `FPFPublicationCarrier`. |
| `FPFPublicationCarrier` | Local designation for one independently identified physical or digital entity whose actual state or realization yields a selected FPF publication expression. `PublicationExpressionBearingRelation` relates that carrier to the expression it yields. When the expression conforms to the selected reusable form, it also witnesses `PublicationFormBearingRelation`. A managed all-in-one file, PDF volume, website snapshot, or bundle may supply the carrier under its own domain identity rule. Readme, Architectural Reference, ToC, logical index, and pattern collection name publication units or forms; name the carrier separately. |
| `FPFAccessCarrier` | Local designation for one independently identified physical or digital entity, such as a versioned skill-pack bundle, retrieval-index file, or response document, whose actual state or realization yields a particular access-facing FPF expression. Identify any selected reusable form and its conformance separately. Services, endpoints, retrieval routes, search functions, and assistant integrations use `FPFAccessRoute`; name a returned carrier separately. |
| `FPFAccessRoute` | One identified service, endpoint, retrieval, search, or assistant route through which a declared audience or system may obtain the selected edition or reach a named carrier. Actual access, availability, reliance, authority, and Work use their own direct predicates and evidence. |
| `FPFEditionRebuildabilityRecord` | Claim-bearing record for one FPF edition. It names the exact sources, publication units and forms, presentation carriers, access routes, edition relations, projections, quality and currentness results, and refresh routes needed to reconstruct that edition's public form. A blocked-overread reference is optional and must pass `F.19`'s grounded-contribution test. |
| `WholeFPFAdequacyAssertionRef` | Exact whole-FPF adequacy assertion under the predicate defined in `E.2.DA`. Individual pattern-quality assertions use `E.21`, and DRR-quality assertions use `E.9.DA`. |

The progressive-minimum F.18 NameCard `NC-FPF-EDITION-REBUILDABILITY-RECORD` names the family of claim-bearing records defined by the `FPFEditionRebuildabilityRecord` row and declaration in `E.4.FPF:4`. That section is the record family's subject-pattern locator. This is an ordinary record family. Keep each under its direct kind: an individual record, its Markdown carrier, the assembly Method, the Work that enacts it, and an E.10 `Map` (a mapping `U.Method`).

The NameCard uses `FPFCoreReferenceScheme` by value. In that scheme, `FPFEditionRebuildabilityRecord` designates only the record family whose instances concern one FPF edition and name the exact sources, publication units and forms, presentation carriers, access routes, relations, projections, quality and currentness results, and refresh routes needed to reconstruct its public form. No Bridge is claimed.

Use the Tech designation in edition and rebuildability records, maintainer diagnostics, and direct consumers; use the Plain designation “record for rebuilding one FPF edition” in ordinary practitioner explanation.

The name comparison covers `FPFEditionRebuildabilityRecord`, `FPFEditionAssemblyRecord`, `FPFEditionSourceAndCarrierIndex`, and the predecessor `FPFFormMap`: rebuildability-record, assembly-record, index, and mapping-Method readings.

`AssemblyRecord` is too narrow because the record also names relations, projections, quality, currentness, and refresh inputs. Assembly follows. `SourceAndCarrierIndex` is too narrow because the record must also keep publication units, forms, and access routes distinct. `FormMap` is retired rather than kept as an alias because E.10 reserves `Map` for a mapping `U.Method`.

Reopen this choice if the named family becomes such a Method, ceases to concern one edition's reconstruction inputs and routes, `FPFCoreReferenceScheme` or the local-sense claim changes, a direct consumer needs another distinction, or a narrower admitted record kind covers every current field and use.

**Current FPF practical-entry declaration.** Apply `E.11`'s content test to every proposed example. The current English FPF Readme declaration is:

| Semantic key | Selected public form |
| --- | --- |
| `NAMING` | Ordinary practical entry |
| `SYSTEM-RECOGNITION` | Ordinary practical entry |
| `TIME` | Ordinary practical entry |
| `CAUSAL-USE` | Ordinary practical entry |
| `MEASUREMENT` | Ordinary practical entry |
| `MATHEMATICAL-MODELING` | Ordinary practical entry |
| `LIVE-WORK-STEERING` | Ordinary practical entry |
| `METHOD-RECOVERY` | Ordinary practical entry |
| `METHOD-CONSTRUCTION` | Ordinary practical entry |
| `WORK-OPPORTUNITY` | Ordinary practical entry |
| `PROFESSIONAL-RESULT` | Ordinary practical entry |
| `UNFAMILIAR-THEORY` | Practical-Use Card |
| `PHYSICAL-RESULT` | Practical-Use Card |
| `ARCHITECTURE` | Practical-Use Card |
| `PRACTICE-ARCHITECTURE` | Practical-Use Card |
| `WORKING-DOCUMENTS` | Practical-Use Card |
| `COMMUNICATION-FOR-USE` | Ordinary practical entry |
| `OPTION-COMPARISON` | Practical-Use Card |
| `RESULT-TO-NEXT-MOVE` | Ordinary practical entry |
| `ACTUAL-TEMPORAL-STRUCTURE` | Ordinary practical entry |
| `CONSEQUENCE-BEARERS` | Ordinary practical entry |
| `PROBLEM-SHAPING` | Practical-Use Card |
| `IMPROVEMENT` | Practical-Use Card |
| `WORDING` | Practical-Use Card |
| `SOTA-PORTFOLIO` | Practical-Use Card |
| `SYSTEM-DELIMITATION` | Practical-Use Card |

Use this declaration as the sole list of selectable keys and their ordinary-entry or card forms when authoring, assembling, or validating the Readme. Follow each entry to its first result or blocker. Can readers tell which part of their question it answers? For work still open, including a question that fits no entry, the Readme must lead back to the Table of Contents, another finding aid or the direct patterns. Any additional coverage correction follows E.11.PFP:4.3.

Four related questions can be recovered without a separate selectable entry for each. `PRACTICE-ARCHITECTURE` and `IMPROVEMENT` serve `CAPABILITY-DEVELOPMENT`. `OPTION-COMPARISON` serves `COSTLY-ACTION`, and `WORKING-DOCUMENTS` serves `DESCRIPTION-USE`. For `DPF-AUTHORING`, use E.4.DPF to develop the explanations the domain practitioner needs. The `SOTA-PORTFOLIO` entry contributes a comparison when that work depends on choosing among source traditions.

`UNFAMILIAR-THEORY` connects recovering a construction and argument with transfer to the project's representation. `PHYSICAL-RESULT` connects physical modeling, mathematics, computation and realization, including returns when one contribution changes. Their mantras retain those dependencies while the direct patterns supply the operations.

`WORK-OPPORTUNITY` starts at the first missing contribution and can end at a local result, an exact gap or continued work without advice. Follow each linked pattern when its condition arises. The route does not require all of them. The Readme presents `WORK-OPPORTUNITY` as an ordinary entry.

`TIME`, `CAUSAL-USE`, `MEASUREMENT`, and `MATHEMATICAL-MODELING` are ordinary examples because each starts with one direct pattern and can stop at its first useful result without a cross-pattern mantra. No `MODELING-FOR-ACTION` card joins them.

`LIVE-WORK-STEERING` and `METHOD-RECOVERY` are ordinary examples for the same reason: each begins at one direct pattern and may stop at its first useful result or blocker.

`PROFESSIONAL-RESULT` is another ordinary entry. Starting with `A.15.9`, a reader can use an adequate answer, identify work still owed, choose a worthwhile further inquiry or explain what blocks the work. Each of these results is available without a cross-pattern mantra.

`COMMUNICATION-FOR-USE` starts with the communication and its intended use. Its ordinary explanation distinguishes interpretation, response, later action and effect, then opens a wording, representation, evidence, causal or repair question only when that question is needed. The reader can stop at a supported use or an explicit blocker.

`RESULT-TO-NEXT-MOVE` starts with the obtained result and its direct pattern. Its ordinary explanation preserves the conditions for a later interpretation, reliance, characterization, comparison or live-choice question and stops before taking up a question that is not current for the result or its receiving use.

`CONSEQUENCE-BEARERS` starts with the bounded consequence account under `A.1.CSD`. Its ordinary explanation retains the boundary challenge, conditional systemhood check, separate obtaining and modal paths, each bearer's changes and uncertainty, and the return when the receiving use changes.

`ACTUAL-TEMPORAL-STRUCTURE` starts with what the temporal claim concerns. Its ordinary explanation distinguishes actual subjects and obtaining relations, a selected structure and its account, and future specifications or representations. Carry out a fresh coordination trial when required. For an optional trial, compare what the observation could change in the answer, its grounds or the action with what obtaining it would cost, delay or displace. Run it only if the gain warrants that burden and the result can still be used. Otherwise give the supported answer and say what remains unknown.

`PUBLICATION-FORM` and `DPF-SUITE-REFERENCE` point readers to `E.11.PFP` and `E.11.DSG` without adding selected examples. Those patterns supply the detailed content. The Readme carries only the recognition, cross-pattern dependency, and return needed for discoverability.

For every card row, keep the card and its practical-use guidance findable by the same key. The current English FPF counts whitespace-separated tokens and requires at most 80 for a card mantra and 220 for a complete compact card. Neither limit sets a minimum.

These token ceilings are calibrated publication limits for this English FPF, not psychometric thresholds or universal DPF, LPF, or translated-publication limits.

Trace a choice from the entry to the guidance available before the choice is due. Group the jobs that still look alike to someone with the stated preparation. Within each group, can the reader [take the same first step and still continue on every job](https://fpf.tools/E.11:4.6.3)? Each pair might allow a different step. Reopen the smallest affected declaration row and consumer if a needed distinction is missing, evidence from first use shows it was missed, a useful card cannot fit without copying direct-pattern apparatus, or either ceiling can be lowered without losing use value. The optional `@FPFReadme` support records may carry FPF links but do not define shared conformance.

For a commission to assemble or republish an FPF edition, create the rebuildability record below. When exposing or evaluating an edition that already exists, use its record for the identity, lineage or expression actually needed for the commissioned result.

```text
FPFEditionRebuildabilityRecord:
  recordRef: <exact rebuildability-record identifier>
  firstPrinciplesFrameworkEditionRef: <FPF edition named by value>
  firstPrinciplesScopeRef: <transdisciplinary scope and non-domain boundary>
  selectedCorePatternSetRefs: <exact selected complete pattern-source refs or declared sections of an accepted source edition>
  selectedFirstPrinciplesProblemSituationRefs: <recurring cross-domain problem situations and forces rendered by the edition>
  selectedFirstPrinciplesSolutionMoveRefs: <reusable solution moves, consequences, and repair routes rendered by the edition>
  selectedPublicationUnitRefs: <selected FPF content-unit refs, for example: public opening | standalone Readme | Architectural Reference | ToC | pattern-body collection | card set>
  selectedPublicationFormRefs: <exact reusable formation or arrangement rules selected for named uses>
  selectedPublicationExpressionRefs: <intended expressions by use, actual refs and any selected-form conformance once verified>
  selectedPublicationCarrierRefs: <planned publication outputs, then verified U.EntityRefs for the carriers that yield those expressions>
  selectedAccessCarrierRefs: <planned access outputs, then verified U.EntityRefs for such carriers as an index file, returned document or skill-pack bundle>
  selectedAccessRouteRefs: <identified services or routes, for example: MCP service | retrieval route | search function | assistant integration>
  relationAndEditionRefs: <direct relation and edition assertions, including edition pins and dependency boundaries; E.4.PFR rows only for a named maintenance consumer>
  firstEntryAndProjectionRefs: <E.11.PFP, E.11, E.17, Readme, Architectural Reference, ToC, and other contribution or projection loci>
  publicationSelfRenderingRefs: <statements in selected publication units of reader, selected first-principles structures, deliberate coarsening, abstraction, omission or deferral, and return to subject patterns, for example: Readme | Architectural Reference | ToC>
  qualityAndImprovementRefs: <E.2.DA for FPF-level adequacy; E.21, E.23, and E.9.DA as evidence or local routes>
  currentnessAndRefreshRefs: <G.11 plus exact source-use and currentness records>
  blockedOverreadRefs: <optional exact refs to explanatory guards admitted by F.19:4's plausible-reader and grounded-contribution test>
```

`firstPrinciplesFrameworkEditionRef` resolves to the edition record for the selected FPF edition; `relationAndEditionRefs` resolves that edition's status and dependency assertions. Keep DPF and LPF package records outside this record. The rebuildability record supplies reconstruction inputs. Base downstream assembly and use claims on their direct results and relations.

Use E.24.PUB to distinguish each expression from the reusable form whose rules it follows. Recovering the expression from the independently identified carrier supplies the basis for the expression-bearing claim. A continuing file, an immutable snapshot value and an individual copy have different identity rules. A route or filename alone settles none of them.

To show that an edition is expressed in a given form, identify an expression that conveys it and conforms to the form. To show that a carrier bears the form, identify a conforming expression it yields. Availability through that carrier in that form requires the same expression to do both jobs. Check this on each route you rely on. Readers may use different expressions where the job allows it (E.24.PUB §4.2.1).

For assembly or republication, use the steps below to produce the edition and its rebuildability record. For access to an existing edition or an evaluation, take the identity, availability and other facts the commissioned use requires from the edition and its records. Carry out a rebuild when the commission or a missing result requires it.

1. Identify the FPF edition or candidate by its stable designation and the record for that edition.
2. State the first-principles scope: FPF supplies transdisciplinary distinctions that can be reused across domains. Domain doctrines remain with their DPFs; the declared scope sets the useful coverage boundary.
3. Identify the selected Core pattern set and any companion or projection loci that expose it.
4. When a public presentation carrier is being assembled or checked, use `E.11.PFP` for the common publication form. Keep a product-declared compact opening and separate exact title and Readme H1 values.

   Represent Readme and Architectural Reference in the product's established ToC grammar before one logical pattern index. Keep one selected practical-entry set with E.11.PFP:4.3’s guidance for keeping the reader’s question through the choice of entry, five-field ordinary examples, six-field selected cards, and one integrated source-hazard plus rendered-structure check.

   Apply `E.11`'s use test before assigning card form, and use the current FPF declaration above for every selected key and form plus the English compactness measure and two limits. Add another public cue only when a named reader decision or action needs it.

   For the established all-in-one FPF carrier, add Readme through the same non-pattern table grammar already used for Architectural Reference, preserve the compact pre-ToC shape, and keep the exact line-position and native-ToC assertions in the builder regression. Keep FPF-specific source selection, body order, and assembly here; the carrier and form remain separate from the FPF edition.
5. Readme, Architectural Reference, ToC, the public opening, cards, and the pattern collection are publication units. Reusable rules for arranging them supply the publication form. Specify the intended expression for each use.

   Identify the planned carrier, such as a managed Markdown file, site snapshot, PDF volume or split-file bundle. When inspecting an existing edition, identify the carrier under its own domain rule and establish which expression its actual state yields. For a new build do this in step 9.

   Record an MCP service, retrieval route, search function, or assistant integration as an access route. Name any returned carrier separately. Record these units, expressions, forms, carriers, and routes as distinct subjects and relations for the `FirstPrinciplesFrameworkEdition`.
6. State relation, dependency, edition, deprecation, supersession, publication, and access claims directly. Open an `E.4.PFR` row only for a named maintenance consumer.
7. DPFs and local practice frameworks may depend on FPF Core. Incorporate an accepted transdisciplinary contribution through a deliberate Core amendment before Core uses it. The amended Core supplies that contribution without depending on the DPF or local framework.
8. Start the `FPFEditionRebuildabilityRecord` with exact references for the required inputs and plans for the outputs. Leave references to actual results open until step 9. Use that one declaration of keys and card assignments for Readme assembly and its checks. Do not add a competing manifest or duplicate the rebuildability account.
9. Assemble the all-in-one edition candidate from the exact predecessor, the selected edition record, the matching `FPFEditionRebuildabilityRecord`, and every selected source, including the complete pattern bodies and changed opening or Readme. Give each replacement or insertion an explicit boundary. Derive the logical index and pattern bodies from the same selection, verify one index row per selected PatternID, report which source supplied each assembled unit, and verify that every unselected predecessor span is unchanged.

   A missing or duplicate record, unresolved required input ref, index/body mismatch, ambiguous boundary, source mismatch, or changed unselected span stops construction.

   Recover the actual expression from each carrier and compare it with the selected content. Complete the same record with the actual expressions and carriers. Report the assembled candidate and source correspondence. Acceptance and publication require their separate decisions and relations. Keep repository paths, commands, helper options, template names, and insertion syntax in maintainer documentation or the selected tool's help.
10. When the assembled publication claims accepted-source integration or continuity with its predecessor, use `E.4.PFIP` for that comparison.

    For whole-FPF adequacy, use `E.2.DA` over the scoped FPF object and declared use. Use `E.21` for individual pattern bodies, `E.9.DA` for a DRR, and `E.4.DPF.DA` only for DPF or local-framework packages.
11. For first entry use `E.11`, for a source-backed presentation `E.17`. Can the reader actually get the required expression in time (`E.24.PUB`)? Keep the Readme and ToC concise enough for entry. Develop the Architectural Reference enough to explain the whole and the connections needed to select, combine and adapt its contributions. Definitions and separately selectable Methods retain their subject-pattern owners.
12. In the FPF Readme, Architectural Reference, and ToC, state the reader and use they serve, which first-principles structures they foreground, what they deliberately coarsen, abstract, omit, or defer, and where the reader returns for subject-pattern detail.

    Use `E.11.PFP` for the common publication-form structure. Preserve the product-declared compact opening, put the direct Readme/Architectural Reference route before the logical pattern index, and keep source paths, digests, machine identity blocks, candidate records, and build instructions outside reader front matter.
13. For source-front, currentness, and refresh claims, use the direct source and currentness assertions under `G.2` and `G.11`. Publication units, forms, presentation carriers, and access routes contribute only their stated publication or access facts.
14. For skill packs or MCP-backed access, expose edition identity, dependency boundary, and currentness or refusal conditions. Distinguish the exact skill-pack, index, or response carrier from the service or route that returns it.

    Use `C.35` for generated candidate text intended for architecture use. Keep tool capability and Work claims separate, using the applicable tool pattern for the former and `A.15` plus the pattern for the exact Work for the latter. Use the applicable patterns for assurance, evidence, and decision-authority claims.

Choose the pattern for your question:

| Live question | Use |
|---|---|
| "What is the form of FPF, and how are publication units, forms, presentation carriers, and access routes separated from the framework edition?" | `E.4.FPF` |
| "Which public title and edition cue, unit order, logical index, and practical Readme entry form should this FPF publication use?" | `E.11.PFP` |
| "How is this all-in-one FPF edition candidate rebuilt from its selected sources without changing unselected predecessor content?" | `E.4.FPF`; use `E.4.PFIP` when accepted-source integration or predecessor continuity is claimed |
| "Does this whole-FPF object realize the Pillars for a declared use?" | `E.2.DA` |
| "How do FPF, a DPF, and a local framework depend on one another?" | `E.4`. State the dependency. Add a record under `E.4.PFR` only when a named maintenance task needs one. |
| "How do we author a domain or local framework grounded in FPF?" | `E.4.DPF` |
| "Is this DPF package good enough for one declared domain or local use?" | `E.4.DPF.DA` |
| "Is this individual pattern body good enough?" | `E.21` |
| "How do new users find and read FPF?" | `E.11.FIND` for a reader starting with a task. `E.11` for the design of the entry, `E.17` for the presentation, `E.24.PUB` for availability. |
| "Which changes to Core and its readers' other sources should reach them together?" | [§4.1](https://fpf.tools/E.4.FPF:4.1) |

#### E.4.FPF:4.1 - Which changes belong in one FPF release?

**What would change for the reader?** Start with the last edition the recipient can use. For a new use, start with the question and the proposed entry. Follow the question through Core, a Reference or a domain pattern to the first difference in what the reader could find, explain, choose or do. What must they learn together to reach and justify that result? Which earlier terms, passages and addresses can still supply it? Derive the [dependencies in the language](https://fpf.tools/E.8.ML:4.3.1) separately from the publication units.

For instance, this pattern directs authors to a way to divide a release. A Reference can point to the same method from the question of moving an explanation. A reader with that entry and an older Core lacking the method needs a compatible Core, an accessible equivalent or a way to recover both from one identified edition. The new Core can serve an author who starts here before the Reference changes. If discovery from the Reference is part of the promise, supply that entry as well.

One assembled Core can carry several independently useful changes. Conversely a Core and a separate Reference published together can reach an agent through different snapshots. From each entry follow the reader’s links and searches. Which edition can they get at each step? Include retained copies where supported. If an update can reach one source first, try the new entry with the old destination and the old entry with the new destination wherever those pairings are possible. Check the combinations the routes can actually supply. Preserve an earlier entry through the transition, identify the compatible sources together or limit the claim to the combinations provided. Check from each affected entry in the resulting edition that the reader can still reach and justify the intended result.

Use [C.32.MWA §4.3.1](https://fpf.tools/C.32.MWA:4.3.1) to compare a staged transition with a joint release. Include the use gained before the next change and the burden of supporting each intermediate edition. Keep a correction urgent for its own readers eligible for early release. The rebuildability record identifies what an edition contains. The reason to issue that much together comes from the use it enables and the alternatives forgone.

