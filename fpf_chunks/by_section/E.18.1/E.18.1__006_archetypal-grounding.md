---
chunk_kind: "child"
pattern_id: "E.18.1"
pattern_title: "P2W Problem-to-Work Carry-Through"
section_id: "E.18.1:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/E.18.1/E.18.1__006_archetypal-grounding.md"
commit_sha: "0ddb71c2e35f03633dfeccb6be32635bbc7c81ad"
heading_path:
  - "E.18.1 — P2W Problem-to-Work Carry-Through"
  - "E.18.1:5 — Archetypal Grounding"
line_start: 119898
line_end: 120005
dependencies:
  - "A.15"
  - "A.15.PROD"
  - "A.19.CPM"
  - "A.19.SelectorMechanism"
  - "A.20"
  - "A.21"
  - "A.3.1"
  - "A.3.2"
  - "A.3.4"
  - "A.6.0"
  - "A.6.1"
  - "A.6.P"
  - "A.6.P.WMR"
  - "A.6.RCD"
  - "A.6.REL"
  - "C.16"
  - "C.18"
  - "C.19"
  - "C.22.2"
  - "C.29"
  - "E.11.PUA"
  - "E.11.PUR"
  - "E.18"
  - "E.18.3"
  - "F.17"
  - "F.18"
  - "F.8"
  - "F.9"
  - "G.11"
  - "G.2"
  - "G.5"
  - "G.9"
  - "U.Mechanism"
  - "U.Method"
  - "U.MethodDescription"
  - "U.Signature"
keywords:
---

### E.18.1:5 - Archetypal Grounding

#### E.18.1:5.0 - Seal-failure carry-through

A maintenance team has an accepted `ProblemCard@Context` for recurrent seal failure. It records the operating conditions, the distinction between thermal deformation and material degradation, and the observations that would challenge that distinction. The team uses E.18.1 because diagnostic-method selection, repair planning, dated repair work, interpretation of the post-repair measurements, and return after a changed diagnosis all depend on preserving these accepted problem-side distinctions.

E.11.PUA may help the team inspect and apply one diagnostic-pattern candidate inside this flow. Its result might be one fit finding or one diagnostic method-selection input. That smaller result does not replace the accepted problem material, the repair plan, the repair work, or the later interpretation and return relations.


In System-facing work, an accepted problem-side record may lead toward method choice, planning, performed work, result records, and result measurement. In Episteme-facing work, the same record may lead toward a `U.Signature(profile=FormalSubstrate)` declaration, mathematical-lens use, description, publication, evidence, or gate-related claims. Both uses ask the same P2W question: which FPF kind or relation can carry the next claim being made?

| Archetype | System-side grounding | Episteme-side grounding |
|---|---|---|
| Working situation | A manufacturing team accepts a problem card showing that a fabrication issue is caused by a missing functional constraint. | A research team accepts a problem card showing that two descriptions may be almost the same only under a declared `U.Signature(profile=FormalSubstrate)`. |
| Failure | The team treats the principle scheme as method selection, work plan, performed work, and acceptance evidence at once. | The team treats mathematical equivalence as real-world identity, measurement validation, evidence, and decision claim. |
| Repaired use | The team carries one accepted claim and separates method comparison from one exact `A.15.2 U.WorkPlan`. That WorkPlan's declaration-local planned-filling content may carry the Method, window, intended performer and kind conditions, evidence-reference pins, freshness requests, and planned constraints; a needed row is cited only through the exact WorkPlan edition and its local-content locator. The team separately records references to dated `U.Work` occurrences while keeping those records as separate epistemes, and unpacks result relations; it writes a compact note only when replay matters. | The team separates mathematical-lens use, `U.Signature(profile=FormalSubstrate)`, bridge, measurement, evidence, and provenance relations, and keeps equivalence bounded by the declared formal relation. |

#### E.18.1:5.1 - Worked slices

Each slice shows only the P2W contribution: the carried distinction, current question, pattern that answers it, independently obtained result or blocker, and next continuation or stop.

1. **Thin first-principles start.** The accepted card says that a conserved structure, not one more tuning defect, matters to the next decision. The current question is a mathematical-lens question, so the practitioner applies `C.29` and carries its lens-use result or stop. A separate declaration question goes to `A.6.0`; method selection waits for its own question and participants.

