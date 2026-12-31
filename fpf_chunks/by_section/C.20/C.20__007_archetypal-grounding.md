---
chunk_kind: "child"
pattern_id: "C.20"
pattern_title: "Composition of U.Discipline (Discipline-CAL)"
section_id: "C.20:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.20/C.20__007_archetypal-grounding.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.20 — Composition of U.Discipline (Discipline-CAL)"
  - "C.20:5 — Archetypal Grounding"
line_start: 70915
line_end: 70978
dependencies:
  - "A.1"
  - "A.14"
  - "A.15.1"
  - "A.17"
  - "A.18"
  - "A.19.CPM"
  - "A.22"
  - "A.3.1"
  - "A.6.REL"
  - "B.1.5"
  - "B.2"
  - "C.13"
  - "C.16"
  - "C.2.1"
  - "C.20"
  - "C.21"
  - "E.24.UK"
  - "F.9"
  - "G.5"
keywords:
---

### C.20:5 - Archetypal Grounding

#### C.20:5.0 - System/Episteme contrast

The examples distinguish the field candidate from a system, episteme and the relations used to describe its construction. Each cell retains its own subject pattern; the table is not an assembly rule.

| Reader function | System-side safety scene | Episteme-side discipline scene | C.20 boundary |
| --- | --- | --- | --- |
| **Exact object** | One production line with hazardous operations is an exact `U.System` under A.1; its work and state remain separate. | One exact canon or discipline-description `U.Episteme` states accident-model and tolerable-risk claims about its declared EntityOfConcern under its effective ReferenceScheme. The `SafetyEngineering-SE` field candidate remains another entity. | Neither the system nor one episteme is the discipline; identify the field candidate and test its construction independently. |
| **Concept contribution** | The plant uses acceptance claims about specified rigs and periods. Identify their content under C.2.1. An empty evaluation form need not state any of those claims. | Canon content can include causality models, design rules, proofs, benchmarks, formal knowledge bases, proof carriers, and concept schemas under their direct episteme, form, or representation patterns. | Ask which exact claim-bearing contribution is constitutive and which whole-forming claim states how it connects to the assembly; conceptual relevance alone creates no part. |
| **Symbolic representation** | Local SOP and checklist notation can express plant procedures for one bounded use. | CLIF, RDF/TriG, proof scripts, diagrams, and other notation packages can express or represent canon content. | Use A.6.3.RT for a change of representation, E.17 and E.24.PUB for form, carrier and publication, and C.29 for a mathematical interpretation; symbolic appearance identifies none of System, Episteme, or Discipline. |
| **Assembly contrast** | Follow a plant procedure back to the safety claim that guides it. Which findings can the plant pass on for reconsideration of that claim? | Find where the canon states the claim and how an incident investigation could challenge it. Which findings would reach those who can revise it? | Test the connection for the same claim and practice (§4.5). For `SafetyEngineering-SE`, establish the parts, `disciplinePartOf` occurrences, couplings, assembly, reidentification, whole characteristic and larger-assembly compatibility (§5.1). |
| **Evidence-lane contrast** | Plant tests can supply validation evidence (LA). A design proof can supply verification evidence (VA). Check that the quantities used by the tests and proof correspond when the argument connects them, and check any tool qualification on which the argument relies. | A proof over kinds can establish a formal consequence. Replications or a meta-analysis can support an empirical claim. If a checker produced a relied-on result, establish its qualification for that check. | A.10 keeps the exact source, currentness, and reliance needed by the use. When an actual named assurance claim is current, B.3 adds only the characteristics and result fields that its argument consumes. Evidence changes no System, Episteme, or Discipline identity and creates no part relation. |

#### C.20:5.1 - Safety engineering as a positive construction

A reader finds a body of safety guidance, a hazard-analysis practice and a practice for learning from incidents. Do they participate in one discipline? To investigate a field, trace a working judgement back to the knowledge it draws on and then trace a finding forward to the practice that can revise that knowledge. Look for a coupling that helps constitute and sustain the field. A list of relevant documents and teams gives places to look.

