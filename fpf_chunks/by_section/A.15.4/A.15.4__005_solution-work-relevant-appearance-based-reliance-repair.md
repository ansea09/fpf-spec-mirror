---
chunk_kind: "child"
pattern_id: "A.15.4"
pattern_title: "Work-Relevant Appearance-Based Reliance Repair"
section_id: "A.15.4:3"
section_title: "Solution - Work-Relevant Appearance-Based Reliance Repair"
source_path: "FPF-Spec.md"
output_path: "by_section/A.15.4/A.15.4__005_solution-work-relevant-appearance-based-reliance-repair.md"
commit_sha: "2518c6d3d0081f00da7bdc01c1570fdb1a088792"
heading_path:
  - "A.15.4 — Work-Relevant Appearance-Based Reliance Repair"
  - "A.15.4:3 — Solution - Work-Relevant Appearance-Based Reliance Repair"
line_start: 33147
line_end: 33284
dependencies:
  - "A.10"
  - "A.13"
  - "A.15"
  - "A.15.1"
  - "A.15.5"
  - "A.16.0"
  - "A.2.1"
  - "A.2.5"
  - "A.2.8"
  - "A.2.8.PER"
  - "A.2.9"
  - "A.20"
  - "A.21"
  - "A.6"
  - "A.6.B"
  - "A.6.C"
  - "B.3"
  - "C.2.1"
  - "E.10"
  - "E.10.MOVE"
  - "E.17"
  - "E.17.EFP"
  - "F.6"
keywords:
  - "allowed or blocked use"
  - "appearance-based reliance"
  - "copied approval"
  - "credential"
  - "dashboard"
  - "exact attempted use"
  - "generated explanation"
  - "governing pattern and direct object"
  - "optional comparison rows"
  - "orientation and source-finding"
  - "prerequisites"
  - "project-side reference"
  - "publication face"
---

### A.15.4:3 - Solution - Work-Relevant Appearance-Based Reliance Repair



#### A.15.4:3.3 - Core stress-case rule


**Ordinary local note.** The opening sentence or six-line note can stop at the first missing prerequisite for source finding or to withhold reliance on that route. Another sufficient basis can still warrant the action.

Treat an irreversible use or one with external impact as high-impact. For several prerequisites, a high-impact use, audit, handoff, or later reliance, keep each prerequisite separately recoverable together with the allowed use, blocked overread, and recovery or stop condition. Use a sufficient note, accessible source account, or worksheet selected for comparison or inspection.

The reliance appearance may be a tile, credential view, approval-looking memo, generated explanation, copied review, provenance mark, API wording, functional-description publication, or composed source-relation chain. The A.15.4 check asks whether every direct object required by the attempted use resolves and meets the posture and currentness predicates defined for that object, not merely whether a project-side reference is named or the reliance appearance is impressive, fluent, easy to inspect, or visually salient.

**Choose the worksheet detail by use.** The questions below help recover the distinctions required by the attempted use and each prerequisite's own rule. Such a rule may require assignment identity, assignment state, credential status, assurance, currentness, revocation, or cross-context detail. Keep that detail available in whichever expression serves the use. The fields can help an ordinary note or a separately identified C.2.1 account.

| Field | Working question |
| --- | --- |
| acting or affected system | Who would act, rely on the appearance or be affected? Use ordinary practitioner wording unless a precise System, Agent or dated Work claim is needed; then recover the applicable A.1, A.13 and A.15.1 basis. |
| system-role-assignment claim | Which assignment occurrence is being claimed, and which `U.SystemRoleAssignment` species declares it? A context field ending in `...SystemRoleAssignmentRef` is typed by `U.RelationRef constrained to U.SystemRoleAssignment` and resolves the occurrence. Keep capability, authority, responsibility, and Work attribution separately recoverable. |
| intended work or work target | Is the user planning intended work, relying on a dated `U.Work` occurrence or result, or making another reliance claim? Name that branch and its required relation or result before the reliance appearance guides it. |
| affected resource or claim | Which resource, claim, gate, credential, credential-status, system-role-assignment-state relation or assertion, evidence, approval, or source-finding pointer with an authority relation is supposedly affected? |
| context | Which bounded context, environment, project slice, API setting, connector setting, protocol setting, or relying situation makes the claim applicable? |
| policy or gate version | Which policy, gate profile, constraint version, method version, or register edition applies to the claim? |
| time window | During which window is the claim, effect, source relation, or recovered-use boundary claimed to hold? |
| currentness or revocation field | Is the source relation current, stale, revoked, superseded, expired, contradicted, or unknown? |
| issuer or required reference | Which issuer, project reference, register entry, source-currentness or credential-status record, speech act, gate decision, evidence relation, or work-occurrence record is required for the current use, and where is its criterion defined? |
| verifier or relying context | Who is checking or relying on the claim, and in which context? |
| evidence or attestation relation | Which independently established evidence, provenance, or attestation relation does the A.10 account cite for this claim and bounded use? |
| sourceRelationClass | Which `E.17:5.1b` source-relation class or claim-use class applies to the reliance appearance and required claim or use? |
| unsupported effect | Which requested work claim, reliance claim, required value, or downstream effect remains unsupported and needs narrowing, repair, reopening, probing, or blocking? |

