---
chunk_kind: "child"
pattern_id: "A.15.4"
pattern_title: "Work-Relevant Appearance-Based Reliance Repair"
section_id: "A.15.4:3.1"
section_title: "Archetypal Grounding - Worked Dashboard And Approval Examples"
source_path: "FPF-Spec.md"
output_path: "by_section/A.15.4/A.15.4__006_archetypal-grounding-worked-dashboard-and-approval-examples.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.15.4 — Work-Relevant Appearance-Based Reliance Repair"
  - "A.15.4:3.1 — Archetypal Grounding - Worked Dashboard And Approval Examples"
line_start: 36417
line_end: 36484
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

### A.15.4:3.1 - Archetypal Grounding - Worked Dashboard And Approval Examples

**Where would you look first (§3.5)?**

| Encountered case | First `A.15.4` disposition |
| --- | --- |
| Release dashboard tile | Rely on the tile for gate passage only if it exposes the current A.21 result with `decisionValue=pass`, directly or through the log, for this release or work target, environment, scope, window, profile and version, with current A.10 support. Otherwise use the tile for display or source finding. Open B.3 for a separate assurance claim. |
| Copied review summary or approval | Follow the copy to the current source. Apply the rows above for each claim you need, including any permission, gate decision, performed Work, attribution and evidence. |
| A predecessor marked a trial “checked” | Which version ran, [which inputs did it use](https://fpf.tools/A.15.3:4.5) and under what conditions? Which response did the trial call for then, what did it return and what does this order require now? Does this order accept the earlier result or require a separate performance (A.15.1:12)? A recorded response may still answer a revised question even when the new assignment calls for a fresh run. For a new run check the applicable entry conditions, including any required readiness verdict (A.15.5) and permission for the proposed performer. |
| Delegation chain with forwarded approval | Each link names delegator, delegatee, delegated operation or work class, affected work target, affected resource, affected claim, scope, window, the delegation record or relation permitting delegation, subdelegation allowance if any, revocation relation, currentness relation, and evidence relation. Test authority to delegate at each handover and the chain’s effect now. A forwarded copy alone cannot settle either. |
| System-role-assignment, revocation, assignment-state, or credential-status display | Resolve an assignment claim to both its occurrence and declared `U.SystemRoleAssignment` species. Resolve the other claims to the assignment-state relation, state-changing speech act, context-state record, credential proof or credential-status result, or gate decision with freshness field, revocation relation, or revocation record; visual display cannot defeat a higher-priority revocation or supersession relation. |
| Conflicting source relations | Do not resolve by color, visual salience, copied wording, or apparent recency. Name source-relation order, the decision or rule establishing that order, freshness policy, and supersession rule; keep the affected claim or effect contested until resolved. Source finding or a bounded reversible probe needs its own grounds (§3.3). |
| Register-backed credential status | Identify the entry episteme, publication and rule giving the register authority for this claim. Test the needed status, assignment, grant, exercise or finding with its evidence, currentness and revocation conditions. Apply the performed Work row to any claimed checking or other Work. The entry alone establishes neither exercise nor non-violation. |
| Rollback command-like cue | Treat the display as a cue; use A.6.A when action-invitation wording leaves its intended claim unclear. Recover any command, authorization, performed-work or result claim independently under the pattern that defines or tests it. |
| Generated explanation says "authorized" | Use that wording to find source publications, claim-bound source relations, or required relations and results. If permission or authority is the live claim, route through the single branch above. Check any grounds the explanation conveys under the applicable rule (§3.5). The word alone establishes neither authority nor gate passage nor performed work. |
| Extracted source publication, rewrite, representation shift, explanation, then gate or release claim | Identify the operative claim and the basis required for the gate or release use. Return to the source-bearing side or repair a transformation when that use depends on a distinction, source relation or result no longer recoverable after the transformation. Retain independently established support and unaffected uses. Establish each required transformation, evidence, explanation, gate or assurance claim under its own rule before allowing the dependent use. |
| Repeated green-tile failures without recoverable source relation | Treat recurrence as upstream source-relation repair work: expose decision refs, fix dashboard semantics, add claim-bound source relations and currentness, revise boundary wording, or add review cues so the acting user is not repeatedly forced to reconstruct missing source relation. |

**Constructed example of a release decision.**

At 09:20 UTC on 2026-05-08, a green tile for `Release-2026.05.08-prod` points to an unavailable gate decision. The immediate question is whether the release gate passed; the engineer uses the tile for source finding and withholds that claim. The source now yields `GateDecision-May08-prod`: `pass` for that release in production during 09:00–10:00 UTC, under the applicable GateProfile, with its required evidence and currentness basis. Matching the release, environment and window supports gate-passage reliance. It establishes neither deployment nor any separate permission or readiness prerequisite. A later superseding `block` decision reopens this reliance and the decisions depending on it. The repair exposes the decision reference, scope and window on the tile, so the next receiver can follow that decision directly.

Use the §3.5 rows to check the recovered decision for this release. Resolve the current A.21 result directly or via `DecisionLogRef`. Match the profile version and check the required replay or freshness pins. If relying on the tile, also use A.10 to check the dashboard query, publication-carrier integrity, evidence references, time, window, freshness field and revocation relation or record in the verifier's and user's contexts. Could a stale display or copied status explain the tile?

What else must the engineer answer? For flow constraint validity recover the A.20 result and its `witnessOrReason`. For a separate assurance claim use B.3 with the target, evidence, limits and reopening condition. For readiness use A.15.5. For deployment use the performed Work row and, if the assignment matters, F.6. The tile's color alone establishes none of these claims. Approval, permission, compliance and rollback success each need their own grounds.

Approval memo green-tile case:

An authenticated approval memo can establish the status of an approval within its scope and window when the decision rule and the content warrant that use. To attribute the approval to particular participants, establish the act or combination of acts, who performed them and any required mandates under A.2.9 and the governing rule. For exact assignment-bound attribution, use F.6 for that performer and act. The publication or copy, evidence for the decision and the decision’s effect remain separately identifiable. A claim of subsequent release, deployment or rollback needs evidence about that work.

Credential-status and system-role-assignment-state green-tile case:

A contractor presents a credential about an inspector. The entry in the register reports no revocation. The rule for this shift also excludes suspended credentials. Check the suspension entry for the same credential and period. Even two favourable answers leave two questions. Was this inspector assigned to this job? Was the proposed action permitted? The contractor’s presentation settles neither. Apply the register rule to the claim it covers, with the required evidence and freshness. Recover authorised entry-producing Work only if the rule or the claim calls for it (§3.5).

**Who can settle the question?** The acting practitioner and the reviewer can go straight to the [prerequisite they need](https://fpf.tools/A.15.4:3.5). A release engineer might need both the gate decision and proof of deployment. The contact who can expose a decision, register entry, revocation, assignment state or evidence need not have any duty to repair it (§3.4). If several users have to reconstruct the same connection, a manager can have it exposed at the source (§3.5).

For a state label intended to guide action, expose the source reference and the scope, time and currentness needed by that action. For example: `Gate decision: pass; GateDecisionRef; release; environment; window`. Add a denied overread only when it is locally plausible and changes the use; F.19 governs that wording decision.

For incident learning, retain only the content needed to explain or repair the overread:

- encountered selected episteme, publication occurrence, form, or carrier
- work or reliance claim under repair
- required relation or result, its `SubjectPatternLocator`, and project-side reference
- acting or affected System
- a context field ending in `...SystemRoleAssignmentRef` only when assignment identity matters to F.6 attribution or another direct relation that independently obtains
- separately recoverable capability, authority, and responsibility claims when current
- affected target, context, and window
- missing or stale source, publication occurrence, source-bearing relation, register entry, or project-side reference
- the direct source, publication, register, communication, access, or contact fact supporting a cheap exposure request
- only for an allocation or duty to repair, its distinct rule, case facts and any unresolved ground under §3.4
- plausible overread
- safe disposition
- smallest upstream repair.

**What if the display now says “suspended”?** The inspector disputes the entry. Before anyone relies on it to cancel the shift, [find the route for challenge](#a15434---repair-assignment-rule). The register will replace the entry at noon. The reviewer meets at 13:00 and can still restore the shift before allocation closes at 14:00. The inspector’s earlier receipt shows only “no revocation”. It will not settle which credential the suspension covered.

The register custodian may retain a signed account for the reviewer showing the credential, reason, period and entry history. Arrange this before noon. If the rules prohibit retention, try to bring the review forward. If that fails, find out who may hold the place open and what other evidence the reviewer can consider. Arrange notice through a channel the inspector can still use if access to the shift system ends. The custodian’s power to supply evidence by itself assigns no duty to reverse the suspension (§3.4).

**Which words or displays invite a wrong inference?** Read the full claim first (F.19). A search can locate these cues. Use §3.5 to test the claim the decision actually needs.

| Cue | What could still change the decision? |
| --- | --- |
| “Guaranteed”, “approved”, “allowed”, “recommended” or “authorised by policy”, even in a generated explanation | Resolve any remaining ambiguity under A.6 or A.6.B. Use A.6.C for an agreement or promise. Check any permission or authority separately. If the kind of explanation matters use E.17.EFP. |
| The tile is green but the decision log says `block` | Establish which source governs, its freshness and the supersession rule. Without the A.21 result and its A.10 support, withhold the gate-passage claim. |
| Last month’s approval, an old badge or a register screenshot | A valid revocation may have taken effect while the old entry remains visible. Check the approval’s current effect and scope at its source (§3.5). For a badge or register entry apply the status and revocation rules. |
| “Grant exercised, no violation” with no recoverable performance | Keep both claims open. The exercise test and the check against a sufficiently complete, current frame need the actual Work. An evaluation occurrence needs its own grounds when claimed. Use F.6 for attribution under an assignment. |
| Provenance or attestation label, model card, datasheet or readiness display | Match intended use, version, evaluation conditions, window, limits and evidence. A.10 can establish the provenance account. Test the claim about truth, readiness (A.15.5), safety, compliance, release or permission separately. For assurance use B.3. See §3.2 for several simultaneous prerequisites. |