2. **Planning from a selected-enough method.** The carried distinction constrains planning and the current question asks for a plan. The practitioner applies `A.15.2` and carries the plan result returned there. Any compact P2W note cites that result and the problem-side claim it preserves; the plan keeps its own content and authority.

3. **Performed work and a positive store-change connection.** The carried claim makes actual population of the artifact-store partition material to the next release question. The current question asks whether `ReleaseBinary12_BuildWork_2026-07-21T0900_0912` is connected to `ArtifactStorePopulationTransformation_12`. `A.15.1` and `A.3.4` identify those two participants, and applying the BuildOps work-to-change predicate yields positive assertion `BuildWorkPopulatedStore-12`. P2W carries that assertion and continues to the separate release question; if the defining pattern instead yields a blocker, P2W stops there. It does not recreate the predicate test, performed-application proof, or negative-claim rule.

4. **Result interpretation without a generic result.** The sentence *the work result proves the approach worked* leaves the result question unresolved. Apply `A.6.P.WMR`; carry each concrete returned claim or blocker on its own continuation. No returned item becomes a generic result or production value merely because the source used the word *result*.

5. **Functional explanatory order.** A source diagram places formal declaration, principle framing, mechanism, normalization, method selection, planning, performed work, and measurement in one readable order. Treat each as a possible question, apply its defining pattern only when that question is current, and carry the separate returned values or stops. Display order supplies no project sequence or authority.

6. **Interface split before P2W use.** A source says a port-throughput limit makes a solution feasible after integration. Ask the module-interface question through `A.6.M` and the selected transformation-flow question through `E.18`. Planning, work, evidence, gate, function, and architecture cues remain stopped until their own questions are stated. P2W carries only the result or stop that matters to the current decision.

7. **Measurement returns to planning.** A source says one work occurrence produced telemetry and an artifact. `A.6.P.WMR` first returns the distinct artifact, telemetry, production, or unsupported results needed by the case; P2W keeps separate continuations. If a later `C.16` result and `G.11` currentness result change the reference plane used by planning, reopen only the planning, method-comparison, or problem-side continuation that relied on it. The earlier dated Work occurrence is not rewritten.

8. **Pump 14 pressure adjustment; positive continuation after an earlier stop.** The carried distinction makes the relation between `W-P14-ADJUST-1010-1020` and `T-P14-PRESSURE-RISE` material. In the earlier case record, no current predicate could state that connection, so applying the defining work-to-change pattern yielded `missing-governor` and P2W stopped.

   In the current record, each precise performer has an independently established A.13 core and A.15.1 has independently admitted the Work. Because this record also carries exact assignment-bound attribution, F.6 afterward establishes that relation for each claimed contribution under that performer's obtaining assignment. That basis and the `P14-REL-2026` application support the positive `AdjustmentWorkCausesPressureRise` result; P2W carries the result without reconstructing the agency, Work-admission, assignment-attribution, transformation, or causation proof.

   The separate claim that `PC-P14-PRESSURE` guided `WP-P14-2026-07-15` still has its own `missing-governor` result and stays stopped. Later measurement and decision questions remain separate.

#### E.18.1:5.2 - Additional worked situations

