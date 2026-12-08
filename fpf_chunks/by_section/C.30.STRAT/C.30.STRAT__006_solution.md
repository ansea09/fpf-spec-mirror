---
chunk_kind: "child"
pattern_id: "C.30.STRAT"
pattern_title: "Clarify Stratification and Architecture Source Labels"
section_id: "C.30.STRAT:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.30.STRAT/C.30.STRAT__006_solution.md"
commit_sha: "4d41bbdc142b072a3c0d57bd3ada09f3f6e63333"
heading_path:
  - "C.30.STRAT — Clarify Stratification and Architecture Source Labels"
  - "C.30.STRAT:4 — Solution"
line_start: 76820
line_end: 76971
dependencies:
  - "A.10"
  - "A.15"
  - "A.19.SPR"
  - "A.2"
  - "A.20"
  - "A.21"
  - "A.22"
  - "A.6.F"
  - "A.6.M"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.16.P"
  - "C.2.P"
  - "C.28"
  - "C.29"
  - "C.30"
  - "C.30.ASV"
  - "C.30.ILC"
  - "C.30.LCA"
  - "C.30.P"
  - "C.30.TFS-REL"
  - "E.10"
  - "E.10.ARCH"
  - "E.11"
  - "E.17"
  - "E.18"
  - "E.8"
  - "F.18"
  - "F.19"
  - "G.5"
  - "G.6"
keywords:
  - "block"
  - "cache"
  - "expert"
  - "gate"
  - "ladder"
  - "layer"
  - "level"
  - "precision restoration"
  - "router"
  - "rung"
  - "source labels"
  - "stack"
  - "stratification"
  - "tier"
---

### C.30.STRAT:4 - Solution

Write the local repair first. For example: `Here “gate” names the neural-network path selector; it selects which expert receives this token.` That sentence can be the complete result. Use E.18 when the receiving question needs the selected transformation-flow organization, path or crossing.

A sufficient sentence can be compared, handed on, or revisited as it stands. Retain a compact note when organizing the repair helps that use:

```text
StratificationSourceLabelRepairNote:
  sourceLabel:
  boundedTextSpan:
  recoveredObjectRelationOrClaim:
  actualParticipantsOrBearer?:
  sourceUseDisposition:
  patternRef?:
  repairedWordingOrDemotion:
  admissibleUse:
  stopOrReturnCondition:
  blockedOverread?:
  remainingReaderUse:
  disposition: direct-pattern-use | local-rewrite | ordinary-source-label |
    quote-only | reduced-use-cue | blocked-use | incomplete-rewrite
```

`groundedOverread?` is an alias for the same optional `blockedOverread?` value, selected through F.19's plausible-reader test.

The note is neither the selected structure nor the relation, claim, publication, or pattern result it points to. Omit it when the sentence is enough.

#### C.30.STRAT:4.1 - Recovery sequence

1. **Read the sentence and label.** Keep enough source context to tell what the sentence is doing; retain a copy when it is needed for the repair.
2. **Try the cheap exits.** If the word carries no FPF claim, keep ordinary prose or quote it and stop. If the source already gives the technical term one clear local meaning, keep that term and use its rule directly. If one local rewrite makes the meaning clear, write it and stop. A controlled vocabulary or preferred-word list is not by itself a reason to replace useful domain language.
3. **Recover plausible meanings.** Treat the label as a designation, not as the object, relation, or claim. If it belongs to a named model, viewpoint, standard, or local vocabulary, recover that source-local convention first. Then ask which object, relation, participants or bearer, claim, scope, time, and source use the sentence could be compressing. Include literal and metonymic readings when both are plausible.
4. **Choose by the recovered meaning.** Use the row in C.30.STRAT:4.2 that matches the recovered claim; separate several claims when they need different rules. Do not choose from the label alone. A standard or model may settle the label inside its declared use, but neither its status nor its popularity extends that meaning to another subject or source.
5. **Open only the needed rule.** Name the participants, relation, structure, characteristic, state, publication, evidence, work, decision, or other object that makes the claim true or false. Do not copy every possible field into the result.
6. **Return to ordinary wording.** Write the shortest sentence that preserves the recovered claim and names the next pattern only when its contribution matters.
7. **State the result.** Give the useful conclusion and any next action or return condition the receiving use needs. Stop if the question is answered. Include a blocked overread only when it passes F.19's plausible-reader test. If the needed meaning or use remains unresolved, state that limit through quote-only, reduced-use, blocked, or incomplete-rewrite disposition.

#### C.30.STRAT:4.2 - Recovered meanings and patterns to use

