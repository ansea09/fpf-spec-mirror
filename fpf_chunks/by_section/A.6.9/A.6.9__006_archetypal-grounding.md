---
chunk_kind: "child"
pattern_id: "A.6.9"
pattern_title: "Cross-Context Sameness Disambiguation - Restoring the claim behind \"same\", \"equivalent\", and \"align\" (RPR-XCTX)"
section_id: "A.6.9:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.9/A.6.9__006_archetypal-grounding.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.6.9 — Cross-Context Sameness Disambiguation - Restoring the claim behind \"same\", \"equivalent\", and \"align\" (RPR-XCTX)"
  - "A.6.9:5 — Archetypal Grounding"
line_start: 29987
line_end: 30029
dependencies:
  - "A.1.1"
  - "A.10"
  - "A.13"
  - "A.15.1"
  - "A.15.6"
  - "A.2.1"
  - "A.2.6"
  - "A.2.8.PER"
  - "A.22"
  - "A.6.3.RT"
  - "A.6.6"
  - "A.6.P"
  - "A.7"
  - "B.3"
  - "C.2.1"
  - "C.29"
  - "C.3.2"
  - "C.3.3"
  - "E.17"
  - "E.17.0"
  - "E.24.PUB"
  - "F.0.1"
  - "F.17"
  - "F.18"
  - "F.5"
  - "F.6"
  - "F.7"
  - "F.8"
  - "F.9"
keywords:
  - "A.10/B.3 reliance"
  - "LocalSenseClaim> projections"
  - "actual receiving object"
  - "ambiguous sameness"
  - "different <ReferenceScheme"
  - "direct-owner dispatch"
  - "exact F.17 SchemeSenseCell endpoints"
  - "explicit stop"
  - "relation-only F.9 Bridge"
  - "separate C.2.1 bounded-use claim"
---

### A.6.9:5 - Archetypal Grounding

#### A.6.9:5.1 - Shared heading for IAM User and CRM Customer

The ambiguous sentence is: “An IAM User is the same as a CRM Customer.”

Treat this as a schematic hypothetical illustration. The abbreviated endpoint readings are:

- `SenseCell(IAMRoleReferenceScheme-v3, User-human-or-service-account-role)`;
- `SenseCell(CRMRoleReferenceScheme-v5, Customer-commercial-party-role)`.

These sketches name the intended scheme editions and sense readings. A full case must still resolve each `<ReferenceScheme by value, LocalExpression, LocalSenseClaim>` value, with `User` and `Customer` as the respective local expressions.

First find out what each scheme classifies. If one classifies accounts and the other commercial parties, an account linked to a party does not show common membership. For the heading comparison below, assume both rules classify parties on the same range by eligibility to hold the respective roles. Assume the rules admit some parties under both, some under the first alone and some under the second alone. These premises do not follow from the ambiguous sentence. Profile `P-IAM-CRM-OVERLAP-v2` states the symmetric `Partial-overlap` relation, endpoint readings, overlap and difference conditions, edition basis, truth condition, and required membership evidence. The example additionally stipulates that the profile applies and its predicate is true, and therefore uses `b-iam-crm` as an obtaining Bridge. The profile description lists what a full test needs; it does not supply that test or its evidence.

Now state the use separately. Dashboard team proposes `u-actor-label`: render IAM users as “actors” in a CRM-oriented comparison. Direction `d-iam-crm` is IAM-to-CRM dashboard reading. Rule `r-actor` changes the heading alone. Both eligibility columns keep their own values, including unknowns, and the display still identifies which scheme and criterion each column uses. Tolerance `t-actor` allows the shared label but no eligibility, assignment, workflow, or Work inference. The reader can therefore recover both judgements without inferring either from the other. The C.2.1 claim about `b-iam-crm` is affirmative for `<u-actor-label,d-iam-crm,r-actor,t-actor>`.

Reliance on that claim remains conditional on the descriptive A.10 evidence-provenance path, the independently established direct relations it cites, and `RelianceDisposition=pass` for the named dashboard comparison. A hypothetical passing result would be an additional example premise, not a result recovered from the endpoint sketches. It would not authorize data processing, create a system-role assignment, or prove that a dashboard publication occurred. Reverse label reuse is another bounded-use claim even though the Bridge relation is symmetric.

An optional actual card may package the Bridge claim, this bounded-use claim, observed counterexamples, the A.10 path and disposition, currentness and any independently grounded use restriction that passes the F.19:4 test. Its EntityOfConcern is `b-iam-crm`; the card neither creates the relation nor performs the dashboard work.

If a later workflow isolates `HumanVerifiedUser` and `VerifiedCustomer`, distinguish a restriction to qualifying cases from a change to the local-sense readings. For a case restriction, retain the existing endpoints and establish the target conditions and bounded-use claim. If a reading changes, identify the changed endpoint and test the resulting Bridge candidate. A stronger use claim over the broad cells cannot make a false relation predicate true or establish an unsupported use.

#### A.6.9:5.2 - Unresolved inclusion of Person in two knowledge-graph schemes

