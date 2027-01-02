---
chunk_kind: "child"
pattern_id: "C.3.A"
pattern_title: "Typed Guard Macros for Kinds + USM (Annex)"
section_id: "C.3.A:10"
section_title: "Rationale"
source_path: "FPF-Spec.md"
output_path: "by_section/C.3.A/C.3.A__011_rationale.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.3.A — Typed Guard Macros for Kinds + USM (Annex)"
  - "C.3.A:10 — Rationale"
line_start: 64560
line_end: 64838
dependencies:
  - "A.15"
  - "A.15.1"
  - "A.2.6"
  - "C.2.2"
  - "C.2.3"
  - "C.3"
  - "C.3.1-C.3.5"
keywords:
  - "ESG"
  - "Method-Work"
  - "assurance"
  - "declaration compatibility"
  - "exact candidate judgment"
  - "guard refusal"
  - "regulatory"
  - "true/false/unknown"
---

### C.3.A:10 - Rationale

Two refusals can look identical even when one calls for a missing observation and the other for changing the producer. The different grounds make that choice possible.

#### C.3.A:Annex A - Regulatory and compliance alignment [A/I]



##### C.3.A:A.1 - Purpose and fit


Regulations name categories such as Adult person, Class II medical device, Personal data, and Lease. A local context needs both a faithful category correspondence and explicit jurisdiction/version/time applicability. The kind channel answers “about what”; USM Scope answers “where and when”; neither answers whether one exact local candidate satisfies the target criterion.



##### C.3.A:A.2 - Normative obligations


**C-REG-1 (Regulatory declarations).** Identify each authority category as an exact local kind. Pin its separate `KindSignature` edition. F characterizes that episteme.

**C-REG-2 (Kind correspondence).** Apply §4.1 steps 1–2 from authority to local kinds, comparing identities before establishing any required distinct-kind correspondence.

**C-REG-3 (Scope).** Put jurisdiction, effective dates, grace periods and other context conditions in Claim scope over exact slices with explicit `Gamma_time`. A product-family or platform distinction belongs in Scope only when it is a context-slice dimension of the claim. When it classifies the target, identify its kind and apply §4.2 for a candidate. A direct candidate feature remains with its own governor and SHALL NOT be treated as a Scope condition.

**C-REG-4 (No synonym shortcut).** A legal label, translation row, or policy card SHALL NOT substitute for the KindBridge relation, its assertion, or the target declaration.

**C-REG-5 (Exact candidate use).** For each policy application use §4.2 with the local candidate, local kind and signature edition, and local slice. Preserve the §3 result.

**C-REG-6 (Consequences).** Apply §3 item 7.

**C-REG-7 (Editioning).** A changed criterion requires a new declaration episteme (C.3.2 §5). Compare kind continuity under C.3.1. Reassess Scope for changed claim applicability. Pin editions and time under E-02.

**C-REG-8 (Local adaptation).** To specify a local constraint or binding for the same kind, you MAY use a local use declaration (C.3.4 and §4.4). Apply C.3.4 KUA-07 to a stable distinction. Establish any new local kind and subkind relation independently.



##### C.3.A:A.3 - Regulatory guards


**Guard_RegAdopt(P, candidate, authorityKind, authoritySignatureEdition, localKind, localSignatureEdition, S_local).**

Use §4.2 from the authority claim to the named local candidate, substituting §4.6 steps 3–4 for the Scope check when translation is needed. Apply C-REG-2 to compatibility and C-REG-3 to `S_local`. Check bridge applicability, the local judgment when admissible, R effects and freshness of both regulatory and candidate support before allowing use.

**Guard_RegChange(change, impactedDeclarations, impactedScopes).**

1. Decide whether the change alters criterion, reference scheme, applicability, or more than one.
2. If the declaration’s criterion, interpretation or applicability changes, identify the required edition under C.3.2:5 and use C.3.1 to settle kind continuity. A change confined to the policy’s jurisdiction or effective period can leave the entire classification declaration in force.
3. Update Scope independently when jurisdiction/version/time coverage changes.
4. Reassess required correspondences under C-REG-2, including any change to loss or permitted use.
5. Apply the declaration in force in the receiving slice. Preserve earlier judgments under their own editions and slices. For a change only to policy coverage reuse classification results whose grounds still hold. Return to §7 D5 for reopened refusals.