Start with the A.15.4 first repair checks above when the reliance appearance is being used as a reason for intended work, reliance, or a work-relevant claim. If the direct question is already known, use the §3 lookup and apply its predicate; permission or authority uses the single branch there. Use A.15.4 while the required object, applicable test or basis for the attempted use still needs recovery.

**When a reliance appearance seems to authorize work or reliance.** Use A.15.4 when a publication, display, credential view, wording, or explanation looks like permission, prohibition, readiness, or evidence for intended work or reliance. Ask what the user intends to do next, what relation or result would make that use admissible, and which test and supporting facts that claim requires.

Name the record or relation that authorizes, forbids, records, or supports the required claim under its subject pattern. Use `E.17:5.1c` for the shared meanings of `orientation use`, `reliance use`, operative claim, unsupported downstream use, and `reopen trigger`; use `E.17:5.1d` when the primary question under repair belongs to another FPF rule or result.

Name the attempted use, recover each required object and apply its governing predicate. Keep episteme, publication and display distinct when those differences affect access or reliance. Follow a record's reference and inspect the content needed for obtaining, applicability, currentness and evidence. Cite the defining ClaimGraph when its identity changes the use; an ordinary pattern citation is otherwise sufficient.

**Positive repaired disposition.** Recover one complete basis the rule allows for this use. Confirm that its prerequisites hold together and each satisfies its own criterion, applicability, currentness and required evidence or source relation. Reuse unchanged applicable results. A permission/norm conflict retains its separate A.2.8.PER disposition: an unresolved or norm-selecting result blocks the affected use without cancelling an independently obtaining grant. State the next supported action; a failed prerequisite blocks only the use depending on it.

Reliance dispositions after prerequisite recovery:

| Work or reliance disposition | Use when | Minimum useful result |
| --- | --- | --- |
| Orientation or source-finding note | The reliance appearance is only a publication face, publication carrier, rendering, cue, retrieval cue, learning aid, or reversible local probe trigger. | Use a sufficient ordinary sentence or note. Name the first missing direct object in plain language; choose `RequiredPositionEntries` only when rows help the current comparison or inspection. |
| Supported bounded reliance | Each prerequisite for the attempted use meets its own criterion, case facts and applicable conditions. | Keep each independently required object recoverable in a sufficient note, accessible source account or selected rows. Include participants, scope, window, assignment, capability, authority and responsibility only when the use consumes them. Retain any additional conditions required for high-impact use under its applicable rule. For each required permission or authority claim, apply the matching row in the branch below or its direct governing rule. |

If the worksheet helps, use only the rows and fields that the attempted use needs:

