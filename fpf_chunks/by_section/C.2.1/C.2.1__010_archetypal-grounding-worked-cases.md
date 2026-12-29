---
chunk_kind: "child"
pattern_id: "C.2.1"
pattern_title: "U.Episteme: Constitution, Empirical Grounding, and Edition Relations"
section_id: "C.2.1:9"
section_title: "Archetypal Grounding — Worked Cases"
source_path: "FPF-Spec.md"
output_path: "by_section/C.2.1/C.2.1__010_archetypal-grounding-worked-cases.md"
commit_sha: "471664ac441f48c38a36064dddaed493e9ed5740"
heading_path:
  - "C.2.1 — U.Episteme: Constitution, Empirical Grounding, and Edition Relations"
  - "C.2.1:9 — Archetypal Grounding — Worked Cases"
line_start: 58811
line_end: 58893
dependencies:
  - "A.1"
  - "A.10"
  - "A.6.0"
  - "A.6.5"
  - "A.6.REL"
  - "A.7"
  - "B.3"
  - "C.29"
  - "C.3.2"
  - "E.17.0"
  - "E.24.PUB"
  - "E.24.UK"
  - "G.11"
  - "U.Episteme"
  - "U.Signature"
keywords:
---

### C.2.1:9 - Archetypal Grounding — Worked Cases

Across these cases, ask what someone wants to learn about an account. To tell whether the account has changed, compare what it claims, what the claims concern and how they are interpreted. To judge which of those claims can be checked against observation, trace each claimed connection to the observation that bears on it. The examples below use `EpistemeEmpiricalGroundingRelation` where they establish such coverage for a specified set of empirical claims.

#### C.2.1:9.1 - Physical engineering

A pump-maintenance specification has a claim graph about exact pump `P` under a reference scheme that resolves part names, states, units, and measurement procedures. Those three participants identify the episteme. For test bench `B`, exact covered claim subgraph `C_B` contains the discharge-pressure-tolerance and leakage claims. Its claim-to-world mapping names the direct pressure-measurement and leakage-inspection relations involving `B`; a maintenance-interval claim outside `C_B` is not grounded by those measurements.

The grounding relation over `(E,B)`, with `covered=C_B`, continues for the maximal interval during which every required mapping obtains. If that coverage continues while an evidence archive or inspection-work log becomes unavailable, only a separately governed support, warrant, confidence, or evidence-use assertion may change.

A publication occurrence makes the episteme available through a rendered checklist form borne by an exact carrier. When checklist marks assert particular maintenance or inspection Work, use :4.0's Work branch; assignment attribution is added only when the checklist account requires it.

When a receiving use needs a separate assertion that `P` satisfies the constructive `U.System` criterion, identify it as another episteme about `P`; renaming or republishing the governing FPF pattern does not change `P` or create its systemhood.

For the same pump `P`, the classification episteme changes identity only with its claim graph or reference scheme. Pump continuity is judged instead under the `A.1` reidentification rule; a changed or unchanged assertion does not establish that continuity.

#### C.2.1:9.2 - Medicine

A diagnostic model concerns one patient-state entity or one admitted patient cohort under a scheme that defines observations, measurements, and diagnostic interpretations. Each `EpistemeEmpiricalGroundingRelation` identifies the exact covered diagnostic-claim subgraph, grounding holon, mapping to the required current observation, measurement, or test relations, and maximal continuous interval of complete coverage; it grounds no unlisted claim. If a threshold revision changes claim content or the effective reference scheme, that changed discriminator identifies another episteme; moving the unchanged model to another screen changes only the exact publication or representation object that actually changed.

#### C.2.1:9.3 - Competence claims, teaching Work, and learner-facing views

A curriculum model concerns an exact competence structure under a scheme that relates assessment or performance evidence to competence claims. If *taught* or *learned* wording leaves the changed subject or result unclear, use `E.10.LRN` to recover the claim first: receiving an intervention and acquiring a capability call for different evidence.

A learner-facing episteme is a `U.View` when it conforms to an exact learner-facing viewpoint under `E.17.0`. If the account needs to establish how the source curriculum model licenses its claims, `A.6.3` tests that viewing relation; an assertion that authoring actually used the source requires its own historical grounds. Changing the selected competence claims changes the receiving episteme; changing only its display preserves it.