**Guard_RegXContextUse(P, candidate, sourceKind, targetKind, targetSignatureEdition, S_target).** Recover the source signature edition from P or its exact declaration reference. Apply §4.6 with those inputs. A bridge cannot supply a missing candidate fact. Preserve the target result under §3, including an open applicability question. Only an admissible case whose criterion remains unsettled gives `unknown`.



##### C.3.A:A.4 - Worked examples [I]


**Age criteria across jurisdictions.** In this example the authority’s `AdultPerson@RegY` threshold is 18 and the hospital’s `AdultPatient` threshold is 21. Apply the age comparison of C.3.3 §9.3 with these local kinds and the dated formulary. For admissible P-44, suppose the bridge preserves age on that date. A source pass on the same date alone leaves the target age condition `unknown`. Refuse a use requiring positive classification. A supported lower bound of 21 would settle that condition.

**Data policies in two jurisdictions.** Check which policies apply to this use of the data item at this date. Compare each applicable category with the local definition. If two distinct correspondences are needed, justify each separately. The very same item may need two classification judgements even when the table uses one name.

**Product classification and shipping.** Evaluate the product against its category in the target signature edition. The shipping policy uses that judgement together with the particular shipment, destination, intended use and date. Establish the kind correspondence or scope translation where each is needed. If the shipment exceeds the policy’s residual-risk threshold for automatic release, the policy may call for manual review even when the product classification is settled.

**Lease exceptions.** A local register omits the lease term. Check the short-term exception against the definitions in force. Can two leases agreeing on the available fields fall on opposite sides of the exception? If so, record that loss for the affected use. If the term affects membership, apply the target definition. If it affects only the obligation, retain the lease classification and check the obligation separately. A bound that puts every possible term on the same side of the cutoff can settle that test. Obtain the term itself if required, or seek further grounds where the answer is still open.



##### C.3.A:A.5 - Guidance and migration [I]


