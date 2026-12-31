---
chunk_kind: "child"
pattern_id: "B.2"
pattern_title: "Meta-Holon Transition - Whole Reidentification"
section_id: "B.2:5"
section_title: "Archetypal Grounding (Worked Cases)"
source_path: "FPF-Spec.md"
output_path: "by_section/B.2/B.2__007_archetypal-grounding-worked-cases.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "B.2 — Meta-Holon Transition - Whole Reidentification"
  - "B.2:5 — Archetypal Grounding (Worked Cases)"
line_start: 49697
line_end: 49791
dependencies:
  - "A.1"
  - "A.10"
  - "A.12"
  - "A.14"
  - "A.15"
  - "A.15.1"
  - "A.19"
  - "A.3.1"
  - "A.3.4"
  - "B.1"
  - "B.1.2"
  - "B.2"
  - "B.2.2"
  - "B.2.3"
  - "B.2.4"
  - "B.2.5"
  - "B.2.P"
  - "B.3"
  - "B.5.TC"
  - "B.5.TU"
  - "C.13"
  - "C.16"
  - "C.2.1"
  - "C.29"
  - "C.30.ILC"
  - "C.32.P2S"
  - "E.24.UK"
  - "G.11"
  - "U.Episteme"
  - "U.System"
keywords:
---

### B.2:5 - Archetypal Grounding (Worked Cases)

#### B.2:5.1 - Closed-Loop Regulated System

Parts: plant, sensor, controller, actuator.

Existing-whole repair may be enough if only a sensor improved or a controller parameter changed. When feedback and supervision around an objective change, use B.2 if the receiving claim leaves a consequential question about retaining or reidentifying the existing whole.

A positive new-whole claim requires constructive relations and a governed assembly, with its boundary, external commitments, and capability envelope no longer sufficiently explained as changes of the existing whole. Designate that proposed whole and test it under the already admitted `U.System` kind.

It can satisfy A.1 only if its boundary, required connections (including any required interfaces), relevant characteristics, and identity-preservation conditions also satisfy at least one applicable governed larger-assembly construction method or rule—for example, a rule under which the regulated system can remain one constituent of a larger plant or production system. If that compatibility condition does not hold, the proposed whole fails A.1; if the needed evidence or dependency is unavailable, evaluation remains `unknown`.

These excerpts from the optional accounts apply when the plant-plus-devices configuration is already an established holon under its identity rule and the regulated system has passed the comparison and recognition tests. If this is the first constitution of a whole from a collection of devices, use the A.1 construction-and-recognition route in :4 instead.

```text
MHTTriggerProfile@Control : U.Episteme
  entityOfConcernRef: plant-plus-devices configuration
  content:
    changedFeedbackClaimRef: FeedbackClosureClaim under B.2.5
    changedObjectiveClaimRef: maintain output y near reference r
    changedCapabilityClaimRef: capability envelope after closure

HolonReidentificationRecord@Control : U.Episteme
  entityOfConcernRef: regulated control system
  content:
    existingWholeRef: plant-plus-devices configuration
    selectedTriggerProfileRef: MHTTriggerProfile@Control
    existingWholeExplanationResultRef: ClosedLoopExistingWholeResult
    resultHolonRef: regulated control system
    resultHolonKindRef: U.System
    resultHolonClassificationAssertionRef: RegulatedControlSystemClassificationAssertion
    wholeReidentificationClaimRef: ClosedLoopWholeReidentificationClaim
    changedClaimPatternLocators: A.1, B.1.2, B.2.2, C.30.LCA, A.2.2
```

The EntityOfConcern is a participant in the C.2.1 `EpistemeConstitutionRelation`; `EntityOfConcernSlot` is only the corresponding declaration-local participant meaning inside `EpistemeConstitutionRelationSignature`. The `entityOfConcernRef` field and indented content fields carry participant or claim designations in each episteme; they are not SlotKinds or participants of a new MHT relation.

The feedback assertion keeps its observation and return-influence relations and its coupling grounds under B.2.5. Any supervision or capability relations retain their identities, while the optional classification assertion retains its C.2.1 identity and does not establish world-side holonhood.

#### B.2:5.2 - Compendium Becomes Theory

A collection of results can remain a catalogue. For a first episteme constitution, establish its claim-bearing structure and interpretation under C.2.1 and apply A.1. When an established prior whole is available, compare the changed claim-bearing structure, explanatory use, and reference scheme with its identity rule through :4.2. Evidence supports the comparison; a change in evidence alone does not reidentify the episteme.

B.2.3:5.1 shows a complete constructed comparison: an existing episteme supports a narrower deployment claim, while the required conclusion needs a changed ClaimGraph and ReferenceScheme and hence a different episteme under C.2.1. The prior episteme remains usable for its narrower claim.

`B.2.3` specializes this case when the candidate new holon is to be tested under the already admitted `U.Episteme` kind. C.2.1 defines episteme constitution and identity. Use E.24.PUB when publication availability, form or carrier matters, and E.17 when a reader needs a publication face of the accepted account. Use C.2.P for unresolved source-expression or source-to-use distinctions and A.10 when a source-to-use account is needed for bounded reliance. Use G.6 when a later user must cite or replay a provenance chain, retaining the established facts, direct relations and their governors.

#### B.2:5.3 - Capability Envelope Appears

A team gains a capability with outside help. What can the same team do after that help changes?