| Recovered meaning | Common source labels | What must become clear | Pattern to use |
| --- | --- | --- | --- |
| Control structure | `layer`, `level`, `tier`, sometimes `gate` | Which relation the design specifies or which control relation actually obtained, what the participants do, and the relevant rates or locality. A claim of supervisor-subholon feedback needs its B.2.5 basis. | `C.30.LCA` for the control account. Use B.2.5, dynamics, temporal, evidence, assurance or gate patterns for those further claims. |
| Selected structure or structural view | `layer`, `level`, `stack`, `block`, `view` | The selected, hidden, lost, or preserved structure; view selection; correspondence; source return; an `ArchitectureClaim` when claim content is needed; and a separate `ArchitectureRelation` only when that relation obtains. | `A.22`, `C.30`, `C.30.ASV`, or the applicable C.30 subpattern. |
| Module, interface, or substitution | `block`, `cache`, `router`, `expert`, sometimes `layer` or `stack` | Module boundary, interface specification, substitutability relation, variation point, conformance relation, or reliance boundary. | `A.6.M`; stop using C.30.STRAT once that relation is clear. |
| Function or transformation flow | `block`, `expert`, `cache`, `router`, `gate`, sometimes `layer` | Identify the transformation or required effect, the participants, and any transfers the claim uses. For a graph node or path, identify what it represents. A flow valuation measures or assigns a value under its declared rule. | `A.6.F`, `E.18`, or `C.30.TFS-REL`. |
| Levels of model abstraction or refinement | `level`, `more concrete model`, `more abstract model` | The two models, their common inquiry and interpretation, the completions that preserve earlier assertions, and which answer differs if a strict step is claimed. | `B.5.MR:4.2–4.3` |
| Characteristic, scale or mathematical lens | `level`, `tier`, `ladder`, `rung`, `layer`, `stack`, `block` | What was measured or classified, on what scale and by what rule? For a score, identify the scoring rule. When changing resolution or grouping measurements, identify the range and the information the decision still needs. For a mathematical analysis, state what it establishes and when to stop. A measured value or band alone says nothing about how the system is divided into levels. | `C.16.P`, the applicable characterization pattern, or `C.29`. Use C.29.PO:4 for an ordering, a name for a position or an interpretation of *scaleless*. |
| Episteme, publication, view, or source use | `stack`, `layer`, `section`, `view`, `cache`, `gate` | Description episteme, publication unit, face, form, carrier, source-currentness or source-use relation, source-return condition, or ordinary publication label. | `C.2.P` for a remaining epistemic distinction; otherwise use `C.2.1` for episteme content, `E.17.0` for `U.View` membership, `E.17` for reader-facing publication of an accepted account, `E.24.PUB` for publication availability, or the pattern defining the source-use claim. |
| State, currentness, time, or dynamics | `cache`, `stable`, `level`, `readiness`, sometimes `gate` | Bearer, state frame and values, validity window, currentness relation, dynamics, temporal aspect or rate band, authored temporal-claim adequacy, and reopen condition. | `A.19.SPR` only while the state-family meaning is unresolved; otherwise `A.3.3`, `C.27.TA`, `C.27`, or the applicable state or temporal pattern. |
| Evidence, assurance, gate, work, decision, or causal use | `gate`, `proof`, `safety`, `decision`, `work`, `effect`, or any label used as authority | Evidence path, assurance argument, constraint-validity record, gate decision, Work occurrence, decision record, causal-use record, and any limits imposed by the applicable pattern on that claim. | `A.10`, `G.6`, `B.3`, `A.20`, `A.21`, `A.15.1`, `C.11`, `C.28`, or the applicable neighboring pattern. |
| Ordinary source-label non-use | any source label | No FPF claim remains after the sentence is read in context. | No precision-restoration pattern; keep ordinary wording, quote it, reduce its use, or block reliance. |

**Functional layers and modular levels.** A functional layer groups functions by what they contribute or are intended to achieve. A module interface states conditions under which another module can use or replace what it supplies. To speak of modular levels, name the order, such as enclosure by a composite module or an acyclic dependency among modules. Two peers may exchange data through a well-defined interface. Their exchange alone supplies no higher or lower module. Dependencies can leave some modules unordered. When a numbered level for each module matters, state how the levels are assigned. A functional layer can span several modules and a module can serve several functions. Use A.6.F for the functional contribution and A.6.M for the module and interface claims.

