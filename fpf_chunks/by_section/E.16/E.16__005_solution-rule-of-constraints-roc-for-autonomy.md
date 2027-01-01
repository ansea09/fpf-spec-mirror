---
chunk_kind: "child"
pattern_id: "E.16"
pattern_title: "RoC‑Autonomy Budget & Enforcement"
section_id: "E.16:4"
section_title: "Solution — Rule‑of‑Constraints (RoC) for Autonomy"
source_path: "FPF-Spec.md"
output_path: "by_section/E.16/E.16__005_solution-rule-of-constraints-roc-for-autonomy.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "E.16 — RoC‑Autonomy Budget & Enforcement"
  - "E.16:4 — Solution — Rule‑of‑Constraints (RoC) for Autonomy"
line_start: 133404
line_end: 133565
dependencies:
  - "A.10"
  - "A.13"
  - "A.15"
  - "A.17"
  - "A.18"
  - "A.19"
  - "A.2"
  - "A.2.1"
  - "A.2.5"
  - "A.2.7"
  - "A.21"
  - "B.3"
  - "C.16"
  - "C.24"
  - "E.10"
  - "E.18"
  - "E.8"
  - "F.15"
  - "F.17"
  - "F.4"
  - "F.6"
  - "F.8"
  - "G.10"
  - "G.4"
  - "G.5"
  - "G.8"
  - "G.9"
keywords:
  - "autonomy budget"
  - "autonomy ledger"
  - "guarded enactment"
  - "override speech act"
  - "scout/probe/commit checkpoint"
---

### E.16:4 - Solution — **Rule‑of‑Constraints (RoC) for Autonomy**

This RoC **applies whenever** wording about a local system-role kind, Method, or Service claims that a System may perform Work involving unsupervised decision or actuation.