| Situation | P2W application | What changes |
|---|---|---|
| First-minute use | A practitioner has an accepted `ProblemCard@Context` and the sentence "the cooling fixture violates the heat-flow invariant." State the accepted card, carried claim, decision or use needing the answer, and next practical question in conversation. Add a compact note only when a recipient or a later operation must recover the path. Then name the pattern whose Solution answers the question and the result it must return, or state the stop. | Apply `C.29` to the preserved structure, lost structure, payoff, declared use, and stop condition. A later formal-substrate declaration under `A.6.0` is separate; neither continuation selects a method or writes evidence. |
| Diagram and approval note in the same source publication or source-use record | The same source publication contains a diagram, a test photo, and a manager note saying "approved." Keep P2W focused on the claim carried from the accepted problem card. | Diagram cue, evidence-looking cue, and gate-looking cue are separated by relation recovery; conversational use or the compact note keeps only the carried claim and current direct relation. |
| Principle story without accepted problem-side record | A source has an inspiring principle story but no accepted `ProblemCard@Context`. | P2W stops before it begins; the source remains a reduced-use cue until `C.22.2` or the problem-side pattern named by value accepts a problem-side record. |
| Acceptance claim with and without a current acceptance rule | For `Fixture-42`, the project-local predicate-definition episteme `ThermalTestAcceptanceRelations` defines when a named fixture is accepted under a named criterion set for a named campaign. Its ClaimContent says that `Fixture-42` is accepted under `CriterionSet-T7` for `Campaign-T7`. `CriterionSet-T7` requires a leak rate at most `0.5 mL/min` and a mounting offset of at most `0.2 mm` from the mounting face. The identified run on `Fixture-42` reports `0.3 mL/min` and an offset magnitude of `0.1 mm` from that face. Suppose the qualified setup warrants absolute errors of at most `0.05 mL/min` and `0.03 mm` for these readings under the test conditions. Even the upper bounds, `0.35 mL/min` and `0.13 mm`, meet the two requirements. P2W can carry this bounded acceptance claim for `Campaign-T7`. In the earlier dashboard record, only a green `accepted` label exists, the offset was measured from the wrong reference plane, and no current rule defining acceptance can be recovered. | Apply that acceptance rule in the positive case. In the earlier case, return `A.6.RCD missing-governor` because no current pattern or project-local rule defines the claimed acceptance relation. Independently repair the measurement: if the correctly referenced measurement is unavailable, return `missing-information`; once current facts support applying the rule, carry its positive or negative result. The label establishes no acceptance, and `C.25` does not define a universal acceptance rule. Any ownership, maintenance, responsibility, or authority claim remains separate and needs its own obtaining relation. |
| Changed unit after source-currentness repair | Later source-currentness repair changes only the unit and reference plane used by the planning constraint. | P2W reopens all applications dependent on that unit or reference plane, including their dependent joins; the earlier dated `U.Work` occurrence is cited, not rewritten. |
| Clinical differential carried into care planning | An accepted problem card distinguishes an adverse treatment effect from progression of the underlying condition. Diagnostic-method choice, care planning, performed clinical work, and outcome interpretation all depend on retaining that distinction. | The practitioner applies the clinical DPF and direct work, evidence, and measurement patterns. The problem-side claim does not grant permission to treat; a changed observation reopens the diagnostic continuation before any dependent plan, permission, or work-entry relation. |
| Learning difficulty carried into teaching and assessment | An accepted problem card distinguishes missing recall from a wrong conceptual model. Teaching-method selection, session planning, performed teaching work, and later assessment depend on that distinction. | Use an applicable assessment to distinguish recall from a mistaken model. To credit the learner's choice, establish what the task, tutor or tool supplied and what the learner recognized and chose. Compare earlier and later observations of what the learner actually recognized and chose, taking account of the assistance available and used on each occasion. A difference across comparable tasks can support a claim of changed capability for the range of work and conditions those observations cover. An inquiry confined to today's performance can stop there. Reopen the affected problem or method if the assessment challenges the distinction. |
| Near-sameness under a formal declaration | A mathematical near-sameness claim preserves heat-flow structure but loses deformation factors outside the model. | The practitioner applies `C.29` for mathematical-lens use. Apply `A.6.0` separately only when the signature's subject, ranged value, and `FormalSubstrate` profile can be named; otherwise keep the signature wording as a stopped cue. P2W preserves the accepted claim across those continuations without settling empirical truth or granting permission to start work. |
| FPF relation rule changes after a P2W use | Reapply the guidance recorded for the earlier use and re-evaluate the independently identified relation result under its own predicate or test and current facts. When relation-occurrence identity is current, apply `A.6.REL` only after that judgement. If the result changed and a later continuation relied on it, record the changed result, what still follows, what no longer follows, and the smallest continuation to reopen. | Age alone does not validate the earlier use. Replay it with the current facts; only the changed relation and dependent continuation reopen. |
| Relation selection would over-select from one phrase | A source says "the new port contract proves integration readiness." P2W splits module-interface relation, `E.18` transformation-flow relation, a dated `U.Work` occurrence, evidence cue, gate cue, and architecture-description cue. | Only the relation that changes the P2W application being made is written; the remaining readings stop as named cues until their relations and participants are stated. |
| Formal claim loses payoff | A `U.Signature(profile=FormalSubstrate)` declaration preserves a neat invariant, but no practical payoff or downstream stop condition can be stated for the accepted problem-side record. | The mathematical phrase lowers to a reduced-use cue; P2W does not justify method selection, evidence, gate, or `A.15.2` planning from mathematical prestige alone. |
| Result source-use relation becomes stale | A result-looking source-use relation or publication cue is later replaced by a fresher source-use relation with a different artifact reference and measurement reference. | The practitioner applies `A.15.4` appearance-based reliance repair before continuing P2W; stale result wording cannot continue as evidence, acceptance, or quality evaluation. |