| Field | Value |
| --- | --- |
| `RelianceAppearanceRef` | Name the appearance being relied on by value, such as the dashboard tile, credential view, copied text, generated explanation, publication face, publication carrier, rendering, or source-finding cue. |
| `RelianceAppearanceKind` | Name the encountered object or relation kind without granting authority by appearance: selected `U.Episteme`, `EpistemePublicationRelation` occurrence or reference, publication form, MVPK face, publication carrier, rendering, `PublicationUnit`, dashboard tile, credential view, generated wording, copied wording, or source-finding cue. |
| `WorkOrRelianceUseKind` and `WorkOrRelianceUseRef` | Name the use being justified by value: intended work, reliance on a claim, reliance on a dated `U.Work` occurrence, method-family selection, selected method, method of work, work plan, planned work, work result, result measurement, release reliance decision, non-work reliance claim, work-relevant P2W claim, or P2W chain position. A planned baseline remains claim content in one `U.WorkPlan`; performed work becomes `U.Work` only after its actual performer is identified and that performer's A.13 core basis is independently recovered and the dated occurrence is independently admitted through `A.15.1`; for a work-result measurement, use C.16 to distinguish the measurement, its result and the episteme stating that result; use A.10 when a separate reliance account is needed. |
| `RequiredPositionEntries` | In this worksheet, use one row per independent direct object, whether it is a claim, instituted effect, relation occurrence, result with a pattern-defined criterion, gate decision, assignment, evidence/currentness relation, plan, or other prerequisite. Each row names its `SubjectPatternLocator`, exact `DirectObjectKind`, native typed `ProjectSideObjectRef`, `RequiredPostureOrCurrentness`, and `DependencyOnAttemptedUse`. The locator must identify the pattern whose content defines, constrains, or tests that direct object. Do not pack several independent prerequisites into one row or coerce their native refs into one generic `U.EntityRef` list. |
| `AllowedUseNow` | State the safe current use. `proceed-inside-recovered-relation` is allowed only after every required entry passes its `RequiredPostureOrCurrentness` and exact-use match; otherwise retain orientation, source-finding, bounded probe, repair request, narrowed reliance, or blocked unsupported use. |
| `AppearanceOverreadBlocked` | State the overread being blocked, such as treating display color as gate passage, copied approval as a current speech act, a credential screenshot as permission, or a generated explanation as evidence. |
| `RecoveryOrStopCondition` | Name the failed prerequisite and what would restore the required basis. Before proceeding, revisit that result and any dependencies affected by the change; reuse unchanged applicable grounds. Apply each direct object's criterion and keep separately required conflict, gate and readiness results recoverable. |

**Borrowed episteme and publication discipline.** A.15.4 borrows the `C.2.1`, `E.17`, and `E.24.PUB` distinctions. The claim-bearing FPF kind here is `U.Episteme`. When availability of its selected edition matters, name the `EpistemePublicationRelation` occurrence or reference. Publication forms, MVPK faces, publication carriers, renderings, `PublicationUnit` instances, and source-finding cues are separate kinds or relation positions in the case; no publication-kind shortcut replaces them. A planned baseline remains one `U.WorkPlan` episteme; any A.15.3 planned-filling rows remain declaration-local ClaimGraph content inside it. Keep launch and finalization values distinct from the project records stating them; decision logs remain gate or decision records, performed-work evidence remains evidence, and dated Work occurrences remain `A.15.1` matters.

When a prerequisite or its applicable test is incomplete, name the attempted work or reliance use and choose the lightest sufficient continuation. Combine the actions below as needed, adding project-side reference detail when the governing rule or receiving use requires it:

1. Use the reliance appearance only for orientation or source-finding.
2. Reopen the selected source `U.Episteme` for the current claim, the `EpistemePublicationRelation` occurrence when availability is the issue, the source-bearing relation, register entry, direct record, or direct relation; or refresh source-currentness, credential-status, system-role-assignment-state, context-state, or another currentness relation.
3. Narrow the proposed use to the participants, action, target, context and window covered by the recovered rule or result. Recover capability through A.2.2, precise assignment-bound Work attribution through F.6, and authority or responsibility through its direct predicate only when the use requires that claim; keep a missing governing rule explicit.
4. Use a bounded reversible probe when its own conditions permit it. Add a WorkPlan only when coordination of that probe needs one; reversibility supplies no missing permission or safety condition.
5. Separate finding or exposing the missing source from assigning its repair. For source finding, ask an identified issuer, maintainer, verifier, holder, publisher, source contact, or acting user to expose the source or record using the direct source, publication, register, communication, access, or contact fact already available. For an allocation or duty to repair, apply §3.4 to that distinct claim. Keep the supported information request available and every additional missing gate, evidence, assignment, state, currentness, or boundary object separately recoverable.
6. Repair the `U.WorkPlan`, `U.MethodDescription`, dashboard label, source-relation link, or boundary wording that made the overread plausible.
7. Proceed only inside the recovered scope and window.
8. Block only the work claim or reliance claim that lacks the required relation.