**How much can be left to the performer?** Start with the decisions the performer needs to make. If you are still choosing them, try giving the performer fixed instructions for the proposed task. Vary what could happen before the work is due. Where would the instructions fail? Could another fixed direction work throughout? If action has to vary, who could recognise the difference in time? Try prescribing a response for each distinction they can make. Check that these responses work together through all the permitted outcomes (E.11.FIND §4.5). The budget still covers unsupervised actuation under a fixed rule. For a choice left open, compare entrusting it to an eligible performer with reserving it for prior approval. [Check who can authorise, limit or withdraw that freedom and when the change could take effect](https://fpf.tools/A.21.AU:4.1). Before granting that freedom, [follow a proposed choice into its consequences and back](https://fpf.tools/C.43:4.1.1). What could the performer commit before anyone else notices? Include the delay until an authorised intervention would take effect and any work it could no longer stop. Combine the consequences of choices that different performers can make together.

For a shared spending limit, deduct expenditure from the limit. Reserve enough of the balance for what earlier commitments could still cost together under the policy (§4, S2). Include charges another party could still trigger even after you stop. Count each charge once. How much more could all holders commit between the last reliable observation and an effective stop? For each holder look at what the system will actually allow per unit of time. Add the upper bounds on continuous rates in common units, or use a tighter bound on the combined rate where a shared limit is enforced. Multiply that rate by an upper bound on the interval, including the wait for the next observation. Start from the time the figures cover, allowing for delayed reporting. If the next report might never arrive, establish what independently limits further commitments before relying on a finite interval. Add an upper bound on the sum of separate one-time commitments over that interval. Set the intervention point early enough to leave that much room. A conservative bound that exceeds the room available calls for a tighter analysis or a different arrangement. An attainable overrun rules out that guarantee.

Where even one permitted action could have an unacceptable effect before intervention, identify the last choice that could prevent it. Reserve that choice for prior approval, limit the action itself or provide an independent stop that can take effect in time. Check that the performer can still deliver what was entrusted to them under the proposed [oversight profile](https://fpf.tools/E.3:6).

**E.16-S1 (Autonomy Budget - mandatory).**
Any autonomy claim **MUST** publish a named, versioned **AutonomyBudgetDecl**. A prospective declaration fixes what is being claimed and how later Work will be bounded. It makes no claim that a performer, assignment, Work item, or authority occurrence already exists. An action-bound declaration supplies the proposed-action and actual allocation references for A.21 permission to start. An enactment-bound declaration additionally refers to already admitted Work.

```
AutonomyBudgetDecl {
  id, version
  bindingState: prospective | action-bound | enactment-bound
  autonomyClaimRef: U.EpistemeRef
  budgetConsumerSystemRoleKindRef: U.KindRef        // local kind required for the Work
  workingSituation: plain statement of the intended Work and its admission condition
  applicablePolicyRef: PolicyIdRef
  scope: ClaimScope
  qualificationWindow: Γ_time
  budget: {                                          // all typed via MM-CHR (C.16)
    action_tokens?     : Unitful quota / rate
    decision_tokens?   : Unitful quota / rate
    risk_bands?        : CHR vector with acceptance bands
    resource_caps?     : set of unitful caps (Γ_work categories)
    time_window?       : Γ_time accounting window & cadence
  }
  AdmissibilityConditionsId: PolicyIdRef             // Aut-Guard policy naming gates & penalties
  overrideProtocolRef: U.EpistemeRef                  // SpeechActs for pause/resume/narrow/escalate
  overrideAuthority: {
    authorizedOverrideSystemRoleKindRef: U.KindRef
    authorityPolicyRef: PolicyIdRef
    authorityRelationOccurrenceRef?: U.EntityRef      // independently obtaining direct relation
    separationOfDutiesRelationRef: U.RelationRef      // A.2.7 incompatibility relation
  }
  actionBinding?: {
    // For each function, use the single holder/assignment pair below or a list of paired
    // records, each with the required contribution and applicable window under the joint rule.
    workEntryClaimRef: U.EpistemeRef                  // prospective A.21 decision subject
    boundedProposedActionRef: governed action or WorkPlan/action locator
    proposedActionIdentityRuleRef: exact local rule, including rescheduling/continuation
    intendedWindow: bounded intended execution/allocation window
    budgetConsumerHolderSystemRef: U.EntityRef constrained to U.System
    budgetConsumerSystemRoleAssignmentRef: U.RelationRef constrained to U.SystemRoleAssignment
    overrideAuthorityHolderSystemRef: U.EntityRef constrained to U.System
    overrideAuthoritySystemRoleAssignmentRef: U.RelationRef constrained to U.SystemRoleAssignment
  }
  enactmentBinding?: {
    // Preserve the same paired-record form for the holders who actually performed the work.
    budgetConsumerHolderSystemRef: U.EntityRef constrained to U.System
    budgetConsumerSystemRoleAssignmentRef: U.RelationRef constrained to U.SystemRoleAssignment
    budgetedWorkRef: U.EntityRef constrained to U.Work
    overrideAuthorityHolderSystemRef: U.EntityRef constrained to U.System
    overrideAuthoritySystemRoleAssignmentRef: U.RelationRef constrained to U.SystemRoleAssignment
  }
  telemetrySpecRef?: U.EpistemeRef                     // what to emit into AutonomyLedger
  editionPins: { systemRoleKindRefs, MethodDescRef?, CHR refs, policy refs, ... }
}
```

An unscheduled `prospective` budget may omit actionBinding, enactmentBinding, nonexistent assignments and authority occurrences. Permission to start a scheduled action uses `action-bound` with its proposed action, work-entry claim, actual allocations and current independent authority. The binding shows a single holder and assignment for each function. Where the policy requires several holders, record each holder, corresponding assignment, contribution and window together with the rule for their joint action. Where authority belongs to one body, identify that body at the scale of the authorized act. Apply the same interpretation to the enactment binding.

Use A.2.7's separately declared prospective incompatibility species for that allocation check. `enactment-bound` adds Work only after A.15.1 admission, retaining the applicable action/permission match. A request, schedule or pass result creates no Work. If authority rotates or a permission-relevant action/window changes, recheck before relying on the permission.

The holder Systems, local kinds, any separate System-classification judgments, assignment occurrences, Work, budget declaration, later override Work, authority relation, and separation-of-duties relation are different objects. A kind reference neither classifies a System nor creates an assignment; an assignment alone grants no authority.

**E.16‑S1.A (Scout / probe / commit partition for bounded specialization).**
When an autonomy-bearing method uses bounded specialization scouting, the budget declaration **MUST** keep the scout budget, probe budget and commit checkpoint separate. A successful probe does not by itself authorize a committed route, wider burn, or scope widening. Leaving probe state requires one explicit checkpoint decision through the declared guard or override path, with budget burn and residual budget recorded in the `AutonomyLedger`. `E.16` governs this budget partition plus guard and ledger enforcement; it does not replace the dyadic move of `A.15` or the `CheckpointReturn` plan semantics of `C.24`.

**E.16-S2 (Guarded enactment - Green-Gate).**
A Method step requiring autonomy **MUST** name the required local kind and `requiresAutonomyBudget: AutonomyBudgetDecl.id`. Green-Gate decides permission for the A.21 prospective work-entry claim and bounded action. It resolves:

* the action's artifact/subject, operation, target and intended window under its identity/continuation rule;
* the prospective performer or performers at the scale the action requires, their obtaining A.2.1 assignments, matching kinds, required A.2.5 states and any separately needed classification judgement;
* the authority for entry and the independent authority for each applicable override. A standing rule can permit a qualifying entry. Where a new assent is required, establish it from the authorized holder or combination of holders. Resolve the distinct assignments and every relevant prospective incompatibility under the governing terms;
* applicable ClaimScope, qualification/accounting windows, remaining budget and every required guard.

For a shared limit, count consumption and outstanding commitments that can draw on the allowance together, using the policy’s window, units and overlap rule. Enforceably exclusive alternatives may share a reservation. Count the actual consumption of each resource once, even when one performance meets two obligations. Secure the action’s share against competing uses as part of granting unconditional permission. Otherwise require an enforceable final check that secures it before use.

A known prohibited allocation blocks the action before performance. Keep every required check present with its source outcome, including missing information, `unknown` or `notRun`, then apply the mapping in the applicable A.21 profile. A required missing or unrun result may map only to `degrade` or `block` under an explicit rule; an unknown result retains its uncertainty and the policy-qualified consequence. Any accepted uncertainty must name its subject, tolerance, permitted bounded action, consequence and recheck/expiry condition.

Reserve `abstain` for a gate that makes no decision and identify any remaining route. A mapped `block` from a participating check settles the aggregate value. Keep the other required checks, their status and restrictions. A pass covers only the checked conditions.

With one token left and two actions each needing it, two separate checks can both see a free token. Serialize commitments or grant conditional permissions under the rule above. A later check cannot discharge conflicting promises. Keep the hard cap and seek another authorized way to meet them or renegotiate. For a risk allowance establish that the risk meets the policy ceiling. An upper bound within it suffices.

Resubmitting the same action changes no action identity. Rescheduling reopens window-sensitive permission even when the action-continuation rule preserves a continuing action. Work is admitted separately from actual performance history under A.15.1.

**E.16-S3 (Autonomy Ledger).**
Every Work item admitted under this budget **MUST** have an **AutonomyLedgerEntry**:

```
AutonomyLedgerEntry {
  entryKind: budgetedWork | overrideWork
  workRef: U.EntityRef constrained to U.Work
  performerSystemRef: U.EntityRef constrained to U.System   // repeat the performer/assignment pair for joint Work
  performedUnderSystemRoleAssignmentRef: U.RelationRef constrained to U.SystemRoleAssignment
  budgetId, version, time
  deltas: { action_tokensΔ?, decision_tokensΔ?, riskΔ?, resourceΔ? }
  guardVerdicts: { checkApplicationId -> GateCheckApplicationResult ref } // A.21; refs may be supplied by the cited GateDecisionResult
  overrideAuthorityRelationOccurrenceRef?             // required for overrideWork
  separationOfDutiesCheckResultRef?                    // required for overrideWork
  pathIds?: { PathId[], PathSliceId? }                 // when the receiving parity, audit or refresh use needs these references
}
```

Existing budget and performance records may supply this declaration and ledger when they retain the required meanings, identities and references. A second accounting store is unnecessary in that case. The ledger is evidence about actual Work. When prior permission is relied on, cite its exact result and the policy-supported match from this performance to the previously bounded action; a shared request label is insufficient. For each claimed performance, retain its Work, the attributed System, its A.2.1 assignment and the `performedUnderAssignment` grounds. For one joint action, charge its actual resource use once under the applicable budget rule. Distinct contributions that consume additional resources retain their charges.

When prior permission reserved an amount, match actual consumption to that reservation and account for any unused balance under the policy. A reservation can affect the next permission before any Work has taken place.

For reporting, use **Γ_work** (B.1.6) for the recorded resource values under the applicable accounting and overlap policy, and **Γ_time** (B.1.4) for the recovered temporal relations among the Work occurrences.

**E.16-S4 (Overrides - SpeechActs, authority, and separation of duties).**
Every budget **MUST** reference an `overrideProtocolRef` that defines the available SpeechActs:

* **PauseAutonomy(budgetId)** - stop autonomy-gated steps immediately;
* **ResumeAutonomy(budgetId)** - resume after the required checks;
* **NarrowAutonomy(budgetId, Δscope)** - apply stricter limits;
* **Escalate(budgetId)** - hand over through the declared override-authority path.

Narrowing this authorization can change who may do part of a service while the commission for the service still stands. For a request about the budget, the new limit can complete the answer. If a recipient also needs the service, establish which authorized performer or arrangement can supply the rest, or take the unresolved commitment to the holder or joint body empowered to revise it.

The declaration names the A.2.7 incompatibility species and its predicate. Before a proposed pause, resume, narrowing or escalation, identify that bounded override action, its independent authority and every holder and assignment required to exercise it. The target Work may already exist; the proposed override is not yet override Work.

Apply the actual-Work species when its condition concerns the existing target Work, or the separately declared prospective species when the policy concerns allocation to the proposed override action. Resolve the actual assignments, holders, subject identity, windows and applicability for every pair the rule covers. Reject a prohibited allocation. Different labels or assignment IDs alone do not establish separation.

Check authority for the proposed override independently. Once the override is performed and admitted under A.15.1, record its `overrideWork` ledger entry and policy-specified zero, negative or other budget delta. Match that performance to prior permission by the policy's action rule. Establish when the override takes effect and which permissions and ongoing steps it covers. Check the effect by the required time. Trace the order to the affected performer and examine the work or a reliable record of it across that boundary. A reply acknowledging the order may arrive while an earlier action can still complete. Check what the controls now allow as well. A quiet interval alone can mean there was nothing to do. Did the affected steps stop on Pause, did Resume enable only permitted steps, did Narrow enforce the new limit or did Escalate transfer the decision? The order alone leaves its effect open.

**E.16-S5 (Depletion behavior).**
When a budget depletes — no tokens remain, an envelope is exceeded, or a cap is breached:

* block ordinary autonomy-gated continuation in the same accounting window;
* emit a **DepletionNotice** SpeechAct and either **Escalate** or **Park** as the policy says; and
* resume ordinary continuation only after the authorized holder or required combination of holders performs **ResumeAutonomy** under the applicable assignments, every required A.2.7 separation check passes, the independent authority relation is current, and the ordinary guards pass.

If the applicable policy permits an exception, recover the condition for that exception, the bounded action it permits, the current authority and every remaining guard. Apply S2 to that action and retain the policy’s accounting and recheck conditions.

A fully reserved allowance can block a new unconditional permission while the ledger still shows unconsumed tokens. Use the policy's release or expiry rule for the reservation and check the resulting availability. Apply the depletion procedure when its defined trigger occurs.

For example, a service policy may permit a qualified security fix while its exhausted error budget still blocks ordinary feature releases. Missing exception authority or a failed remaining safety condition leaves that action blocked. Permission for the exception does not resume ordinary continuation.

**E.16‑S6 (Publication in UTS).**
A UTS row that carries an autonomy claim about Work described through a local system-role kind, **Method**, **Service**, or **Selector** **MUST** include:

* `AutonomyBudgetDeclRef` (id and version) and `bindingState`;
* `Aut-Guard policy-id (PolicyIdRef)`;
* `OverrideProtocolRef`;
* declared **Scope (G)** and **Γ_time** window;
* edition pins for the referenced local system-role kind, Method, CHR, and policies. When action-bound, include the proposed-action and real allocation refs. When enactment-bound, add the actual Work refs needed by the receiving use.
* *(optional, if a scale preference is declared)* `ScaleLensPolicyRef` and `ScaleLensOptIn ∈ {OptedIn, Neutral, OptedOut}`.

**E.16‑S7 (Scale & selection — optional lens).**
When autonomy interacts with open‑ended search (C.18 and C.19), **budget consumption** and **guard violations** are **selection lenses** in Part G (G.5/G.9). Applying a **Scale‑Lens / Bitter‑Lesson** preference is **OPTIONAL**. Authors **MAY** declare a **ScaleLensPolicy** for the autonomy claim; when declared, it **MUST** state:
* **Trigger criteria** — evidence of continued expected gain over a stated range on held-out tasks under comparable conditions and cost limits. Identify where scaling beats the structured alternatives within that range.
* **Budget fit** — compute/latency/cost targets **within** the declared `AutonomyBudgetDecl` (Γ_time, resource_caps).
* **Safety invariants** — scaling must not weaken guards or SoD. No policy may bypass E.16 gates.
* **Fallback** — a degrade‑gracefully plan if scaling fails to clear the trigger criteria within budget.

If no **ScaleLensPolicy** is declared, selection remains **neutral** with respect to Bitter‑Lesson; RoC does **not** authorize ignoring scale‑safety guards under any policy.