#### E.18.1:5.3 - Pilot examples for transformation-flow structures and networks

Distinguish three cases in the examples: several valuations or path slices of one TFS; one parent-relative internal `SubflowRef`; or an E.18.NET network of independently identified TFS or nested-network members connected by already-obtaining cross-boundary relations. A diagram, common product, display order, shared Work or source wording decides none of them.

For one TFS, every valuation uses E.18:5.2’s resolved connection/cut domain while retaining the same A.22 selection O/R/C/F. A new actual application or selected relation occurrence first reopens that identity.

In a network, each member retains its boundary. Keep Work, actual transformations, valuations, position bindings and any `DesignRunTag` at their respective leaf TFSs. Cross-flow occurrences retain their defining predicates, signatures, participant order and endpoint bindings. Membership is acyclic; feedback relations may cycle when their own rules permit it.

Use a pilot to check the carried object's exact member-local position, the direct relation that crosses a boundary when one exists, and every dependent member or continuation. When two branches use the same changed calibration, the pilot covers both branches and their join; the first detected slice is only an address into that work.

| Pilot | P2W use being made | What it tests |
|---|---|---|
| Coffee service TFS | Accepted `ProblemCard@Context PC-COFFEE-SERVICE-17` keeps the service-temperature and throughput problem visible while each next claim opens separately: `C.29` returns `CoffeeHeatMassBalanceLensUse-17`; `A.6.0` returns `CoffeeFormalSubstrateSignature-v3` only for its declared subject and ranged value; `A.6.1` returns `CoffeeBrewHeatTransferMechanism-v2` and exact application bindings; `A.19.UNM` returns `CoffeeTemperatureNormalization-v4`; `A.3.1` returns `CoffeeBrewMethod-v5`; `A.15.2` returns `CoffeeShiftPlan-17`; `A.15.1` returns dated `CoffeeBrewWork-17-0815`; `C.16` returns the temperature and throughput measurements; and `G.11` reopens only a continuation relying on the changed source, normalization, Method or measurement. Treat them as positions or continuations of one TFS only while every use resolves to that same selected structure and its selected internal relation occurrences, resolved through their E.18 connection positions. | A signature supplies no mechanism or Method; a plan supplies no Work; telemetry supplies no measurement result until `C.16` applies it; another valuation or slice does not mint another TFS; refresh changes only the relation that relied on the changed value. |
| Compiler design and run | Compiler preparation/build, later compiler use, release assurance and product operation retain independently identified TFS values when their boundaries, Work or change cadence differ. Release-assurance use, launch-gate use, reproducible-build currentness and `G.11` source-currentness remain separate claims. Select an E.18.NET network only after the source-use, production/inception, operation-application, evaluation or other cross-member occurrences and endpoint bindings independently obtain. | No collapse of build, run and product Work; no giant flow; no universal `produces`/`uses` edge; local `DesignRunTag`; and no transformation, production, gate or currentness result from a build arrow or intended realization. |
| TAMP and MPC robotics | Method selection and `A.15.2` planning may be revised under a declared progress or budget condition before performed Work. That planning/replanning cycle may be one TFS valuation or path-slice family when the structure identity is shared; separately selected development, controller-execution and evaluation flows require E.18.NET and cross-member relations. | Branching and cycles without a fixed work procedure; a prospective launch decision remains distinct from later dated Work; and feedback cycles do not make membership cyclic. |
| AutoML and QD | Method selection retains alternatives from a declared front or archive as a `Shortlist`, or as a `RankedShortlist` under an admissible order (G.5:4.4b–4.4e). The result preserves the source reference, comparison basis and ordering, with comparator and descriptor editions pinned. If generation, evaluation and deployment are independently selected flows, relate them only through direct occurrences in E.18.NET. A changed descriptor, comparator or retained-set relation reopens only the dependent selection or publication continuation. | Set-return discipline, comparator currentness, no hidden scalarization, retained-set refresh, and no evaluation label used as a universal edge. |
| Freshness or physical-transport case | Work planning and performed Work depend on freshness windows, transport relations, units, reference planes and source-currentness. A detailed internal route remains a `SubflowRef`; independent transport and use flows require a network. | No implicit `latest`, no unbridged unit or plane comparison, exact member boundary, and the full dependency closure, retaining independent uses. |
| Integration under module-interface constraints | After assembly, a result phrase may say *role enactability* under module-interface constraints or may point to evidence, a gate, architecture, function-like wording, or a Work relation. | Treat *role enactability* as unresolved wording and apply E.10.ROLE; then recover the local system-role kind and classification, assignment occurrence, direct participation or functioning relation, ordinary non-use, or exact missing governor that the current claim needs. Recover module-interface, evidence, gate, architecture, and Work claims separately under their own patterns; route claim-bearing function-like wording through A.6.F. |
| Tool-product-use network | One member contains dated tool-building Work, actual substrate changes, and only the local A.15.PROD production-work, inception, or completion claims that are current; another member uses the admitted tool through an operation-application or subject-use occurrence. In the concrete chain, a later member may use that tool to make a chair and another may use the chair as context for writing a text. Every current A.15.PROD claim and every direct tool-use or context relation must pass the test defined for it. | The same carried object may occupy a run-result, design-side input, tool, context, or constraint position in different members without changing kind. Source and use relations, together with the local A.15.PROD claims, connect members; a design tag, result label, or adjacency does not. |
| FPF pattern development and use network | One member carries exact drafting or repair Work and episteme-edition changes; quality evaluation, publication projection, admitted publication, later application to another EntityOfConcern and use-found evaluation remain separately identified values or members when independently selected. An evaluation member may return a defect through exact source-use, evaluation and change relations to the dependent development continuations. | Development, publication, application and evaluation remain separate; evidence stays outside practitioner prose; repair identifies the exact development object and applies the pattern for its change, rather than treating the publication as acting or every edit as production. |