**Parts, extent and model abstraction.** “Review the installed instrument, then the rack assembly of which it is a component” takes the reader from a part to its whole. A spare instrument stored in the same rack would require a different account. “Use a simpler model of this instrument” can leave the assembly untouched. A system breakdown may define numbered *system levels* relative to a reference whole and a rule for assigning depth. With technical readers who use *holon*, *holon scale* identifies where in a specified part–whole relation the inquiry takes place. For another kind of whole, establish its own relation. A method can admit a sampling technique; records of a particular job can show that the crew used it on Friday. When the question is about size, state the physical quantity and basis of comparison. B.5.MR compares what two models admit for the same inquiry.

“Separate the layers” could ask a team to separate responsibilities in the code or to put components on separate hosts. Several logical layers can run on one physical tier. Ask which deployment or change of dependency the architecture requires. A stack diagram can show order of calls, dependence, or simply which techniques people use together. To infer precedence or support, identify the connection that gives that inference. [Microsoft, N-tier architecture](https://learn.microsoft.com/en-us/azure/architecture/guide/architecture-styles/n-tier)

Two occurrences of the same tagged sensor in different boxes can denote one sensor serving two systems. Check its identity and function in each. An inventory table and two system schematics can agree about that arrangement. Removing a duplicated icon, correcting an inaccurate inventory and installing a second sensor are different assignments. A.22:4.3a supplies the test for orientation in a representation.

In a functional account, *functional layer* names the local kind of grouping defined by its organizing contribution. Identify the organizing function and the membership criterion. An analyst can group observations in one layer of a model to locate information loss. In a design, identify the functions allocated to the proposed observation layer and the estimates it is to deliver. For a claim about an operating installation, trace who or what produces the estimates and how the intended users obtain them. Different Methods can realise the same functional layer. When the source uses *layer* to designate the repeatable Method itself, identify that Method under A.3.1. Call the Method composite when its construction admits the specified constituent Methods and organizes their contributions under B.1.5.CM. If the layer denotes a functional grouping, the composition claim concerns its implementing Method. Membership of that Method in a further encompassing Method needs its own basis. A supervisor's command to a controller may establish a control relation across layers while both perform separate Methods. Use C.30.LCA or C.32.LCA for that relation. Library.Reference:6.2.2 collects the working terms for these different uses.

When a source names several functional layers, ask what orders those groups for the present claim. A grinding operation can supply material to packing; two different grinders can supply packing independently. A supervisor can set the speed limit that local regulators apply; their observations can travel back. Receiving a result and being subject to a control decision are different relations, even when the same network carries both messages. On a flowsheet, a layer may instead group symbols, dimensions or labels that a reader can show or hide. If a controller actually loads a diagram as its program, trace its interpretation and commands as part of the operating arrangement. E.18:5.1, E.18.2:4.3 and C.43:4.1.1 supply the corresponding subject tests.

**When a level claim matters.** When an explanation, comparison or design relies on a sentence such as “X is at level L” or “A is above B,” name the subject at stake (the `EntityOfConcern`), what is being ordered, compared, grouped, or mapped, the relation or scale mapping that gives the claim its meaning, when it applies, and whether the sentence asserts, proposes, assumes, or illustrates the claim. Apply the same test when `layer`, `tier`, `band`, `scale`, or `stage` carries the stronger claim.

A named model or standard may provide this mapping within its declared use; its status does not extend the claim beyond that use. The source word may remain, but these facts—not the label—carry the claim.

A list, diagram row, first-then order, carrier section, curriculum, scale label, stage sequence, or coarse-grained description does not establish a subject level by form. If the facts are missing, keep the wording local or illustrative and block reliance on the stronger level claim.

**When orientation carries the claim.** Recover the structure's subject, the represented relation and the convention that gives vertical or horizontal its meaning through A.22:4.3a. Keep literal spatial directions under their reference frame. For a Method-architecture question, C.30.ASV:4.5a helps choose the structure; the axis does not choose it.

#### C.30.STRAT:4.2a - Same-sentence claim boundary

One sentence may use a source label while making several claims. Split them instead of adding a local catalogue of everything the label does not prove. C.30.STRAT repairs the label; the applicable pattern defines, constrains, or tests each separate claim. The table above lists common destinations, not a mandatory reading list.

For a dated Work claim, recover the performer basis under A.13 and independently admit the Work under A.15.1. Use F.6 afterward only for assignment-bound attribution. The source word *expert*, ordinary practitioner action or instrumental use of a pattern does not require inventing those identities.

#### C.30.STRAT:4.3 - Source-label cue table

Use the source context and receiving question to select plausible readings from this cue table. It is not a required sweep of every meaning; stop when the intended claim is recoverable.

| Source label family | Recovery discipline |
| --- | --- |
| `layer` | Do not choose by the word. Test control structure; selected structure or structural view; module or interface; scale or mathematical lens; and publication or source-use meanings. |
| `level` | Before relying on “X is at or above level L,” name the subject, what is being ordered, compared, grouped, or mapped, the relation or scale mapping that gives the claim its meaning, when it applies, and whether the claim is asserted, proposed, assumed, or illustrated. List order, a diagram row, first-then sequence, carrier section, curriculum, scale label, stage sequence, or coarse-grained view supplies none of these. Then test holon or aggregation use only when a named relation or structure pattern defines it; when the level concerns what two models permit for one inquiry, use B.5.MR. Otherwise test characteristic or scale, ordinal classification, organization scope, Work scope, evidence scope, publication grouping, or ordinary source-label non-use. |
| `tier` | Test deployment, service, organization, classification, aggregation, and publication meanings. When the sentence makes one of those claims, use the pattern that defines or tests it; `tier` itself is not the ontology. |
| `stack` | Test signature or slot construction, relation set or relation chain, architecture or control arrangement, aggregation arrangement, virtualization arrangement, deployment arrangement, publication-section ordering, or ordinary source-label non-use. A stack is not architecture by itself. |
| `ladder` and `rung` | Recover the arrangement and the meaning of a position within it. Pearl’s ladder separates three classes of causal questions under C.28:4.1. For a claimed ordering, choose and justify the comparison in C.29.PO. A class required by an external policy uses that policy’s stated conditions. |
| `degree`, `grade`, `rank`, `hierarchy`, `scaleless` | What does the word let the reader determine here? In a simple undirected graph, a node’s *degree* counts the edges meeting it. For a *grade*, *rank* or *hierarchy*, find the rule that assigns a class or orders the elements (C.29.PO:4.3). In systems thinking, *scaleless reasoning* can mean following a connection across the scales the question calls for (C.39.SA:4.1). For a method used independently at several sizes, or a model transformed under physical rescaling, see C.29.PO:4.4. A source that distinguishes *cross-level* for positions on one axis from *cross-scale* for interactions between axes uses its own definition of those axes. |
| `block` | Test module or interface, selected structure or structural view, function or transformation flow, mathematical lens or coarse-graining, evidence, causal use, gate, and decision meanings. |
| `expert` | In MoE-like prose, first test submodel, subholon, specialized transformation, path-selection relation, candidate-selection relation, ordinary wording, or source-label non-use. If claim-bearing wording still means only “role,” use `E.10.ROLE`; then recover independently any local system-role kind, separate System-classification judgment, obtaining assignment, performer System, Work occurrence, complete F.6 basis only when assignment-bound Work attribution is at issue, responsibility or authority relation, or another subject relation. Infer none from `expert`. |
| `cache` | Test module-interface, flow buffer or path, state or currentness, capacity characteristic, latency characteristic, memory characteristic, reuse characteristic, source-currentness, publication cache, temporal-aspect or rate-band claim, authored temporal-claim adequacy, or ordinary source-label non-use. |
| `router` | Test path selection, flow relation, transformation function or selection function, module-interface relation, candidate selection, decision, ordinary label, local system-role kind, separate System-classification judgment, obtaining assignment, or Work only when that claim is being made. |
| `gate` | Test constraint-validity record or gate-decision record, gating function, path selection, flow relation, publication label, or ordinary source-label non-use. A source label `gate` is not gate passage. |

#### C.30.STRAT:4.4 - Choose by recovered meaning

C.30 placement does not decide the recovered meaning. After recovery, use the rule that defines, constrains, or tests the object or claim.

#### C.30.STRAT:4.5 - Worked cases

| Wording | Repair |
| --- | --- |
| `The module layer is stable.` | Find out what the maintainer wants to keep stable. If clients must work across a replacement, compare the old and new contracts at the module boundary against the operations those clients use. If the author means that the same diagram has been published for two releases, compare the two diagram editions. Use only the matching pattern: for example `A.6.M`, `C.16.P`, `C.29`, `C.2.P`, `A.19.SPR`, `A.3.3`, `C.27.TA`, or `C.27`. |
| `The expert routes the token.` | In mixture-of-experts prose, first test submodel or subholon, specialized transformation, path selection, architecture-to-flow relation, candidate selection, ordinary wording, or non-use. Only an unresolved claim-bearing use of *role* opens `E.10.ROLE`; any system-role kind, classification, assignment, performer, Work, responsibility, or authority claim must be established independently under its pattern. |
| `The cache proves the architecture scales.` | Recover the cache's subject, the scaling claim and grounds appropriate to that claim. A formal bound may follow by derivation under stated assumptions; empirical performance and named assurance claims need their own grounds. Use only the corresponding domain, measurement, evidence or assurance branch. |
| `The LCA upper layer guarantees safety.` | First decide whether `layer` names a control relation. If so, C.30.LCA records the relation, participant meanings, rate band, and relevant locality or model-use boundary. Safety, evidence, assurance, dynamics, temporal, and gate claims remain separate. |
| `The architecture description places service logic in the application layer.` | Recover the description's declared viewpoint or model-kind convention and what `application layer` means there. It may be a useful grouping in the description. State separately any claim that the described system itself has an obtaining layer, dependency, module, control, or flow relation; neither the diagram position nor architecture-description conformance establishes that world-side claim. |
| `Our operating model has strategic, coordination, and execution levels.` | To decide who can reassign work, inspect the delegation between the roles. To decide which shifts a dispatch rule permits, compare models of that decision. A disciplinary model may permit either shift while a site's standing instruction permits only the early shift. The latter is a more concrete model for that choice under B.5.MR. Staff at several ranks can use the very same rule. To establish when one order was actually dispatched, inspect the occurrence. If the three terms only name sections of a document, use them as headings. |
| `This gate selects the winning architecture.` | A neural-network gate or router uses `A.6.F` or E.18; an internal-constraint result uses A.20; a project gate decision uses A.21; a selector-facing set-result declaration uses G.5, while a local choice among already available options uses C.11. The label alone decides none of these. |

#### C.30.STRAT:4.5a - Filled repair note

For `The cache proves the architecture scales`, do not hide the split inside one formal record. Read it as three candidate claims:

1. `cache` may name a state-bearing module, interface arrangement, flow buffer, or ordinary source label; the sentence does not yet decide which;
2. `proves` needs grounds appropriate to the claim: a formal derivation under stated assumptions, support for an empirical claim, or the argument required by a named assurance use. Retain proof wording only within the established scope;
3. `scales` requires a characteristic and bearer, comparison or scale construction, architecture scale-preference claim, or mathematical-lens use.

The note can remain compact:

```text
StratificationSourceLabelRepairNote:
  sourceLabel: cache
  boundedTextSpan: “The cache proves the architecture scales.”
  recoveredObjectRelationOrClaim: cache meaning unresolved; proof and scale are separate claims
  sourceUseDisposition: keep cache as a source label until its relation or bearer is known
  patternRef?: A.6.M, A.6.F, E.18, A.19.SPR, or A.3.3 for the cache;
    the domain rule for a formal claim; C.16.P or C.31.ASAP for a scale/comparison question; C.29 only for unresolved mathematical formulation, transfer or reliance; A.10/G.6 for replayable source use or B.3 for named assurance
  repairedWordingOrDemotion: “Identify what ‘cache’ names, the scaling claim and the grounds that support it.”
  admissibleUse: start the three-way investigation
  stopOrReturnCondition: return for the missing cache meaning, scaling basis or claim-specific grounds; finish with the supported result
  blockedOverread?: the source's proof-and-scale claim remains unsupported while its subject, scaling basis or required grounds are unresolved
  remainingReaderUse: state the smallest result for each recovered claim, or keep ordinary source wording
  disposition: reduced-use-cue; direct-pattern-use only for claims being examined
```

The questions can be resolved separately. Recovering the cache referent does not establish the scaling claim; a sufficient answer to one question remains usable within its boundary.

For a formal result, suppose a memoizer processes requests one at a time, starts with an empty cache, uses exact input keys for a pure deterministic function `f`, stores each computed result, and retains all entries. On a hit it returns the cached value without calling `f`; on a miss it calls `f` once and stores the result.

These steps preserve the invariant that, after each request, the cache contains `f(x)` for every input seen so far. Therefore `N` requests with `k` distinct inputs cause exactly `k` calls to `f`. This derivation can finish that mathematical question without measurement or an assurance record.

Eviction or state-dependent outputs change the premises and require a different argument. The result alone predicts neither wall-clock speed nor the behavior of an implementation that has not been shown to satisfy the premises.

#### C.30.STRAT:4.6 - Lowering and reopen conditions

A repair remains usable while its source meaning, applicable rule and conclusion remain clear for the intended use. Reopen or narrow it when the label begins carrying another relation or claim, the object becomes clear and makes this detour unnecessary, the interpretation was chosen from word similarity rather than evidence, or the repair still fails to answer the receiving question.

Use ordinary wording or quotation when that is the intended result. Narrow or block a stronger use when its needed object, rule or support cannot be recovered; an adequate answer needs no invented next action or return condition. Include a blocked overread only when it passes F.19's plausible-reader test.