#### A.15.4:3.4 - Repair assignment rule


**Missing source exposure versus repair assignment.** If a required source or record is unavailable, ask an identified issuer, maintainer, verifier, holder, publisher, source contact, or acting user to expose or locate it using the available direct source, publication, register, communication, access, or contact fact. Assign repair work through the applicable allocation rule and its case facts. A claim of responsibility, commitment or duty, permission, or authority needs its own predicate, participants and grounds: permission to repair does not by itself allocate the work, and allocation does not by itself institute a duty. Use A.2.8 for an asserted commitment or duty and the §3.5 permission branch when that claim is current. A system-role kind or assignment contributes only the applicability ground consumed by the particular rule.

Keep the reason for an unresolved repair claim precise under A.6.RCD: use `missing-governor` when the needed predicate or governing condition is absent, `missing-information` when a deciding fact is unavailable, and `factually unsupported` when sufficient facts fail the positive test. A failed positive test alone does not establish a negative claim. These limits apply to the affected allocation, duty or other stronger claim; retain a source-finding request or narrowed use whose own conditions are satisfied.

**Reliance-appearance kind check.** First name the kind of the reliance appearance: episteme, publication occurrence, publication form, carrier, rendering, dashboard tile, credential view, generated/copied wording, or source-finding cue. If it exposes a typed ref, follow that ref to the required relation or result and apply the criterion defined in its `SubjectPatternLocator`. Resolve a defining or constraining `ClaimGraph` only when the rule identity or edition changes this use. If the required object and its grounds remain unrecoverable, retain only the supported orientation or source-finding use. A record's content may supply those grounds even though its form alone does not.

**Source-relation guard.** A dashboard tile may guide release when its content exposes the applicable `GateDecisionResult`, scope and window, with the evidence and currentness grounds required for this reliance. Release urgency, display color, copied wording or fluency cannot supply a missing prerequisite.



#### A.15.4:3.5 - Prerequisite lookup table


Patterns and checks by required direct-object kind:

- cue-only orientation: use only for attention, learning, source-finding, or a reversible local probe trigger; stay with `A.16`, `A.16.1`, or `A.6.A` when those claims are being made.

**Permission and authority branch — for a live permission or authority claim.** Start with what the reliance decision requires. An affirmative standing rule can directly permit an action. Establish its applicability to the beneficiary and circumstances. For exercise under such a rule, establish the actual eligible action. For incompatible norms, establish which one governs under the applicable priority or resolution rule. Where an instituted grant or decision is claimed, the rows below identify its grounds.

