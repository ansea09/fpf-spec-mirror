---
chunk_kind: "child"
pattern_id: "B.1.5"
pattern_title: "Gamma_method - Order-Sensitive Method Composition and Work Enactment"
section_id: "B.1.5:5"
section_title: "Archetypal Grounding — Worked Slices"
source_path: "FPF-Spec.md"
output_path: "by_section/B.1.5/B.1.5__006_archetypal-grounding-worked-slices.md"
commit_sha: "b3afa1ddf451abe2dcc66e17bc6af88a787ced43"
heading_path:
  - "B.1.5 — Gamma_method - Order-Sensitive Method Composition and Work Enactment"
  - "B.1.5:5 — Archetypal Grounding — Worked Slices"
line_start: 46999
line_end: 47076
dependencies:
  - "A.1"
  - "A.15"
  - "A.15.1"
  - "A.15.2"
  - "A.2"
  - "A.2.1"
  - "A.22"
  - "A.22.CGUS"
  - "A.3.1"
  - "A.3.2"
  - "A.6.0"
  - "A.6.RCD"
  - "A.6.REL"
  - "B.1"
  - "B.1.4"
  - "B.1.5"
  - "B.1.6"
  - "B.2"
  - "B.3"
  - "C.13"
  - "C.2.1"
  - "E.10"
  - "E.24"
  - "E.24.PUB"
  - "E.24.UK"
  - "F.6"
  - "G.5"
  - "U.Signature"
  - "U.Work"
keywords:
  - "A.6.RCD claim disposition"
  - "assurance hooks"
  - "capability continuity"
  - "composite-Method boundary account"
  - "method composition"
  - "method relation structure"
  - "method/work granularity"
  - "methodPartOf"
  - "order-sensitive method"
  - "submethod"
  - "typed join"
  - "work enactment"
---

### B.1.5:5 - Archetypal Grounding — Worked Slices

#### B.1.5:5.1 - Manufacturing Recipe

`AssembleFrame`, `InstallMotor`, `AdaptMotorConnector`, `RunFunctionalTest`, and `BuildAndVerifyPumpUnit` are `U.Method` values already identified under A.3.1; the last is now the candidate for a composite-method qualification. The four participant-determined occurrences `methodPartOf(AssembleFrame, BuildAndVerifyPumpUnit)`, `methodPartOf(InstallMotor, BuildAndVerifyPumpUnit)`, `methodPartOf(AdaptMotorConnector, BuildAndVerifyPumpUnit)`, and `methodPartOf(RunFunctionalTest, BuildAndVerifyPumpUnit)` obtain because the stable whole construction rule names each contribution.

Every already admitted connector-adapter alternative may stand in `methodPartOf` simultaneously; one Work occurrence selecting an alternative does not toggle those atemporal occurrences. Removing a contribution from the construction rule, adding a new admitted alternative, or changing a required order, join, whole result, or boundary outside the declared variations identifies another whole Method.

For this use, say: the installed motor must provide the harness-installed condition required by functional test; when the supplier connector does not provide it, `AdaptMotorConnector` must provide the conversion before test; adapter failure stops the whole before test.