#### E.18.1:5.4 - Filled P2W carry-through notes

These examples show how to fill and replay the compact note in `4.1`.

**Cooling-loop mathematical-lens continuation.**

| Compact note field | Filled value |
|---|---|
| Accepted problem card reference | `ProblemCard@Context PC-COOL-017`, accepted for a cooling-loop stabilization problem. |
| Carried problem-card claim | The observed deformation is not one more tuning defect; the later method-comparison use relies on preserving the conserved heat-flow structure. |
| Receiving use | Determine the mathematical-lens result needed before any formal-substrate declaration or method comparison. |
| Next practical question | Which structure is preserved, which is lost, and where does the heat-flow lens stop? |
| Applicable pattern | `C.29` Mathematical Lens Use. |
| Result written and use it answers | For a candidate loop regime with 100 W supplied, 100 W removed and no other energy exchange, the energy accumulation rate is 0 W. If removal falls to 90 W with the other premises unchanged, the rate becomes +10 W and that regime cannot be steady. Either balance leaves the spatial temperature profile open. Use the result to compare net heat rates, and return to the spatial model or suitable observations for deformation. |
| Local non-overread | Method comparison waits until comparator, measurement, and candidate-set relations are named. A later `A.6.0` signature declaration is a separate continuation. |

**Port-throughput continuation split.**

| Compact note field | Filled value |
|---|---|
| Accepted problem card reference | `ProblemCard@Context PC-PORT-008`, accepted for an integration-throughput problem. |
| Carried problem-card claim | The port-throughput constraint affects integration, but the source phrase does not decide which module-interface, transformation-flow, planning, work, evidence, gate, or architecture relation is current. |
| Receiving use | Make the current module-interface relation and selected transformation-flow structure inspectable without inferring readiness. |
| Next practical question | Which relation are you stating now? |
| Continuation 1 | Apply `A.6.M` and write the exact module-interface relation for the port contract. |
| Continuation 2 | Apply `E.18` and identify the selected transformation-flow structure and the exact interface-bearing position or binding used by the current question. |
| Stopped cues | Apply `A.15.2` only if a planning constraint is being stated. Evidence, gate, and architecture cues remain stopped until their direct relations are current. |
| Local stop | No readiness result, granted permission, performed-work claim, evidence verdict, or gate decision follows from the port phrase by itself. |

