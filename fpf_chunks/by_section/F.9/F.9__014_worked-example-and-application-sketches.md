---
chunk_kind: "child"
pattern_id: "F.9"
pattern_title: "Relate Local Meanings across Contexts (Alignment and Bridge)"
section_id: "F.9:12"
section_title: "Worked example and application sketches"
source_path: "FPF-Spec.md"
output_path: "by_section/F.9/F.9__014_worked-example-and-application-sketches.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "F.9 — Relate Local Meanings across Contexts (Alignment and Bridge)"
  - "F.9:12 — Worked example and application sketches"
line_start: 150675
line_end: 150730
dependencies:
  - "A.10"
  - "A.13"
  - "A.15.1"
  - "A.2"
  - "A.2.1"
  - "A.6.3.CSC"
  - "A.6.5"
  - "A.6.9"
  - "A.6.REL"
  - "B.3"
  - "C.2.1"
  - "C.26.1"
  - "C.26.2"
  - "C.29"
  - "C.3"
  - "E.10.ROLE"
  - "E.17.ID.CR"
  - "E.24.PUB"
  - "F.0.1"
  - "F.10"
  - "F.17"
  - "F.18"
  - "F.4"
  - "F.5"
  - "F.6"
  - "F.7"
  - "F.8"
  - "F.9.1"
keywords:
  - "A.10/B.3 reliance"
  - "LocalSenseClaim> projections"
  - "different <ReferenceScheme"
  - "exact F.17 SchemeSenseCell endpoints"
  - "inverse/composition checks"
  - "obtaining Bridge"
  - "optional CL evidence-strength shorthand"
  - "optional card"
  - "quantum/coarsening exit"
  - "relation-semantic profile"
  - "separate C.2.1 bounded-use claim"
---

### F.9:12 - Worked example and application sketches

#### F.9:12.0 - Two display glossaries

In this constructed case, display scheme A has the closed value domain `{0, 1, 2}` and uses `high` exactly for value `2`. Display scheme B has the same closed domain and uses `high` exactly for values `1` and `2`. These sentences are the complete glossary definitions for this case; no claim about a real measurement scale or acceptance status is made.

Cell A is `<scheme A by value, high, value = 2>`; cell B is `<scheme B by value, high, value = 1 or value = 2>`. The different sense claims give different semantic-context projections. Each glossary definition directly supports its cell's exact claim under that scheme, so its F.17 `LocalSenseBasisRelation` can be cited separately.

Profile P declares `Narrower-than`, oriented A → B. Its relation condition is proper inclusion of the admitted values; it applies only to the two complete definitions printed above. The Boolean test is `{2} ⊂ {1, 2}`: `0` belongs to neither set, `1` only to B's set, and `2` to both. The closed domain and both membership rules are its required dependencies; an absent or unresolved rule stops the test. All dependencies are present and the test is true, so the exact Bridge b obtains for these cells and P.

First try to carry a positive result in each direction. For the first, `u` is to explain that every A-high value is B-high; `d` is A → B; `r` is membership implication for each value in the closed domain; `t` permits no counterexample. The C.2.1 claim about b is affirmative.

For the second use, `u` is to replace B-high by A-high in the same explanation; `d` is B → A; `r` again requires membership implication for every value; `t` again permits no counterexample. Value `1` defeats that rule, so this claim is negative while b remains unchanged.

Now keep the direction B → A and ask what a finding of *not B-high* entails. Only `0` gives that result. It also fails the A test. For this third use, `u` is to explain why every value outside B's high set lies outside A's, `r` is implication between the two non-membership tests and `t` permits no counterexample. The claim about this use is affirmative. The conclusion about the value is negative.

For reliance on this bounded explanation, the A.10 descriptive account cites the two exact glossary definitions, their independently established cell-basis relations, and the complete three-value comparison. Those inputs supply the evidence required by these membership rules; `pass` is limited to this explanation of the printed definitions. No actual named assurance claim is current.

The same Bridge supports the comparison of meanings throughout this example. Of the three proposed uses, two work, one in each direction. The failed use would carry a positive result in the wrong direction. The comparison concerns only the printed definitions. It needs no Card and establishes no publication, operational classification or performed Work.

Sections 12.1–12.4 are application sketches. Their external source labels and profile placeholders must be replaced by exact cells, rules, dependencies and evidence before an actual positive Bridge or passing reliance is claimed.

#### F.9:12.1 - Service target and monitoring observation

Suppose a service team has recovered the source-local meanings of an availability target and an availability observation from the ITIL and SOSA passages it uses. The question is whether the quantity observed bears on that target and under which conditions a value can be compared with it. Profile `P-SLO-OBS-v2` states a `Measurement-evidence-for` semantic relation: the observation sense concerns a measured availability quantity relevant to the target sense, while observation and target remain different kinds of claim. The profile names the endpoint readings, direction of the semantic relation, applicability to the cited editions, Boolean condition, and required quantity-definition dependency. In the sketch, assume the two meanings satisfy that condition, so Bridge `b-slo-obs` obtains. To reach that conclusion for a real service, test the condition against its definitions of the target and the quantity observed.