In this one use, `PumpInstallBeforeTest` and `PumpConnectorAdapterJoin` are labels for local compound claim content in the `PumpBuildCompositionDescription-v1 : U.MethodDescription` episteme under A.3.2 and C.2.1, not relation-kind names or occurrence designators. Naming the order `precedesInMethod` would still leave the author to establish what the installed motor must supply for the test ([§4.2](https://fpf.tools/B.1.5:4.2)).

If several pump-family uses need the same parameterized rule, A.6.RCD can identify a reusable predicate-definition episteme. Only a later named receiver that needs stable occurrences can justify evaluating a derived-kind candidate under E.24 and E.24.UK.

The composite qualification additionally requires the candidate's generic participants, applicability, preconditions, accepted inputs, final effect, preserved conditions, exposed start and abort interactions, encapsulated calibration interaction, failure routes, and reidentification rule. A list of the five names or an arrow diagram establishes none of these facts.

`PumpUnitBuildWork-2026-07-29` may enact the whole through one `enactsMethod` occurrence without four corresponding work parts. If a separately admitted `MotorInstallationWorkPart-2026-07-29` exists, it enacts `InstallMotor` only through its `enactsMethod` occurrence. Resource use, test telemetry, the produced pump unit, acceptance, and evidence remain under their subject patterns.

Start instead from the bench operator's functional test. Which procedures need the operator to run it? The build instructions require the test before release. Suppose the repair manual admits the same test to demonstrate restored service. Its acceptance decision uses the time to reach the required flow as well as the flow subsequently sustained. A warranty desk that accepts a copy of the certificate can use that result without running the test. The first two procedures give reasons to examine the test's design. If the test conditions and definitions meet both procedures’ requirements, a record of elapsed time and sustained flow can answer both. Keeping only the factory's steady-flow pass mark would leave the repair decision open. If the bench cannot measure the elapsed time, the repair decision still needs a timing observation. The repair team must obtain a suitable measurement or choose another admitted test.

#### B.1.5:5.2 - Emergency Intake

`RegisterPatient`, `AssessVitals`, `ClassifyUrgency`, and `RouteToCare` are independently identified Methods. For a one-off protocol review, the practitioner may state two local claims in ordinary language: the intended vital-sign result meaning of `AssessVitals` must satisfy the admitted input meaning of `ClassifyUrgency`; and the declared triage rule decides which admitted urgency category holds from the declared vital-sign conditions and, when the protocol uses them, the declared symptom conditions, then maps that category to one compatible `RouteToCare`.

For each admissible input, does the rule resolve even overlapping conditions to one admitted urgency category and map it to one compatible route? Return a demonstrated defect for repair. Missing observations can leave this patient’s route undecided even when the rule passes. In the review withhold that particular routing conclusion until a permitted route is established. Neither local claim admits `MethodResultPreconditionRelation` or `MethodDispatchRelation`.

The two claims can finish this protocol comparison. If the receiving question instead needs a selected `U.Structure`, recover all four A.22 discriminators: constituents, independently obtaining relation occurrences, applied constraints, and use frame. The local claims cannot be relabelled as relation occurrences. Identify dated selection Work only when that occurrence is asserted, and a separate result episteme when the judgment must persist.

The local claims leave composition open. No reusable whole action, complete precondition-to-result boundary, response to every guard conflict, or whole reidentification rule has been established. Return to [§4](https://fpf.tools/B.1.5:4) before treating the local comparison as an account of one reusable Method.

A wall poster may be a carrier bearing an expression that conforms to a publication form. A `U.MethodDescription` edition is the claim-bearing episteme conveyed by the expression; a publication occurrence makes that edition available to an audience for a bounded use.

For intake Work, recover each performer through A.13 and admit the Work independently through A.15.1. Only if this comparison also consumes which assignment covered that Work should it separately check the A.2.1 occurrence and obtaining F.6 attribution; capability or admission claims consumed by entry remain separate. None of these facts is a Method part.

If a later hospital protocol first identifies an A.3.1 Method such as `EmergencyIntakeMethod-v4` with the missing whole semantics, B.1.5 can test its composite-method qualification. Neither a poster, the one-off comparison, nor a later selected structure turns into that Method.

#### B.1.5:5.3 - Learned Model Pipeline

A neural-network pipeline may describe feature extraction, embedding, attention, retrieval, ranking, and explanation generation. Some blocks may be formal substrate or mechanism material, some may be constituents of a `U.MethodDescription`, and some may be recovered as `U.Method` values.

After the candidate whole represented by the pipeline and every claimed part have been independently identified as A.3.1 Methods, that candidate qualifies as composite only when `methodPartOf` occurrences, whole-forming claims at their A.6.RCD dispositions, an account of the accepted inputs and outputs, and a rule identifying the Method across its admissible variations are established. Include the joins, fallback routes, stops and interface decisions on which this particular pipeline depends. Where the grounds for Method composition are missing, identify what the graph does supply. It may be a MethodDescription, a mathematical lens, or an account of the mechanism. A claimed A.22-selected `U.Structure` needs its selection basis and receiving use. A diagram of the fallback registry could tell us which ranker to invoke if the first fails. The diagram relates descriptions and the registry selects a fallback. We still need the rule for what the pipeline as a whole must deliver ([§4.6](https://fpf.tools/B.1.5:4.6)).

Suppose one dated training Work enacts the pipeline Method while three independently identified transformations occur: the feature store changes, model parameters change, and the ranking index changes. Common Work, shared data, Method order, and temporal adjacency do not establish transformation parts or one composite transformation.

Without a transformation-composition governor, retain the three transformations and return `missing-governor[transformation-composition]` for the proposed three-change whole; do not call them atomic either.

#### B.1.5:5.4 - Evidence Synthesis And Publication

`CollectDatasets`, `NormalizeSchemas`, `EstimateModel`, `CrossValidate`, `DraftManuscript`, and `EvidenceSynthesisAndPublication-v3` must first be A.3.1 Methods. B.1.5 can qualify the last as composite only when every claimed `methodPartOf` occurrence obtains and its whole-forming claims and constraints pass A.6.RCD's lightest sufficient disposition.

In ordinary language, the intended result of `NormalizeSchemas` must satisfy the admitted input meaning of `EstimateModel`; legacy datasets may require adapter Methods; `CrossValidate` may be a critical cutset for later assurance; and a provenance condition may be a precondition of `DraftManuscript` before publication Work begins.

A paper draft, workflow diagram, repository, or notebook may be a claim-bearing episteme, a representation, or a carrier; its form does not make it the Method. Publication Work is `U.Work`. Compute, storage, reviewer time, artifact production, release, and acceptance stay with their subject patterns.

`EvidenceSynthesisInterfaceDescription-v3 : U.MethodDescription` states that the Method exposes `Submit()` and `ReleaseArtifacts()`, forwards `CrossValidate.Folds(k)`, and encapsulates ad hoc scrubbing utilities. A submitting researcher can use this boundary account to distinguish supported calls from internal operations.

For the published account, `EvidenceSynthesisMethodsPage-2026-07` is the digital carrier of an ordered-text expression of that edition. `SubmittingResearchersAudienceDeclaration-v1` identifies the authorized submitting researchers; `SubmissionAndArtifactReleaseUse` states the supported submission and artifact-release operations, their conditions and any needed stronger-use boundary. If the selected `SubmissionReleaseBoundaryAccountForm-v3` constrains the arrangement, check that this expression conforms to it.

E.24.PUB tests whether the same expression conveys the required claims, is recoverable from that carrier, and is available to the declared audience for that use. Its five participants and maximal continuous availability interval identify the publication occurrence. Uploading or granting access may establish that availability; an assertion of publication Work has separate A.13/A.15.1 grounds. Availability alone establishes neither actual use nor the Method's composition facts.

#### B.1.5:5.5 - Ordered Preparation And Simultaneous Performance

A music-and-dance performance can contain both kinds of fact. Venue setup, safety checks, and interface checks may need an order before the public performance starts; a failed safety check may stop the unfolding. Preserve that order when the Methods and conditions support it. It is not a level structure.

During the performance, dancing, music making, sound mixing, lighting, and stage coordination may contribute at the same time. If the project identifies one performance Work whole, it may enact several Methods through separate relations. If it identifies several Work occurrences, state which overlap. Do not rewrite these contributions as five stages merely because a production plan or review lists them one by one. Conversely, do not erase setup, cue, or handoff order merely because the overall performance is simultaneous.

The same two-way check applies elsewhere. In engineering Work, a lifecycle or product order does not prove that architecture, realization, integration, assurance, and feedback form one sequence. In operating Work, a workflow line does not serialize queues, commitments, resources, measures, and improvement. In capability development, preparation Work may precede the target Work while several target Methods contribute together during the transfer check. Preserve every continuation condition, but do not invent order among concurrent contributions.

#### B.1.5:5.6 - Which operations must the recipient repeat?

**Taking a sample.** A delivery team can accept an existing supplier’s test result or inspect the lot itself. On the inspection branch its acceptance procedure calls for sampling and uses the measured quality. Sampling in turn requires choosing locations and drawing samples there. The choice of locations tells the sampler which parts of this lot to test. These are two successive applications of [§4.1](https://fpf.tools/B.1.5:4.1). Sampling belongs to the acceptance Method even on a day when the team uses a certificate. To say what the team did that day, look at the [work performed](https://fpf.tools/B.1.5:4.5).

If the team calls selection and collection *layers*, ask which Methods each contains and what result one supplies to the other. Even an accurate measurement at the accessible edge needs a further reason to support acceptance of the whole lot. Who can change the locations if that reason fails?

Now require two independent assessments of this lot in sequence, with the first finding sealed until both finish. The second assessor must wait but must form a judgement without seeing the first finding. Whoever compares them needs both. This separates [the order from the handover](https://fpf.tools/B.1.5:4.2). A team supervising the process can check that the seals stayed intact without itself making either assessment.

**Deriving an expected answer.** The testing Method requires deriving the expected answer from the approved rule in the test programme and comparing it with the program’s actual answer. A supplier can perform the derivation. The rule says “accept 10 or above”. The program accepts 10. Copying its answer into the test would give the same verdict today. Change just the rule to “accept above 10” and the expected answer becomes rejection. Keep the old rule and change just the program to reject 10. The expected answer remains acceptance. Copying would pass both faulty combinations. A successor can reproduce the comparison only if the expected answer remains available on the terms [the Method requires](https://fpf.tools/B.1.5:4.1). If the team can order a fresh test, [who can choose its input](https://fpf.tools/B.1.2:4.3)?