For example, a supplier selected parts of two methods for each order. The team assembled and tested the combinations. Now it must generate them too. Set the supplier’s selections aside in the analysis. For each order, trace what each participant could still learn in time to choose (A.2.2 §2.1). If the choices leave that information unchanged, try assigning one choice to each participant for each input that participant can distinguish. Can the choices work together under every possible combination of inputs on every order? C.40 §4.11.3 shows how to find the missing distinction even when every order has a feasible combination.

With the facts alone, who can devise or revise the rule for combining parts? Try a newly permitted combination. Follow it through generation and checking. Which rule still blocks it and who can change that rule (C.40 §4.2.1)? Recover actual contributions under B.1.5.EW §4.3. Apply :4.2 to the team’s continuity under its own rule. Use B.2.4 when the capability or functioning change calls into question which whole can carry that claim.

#### B.2:5.4 - Lathe And Workpiece

On the machining order, the lathe cuts the workpiece to the specified profile. The run record identifies the turning Method used on this piece, and measurements before and after the cut establish its change in shape. These facts support both the performed Work and the transformation it produced. A mark found on a clamped piece, without that history, leaves open how it arose. B.2 becomes current when changes in the manufacturing arrangement raise a consequential question about retaining or reidentifying the existing whole.

If the comparison establishes that a new whole is needed, recover the proposed candidate—for example, a production cell with constituents, obtaining coordination and supervision relations, a governed assembly, an objective, a capability of the whole, and its reidentification rule—and show why the earlier arrangement cannot meet the receiving use while retaining its identity.

A.1 recognition additionally requires the cell's boundary, required connections (including any required interfaces), relevant characteristics, and identity-preservation conditions to fit at least one applicable governed construction method or rule under which the cell can remain a constituent of a larger production system.

#### B.2:5.5 - Same Whole, New Whole, And Lost Evidence

Replacing Pump #37's seal is an ordinary constituent change when the pump's reidentification rule admits that maintenance phase. The same pump remains the EntityOfConcern; use the maintenance, part-relation, work, transformation, and characteristic patterns and stop B.2.

For the regulated system in :5.1, recover why the prior configuration cannot carry the claim and apply the construction, larger-assembly and System tests there. Establish the objective, supervision and capability on their own grounds.

Now suppose the evidence becomes unavailable. Reassessment may now give `unknown`. Check the assertion’s currentness under G.11 and whether reliance is still justified (:4.8). Rely where support still suffices, defer, decline or reopen the question. Losing support changes neither the construction nor its history.

#### B.2:5.6 - Selected Structure And Transformation Stops

A selected `BoundedModelUseStructure` organizes model-use relations. It is not the new holon named by an MHT claim and gains no parts, agency, or whole identity from selection, naming, or a Context Map.

Several changes during assembly may each be `U.Transformation` occurrences. B.2 does not treat them as constituents of one composite transformation.

If whole reidentification would require positive transformation composition, transformation parthood, or composite-transformation identity and no governor supplies contribution, compatibility, boundary, interfaces, and reidentification, retain the blocker and the independently identified changes. The missing composition facts do not show that any change is atomic.

#### B.2:5.7 - Obtain a criterion before judging a production-cell change

In this constructed case, a maintenance engineer must decide whether replacing a robot and transferring supervision continues the commissioned production cell or requires identifying another whole. Three proposed accounts track the listed components, the achieved output and the installed organization. The receiving question concerns the maintained installation; scheduling separately needs the resources currently assigned to an order.

The available engineering material provides grounds for comparison. The design makes the robot exchangeable through specified mechanical, safety and control connections to the retained base, guards and fixtures. The maintenance procedure isolates the installation, replaces that module and tests those connections before return to service. The control arrangement permits supervision to be reassigned through the same interface. Separately commissioning another installation gives it its construction and maintenance history. The practitioner must turn these commitments and the construction facts into a continuity rule for the installation.

Apply B.5.TC to the three proposals. Requiring the same component individuals throughout conflicts with the design's exchangeable-module construction: it would terminate the cell's identity at the substitution that the maintenance operation performs within the retained organization. Preserved output is also inadequate as an identity criterion. The isolated cell temporarily produces nothing, and a second independently assembled cell can produce the same output at the same time. A named supervisor identifies a control participant; the design permits that participant to change while retaining the installation and its control interface.

The supported criterion therefore follows continuity of the installed assembly and its organizing connections, allowing the component substitutions those connections and the maintenance practice support. Its grounds are the design's organization and the lifecycle operations on that organization. Component serial numbers, production measurements and supervisor assignments supply different facts needed by that account; none of the three alone identifies the continuing installation.

Now inspect the change. The base, guards and fixtures remain; the replacement robot fits the specified connections; the required connection checks pass; supervision transfers through the retained interface. Under the recovered criterion, the replacement is an admitted constituent change of the same cell. In :4.2, that supported maintenance explanation is sufficient, so keep the cell and update the changed component and responsibility claims under their subject patterns. The scheduling account can separately change its resource membership.

Keep the criterion of continuity of the installed assembly. Suppose that the crew dismantled the assembly instead of replacing the robot in place. Under that criterion, the original installation ceased to exist. Another installation achieving the same output can meet a production target. For a claim about which installation supplied it, establish the new assembly and its link to the production history. For a proposal to preserve output after dismantling, the engineer can instead design the new arrangement and show what it would supply under its stated conditions. Realization and production remain separate claims.

If only output logs are available and the construction and maintenance grounds cannot be recovered, state the missing connection: whether the change preserves the installed organization under an applicable lifecycle rule. Retain the conditional identity alternatives. The logs can still support their bounded production claims.

