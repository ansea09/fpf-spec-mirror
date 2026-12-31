---
chunk_kind: "child"
pattern_id: "E.3"
pattern_title: "Principle Taxonomy, Precedence and Agent Autonomy Profiles (ABL)"
section_id: "E.3:6"
section_title: "Governing policies and conflict resolution"
source_path: "FPF-Spec.md"
output_path: "by_section/E.3/E.3__007_governing-policies-and-conflict-resolution.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "E.3 — Principle Taxonomy, Precedence and Agent Autonomy Profiles (ABL)"
  - "E.3:6 — Governing policies and conflict resolution"
line_start: 116378
line_end: 116452
dependencies:
  - "E.1"
  - "E.2"
keywords:
  - "ABL"
  - "Arch"
  - "BLP waiver"
  - "Did"
  - "Epist"
  - "Gov"
  - "Prag"
  - "autonomy budget"
  - "conflict resolution"
  - "oversight"
  - "precedence"
  - "principle taxonomy"
  - "profile change"
---

### E.3:6 - Governing policies and conflict resolution

**BLP-policy precedence (high → low, for applicable rules).** Law & Regulation → **E.5 Guard-Rails** → **B.3 assurance requirements consumed by the use** → **E.3 governance decisions** → **E/E-LOG policies** (editioned) → **BLP derived policy (E.2 §6)** → Product Policies → Implementation Tactics. This scope-specific ordering implements the stated BLP safeguards; it does not place a derived policy above a pillar or create unconditional file-to-file edges.

**Notes.**
* BLP is a constitutional policy (E.2) governing an activated scale comparison. E.5 Guard‑Rails and applicable B.3 assurance floors retain their force. A project can apply a separate generality preference only under the conditions its policy specifies.
* Wherever **NQD/E/E‑LOG** promotes illumination telemetry to dominance (via an explicit **CAL** policy; **policy‑id recorded in SCR**), include the result the policy specifies for that report (C.17 §5.1) when deciding whether one admissible option dominates another under BLP. Apply it with the other declared objectives (see E.2 BLP‑6).
* Any exception to policy **MUST** include a DRR with rationale and expiry.
* **BLP Override (Waiver).** A waiver is needed only when an applicable declared generality policy would otherwise decide the use and its exception rule is invoked. Name that policy, the rationale, responsible review System and direct responsibility basis, expiry/review, and the evidence required by the exception. Apply C.19.1's waiver and debt conditions. Ordinary bounded specialization is not an override. Add an AutonomyProfileId and GateDecision authority only when an independently applicable agentic profile governs the action.

**Set-returning parity.** Activated scale comparisons preserve parity and admissible operations under A.18; use G.5/G.9 where their selector/parity contracts apply. Independently applicable stronger profiles retain those requirements. Mixed-scale scalarization without an admissible operation remains prohibited.

**BLP — Bitter-Lesson Hooks into Precedence**
1) **Comparison and tie-breaking.** Under E.2 BLP-2, compare usable performance over the declared range and receiving conditions, with uncertainty in the contrast and applicable α/δ tolerances. When the comparison yields no scale-based preference, identify whether it establishes equivalence, establishes a trade-off or leaves the order open. A declared generality policy can settle the case if its terms cover that outcome and higher rules permit the choice.
2) **Procedure and search.** Trace where the task calls for a particular action and where the agent needs a choice. Select a positive procedure or general search within the limits on that choice set by the applicable policy. A mandated safety procedure keeps its force. BLP adds no universal prohibition-first rule or waiver for a fixed procedure.
3) **Publication.** A BLP precedence result retains the policy/edition and comparison basis. For a full audit publish the material resource and assurance accounts under E.2 BLP-1d and the references under BLP-1e. Use G.11 for refresh. A bounded use alone calls for no audit. Check any scale claim, generality policy and independently applicable requirements (§6).

**ABL — Autonomy‑Budget & Oversight Profiles (GateProfile)**
**Which choices should a tool-using agent have?** Follow the task from the request to its effects. Can a fixed script suffice? Where conditions could call for a different action, what must the agent know and decide by then? Use the governing limits on resources and risk or seek them from whoever can set them.