For a claim about one learner, a team, or a learner using particular assistance, identify that holder and the conditions the claim covers. For empirical grounding under :4.3, connect the covered claims to the observations or tests involving the relevant holon. The performance of a group can establish what its members accomplished together. An inference about one member needs grounds for that member’s contribution. To claim development, check what the learner could already do. For transfer, compare a demonstrated contribution with performance on a relevant unfamiliar variation. For retention, compare earlier and delayed performance. In each case establish what support the learner had and what it supplied. For human learners see HCD.11–13. Use `A.10` when the source-to-use account must remain replayable and :4.0 when particular teaching, assessment or construction Work must be established. For model identity alone, the claims, exact subject and effective scheme suffice.

#### C.2.1:9.4 - Episteme about an episteme

Simulation model `M` is one episteme. Review `R` concerns `M`, so the EntityOfConcern in `R` is the episteme `M`, not the physical system modeled by `M`. Claims in either episteme may cite separately governed evidence-use relations concerning the simulated or physical system. Publishing `R` does not revise `M`.

A theory episteme is recognized through its claim-bearing constitution and inferential characteristics of the whole. A textbook publication can make one edition of that theory available, but the publication occurrence, form, and carrier are not constituents of the theory and do not establish its holonhood.

#### C.2.1:9.5 - Edition succession

Episteme `E1` is the exact source used to produce candidate edition `E2`. The applicable continuity policy says that the EntityOfConcern remains the same, specified core claims must remain traceable, listed claims may be corrected, and a translation into another reference scheme counts as a derivative rather than an edition. E2 follows E1 in the family order, preserves the core claims, corrects only listed claims and keeps the same EntityOfConcern and scheme. Those facts satisfy the policy, so the positive `EpistemeEditionRelation(E1,E2)` assertion is available.

If the same Work instead retargets the claims to another EntityOfConcern, translates them under a rule that the policy classifies as a derivative, or reconstructs similar content without using E1 as source, the edition predicate fails even when the Method is named “revision.” Work, Method, provenance, change facts, evaluation, and evidence remain outside the two-participant relation. Later repackaging or publication establishes neither another episteme nor edition continuity.

#### C.2.1:9.6 - Grounded identity across two observations
A morning-observation episteme concerns an object designated `M`; an evening-observation episteme concerns an object designated `E` under another reference scheme. A.1.RI supplies the Method for deciding whether these observations concern the same continuing object: recover its continuation criterion, construct connections under the subject and observation rules, and compare the alternatives. Carry the identification with its supporting premises; retain ambiguity when the observations leave materially different connections possible.

The two observation epistemes can retain different identities after the object is identified: they can make different time-indexed claims or use different reference schemes. C.2.1:4.2.3 permits the identifying claim in ordinary language. If a later use needs a separately designated relation occurrence, apply A.6.REL with the direct relation pattern's obtaining predicate and occurrence-identity rule. A missing relation definition then blocks that occurrence-dependent use. It does not erase a conditional identification already established under stated premises; an unspecified object-continuation criterion, by contrast, leaves the identification itself unresolved.

**Construct a bounded identifying result.** A.1.RI:5.1 develops the complete two-object case: independent persistent point objects at 0 and 10 cm are observed one second later at 1 and 9 cm, with exact positions in one frame and crossing permitted. With one observation of each object at each end of the interval and a 2 cm/s speed bound, only the association requiring 1 cm per object is admissible. Raising the bound to 10 cm/s also permits the crossed association requiring 9 cm per object. The observation claims retain their different occasions after an identification; the changed premise instead leaves the object correspondence unresolved. The receiving use determines whether a discriminator is worth obtaining.