Suppose `SafetyEngineering-SE` is one exact field candidate. C.2.1 independently identifies `HazardCausalityCanon-v5` as a claim-bearing episteme. A.3.1 independently identifies `HazardAnalysisMethod-v4` and `IncidentLearningMethod-v2` as reusable Methods. Their identities alone leave parthood open.

The field assembly makes these exact contributions current:

- `HazardCausalityCanon-v5` supplies the hazard, causal, and acceptable-argument meanings used by the two Methods;
- `HazardAnalysisMethod-v4` supplies the reusable analysis practice by which those meanings constrain identification and treatment of hazards;
- `IncidentLearningMethod-v2` supplies the reusable practice by which separately governed incident and evaluation results can challenge or refine the canon claims.

The three exact relation occurrences are `disciplinePartOf(HazardCausalityCanon-v5, SafetyEngineering-SE)@I-SE-core-1`, `disciplinePartOf(HazardAnalysisMethod-v4, SafetyEngineering-SE)@I-SE-core-1`, and `disciplinePartOf(IncidentLearningMethod-v2, SafetyEngineering-SE)@I-SE-core-1`. They share the maximal current continuous obtaining interval `I-SE-core-1 = [2024-04-01T09:00Z, open)`: assume that this assembly first came into existence at that instant with these three contributions (§4). None could have been a part of this field earlier.

At the continuation check `2026-07-31T23:59Z`, each contribution remains required, the canon meanings remain connected to method preconditions and result meanings as stated by the exact whole-forming claims, the same candidate and reidentification rule continue, and no cessation boundary has occurred; therefore the right boundary remains open. If the part ceases to qualify under §4.2 and later qualifies again, its interval ends at cessation and a new `disciplinePartOf` occurrence begins on return. The field assembly requires those contributions, and the reidentification rule admits them as current parts.

The A.17 Characteristic `PracticeKnowledgeCouplingReplayability` concerns `SafetyEngineering-SE`. Follow the same claim in both directions within each class of safety work (§4.5). On this local ordinal Scale, `broken` means both directions work together in no class, `partial` in some but not all, `replayable` in all. Require a nonempty set of classes. If the evidence allows more than one rating, keep that uncertainty. No constituent has this whole property alone.

If a current use needs a measured value, C.16 requires the exact measurement subject, method, model, Scale, dated measurement Work, uncertainty, and result episteme; the label alone supplies no reading.

The reidentification rule permits a compatible canon revision or replacement Method only when the field boundary, causal and argument meanings, practice-knowledge feedback, and whole characteristic remain within declared continuity conditions. Removing the feedback route, changing the governing safety concern and field boundary, or replacing the assembly by unrelated document and method lists falls outside the rule.

`Safety Journal`, a standards committee, a university curriculum, a laboratory, a bridge to resilience-engineering terminology, a comparison CG-Spec, and a published discipline card remain separately governed. This example establishes no C.20 part predicate for them, so their parthood remains unresolved. A positive or negative part claim needs the corresponding C.20 grounds.

For A.1's larger-assembly test, suppose `EngineeringFieldAssemblyRule-v3` describes a possible engineering assembly with a place for a safety discipline. Its design and verification practices can use stable hazard constraints and analysis results and return their findings for incident review. Suppose the rule admits any safety discipline that sustains those exchanges with the agreed meanings while retaining its identity. `SafetyEngineering-SE` supplies the constraints and results, accepts the findings through its incident-learning practice and can maintain those connections under its reidentification rule. This establishes a possible fit. The rule episteme alone supplies no such facts and we have not established an actual `disciplinePartOf(SafetyEngineering-SE, Engineering-E)` occurrence.