| Plain question | Pattern and required object | What closes or blocks this branch |
| --- | --- | --- |
| Who performed an approval, authorization, delegation, grant or revocation communication? | `A.2.9` for each claimed `U.SpeechAct` occurrence. | Recover the actual communicative Work under A.13 and A.15.1. One representative may act for several parties, several performers may issue a joint declaration, or a rule may require separate approvals. Establish each contribution that the rule uses, its authority and any F.6 assignment attribution on which the claim relies. Keep the act’s scope, time and evidence with the act. Establish its institutional effect under the applicable rule. |
| Does a policy-valid strong grant currently obtain for this beneficiary and action? | `A.2.8.PER`; one `GrantedPermissionRelation@Context` occurrence. | Match beneficiary, action specification, policy/context, scope/window, and the act or combination that instituted the grant under the rule. A joint act has one `SpeechActRef`. Separate required approvals have distinct act references. A valid revocation, supersession, or policy failure may prevent or end the grant. An unresolved same-case conflict can block this attempted use without making the grant cease to obtain; keep those results separate. This is the permission-side instituted effect. |
| Before action, did a current frame complete enough for this use contain no applicable prohibition? | `A.2.8.PER`; one `NonProhibitionFinding@Context`. | Name the frame, use, beneficiary/action, scope/window, and evaluation. A stale or incomplete frame returns `unresolved`, not permission. |
| Did dated Work actually exercise one obtaining grant? | `A.2.8.PER`; one `PermissionExerciseRelation@Context` occurrence. | Identify the performers of the claimed exercise under A.13 and admit the dated Work under A.15.1. Where joint action is required, establish the eligible contributions together. Providing technical support can fall outside the action covered by the grant. Match its action and scope to the grant, which must obtain throughout the exercise interval. An assignment beneficiary requires the named covering assignment with that performer as holder. A kind beneficiary requires a covering assignment with that holder, the named kind in its declared kind slot, and satisfaction of the policy's eligibility rule. For a party beneficiary, the performer must be that party or act under the obtaining on-behalf-of relation licensed by policy. Use F.6 when the receiving claim additionally needs precise assignment-bound attribution. No dated Work means no exercise; non-exercise is not violation. |
| After Work, did a current sufficiently complete frame find no applicable violation? | `A.2.8.PER`; one `NonViolationFinding@Context`. | Independently admit the acted-on Work under A.13/A.15.1. Recover the checked frame, its sufficient completeness and currentness, applicable prohibitions, evaluation and finding. Identify a separate dated evaluation Work only if that occurrence is asserted; then it needs its own admission basis. If the prohibition concerns representation, establish the mandate covering each relevant performer and contribution. Use F.6 for a claimed assignment-bound attribution. Exercise or non-exercise alone settles no violation result; a stale or incomplete frame returns `unresolved`. |
| Do an obtaining grant and a current norm reach incompatible conclusions for the same beneficiary/action and overlapping scope/window? | `A.2.8.PER`; one `PermissionNormConflictFinding@Context`. | For `settledByApplicableRule`, cite the policy rule whose conditions match and which selects the governing claim. For `settledByDecisionResult`, recover the current `PermissionConflictResolutionResult@Context` and its decision basis under A.2.8.PER:4.6. Identify the deciding Work and required authority, including any combination of decisions. Check the direct result, selected grant or norm, effective scope and window and reopening condition. Use F.6 for each required assignment-bound attribution. If neither branch resolves the conflict, keep it `unresolved` and block the affected use. |
| Is an actual system or separately governed party obliged, prohibited, or given a recommendation-as-duty? | `A.2.8`; one `U.Commitment`. | Name the actual duty bearer, direct predicate, modality, exact referents, scope and window, applicable constitutive policy and rule, and actual instituting basis. A system-role kind or assignment may satisfy a rule antecedent but is not the duty bearer or commitment. The utterance, record, and carrier are not the commitment. |

Keep any required gate decision (A.21) or readiness result (A.15.5) separate. Test each permission or authority claim by the applicable row above or its direct rule. Keep its own result. When only a permit, badge, message, record or tile is visible, use it to orient yourself or find the source. Before relying on it, establish each prerequisite for that use.

| What do you need to establish? | What to recover |
| --- | --- |
| A boundary, policy, API, schema or wording such as “allowed”, “authorized”, “approved”, “recommended” or “guaranteed” | Split the statement under A.6 or A.6.B. Identify the claim, quadrant and governing pattern. For permission wording use A.6.B's permission branch. For actual permission apply the rule or row above. A.6.B recommends stable `L-*`, `A-*`, `D-*` and `E-*` IDs. A material dependency needs an ID or canonical location. A one-off sentence needs no separate Claim Register. |
| Assignment or status | For assignment recover the A.2.1 occurrence and declared species. For its state use A.2.5 `SystemRoleAssignmentStateRelation`. Apply the credential-status rule to the credential, the direct state pattern and record to a context state. Retain any A.21 decision that established the state. |
| Gate decision or passage | Recover the A.21:4.1 `GateDecisionResult` referenced by the local `GateDecisionRef`, including `gateRef`, `profileApplicationRef`, profile and version, complete effective check set, check-application results and mappings, `rationale`, decision and action consequence, scope, window and recheck condition. Use `DecisionLogRef` for access, audit or replay through a log or when policy requires it. Retain required replay or freshness pins. |
| Flow constraint validity | For the A.20 `ConstraintValidityResult` retain evaluation state, outcome if present and `witnessOrReason`, plus `PathId` or `PathSliceId`, window, sentinel and pins as applicable. For gate use recover the `GateCheckRef` to the `GateCheckApplicationResult` citing that result by `sourceResultRef`. |
| Performed Work, such as release, deployment, repair, inspection or rollback | Establish each actual performer and its A.13 basis from performance facts. Admit dated `U.Work` independently under A.15.1. Use F.6 separately if the claim identifies the assignment under which the Work took place. For reliance use A.10 to recover the direct evidence or provenance relation. |
| Evidence, provenance, authenticity or currentness, including credentials, copies and generated material | Establish each direct relation under its own rule. The A.10 account describes those relations and cites their grounds and currentness facts. Keep the `RelianceDisposition` for this claim and use. |
| Assurance | First apply the direct test for safety, compliance, trust, release or the characteristic at issue. If assurance is required, recover the B.3 typed claim, limits and reopening condition or the decision to reject, downgrade or forgo assurance use. |
| A generated explanation | Recover the operative claim and its grounds. Use A.10 for replay of the evidence and provenance account. If the kind of explanation affects review or use, recover the E.17.EFP classification for the source or target episteme, the required relation between them and any publication occurrence affecting availability. |

