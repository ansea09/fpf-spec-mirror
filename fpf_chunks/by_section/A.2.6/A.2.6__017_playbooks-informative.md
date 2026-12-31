---
chunk_kind: "child"
pattern_id: "A.2.6"
pattern_title: "Unified Scope Mechanism (USM): Test Scope Membership and Combine Scopes"
section_id: "A.2.6:16"
section_title: "Playbooks (Informative)"
source_path: "FPF-Spec.md"
output_path: "by_section/A.2.6/A.2.6__017_playbooks-informative.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "A.2.6 — Unified Scope Mechanism (USM): Test Scope Membership and Combine Scopes"
  - "A.2.6:16 — Playbooks (Informative)"
line_start: 8717
line_end: 8770
dependencies:
  - "A.1.1"
  - "A.15.1"
  - "A.2.2"
  - "A.22"
  - "A.6.0"
  - "A.6.1"
  - "A.7"
  - "C.2.1"
  - "C.2.2"
  - "C.2.3"
  - "C.29"
  - "C.3"
  - "E.24.UK"
  - "F.9"
keywords:
  - "alone"
---

### A.2.6:16 - Playbooks (Informative)

#### A.2.6:16.1 - Using a scope

1. **Name the claim and exact scope.** If you have only a label or table, follow it back to the rule that put a job there (§14). Find the claim and its stated limits before judging coverage. If those limits are missing, distinguish any proposed scope from what the author actually claimed.
2. **Identify the possible target slices.** For an uncertain target, establish what holds across the possibilities (§7.1). Identify the actual slice when needed. For each application of `evaluateMembership`, bind one full independently identified slice as `targetSlice` and put the selector resolutions and translation inputs needed by this evaluation in `interpretationBasis`.
3. **Translate only when needed.** Use ordinary designation resolution first. If the membership predicate needs translation between exact local senses, name the obtaining F.9 Bridge and the separate affirmative C.2.1 claim for this translation's direction, rule, and tolerance. Derive the scope for the target reference scheme and establish its A.10 or B.3 reliance branch before using the returned scope.
4. **Evaluate membership.** Use the returned translated scope when step 3 derived one; otherwise use the named scope. True admits the scope condition; false stops it; unknown calls for abstention, obtaining the missing input, or narrowing the attempted use.
5. **Keep other checks separate.** Evaluate any required freshness, formality, time-currentness and assurance conditions separately, along with capability measures and qualification when required. The gate decision remains under A.21.
6. **Persist only what the use needs.** A C.2.1 result episteme may record the judgment when a named receiving use needs it to persist; a C.29 table may display it. Use A.15.PROD only when the current claim is that the work first constituted that episteme.

#### A.2.6:16.2 - Declaring and combining scopes

* **Make membership conditions explicit.** Start with the claim or use you want to cover. Trace the proposed or observed work, the argument for the claim or the intended publication back to the conditions each requires. Include restrictions on who may use the publication (§6.5). Vary conditions together where necessary. Recheck any premise that could fail. Supply other grounds there or limit the claim. Name the parameters, ranges and standard editions that affect membership. Ordinary prose can express the predicate when its meaning is recoverable; name `gammaTime` only when time affects membership.
* **Factor common conditions.** Use Refit to normalize units and factor shared predicates while preserving membership.
* **Combine scopes for the claim you need.** Intersect conditions on the same original slice. Where one stage feeds another, trace reachable outputs and check completion for a promised delivery (§7.2). To cover cases, justify the same conclusion in each, retaining any common premises. For a **SpanUnion** also establish and document independence (§7.3).
* **Publish supported scope.** Identify lost uses and justify every added slice (ΔG+), including in a revision that also removes slices.
* **Prepare needed translations.** When the receiving use needs a translation, establish the F.9 Bridge, then state the proposed use with its direction, mapping rule, tolerated loss and evidence plan. Establish the §7.5 reliance condition before using the mapping.

#### A.2.6:16.3 - Minimal DSL snippet for scope blocks (illustrative)

In the adhesive test, compare the temperature and hold time covered by the claim with the rule about the age of evidence used to assess it. They constrain different decisions.

```
claimScope:
  effectiveReferenceScheme: MaterialsLabScheme@2026
  Standards:
    - rig: Calib-v3
  env:
    substrate: Al6061
    temp: [120, 150] # °C
    dwell: { max: "2h" }
receivingGuards:
  evidenceProvenanceUse:
    relevance_window_days: 365 # A.10/R guard, not Claim scope
```

The specification does not mandate a particular syntax.

#### A.2.6:16.4 - Profiles as Scope configurations (informative)
**Idea.** A **Scope profile** is a **named, editioned configuration** that expands to a concrete `U.Scope` predicate block (over `U.ContextSlice`), used to avoid repetition and to keep declarations consistent across carriers.

**Rules.**
* **P1 (Expansion).** Profiles are macros: guards **MUST** expand them to explicit predicates before evaluating `Scope covers TargetSlice`.
* **P2 (Edition).** Profiles are editioned. A changed predicate expression changes the profile declaration even when the exact scope extension is preserved; a changed extension additionally identifies another scope value.
* **P3 (Explicit widening).** A profile update MUST NOT silently add slices to a published scope. It MUST make the additions (ΔG+) explicit in each affected publication even when the update also removes slices (§7.6).
* **P4 (Translation awareness).** If a profile expands to predicates whose exact local senses require translation, name the obtaining F.9 Bridge and the separate affirmative C.2.1 claim for that translation's direction, rule, and tolerance. The receiving guard must recover the current A.10 or B.3 reliance branch; a different label, scheme, profile, or Bridge Card alone is insufficient.
* **P5 (No hidden context container).** A profile expands to predicates; it is not a context object, scope pattern, or additional scope kind.

**Examples (illustrative).**
- An engineering team defines `Ops-Lab-v3` as a profile pinning standard editions and environment selectors. It leaves `LabEvidenceRelevanceWindow365d` to the receiving A.10/R guard and contains no `gammaTime`, because evidence age does not change scope membership.
- A field team defines `WinterCampaign-v1` with `gammaTime in [2026-11-01, 2027-03-31]` because the scope predicate admits only slices during the declared winter campaign; a slice before or after those boundaries is a non-member.
- A publication stack defines `TechCard‑Lite@Σ` as a profile that **narrows** `U.PublicationScope` to slices where required pins are available.