The sentence is: “Person in KG-A is equivalent to Person in KG-B.” The named readings are `Person-including-fictional` under KG-A v4 and `Person-real-with-external-id` under KG-B v7. Sherlock Holmes illustrates the fictional-person distinction; the external-id rule adds another membership condition. These cues establish neither `Partial-overlap` nor inclusion.

To test `Partial-overlap`, recover the membership definitions and a common admissible case, an A-only case and a B-only case. To test inclusion, establish the chosen proper-inclusion predicate from those definitions and case facts; the short labels do not supply it. Until then, stop and name the missing membership definition or case fact. No overlap Bridge is asserted by this sketch.

The two proposed uses remain conditional illustrations. If a Bridge obtains, a glossary comparison that labels both rows “Person” while displaying the fiction and external-id differences can receive affirmative polarity only for a stated direction, correspondence rule and loss tolerance, with a warranted A.10 result when relied on. Reject a merge in a specified direction if its rule loses more membership distinctions than the tolerance permits. Those rule and case premises still have to be supplied.

When their basis is supplied, both claims concern the same obtaining Bridge; neither changes its identity. Refining KG-A into `RealPerson` and `FictionalPerson` changes an endpoint and opens a new Bridge test.

#### A.6.9:5.3 - Published NAICS language and a `Conformist` cue

Consider a hypothetical application with the following independently identified objects. C.2.1 identifies the model episteme edition `NAICS-2022-ClassificationEpisteme` by its ClaimGraph, EntityOfConcern, and effective ReferenceScheme; A.1 independently identifies `IndustryClassificationApplication-7 : U.System`. If availability matters, E.24.PUB separately tests `EpistemePublicationRelation(NAICS-2022-ClassificationEpisteme, ClassificationAudienceDeclaration-2, ClassificationUseDeclaration-5, NAICS-2022-TableExpression, NAICS-2022-PDFCarrier)` together with its expression and expression-bearing occurrences. Identify NAICS-2022-TableExpression independently as the keyed typed classification table, and test its conformance to reusable NAICS-2022-TableForm when that form matters. The episteme, publication occurrence, expression, form, carrier, declarations, and application system keep different identities. Publication establishes availability to the audience and use declarations. Access, adoption, applicability, actual use, performed Work, and any application-side parthood remain claims under their own predicates and facts.

Recover the use branch before selecting structure. The [2022 US NAICS manual](https://www.census.gov/naics/reference_files_tools/2022_NAICS_Manual.pdf#page=21), p. 19, classifies establishments by primary activity. A company can run establishments in different industries. Suppose here that `ClassifiedOrganization-42` is a single establishment. Establish the A.13 basis and independent A.15.1 admission of ClassificationWork-4. This model-use claim additionally consumes assignment-bound attribution: require `HolderSystem(ClassificationAssignment-3)=IndustryClassificationApplication-7`, F.6 `performedUnderAssignment(ClassificationWork-4, ClassificationAssignment-3)`, and the application's actual use of the selected NAICS content during that Work concerning `ClassifiedOrganization-42`; only then may `ModelUseRelation(ClassificationAssignment-3, NAICS-2022-ClassificationEpisteme, ClassificationWork-4, ClassifiedOrganization-42)` obtain. A positive `NAICSClassificationModelUseStructure` additionally requires `ModelApplicabilityRelation(NAICS-2022-ClassificationEpisteme, ClassifiedOrganization-42, ClassificationClaimScope)`, fixed-content coherence with the classification-expression episteme under a declared predicate and ReferenceScheme, applied constraint claims naming the edition and classification distinctions to preserve, and `NAICSClassificationFrame`: “Which NAICS edition and distinctions govern the classification of `ClassifiedOrganization-42` as a single establishment?” Model use comes from the actual-use facts above; any application-system parthood claim requires its own predicate and facts. Without the complete A.1.1/A.22 basis, stop at publication availability or the direct relation that does obtain.

Treat DDD *Conformist* only as a Plain cue to a proposed directed subject dependency. Preserve the proposed source, target, direction, adoption condition, dependency predicate, update authority, required preserved meaning, permitted loss, claim scope, and standard-edition basis. A positive occurrence would additionally require participant meanings and fillers, its direct relation kind and predicate, obtaining and applicability conditions, occurrence identity and recurrence, all supplied by one compatible direct subject governor. The label, published-language status, table edge, and selected structure may cue or represent the proposal; only a compatible direct subject governor supplies its predicate and occurrence rules. When no such governor is current, return `missing CROSS-LOCALITY-BRIDGE governor`.

An F.9 Bridge may separately obtain between NAICS-side and application-side `SchemeSenseCell` values and may support one bounded interpretation claim. Adoption, dependency, update authority, preservation of application meaning, and a subject-crossing occurrence remain separately governed claims. A later NAICS edition is a distinct C.2.1 episteme. For the new edition establish applicability, actual use and coherence again before selecting `NAICSClassificationModelUseStructure` under the constraints and frame above. For a question about the organization of crossings, then test each crossing and its preservation and loss conditions under §4.8. Republishing unchanged claims in another form or carrier changes the publication objects only; it does not establish the application's use of another episteme edition.