For consequential reliance keep the participants, conditions and evidence for each required claim recoverable. A supported narrower use can end with orientation, source finding or a permitted reversible probe.

Quick dispositions:

| Encountered case | First `A.15.4` disposition |
| --- | --- |
| Release dashboard tile | Rely on the tile for gate passage only if it exposes the current A.21 result with `decisionValue=pass`, directly or through the log, for this release or work target, environment, scope, window, profile and version, with current A.10 support. Otherwise use the tile for display or source finding. Open B.3 for a separate assurance claim. |
| Copied review summary or approval | Follow the copy to the current source. Apply the rows above for each claim you need, including any permission, gate decision, performed Work, attribution and evidence. |
| A predecessor marked a trial “checked” | Which version ran, with which inputs, against which requirement? Does this order accept the earlier result or require a separate performance (A.15.1:12)? A recorded response may still answer a revised question even when the new assignment calls for a fresh run. For a new run check the applicable entry conditions, including any required readiness verdict (A.15.5) and permission for the proposed performer. |
| Delegation chain with forwarded approval | Each link names delegator, delegatee, delegated operation or work class, affected work target, affected resource, affected claim, scope, window, the delegation record or relation permitting delegation, subdelegation allowance if any, revocation relation, currentness relation, and evidence relation. Test authority to delegate at each handover and the chain’s effect now. A forwarded copy alone cannot settle either. |
| System-role-assignment, revocation, assignment-state, or credential-status display | Resolve an assignment claim to both its occurrence and declared `U.SystemRoleAssignment` species. Resolve the other claims to the assignment-state relation, state-changing speech act, context-state record, credential proof or credential-status result, or gate decision with freshness field, revocation relation, or revocation record; visual display cannot defeat a higher-priority revocation or supersession relation. |
| Conflicting source relations | Do not resolve by color, visual salience, copied wording, or apparent recency. Name source-relation order, the decision or rule establishing that order, freshness policy, and supersession rule; keep the affected claim or effect contested until resolved. Source finding or a bounded reversible probe needs its own grounds (§3.3). |
| Register-backed credential status | Identify the entry episteme, publication and rule giving the register authority for this claim. Test the needed status, assignment, grant, exercise or finding with its evidence, currentness and revocation conditions. Apply the performed Work row to any claimed checking or other Work. The entry alone establishes neither exercise nor non-violation. |
| Rollback command-like cue | Treat the display as a cue; use A.6.A when action-invitation wording leaves its intended claim unclear. Recover any command, authorization, performed-work or result claim independently under the pattern that defines or tests it. |
| Generated explanation says "authorized" | Use the explanation only to find source publications, claim-bound source relations, or required relations and results. If permission or authority is the live claim, route through the single branch above. The explanation itself supplies none of that branch's objects and proves neither gate passage nor performed work. |
| Extracted source publication, rewrite, representation shift, explanation, then gate or release claim | Identify the operative claim and the basis required for the gate or release use. Return to the source-bearing side or repair a transformation when that use depends on a distinction, source relation or result no longer recoverable after the transformation. Retain independently established support and unaffected uses. Establish each required transformation, evidence, explanation, gate or assurance claim under its own rule before allowing the dependent use. |
| Repeated green-tile failures without recoverable source relation | Treat recurrence as upstream source-relation repair work: expose decision refs, fix dashboard semantics, add claim-bound source relations and currentness, revise boundary wording, or add review cues so the acting user is not repeatedly forced to reconstruct missing source relation. |