In [Rodin's astronomical reconstruction](https://philsci-archive.pitt.edu/12116/1/vh.pdf), the connecting trajectory is supplied through theory and observations. In the HoTT reconstruction, MS and ES are represented as terms of a point-object type Pt; `p : MS =_Pt ES` expresses the identifying construction as a term of their identity type.


#### C.2.1:9.7 - Readable wiring diagram as a proxy

Wiring-model episteme `E1` concerns exact harness `H` under reference scheme `S1`, which resolves connector designators, pin identities, and connection predicates. If only layout changes in a wiring-diagram representation, identify the exact representation transition and preserved connector, pin, and connection correspondence; `E1` remains the same. If instead only an exact publication form, carrier, or rendering changes, identify that E.17/E.24.PUB object and relation; `E1` again remains the same. If a connection claim is removed from `E1`'s ClaimGraph or the legend changes the effective reference scheme, the changed claim content or scheme identifies episteme `E2`.

The wiring-diagram representation under its stated diagram scheme represents the connectivity of `H`; its mapping resolves connector marks and pin marks to the independently identified connectors and pins. A layout-only transition preserves connector identity, pin identity, and connection predicates. If the diagram omits a connection that remains in `E1`'s ClaimGraph, that representation loses one connection predicate. If a revised legend no longer resolves an earlier mark to its connector, that mark-to-connector reference is lost. The diagram remains admissible for maintenance diagnosis only while the connections on which that diagnosis depends are preserved and recoverable; stop that use or return to the source relation structure when they are not.

For a concrete typed receiving use, let local kind `K_H` admit already identified epistemes about H whose complete content consists of affirmative or negative physical-connectivity claims between identified pins under S1. The criterion excludes other subjects, proximity readings, and additional claim families; it classifies whole epistemes, not claim-content or scheme individuals. C.3.2 judges candidates against that criterion. Let E1 assert that pin P1 is connected to pin P2.

| Proposed replacement | Constitution and receiving-use result |
| --- | --- |
| a layout change preserving every connector, pin, connection claim, and S1 rule | the same E1; the receiver still checks that its representation exposes the connections needed for diagnosis |
| the same claim field now denies that P1 is connected to P2 | a different episteme that still meets K_H; admissible input does not mean equal content or a conservative replacement of E1 |
| the same marks now mean spatial proximity under S2 | a different episteme because interpretation changes; it fails K_H's fixed physical-connectivity criterion |
| a proposed input whose governing legend is unavailable | leave membership or identity open to the extent that it depends on rules you cannot recover; a PDF carrier alone is not an episteme candidate |

A readability score can improve while the diagram makes the connections needed for diagnosis harder to recover. When that score is used as the practical value, apply `E.13`: name the intended diagnostic value, the readability proxy, and what became worse. Use the representation branch in :4.0 for the transition and its preserved or lost structure.

#### C.2.1:9.8 - Trained or probe-derived representation and tool-using inference

A distributed activation pattern observed during inference is a system-side phenomenon. A trained probe or decoded rendering can represent it for a declared use through an identified correspondence. Use `A.6.3.RT` for a same-subject transition and `C.29` for mathematical lens choice, transfer or reliance. To identify the probe report as an episteme, recover what it claims about that phenomenon and the effective interpretation. A readable label alone leaves this open (`E.10.LRN`).

For an inference or tool call as Work, see §4.0. If the trace occupies an `A.6.1` result position, identify that binding. If it makes claims about the call, identify the episteme through those claims, that Work and the effective reference scheme. Use §4.9 only for a question about first existence.

**Who chose the check?** In §4.0.11, a trace can show that a solver returned a 7 m route given the entered widths. If an inspection of B–D was requested, what was the agent given? Which inspections did it have the means and authority to request? Whose choice determined the request (A.15 §4)? Trace who measured the clearance and which finding the dispatcher used. A test report can establish how a proposed solution scored. To rely on the solution, check the grounds for its claims. Grounding the clearance claim requires the observation mappings in §4.3.

If changing tools changes inference, locate the change in Method, Work or representation and its evidence. Update the grounding occurrence if its coverage predicate changes. Reidentify the episteme only if claim content, EntityOfConcern or effective reference scheme changes.

#### C.2.1:9.9 - Develop a naming claim in writing

A naming note starts with a concern that the proposed name hides a distinction. Following C.2.4:4.6, the author writes competing interpretations, identifies what the name would designate, and states the reason for preferring one reading. The note helps obtain the claim; a completed NameCard is useful only when the naming work needs its arrangement and comparison. Identify the resulting claim-bearing whole under :4.1.1 once its content, subject, and interpretation are recoverable.

Suppose the designation claim in that card stays the same, but `SelectionRationale` now asserts a different reason for the choice. The complete asserted content changed, so the card's episteme changed. Merely reordering fields or making the same reason easier to read can preserve it. A newly asserted reason needs its own support; preserving the designation does not transfer the earlier justification. If only an external evidence-use relation changes while every assertion in the card stays fixed, reconsider that relation and reliance without automatically changing the card's episteme.