The team next proposes use `u-slo-check`: compare one observation result with the target. Direction `d-slo` is observation-to-target; rule `r-slo` requires the same quantity and covered service intervals, the same denominator and the stated unit conversion; tolerance `t-slo` permits the named rounding loss but no quantity-kind change. If rounding can change the verdict, recover the original value or bounds that settle it. Suppose the checks pass. A C.2.1 claim with EntityOfConcern `b-slo-obs` affirms that this Bridge suits `<u-slo-check,d-slo,r-slo,t-slo>`.

Because this is an ordinary bounded evidence use and no assurance claim is made, the team recovers the descriptive A.10 evidence-provenance path for the observation record, checks the independently established direct relations it cites, and states `RelianceDisposition=pass` only for `u-slo-check`. The team may therefore rely on the comparison claim within that boundary. The disposition does not establish SLO fulfilment, authorize acceptance, or prove that comparison Work occurred.

#### F.9:12.2 - Behavioral participant and access role

In a given population and period compare parties represented as BPMN participants with parties assigned the named RBAC role. Use those two readings for the cells. Recover which parties each participant designation covers. If it names only a partner role, seek the evidence identifying the parties in the period or leave their identities open. Independently recover the parties assigned the access role. Match in both directions, keeping unmatched parties on each side. For `Partial-overlap` establish that one party belongs to both groups, another only to the first and a third only to the second. For each exclusion, check that the relevant source would have shown membership or establish absence on other grounds. Suppose the Bridge obtains. The team proposes the label "actor" for one glossary row read from BPMN participation to access-role assignment, under a rule that preserves assignment moment, enforcement locus, multiplicity, and accountability differences, with zero tolerance for reading the label as a local system-role kind or assignment occurrence. Can the reader still recognise a participant without the access role? Check this and the other distinctions before affirming that the Bridge suits this use (§4.2). Assess the grounds for relying on that claim under A.10.

When a later claim uses the RBAC source word *role*, apply `E.10.ROLE` and first say whether it concerns access, permission, authority, a work-facing classification, an assignment, or performed Work. For access, permission, or authority, use the direct pattern for that relation. Use A.2.8.PER for granted permission while keeping actual access separate. If access wording still hides the subject or relation, use A.6.P:4.11a; if the participants and predicate are clear but no direct pattern defines the relation, return A.6.RCD `missing-governor[direct access relation]`.

A work-facing classification requires an admitted System, one exact local system-role kind with its `KindSignature`, and the C.3.2 classification judgment under A.2 and C.3. Use F.4 only when the receiving use needs a `SystemRoleKindDescription` episteme, and F.5 only when it needs a durable designation.

An assignment claim separately identifies an occurrence of a directly declared species under `U.SystemRoleAssignment` through A.2.1.

If the use of a Bridge also depends on a claim about performed Work, identify the System or Systems whose performance the claim needs under A.13. Independently recover the dated Work, enacted Method, time and containing System under A.15.1. For an audit by a municipal service, the service's Work may suffice to interpret its protocol even when the author of a particular entry is unknown. A claim about that entry's author needs grounds for the member's own contribution.

Use F.6 only when the Bridge account or receiving use explicitly represents precise assignment-bound attribution of a particular contribution to its performer's obtaining A.13 assignment. Establish the case fact that links that Work–assignment pair. Missing or failed F.6 alone leaves independently admitted Work intact. If the same finding invalidates a premise consumed by A.13/A.15.1 admission, recheck that premise and its dependent conclusions under F.6:4.2. The Bridge, bounded-use claim, and reliance result establish none of these facts.

#### F.9:12.3 - Subtype notions in one structural row

The endpoint senses are `OWL2:SubClassOf` under a cited OWL profile and curated-taxonomy `is-a` under one named taxonomy edition. To test `Equivalence`, align the domain and class interpretation, compare which inclusions each sense admits, and test the relevant intensional criteria in §6.1. If the profile also requires acyclicity and antisymmetry, specify the objects and relation for each check. Under [OWL 2 Direct Semantics, §2.3.1](https://www.w3.org/TR/owl2-direct-semantics/#Class_Expression_Axioms), subclass inclusion allows a class to include itself and distinct names to have equal extensions. Try a path back to the starting class. A cycle among names need not be a cycle of strict inclusions. Check what grouping equal extensions would lose before using that grouping. When the full equivalence test passes and its dependencies are current, the Bridge obtains.

A second premise is still required. The C.2.1 claim affirms or denies that this Bridge suits the proposed type-structure row. It gives its source-to-receiving direction, the rule for carrying class inclusion and any further properties this profile prescribes for the relation, such as acyclicity and antisymmetry, and zero material-loss tolerance. To rely on the row, first establish a current affirmative claim of suitability. For ordinary reliance require a passing A.10 result. When a named assurance claim is current, require a B.3 `AssuranceResult` for the same use with `disposition=supported-for-use`. If the use requires such a claim and none is current, follow §4.2 before relying on the row.

A contradicted relation invariant makes the Bridge predicate false; a use-specific tolerance failure can instead make the bounded-use claim negative while the Bridge remains unchanged.

#### F.9:12.4 - Setpoint versus service target

Suppose the controller’s `setpoint` gives a physical reference value for this control calculation and the service `target` specifies a fraction of requests to be completed on time. Both are called a “target”. In this case each target entry in this register specifies just one quantity. The controller needs a temperature. The two sets of entries are `Disjoint` in this register. Transferring the fraction as the temperature would lose the required quantity, so reject that use. An explanation showing both meanings side by side can preserve the distinction. If one entry can specify both quantities, test the relation again.

