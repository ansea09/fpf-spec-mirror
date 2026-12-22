---
chunk_kind: "child"
pattern_id: "A.15.4"
pattern_title: "Work-Relevant Appearance-Based Reliance Repair"
section_id: "A.15.4:3.1"
section_title: "Archetypal Grounding - Worked Dashboard And Approval Examples"
source_path: "FPF-Spec.md"
output_path: "by_section/A.15.4/A.15.4__006_archetypal-grounding-worked-dashboard-and-approval-examples.md"
commit_sha: "4f2ece17f0a03994781037126715cf2840540941"
heading_path:
  - "A.15.4 — Work-Relevant Appearance-Based Reliance Repair"
  - "A.15.4:3.1 — Archetypal Grounding - Worked Dashboard And Approval Examples"
line_start: 33284
line_end: 33335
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

**Constructed example of a release decision.**

At 09:20 UTC on 2026-05-08, a green tile for `Release-2026.05.08-prod` points to an unavailable gate decision. The immediate question is whether the release gate passed; the engineer uses the tile for source finding and withholds that claim. The source now yields `GateDecision-May08-prod`: `pass` for that release in production during 09:00–10:00 UTC, under the applicable GateProfile, with its required evidence and currentness basis. Matching the release, environment and window supports gate-passage reliance. It establishes neither deployment nor any separate permission or readiness prerequisite. A later superseding `block` decision reopens this reliance and the decisions depending on it. The repair exposes the decision reference, scope and window on the tile, so the next receiver can follow that decision directly.

Use the §3.5 rows to check the recovered decision for this release. Resolve the current A.21 result directly or via `DecisionLogRef`. Match the profile version and check the required replay or freshness pins. If relying on the tile, also use A.10 to check the dashboard query, publication-carrier integrity, evidence references, time, window, freshness field and revocation relation or record in the verifier's and user's contexts. Could a stale display or copied status explain the tile?

What else must the engineer answer? For flow constraint validity recover the A.20 result and its `witnessOrReason`. For a separate assurance claim use B.3 with the target, evidence, limits and reopening condition. For readiness use A.15.5. For deployment use the performed Work row and, if the assignment matters, F.6. The tile's color alone establishes none of these claims. Approval, permission, compliance and rollback success each need their own grounds.

Approval memo green-tile case:

An authenticated approval memo can establish the status of an approval within its scope and window when the decision rule and the content warrant that use. To attribute the approval to particular participants, establish the act or combination of acts, who performed them and any required mandates under A.2.9 and the governing rule. For exact assignment-bound attribution, use F.6 for that performer and act. The publication or copy, evidence for the decision and the decision’s effect remain separately identifiable. A claim of subsequent release, deployment or rollback needs evidence about that work.

Credential-status and system-role-assignment-state green-tile case:

For a register-backed credential or assignment-state response, identify the entry episteme and its publication separately from the status assertion or `SystemRoleAssignmentStateRelation`. Apply the named register rule to determine which claim the entry supports, with the issuer/holder binding, relying situation, freshness and window it requires. Recover authorized entry-producing Work only when that rule or the current claim consumes it. Test the direct status relation or finding and its evidence under the selected §3 rule. A response's presence alone supplies no further Work, gate, permission or evaluation result.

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

Contestability and redress relation: when an authority-looking case affects assignment state, credential status, access, assignment, responsibility, release blockage, compliance claim, or safety-impacting Work, name the available challenge, review, redress, communication, source, publication, register, access, or contact relation before the work claim or reliance claim hardens. Recover the disputed source relation or claim, affected use or harm, allowed evidence or argument, possible disposition change, outcome route, and reopen trigger. Keep source exposure available under its own access conditions.

A claim that a System has a duty to conduct later review or repair needs that duty's bearer, predicate and instituting basis; allocation and permission remain separate claims under §3.4. An unresolved duty limits that assertion, while a challenge can continue under its own established conditions.

**Which words or displays invite a wrong inference?** Read the full claim first (F.19). A search can locate these cues. Use §3.5 to test the claim the decision actually needs.

| Cue | What could still change the decision? |
| --- | --- |
| “Guaranteed”, “approved”, “allowed”, “recommended” or “authorised by policy”, even in a generated explanation | Resolve any remaining ambiguity under A.6 or A.6.B. Use A.6.C for an agreement or promise. Check any permission or authority separately. If the kind of explanation matters use E.17.EFP. |
| The tile is green but the decision log says `block` | Establish which source governs, its freshness and the supersession rule. Without the A.21 result and its A.10 support, withhold the gate-passage claim. |
| Last month’s approval, an old badge or a register screenshot | A valid revocation may have taken effect while the old entry remains visible. Check the approval’s current effect and scope at its source (§3.5). For a badge or register entry apply the status and revocation rules. |
| “Grant exercised, no violation” with no recoverable performance | Keep both claims open. The exercise test and the check against a sufficiently complete, current frame need the actual Work. An evaluation occurrence needs its own grounds when claimed. Use F.6 for attribution under an assignment. |
| Provenance or attestation label, model card, datasheet or readiness display | Match intended use, version, evaluation conditions, window, limits and evidence. A.10 can establish the provenance account. Test the claim about truth, readiness (A.15.5), safety, compliance, release or permission separately. For assurance use B.3. See §3.2 for several simultaneous prerequisites. |