1. Inventory claims, categories and slices. Follow C-REG-1 to C-REG-4 to recover or author the declarations, establish any required correspondence and locate coverage gaps.
2. Replace label-based checks with C-REG-5 and the [regulatory guards](https://fpf.tools/C.3.A:A.3). Keep uncertainty separate from refusal. Apply C-REG-6 to C-REG-8 on reliance, revision and procedural tailoring.



##### C.3.A:A.6 - Manager's compact pattern [I]


- **Where and when?** Claim scope over exact context slices.
- **About what?** Exact local kind and signature declaration; KindBridge relation/assertion for a required correspondence between distinct kinds.
- **Which exact thing?** Check admissibility first. For an admissible candidate recover the target judgement `J(candidate, kind, signatureEdition, slice)`.
- **Can we act?** A separate guard disposition after scope, judgment, bridge, freshness, and policy checks.

#### C.3.A:Annex B - Assurance lanes and evidence design [A/I]



##### C.3.A:B.1 - What typed assurance adds [I]


Verification (VA) can establish a consequence for all members of the declared kind under the stated assumptions. Validation (LA) can test particular candidates and boundary cases. On reuse, check the types and meanings the argument connects (C.2.2:4.6). If the evidence depends on a tool, check separately whether the version used was qualified for that operation. A classification judgement still needs the candidate facts and the applicable criterion.



##### C.3.A:B.2 - Normative obligations


**EA-1 (Declaration and candidate binding).** Every VA/LA artifact SHALL identify the claim, quantified kind, signature edition and assumed Scope. Candidate-specific evidence also binds each candidate and its §3 result, with the four-input judgment when admissible.

**EA-2 (Subkind coverage).** Justify coverage of relevant subkinds under their paired signature editions. Local use declarations cover procedures and cannot stand in for subkinds.

**EA-3 (Three values in evidence use).** Evidence may support a classification assertion. Failed retrieval alone cannot establish failure. Preserve a settled result, including a known false conjunct (C.3.4). Otherwise retain `unknown` for an unsettled admissible case. To refute “all K meet P”, establish an in-scope member of K that fails P. Non-membership alone leaves that claim open. Preserve the counterexample even when refusing a proposed use.

**EA-4 (Independent unions).** Apply §4.5 to SpanUnion.

**EA-5 (Bridges).** Apply §4.6 to cross-context evidence. Earlier evaluations count within their established conditions. Carry out any required fresh assessment.

**EA-6 (Freshness).** Bind evidence windows and tool and declaration editions to the slice. Expiry may prevent reliance or leave a judgment open. It cannot widen Scope.

**EA-7 (Tool qualification).** Distinguish [qualification for the intended use](https://fpf.tools/C.3.A:B.6), checking inference types and meanings, proving the claim, establishing facts, judging the candidate and deciding reliance.

**EA-8 (No scope-by-wording).** Broader wording, more candidates or extra matrix rows cannot widen G. For `ΔG+` justify every added slice directly for the receiving use (A.2.6 §§7.5–6). Even a justified translation alone supplies no such support. Otherwise retain or narrow Scope.



##### C.3.A:B.3 - Evidence matrix [I]

A matrix can make declarations and slices jointly inspectable. A sufficient ordinary test record may carry the same content, directly or through accessible exact returns.

| Rows | Columns | Cell content |
| --- | --- | --- |
| exact signature editions of kinds or subkinds, or local use declaration editions | exact slices with all declared selectors, including versions and any `Gamma_time` | actual candidates and §3 results where relevant, evidence units, support relations, freshness, bridge and assertion references, receiving use |

A proof of a universal claim may stay at declaration level. For tests and monitoring identify the candidates actually exercised. Work back from a possible in-scope failure. Would selection include that case, would the observation reveal the failure and would it reach the recipient assessing the claim? If the failure could go unnoticed at any stage, check whether the same set of passing reports could still reach that recipient. If so, those reports cannot rule out the failure. To extend a result to unexamined cases, establish why the relevant property must carry over or limit the conclusion. For a statistical estimate justify the population and sampling assumptions separately. An empty cell alone tells you neither what was tested nor the outcome.



##### C.3.A:B.4 - VA lane [A/I]


- **VA-1.** A proof carrier SHALL cite the exact claim, quantified kind, `KindSignature` edition, and assumed scope slices.
- **VA-2.** A proof of a universal claim need not invent a candidate; application to an actual candidate uses `Guard_CandidateUse` separately.
- **VA-3.** Cross-context proof reliance SHALL recover the target declaration and any required bridge channels, with their loss and R consequences.
- **VA-4.** If the proof check relies on a particular kernel, establish that the kernel used is qualified for this check. The declaration retains its expression properties, and classifying a candidate still requires the applicable criterion.

Example: a proof over `PassengerCarSignature@v4` assumes a dry-road slice. Reuse at Plant-B requires kind-identity and scope settlement, with bridges only where required. Application to VIN-17 then uses the Plant-B target signature and target judgment.



##### C.3.A:B.5 - LA lane [A/I]


- **LA-1.** Make declaration editions, slices, tested candidates and §3 results recoverable directly or by accessible exact references.
- **LA-2.** Boundary probing SHALL distinguish criterion boundaries from Scope boundaries.
- **LA-3.** A KindBridge assertion that records collapsed distinctions SHALL prompt assessment of their effect on the intended claim and use. Where those distinctions matter, repair coverage, restrict the supported use or refuse reliance. The bridge assertion does not alter target truth.
- **LA-4.** Freshness and SpanUnion independence SHALL remain explicit.

Example: rows `PassengerCar` and `LightTruck` use pinned signature editions; columns cover dry/wet slices. The tested VINs are exact candidates. If the missing sensor reading leaves one VIN’s classification unsettled, record `unknown` for that VIN.



##### C.3.A:B.6 - Qualify a tool for its intended use [A/I]


Qualify provers, checkers, measurement pipelines and classifiers separately. Classifier output may support a judgment. The tool is neither the candidate nor a substitute for satisfying the criterion. A version change can invalidate that support (EA-3).

- **B.6-1.** When a relied-on proof, observation or correspondence between meanings depends on tool qualification, the receiving guard SHALL recover the tool version used, the operations and conditions its qualification covers, and its qualification status at the time that matters for this use.
- **B.6-2.** Missing or weaker tool qualification MUST NOT be hidden by lowering the owning episteme's F or widening G. The receiving policy may require additional independent support, reduce or condition R, or refuse the use while preserving the exact unavailable-support reason.



##### C.3.A:B.7 - Evidence guards


**Guard_EvidencePlan_Typed** SHALL check planned declarations and slices, required bridges and assertions, candidate selection, freshness, independence and tool qualification. A plan supplies no candidate judgment.

**Guard_EvidenceAttach_Typed** SHALL bind each unit to its claim and use, declaration edition, slice, support relation, freshness and bridge consequences. For candidate-specific evidence or use, bind candidate and §3 result. Record membership and the tested property separately. State what the evidence supports or challenges. Refusing candidate use can leave valid negative evidence to attach (EA-3).

Both checks can use direct inputs or accessible exact references.



##### C.3.A:B.8 - Anti-patterns and remedies


| Anti-pattern | Remedy |
| --- | --- |
| one golden case stands for a kind | state the claim and plan coverage of subkinds and boundaries. Could a failure escape selection, observation or reporting? Establish what carries over to untested cases or limit the claim (§B.3) |
| a matrix row is treated as classification | name exact candidates and judgments in candidate-bearing cells |
| “latest data” | pin freshness and time policy |
| trusted tool substitutes for content support | recover the proof and premises or other support for the claim, including candidate facts when the claim concerns an individual candidate |
| bridge presence substitutes for target evaluation | use the independent target declaration and, for a candidate-bearing use, the judgment that the available grounds support for the target case |



##### C.3.A:B.9 - End-to-end example [I]


Plant A proves a braking claim under its pinned `PassengerCar` declaration and Scope. Its dry and wet tests identify the VINs, judgments, instrument version and measurements covered by its qualification.

For Plant B trace each measured quantity from the test procedure through the instrument and calculation to the reported value. Check units, reference points and operating conditions against what B’s claim requires. Apply EA-5, including any required bridges and R consequences, then the [evidence guards](https://fpf.tools/C.3.A:B.7) for each target candidate. If B also receives a newly qualifying subkind, which of A's proofs or trials covers it (EA-2)?

#### C.3.A:Annex C - ESG and Method–Work guards



##### C.3.A:C.1 - ESG obligations (normative)


For a state transition publishing or using a quantified claim, the ESG guard SHALL:

1. apply §4.1 steps 1–3 with both declarations, the required direction of compatibility and exact slice including any required `Gamma_time`;
2. apply §4.2 steps 3–6 for each actual candidate, distinguishing `not-applicable` from unsettled applicability and retaining the four-input result only if admissible;
3. also recover each required local use declaration and apply §4.4 for candidate use;
4. follow E-01, including R effects, required expression properties and freshness on their proper owners, then return the separate transition disposition.

ESG MUST NOT widen G to hide incompatibility, substitute a label for a judgment or turn `unknown` into `false`.



##### C.3.A:C.2 - Method–Work obligations (normative)


Open this Method–Work guard when capability, method and WorkPlan are part of the prospective or actual Work use. A transformation identified under A.3/A.3.4 may already be a sufficient result: natural, spontaneous or formal change, for example, can be described without claiming Work.

Apply A.13 when the claim concerns scale-free agency. If the receiving use also claims that particular Work occurred, establish that occurrence under A.15.1. Identify who acts and what changes. For A.12:4.2 Reflexive Split, establish two distinct participants and the part relation of each to their common containing holon. Where the work instead concerns joint dynamics without separable acting and affected participants, use the applicable dynamics, interaction or causality account.

Method–Work use has two different boundaries.

**Prospective entry.** Check whether the holder's capability, method, `U.WorkPlan`, JobSlice and inputs support starting. Distinguish the ability itself from statements about it and assessments of their currency. The entry decision concerns the proposed execution. The work of preparing and revising the plan may already have occurred.

During planning, use §4.3 to project what the proposed execution would require of others and what it could prevent. Return any threatened obligation and its grounds while the responsible participant can still change the proposal ([C.43 §4.1.1](https://fpf.tools/C.43:4.1.1)). If that exchange itself commits resources, include the commitment when reassessing entry. Establish any work already set in motion on its own grounds.

**Actual result or acceptance.** Identify `W : U.Work` under A.15.1 as an independently grounded, dated 4D occurrence. Distinguish W from its kind and from a log or assurance episteme whose content designates W.

A conforming Method–Work check SHALL:

1. recover from the method and job what each input must supply and which outputs must be obtained from which inputs, in what quantities and at what times. Include their dependencies and any terms governing acceptance. Pin the expected kinds and signature editions;
2. for cross-context candidates, compare kind identity and recover target declarations and any required bridges;
3. require the capability's governed Work scope to cover exact JobSlice with explicit time;
4. for every actual input candidate and, after execution, every actual output candidate relied on, check admissibility and evaluate the four-input judgment under its pinned expected declaration only when admissible, preserving all three values;
5. use exact local use declarations and, where applicable, judgements under them (§4.4) when procedural tailoring is used;
6. apply any justified bridge consequence to R, then check capability measures, qualification/currentness, and fit as separately governed predicates before deciding entry or acceptance;
7. for prospective entry, return only the entry disposition for the proposed execution and keep W absent. Account separately for the forecast and any work already done.
8. after execution, establish which outputs W actually delivered for these inputs. Before acceptance match them to what was due under step 1, including any required input-to-result relation. For a calculated result, identify the inputs used and recover what the order allows for the required inputs. Where a rule fixes the result, compare with that result or use a valid verification. Where a range or several combinations are allowed, check the delivered values against all the applicable limits together. If the procedure itself is prescribed, establish which rule and version were actually applied and check that they meet that obligation too (§C.4). A check confined to submitted outputs can pass even when a required result is absent (§4.3);
9. keep W, inputs, outputs, JobSlice, capability, plan, logs, and assertions distinct; and
10. refuse the affected use when a prerequisite for that entry or acceptance fails or remains unestablished. Preserve the actual finding (E-04).



##### C.3.A:C.3 - Ready-to-use skeletons


**ESG_TypedGate(Claim, claimKind, claimSignatureEdition, receiveKind, receiveSignatureEdition, TargetSlice, candidates?).** Apply the [ESG obligations](https://fpf.tools/C.3.A:C.1), recovering any required local use declaration from the transition rule. Use the applicable declaration, Scope, reliance and policy checks without a judgment where no candidate is involved. Reuse shared checks under E-01.

**MethodWork_EntryGate(Capability, WorkPlanRef, JobSlice, inputCandidates, inputDeclarations).** Recover the method, holder and promised output declarations from the referenced plan and capability. Check [prospective entry](https://fpf.tools/C.3.A:C.2) and freshness in E-01 order. Return entry allowed or refused. Leave W absent.

**MethodWork_ResultGate(W, JobSlice, actualInputs, actualOutputs, declarations, ResultRecordRef?).** Identify W under A.15.1. Recover its performer, method, capability and any governing plan. Apply the [Method–Work obligations](https://fpf.tools/C.3.A:C.2) in E-01 order before acceptance. Was everything due obtained from the right inputs? Keep the optional record as a separate episteme about W.



##### C.3.A:C.4 - Worked examples [I]


**ESG braking policy.** The claim pins `VehicleSignature@v4` and the dry/wet TargetSlice. The consumer is restricted to `PassengerCar`, and `SubkindOfObtains(PassengerCar, Vehicle; plantVehicleScheme)` holds under the paired exact declaration editions.

For VIN-17, apply §9 E1 in this slice. If missing brake-configuration data leave the passenger-car criterion unsettled, record `unknown` and refuse the transition. Otherwise use the established result.

**Risk-score Work entry and occurrence.** For `ComputeRiskScore` in JobSlice `api-v2.3/eu-west/t-204`, suppose the missing grounds in §9 E3 are now available and establish that `req-884` meets the pinned `AuthenticatedRequest` criterion. With the other entry conditions met, allow execution. This still leaves performance open.

After execution, actual `W = RiskScoreRun-2026-07-22T10:03Z-884 : U.Work` is independently grounded as the dated world-side occurrence. `RiskScoreRunLog-884` is a separate episteme designating W. The output score value is a separate candidate evaluated under its declared output kind and signature edition. Trace `req-884` from receipt through the inputs used by this run to the score it returned. Check what linked the records, which rule version the service applied and when it produced the score. For the value itself, compare it with what the prescribed rule gives on those inputs or use an applicable verification of the computation. Accept only if the required score was produced for this request under the prescribed rule and within any required window. A valid score from another request could pass the type check.

**Cross-context plant use.** The source claim and source kind cross via separate Scope and KindBridge channels. Plant-B recovers its own target declaration and evaluates TransportUnit candidate TU-9. Bridge assertions affect R; they do not classify TU-9 or create the later Work occurrence.



##### C.3.A:C.5 - Anti-patterns and remedies


| Anti-pattern | Remedy |
| --- | --- |
| widening Work scope to hide an input mismatch | repair declaration compatibility, adapter, local use declaration, or bridge; otherwise refuse |
| calling JobSlice or WorkPlan the work | before execution keep W absent; after execution identify the independently grounded dated W |
| treating a log or result row as W | check which occurrence, if any, the record identifies. Establish W on its own grounds (§C.2). A row can report a result without identifying the work that produced it |
| omitting the exact candidate or signature edition | pin all four classification inputs and, for a tailored use, the local use declaration edition (§4.4) |
| converting unavailable support to `false` | preserve any independently settled result (EA-3). Decide admission separately. |
| treating bridge or adapter records as target truth | use the target declarations and establish any required candidate judgments on their applicable grounds |