Compare a proposed profile with those needs. To design one, start with the choices the agent needs and the limits that bind them. For either task, [bound what all performers together could commit from the last reliable observation until intervention takes effect](https://fpf.tools/E.16:4). Include the wait for the next observation and work that could no longer be stopped. If they could exceed a limit, try reserving a choice for prior approval or dividing the remaining allowance among them. Check the combined effect again. Can they still do the work on time?

Who can withdraw permission? Check the governing mandate and required independence (E.16 §4). [Try a withdrawal between clearance and execution](https://fpf.tools/A.21.AU:4). When does it take effect under the rule? Which steps must then stop or continue? Can those responsible learn of the change and act in time? If the controls fall short, restrict the proposed delegation or seek a change from whoever can authorise it.

Compare the profiles below on those terms, including who can authorise execution. A budget that covers a proposed action can coexist with an outstanding safety approval. Apply the precedence rule to the provisions that actually govern that action. The following **extensible family of autonomy oversight profiles** defines the terms for this use: each profile specifies (i) a budget envelope, (ii) a Freedom‑of‑Action (FoA) descriptor, and (iii) the required **publication of a gate decision authorizing execution** under that envelope. The labels **L0…L4** are treated here as **profile identifiers** (not a fixed managerial ladder): projects MAY introduce additional profiles or sub‑profiles by minting new profile ids, provided they publish the same fields (budgets, FoA, decision roles, telemetry requirements) and keep profile changes explicit and auditable. For a further profile, declare which standard obligations it inherits and which additional safeguards govern it. Here “L1+” and “L2+” apply to the named standard profiles at or above those identifiers and to any additional profile that inherits the specified obligation. In documents that also use model abstraction levels, write *autonomy profile L2* for the oversight rule and *model abstraction level L2* for the modelling use in B.5.MR. A model at any abstraction level can be discussed under any applicable oversight profile.

| ProfileId | Name                         | Freedom‑of‑Action (FoA)                  | Explore‑Share (default) | Typical Use                                     | GateDecision authority |
|---------:|------------------------------|------------------------------------------|-------------------------|-------------------------------------------------|------------------------|
| **L0** | Scripted Execution           | **Whitelist only**; fixed scripts        | 0                       | Compliance‑critical, deterministic procedures   | Engineer‑of‑Record (EoR) or duly appointed maintainer |
| **L1** | Constrained Sequencing       | Negative constraints; **single‑tool**    | ≤ 0.10                  | Low‑risk automation with bounded novelty        | EoR + Peer Reviewer |
| **L2** | Supervised Autonomy          | Multi‑tool plans; bounded replanning     | 0.20 (±0.10)            | Ambiguous tasks; moderate budget                | Team Lead + Safety |
| **L3** | Auditable Autonomy           | Multi‑step, self‑replanning; adaptive    | 0.30 (±0.10)            | Production agents with learning under guard‑rails | Product + Safety + Legal |
| **L4** | Open‑Ended / Research Mode   | Broad FoA within sandbox & rails         | 0.40–0.50               | Illumination‑first exploration, sandboxes only  | Governance Board (Gov‑CAL) |

**Normative requirements by profile.**
* **Budgets.** Each profile **MUST** declare ceilings for **time / compute / cost / risk** and a FoA descriptor; each ceiling's meaning and scale must be explicit, with units where applicable under **C.16**. Planned ceilings remain **A.15.2** WorkPlan content, and run‑time consumption is tied to dated Work, aggregation, and provenance under **A.15.1**, **B.1.6**, and **A.10**. Budgets are **hard gates** at run‑time (**A.21**; C.Agent‑Tools‑CAL **ATC‑3** for stopping or replanning when a ceiling is breached).
* **Profile binding & change visibility.** Every CallPlan **MUST** declare the active profile id. A profile change **MUST** retain its from/to profiles, policy editions, effective window and A.21 permission result in the DecisionLog. Recompute the decision when its subject, action, rule, checks, scope or window changes. Cite an E.18 GateCrossing only when an independently selected TFS, exact source/receiving positions and changed CtxState bindings establish that structural transition. Add an F.9 Bridge only for its independently obtaining relation between the two F.17 local senses.
* **Assurance floors.** Apply B.3 to the named assurance claim and receiving use. A formality requirement names the expression properties needed under C.2.3, or a justified threshold on a declared local scale; any R threshold, composition, or CL loss needs its justified quantity, scale, and model under B.3/C.2.2. No universal F/R weakest-link minimum is imposed by an autonomy-profile label, and F does not substitute for R. Any justified profile-specific tightening for broader FoA **MUST** be declared on the profile and pinned by policy-id; the protection and decision-authority conditions remain binding. Pre-deployment **assurance deltas** MUST be recorded for L2+.
* **Exploration discipline.** When a live C.19 pool constrains the `CallPlan`, cite its `PoolPolicyResult`. Include the `EmitterPolicy` used by the plan and `explore_share` only when the plan uses that profile, including `0` when it explicitly plans no exploration. Apply the declared profile's exception rule to a deviation; do not invent live-pool refs after the action is fixed and pool treatment is irrelevant.
* **Provenance.** L1+ MUST emit a **CallGraph** with Service/Method editions, any used EmitterPolicyRef, budget deltas, and observation hooks (C.Agent‑Tools‑CAL **ATC‑5**).
* **BLP conformance.** Apply E.2 BLP when selection makes a scale claim or invokes a declared generality policy, retaining its α/δ tolerances and conditional debt requirements. L2+ alone does not establish a scale claim. A profile that independently requires a fuller comparison or audit must state that trigger and basis; its other budget, oversight and assurance duties remain binding.
* **Learning/Adaptation.** L3–L4 MAY enable adaptation only under product permission, change authority, E.5 and privacy controls. L0–L2 retain their profile default off unless their authorized policy change documents mitigation. Remaining fixed needs no BLP waiver; for an exception to a product rule, follow its exception procedure where one applies. Otherwise obtain an authorized change before departing from that rule.
* **Authority at a gate or pause.** Use the profile’s **gate decisions and pause/resume hooks**. Recover the governing terms for the particular action. They may reserve a judgement to a person, authorize another System to make it within a specified remit, or require several holders to act together. A sentinel that signals a pause supplies the signal. Authority to permit resumption comes from the applicable rule. First distinguish authority to decide from a decision already in force. If the profile permits a standing resolution, establish that it covers this action, budget and window. Obtain a fresh decision wherever the profile requires one.
  * **L0–L1:** execution MAY start only after a **GateDecision** authorizing the CallPlan is present in the declared window.
  * **L2:** sentinels MUST be able to pause execution; resumption requires a new **GateDecision** recorded in the DecisionLog.
  * **L3:** the profile MUST declare periodic review windows; continued execution across a review boundary requires a **GateDecision**.
  * **L4:** continuous telemetry review; the default execution context is **sandboxed**. Leaving the sandbox requires an A.21 GateDecision for that bounded action, with the applicable signers, budget, scope/window and stop conditions. Publish the decision and profile/policy change. When the case also satisfies E.18’s structural crossing conditions, cite its CrossingRef and required per-binding accounts. Unchanged local meanings need no invented F.9 Bridge.

**Gate‑decision authority map (default signers; who may author GateDecisions).**
* **L0:** EoR or a duly appointed maintainer with authority for this action.
* **L1:** EoR **and** peer reviewer. Two distinct authorized holders exercise judgement in these roles. Each must be free to object, and both must actually assent within the scope the profile requires. They can issue one joint resolution. When the applicable rule requires two people, each person must exercise that judgement, including when a service prepares the evidence or records their assent. Where a qualified review service may hold the peer appointment, establish its remit, access to the evidence, ability to withhold assent and the independence required of the peer. Two outputs from a single decider do not satisfy the two-holder rule. Require separate determinations or additional independence where the applicable profile prescribes them.
* **L2:** Team Lead **and** Safety representative.
* **L3:** Product Owner **and** Safety **and** Legal/Privacy.
* **L4:** **Gov‑CAL Board** (multi‑disciplinary) with documented scope, time‑boxed **trial budget**, and rollback criteria.

**Profile promotion / demotion triggers.**
* **Promotion.** Use the active profile’s required performance and assurance evidence for the actions and conditions it covers, including stability within the declared tolerances and budget for ≥ **N_policy** runs. Establish what the proposed profile would newly permit, which commitments and controls must hold together and what evidence covers those uses. Promotion requires its A.21 GateDecision. A supporting scale claim uses the usable-response comparison under E.2 BLP-1c. All independently required profile checks apply.
* **Restriction and reassessment.** Suspend affected execution on a breach of the risk or budget ceiling, assurance below a required floor, or expiry of significant **heuristic‑debt** without replacement. To demote, establish which permissions an authorised replacement restricts and which safeguards it retains. If none suffices, keep execution suspended, including at L0. Reassess permissions when policy changes. Publish changes with the applicable policy, budgets, permission result and effective window. Apply E.18 to a structural crossing.

**Applying these rules.**

**Same-kind wording.** First recover the intended kind under A.1. For an identified U.System, compare the plain name System with its technical expression U.System; both name the same kind. P-1 supports a precise, economical expression, while P-2 expressly gives human comprehension priority over theoretical or tooling purity. Use the familiar wording where it preserves the required meaning and make the technical designation recoverable where needed. The default Arch-over-Did order does not reverse that explicit P-2 priority. U.System is a proper subtype of U.Holon: replacing a non-System Holon with System would change the subject’s extension before any legitimate wording comparison.

**Two Gov rules with no priority.** G1 requires publishing report R to audience A at noon. G2 forbids the same publication. Both are Gov and have the same FPF precedence rank. Hold the report. Suppose the charter gives a duty officer power to decide individual report disputes. Naming the officer leaves today's decision open. If the officer rules that R must be withheld from A today, apply that ruling. Tomorrow's report still falls under the standing rules. A proposed change to their priority needs a decision from the authority empowered to change it.

**Changed case.** Suppose an authorized G2-over-G1 priority is in force for R, A and the noon window. G2 governs, so publication is forbidden; this pair needs no further priority resolution. A proposed G1-over-G2 edge would create a cycle and is rejected. The existing priority and G2's prohibition remain in force.

**Three provisions, two notice channels.** A service must send a notice today through either channel A or channel B. One provision closes A and another closes B. Both channels are working, yet there is no permitted way to send the required notice. Any two of these provisions could be met together. Report all three and the outstanding duty. If an authorized, effective exception opens A for this notice, send it through A. The restriction on B and the terms for tomorrow’s notices still apply.

**BLP and a guard.** If an applicable E.5 guard excludes a proposed implementation dependency, BLP-6 gives that guard priority over BLP. Compare those rules in their current scope, not the E.2 and E.5 files as whole nodes. B.3 enters the policy ordering for an assurance requirement consumed by the use.

**Local product policy and a pillar.** A product preference cannot override an applicable pillar merely because a local policy says it wins. A disclosed local tie-break can settle only a preference left open by the applicable higher rules. Classify the compared principles; a compound policy such as BLP need not receive one class for all its provisions.

**Profile-change cases.** A local budget revision from twenty to thirty minutes with unchanged meanings requires the authorized profile/policy change and its permission result; absent a selected TFS transition, it has no GateCrossing. If the profile label remains L2, the original twenty-minute permission cannot authorize execution at minute twenty-five. Apply the authorized new ceiling, required checks and effective window before continuing; otherwise stop at the old ceiling. A case that changes a CtxState binding between two positions in an independently selected TFS also satisfies E.18’s crossing obligations. Leaving a sandbox with unchanged F.17 senses needs the declared authorization and oversight, but supplies no semantic Bridge. Stop/resume, signer and budget duties remain applicable in each case under its profile.