Consider a verification team that uses incident reports. Its safety argument depends on whether an intervention preceded an incident. Sites that transmit reports in batches have been recording when each report arrived. Trace when the source creates each time stamp through its recording procedure and records. Ask an investigator if that fact remains in doubt and matters. From a receipt time subtract the possible delays to find when the event could have occurred. Allow for clock differences and resolution. Keep pairs of times possible together. If no pair fits, recheck the records, clock offsets and delay bounds before inferring an order. Otherwise the answer is yes if every pair puts the intervention first and no if none does, even if simultaneity remains possible. When the available evidence settles the question, use it directly. If both answers fit the evidence, the earlier case remains unresolved. For future reports, agree which comparisons the two practices need. Could the proposed procedure give investigators the same records for events requiring opposite answers? If so, arrange observations that resolve the difference where possible, or limit the inference. The hazard guidance must tell verification teams which comparisons the records support and how to make them. Use evidence of their work if actual performance is at issue. A verification team can make use of this improvement as an external customer.

A stronger conclusion is possible if a verification discipline actually incorporates the safety field. Suppose its operative assembly requires the safety field to maintain the hazard assumptions used across design comparisons, and its verification findings feed the safety field's incident-learning practice. Establish that the assembly admits the identified safety discipline in that role, that both connections operate in the interval being examined and that the field's continuity rule retains this contribution. Those facts can warrant the particular inclusion under §4.2. A contract for individual reports establishes only the contribution the contract specifies.

A C.13 `Gamma_m.sum` trace may report the candidate, three parts, three part-relation occurrences, whole-forming claims, assembly, reidentification rule, and whole characteristic. Writing or publishing that trace does not construct `SafetyEngineering-SE`.

#### C.20:5.2 - A department, corpus, and method registry are not yet a discipline

`Safety Department A` performs research and teaching Work. Its repository contains standards and papers, and its registry lists analysis Methods. Those facts identify the organization, its research and teaching Work, the standards and papers, and registry membership under their subject patterns. Any publication occurrence additionally needs its own audience-availability basis under E.24.PUB.

They leave the field constituents, `disciplinePartOf` occurrences, practice-knowledge assembly, whole characteristic and reidentification rule unresolved. The discipline classification is therefore unknown on these facts. The recovered collection and work organization may suffice for the current question; do not treat filled card positions as grounds for a positive classification.

#### C.20:5.3 - Cross-field reuse does not create a transdiscipline

A safety-engineering team proposes to reuse one resilience-engineering term. F.17 resolves the two exact `SchemeSenseCell` values, and their semantic-context projections differ. The stated directed `BridgePredicateProfile` applies to those endpoint readings at its stated as-of basis; the current endpoint meanings satisfy its relation-kind-specific semantic condition and Boolean truth condition; and all required dependencies are present. F.9 therefore identifies an obtaining directed Bridge. A separate bounded-use proposition states the direction, mapping rule, tolerated loss, and polarity for this hazard-review use. Review Work may rely on that proposition through A.10, and a comparison may apply A.19.CPM.

The directed correspondence relates the two meanings of the term. To rely on that correspondence in the hazard review, the bounded-use proposition must support this use in the stated direction, and the A.10 reliance check must permit it. If the teams combine their methods to produce this review, the joint result can establish interdisciplinary work. A resilience principle has transdisciplinary reach when the same relation admits warranted interpretations in different disciplines under stated conditions. To show that the safety team used it here, identify which distinction, inference or choice in its hazard review depended on the principle. Evidence from the second discipline may already establish the wider reach. To establish a new discipline, identify the candidate whole and examine all six construction components in section 4.1.

#### C.20:5.4 - Canon revision, same field, and another field

`HazardCausalityCanon-v6` changes claim content and is another C.2.1 episteme. Historical continuation from v5 is tested separately. The same `SafetyEngineering-SE` can continue if its C.20 rule permits that replacement and the required contribution meanings, whole-forming couplings, boundary, and whole characteristic persist. Establish when v6 begins to contribute and when v5 ceases. Their periods as parts can overlap if both are in use as admitted alternatives; a description or evidence window does not decide those intervals.

If the replacement rejects the field's former causal object, changes the practice-knowledge feedback rule, and changes the field boundary beyond permitted continuity, the same-discipline claim fails. The project then tests another candidate and uses B.2 only if a receiving use needs a whole-reidentification conclusion. A new canon edition, renamed department, or republished card alone decides neither branch.

