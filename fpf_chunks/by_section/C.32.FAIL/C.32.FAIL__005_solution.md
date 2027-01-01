---
chunk_kind: "child"
pattern_id: "C.32.FAIL"
pattern_title: "Architecture Failure Recognition and Repair"
section_id: "C.32.FAIL:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.32.FAIL/C.32.FAIL__005_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.32.FAIL — Architecture Failure Recognition and Repair"
  - "C.32.FAIL:4 — Solution"
line_start: 93332
line_end: 93368
dependencies:
  - "A.10"
  - "A.13"
  - "A.15.1"
  - "A.19.CPM"
  - "A.19.SelectorMechanism"
  - "A.2"
  - "A.2.1"
  - "A.20"
  - "A.21"
  - "A.6.F"
  - "A.6.M"
  - "A.6.P"
  - "A.6.RCD"
  - "B.3"
  - "C.11"
  - "C.18"
  - "C.19"
  - "C.19.1"
  - "C.27"
  - "C.29"
  - "C.3"
  - "C.30"
  - "C.30.AD"
  - "C.30.ASV"
  - "C.30.P"
  - "C.31"
  - "C.32"
  - "C.32.CONWAY"
  - "C.32.MLAO"
  - "C.32.P2S"
  - "C.32.PAD"
  - "E.10"
  - "E.10.ROLE"
  - "E.17"
  - "E.18"
  - "E.18.NET"
  - "E.24.PUB"
  - "F.6"
  - "G.5"
keywords:
  - "architecture failure cue"
  - "architecture repair cue"
  - "candidate repair"
  - "repair-entry family"
  - "selected-structure relation"
  - "source overread"
  - "stressed architecture object"
---

### C.32.FAIL:4 - Solution

Develop the first repair action from the warning cue. The following six moves guide that work:

1. Establish what the recipient needed to accomplish and whether the observed work or proposed arrangement could meet that need. If support breaks down, locate the break. Trace what each step needed, what it could get and when. Check the proposed or actual connections as well as the report of the difficulty. A worse result than a rival’s may still meet every requirement and prediction.
2. Identify the holon and affected architecture relation as far as the evidence warrants. Try explaining the symptom first by what the design allows, then by how it was implemented, used or observed. Where the explanation or repair depends on which account holds, follow each account to what you would expect to find at the point in question. Look for an observation or comparison that distinguishes the accounts (§5). Use the applicable rule to establish what was prescribed. For a claim about what happened, check the actual work or installation. If the cause remains open, try to find a repair that would work on every account still possible. Before acting, check the other affected uses, applicable limits and authority to make the change. If an explanation is due, report what the evidence establishes and what remains open. Carry forward the claim scope or qualification window when it affects the inference.
3. If a mistaken inference explains the failure, state it and the distinction needed to correct it.
4. Use the subject pattern for the architecture object or lens relation when its definition or test is needed; cite it when the next user needs that route.
5. Take the first missing or incompatible contribution. Try changing the connection that supplies it, the way it is used or the evidence about it. Trace the change to the original difficulty and the other uses that rely on this connection. Propose a proportionate next action. If it depends on an unknown premise, establish it first or keep the proposal conditional.
6. State where to stop, or which neighboring pattern defines or constrains the next claim if another claim is already current.

Core repair families for a first repair-cue draft:

| Repair family | Symptom | Architecture object under stress | First repair action | Stop or pattern for the next question |
|---|---|---|---|---|
| Weak module-interface | A source-side bearer is called a module because it has a convenient boundary. | Candidate module-interface relation and selected structure boundary. | Take an exchange the other part relies on. Check the permitted uses and changes. Trace the inputs, outputs and timing in the proposed use and across any change you intend to allow. Identify what would demonstrate conformance and obtain it if the repair requires that judgement. | Stop at repaired interface cue; module-interface structure claims belong to `A.6.M`, `C.30.ASV`, or `C.31` when current. |
| False platform | A reusable-structure promise hides variation pressure and local exceptions. | Variation structure, substitution policy, evidence scope, and exception boundary. | Take an actual or anticipated exception. Compare the requested variant with what the platform lets a user substitute and how it checks the replacement. Find which new demands could force further exceptions and when to reconsider the design. | Cross-scope residual work belongs to `C.32.MLAO` when current. |
| Hidden single winner | A comparison or generation result is treated as selected architecture. | Candidate palette and retained alternatives. | Recover the alternatives considered, expected gains and losses from the proposals and comparison records. Keep any conditions for returning to sources. Reuse an adequate set. To look for a missing alternative, find where the leading design falls short, leaves little margin or imposes a cost. Trace the dependency and try another way to supply that contribution (C.32 §4, step 4). Check whether the difference matters to the choice. Distinguish new proposals from those known to have been considered. | State explicit comparison under the A.19.CPM predicate, set-returning selection under A.19.SelectorMechanism, selected-set result declaration under G.5, local choice under C.11, and a project architecture decision under C.32.PAD. For publication, state the E.24.PUB occurrence and audience availability, with E.17 source-backed face and source return when needed. |
| Proxy result or description as authority | A score, graph, residual vector, generated output, architecture-description artifact, or MVPK publication face is used to accept or prefer an architecture candidate before the selected structure and pattern for the next question are named. | Candidate architecture claim and selected-structure relation hidden behind the proxy, description, or visible result. | Trace a mark or score to the part, connection or use it describes. Work out which arrangements could produce the same mark or score. Trace what the user could do in each. For a recommendation, what could the user do across all the arrangements they cannot yet distinguish, including any checks they could make in time (§4, step 2)? Use `C.29` for a remaining question about choosing, transferring, or relying on a mathematical representation; use `C.30.ASV` or `C.30.AD` for view or description use, `A.19.CPM` for comparison, `C.11` for local choice, `A.19.SelectorMechanism` for set-returning selection, and `G.5` for selected-set result declaration. For publication, use `E.24.PUB` for the occurrence and audience availability; add `E.17` when a source-backed face and source return are needed. | Stop when the visible work product only orients repair; retain the grounds needed by the claim, use `A.10` for a needed replayable support account and `B.3` for assurance. |
| Coordination cost displaced by responsibility change | A change in ordinary work organization or a responsibility relation improves local flow while pushing coordination into module interfaces, shared test, evidence, approval, or deployment structures. | Team or organization System and its relations; coordination relation; module-interface, evidence, deployment, Method or plan structure; and, only when current, local kind, separate System-classification judgment, assignment, enactor relation, and actual Work network. | Trace the same job under the present and proposed arrangements. At each handover or shared operation find who has to coordinate, resolve a mismatch or wait. For a release include each shared test. Count the extra work and delay where they arise. If responsibility retargeting is claimed, recover its direct predicate, old and proposed participants, and occurrence identity. Return `missing-governor` only when no applicable predicate governs the relation; leave an unestablished application premise unresolved. Then decide whether the architecture repair belongs to `C.32.CONWAY`, `A.6.M`, or `C.32.MLAO`. | Route unresolved role wording through `E.10.ROLE`. Keep ordinary work organization, Method or plan structure, local kind, separate System-classification judgment, assignment, enactor relation, dated Work, and responsibility as separate branches under their subject patterns. |
| Temporal or control coupling | Named parts need brittle timing or control coordination. | Temporal relation, control relation, and affected work or evidence relation. | Find which actions must coincide, follow one another or stay within a limit. When could a correction still help? Would completion exactly at the limit count? Work back through action, decision, communication and detection. Try changing the order, who decides or how a signal reaches them (C.32.LCA §§4.4–4.7). Check the effect on the parts and connections at issue. | Temporal adequacy claims belong to `C.27`, control or mechanism placement claims belong to the governing mechanism pattern, and flow-structure claims belong to `E.18` when current. |
| Evidence jump | The team asks for more evidence without naming the architecture uncertainty it would settle. | Architecture object whose evidence relation may be stale, misplaced, or bearer-dependent. | Follow the disputed use to the connection in doubt. Compare what you would expect to observe there under each explanation still open (§4, steps 1–2). Reuse available evidence or obtain the needed result under the subject rule; use `A.10` when a replayable support account is needed; then decide what investigation or change the evidence warrants. | The subject rule governs the evidence required; `A.10` supplies a needed replayable support account, `B.3` assurance, `A.20` internal-constraint validity, and `A.21` a named gate decision under an applicable profile. Release requirements remain with the patterns that define them. |
| Generated output as authority | A generated architecture-looking output is treated as carrying an authority relation for architecture adequacy. | Source cue, generated description, candidate selected structure, and evaluation boundary. | Trace the generated account to the part or connection it describes or would change. For a claimed gain, compare the arrangements in question for the same use. Check what a user could gain or lose, including what a score might miss. Establish which review the intended reliance needs. | Use `C.32` for candidate generation and `C.30.AD` for generated-description use. For publication, use `E.24.PUB` for the occurrence and audience availability; add `E.17` when a source-backed face and source return are needed. |
| Single-structure synthesis | An improvement to one selected structure is credited to the whole architecture. | The receiving result and the structures on which it depends. | Trace the changed interface or operation through its consequential dependencies. If one change delivers the result, check the other obligations of the affected parts and the shared limits on their use. Retain the repair when it meets them too. Develop a different configuration when a material dependence or trade-off is still open. | Return the supported repair or use C.32.MLAO for a conflict that crosses scopes. |
| User function as architecture characteristic | A user-visible function is treated as the architecture quality being optimized. | Functional demand, architecture characteristic, and quality bundle boundary. | Recover the function through `A.6.F` or `C.30.ASV`; then trace how a change in the arrangement would affect delivery of that function and identify the characteristic (C.32.HCS §4.1) or `C.25` quality bundle separately. | Keep function and characteristic distinct in the explanation before relying on their comparison. |
| Feasibility of a required function | No qualified bearer has yet been identified, or a constraint rules out a proposed bearer. | Functional demand and the module, placement, resource, control and evidence conditions of each proposed bearer. | Work back from the required effect to what could produce it with the means available (C.32 §4, step 4). Try splitting the function or changing its placement or provision. Exclude a configuration when no permitted way of completing it meets the obligations together. To exclude the whole set, account for every permitted configuration. Different constraints can rule out different configurations. Take a proposed reduction in the obligation to the authority that can change it. | Retain a provisional or infeasible alternative where it explains the difficulty. Compare feasible candidates against the obligation in force. |
| Static optimum | A front member or local winner is treated as durable optimum. | Evolution window, result governed by the pattern for the next question, front or archive relation, and reopen trigger. | Trace the preference to the comparisons and assumptions that support it. Vary what can change over the period of use. When would a rival serve better or the present choice cease to work? State how far the preference holds and when to return to the sources. Use C.18 and C.19 for retention or pool policy. | Use `A.19.CPM` for comparison, `A.19.SelectorMechanism` for set-returning selection, `C.11` for local choice, `G.5` for selected-set result declaration, and `C.32.PAD` for an architecture decision. For publication, use `E.24.PUB` for the occurrence and audience availability; add `E.17` when a source-backed face and source return are needed. |
| Ideality shortcut | Having fewer bearers or fewer modules is treated as architecture improvement by itself. | Function-bearing allocation, selected structure count, and architecture characteristic bundle. | List what the removed or generalised part used to supply. For each use show what would now do the job or make it unnecessary. Check for lost connections and new demands on the remaining parts. | Use `C.32`; use `C.31`, `A.6.F`, `A.6.M`, and `C.19.1` when their claims are current. |
| Universal bearer as adequacy shortcut | A universal module or general substrate is treated as architecture adequacy or scale adequacy by itself. | Scale-amenability claim, module-interface relation, evidence burden, control burden, and safety or admissibility boundary. | Treat the proposed universal module or general substrate as a candidate bearer; apply C.19.1 to a claimed scale advantage or when the applicable policy selects it, retaining its scale window and any policy-permitted waiver; assess relevant coupling, evidence, control, and source-return effects. | Stop before G.5 selected-set result declaration, actual publication, assurance, release, or decision claims unless patterns for the next questions are current. |
| Mismatch between architecture influence and transformed-side structure | An influence-source architecture is collapsed with transformed-side architecture content, a desired transformed-side structure is paired with no compatible influence-source arrangement, or an architecture or selected structure is treated as the changing actor. | The changed referent and the arrangement, rule or Work that can constrain the change. For a claim of correspondence between two architectures, identify both architecture sides and the grounds for that relation. | Open `C.32.CONWAY`; follow the influence to the proposed change. Identify the two architecture sides and the direct predicate or `missing-governor` when that correspondence is at issue. Compare source-side, transformed-side or joint changes when each could meet the commission. Add acting systems, assignments, Work, and actual transformation only through their subject patterns when those claims are current. | Use `A.6.M` only for module-interface repair, `C.29` when a separate question remains about choosing, transferring, or relying on a mathematical representation of structural similarity, and E.18.NET only for an independently selected network; a C.32.CONWAY frame or exact pair row is neither an actor, network, nor cross-flow occurrence. |

Admit a new repair family only when its row tells the practitioner what to repair first. A suspicious name alone is not enough; the row must name the architecture object under stress, the first repair action, and the stop or pattern for the next question.

**Stop condition.** Stop when the affected object and justified next action are clear. Carry a source-return condition or another pattern when the next use needs it. A precise unresolved question can be the useful return; the cue itself supplies no evidence, assurance or decision verdict.

**Reconsideration condition.** Keep the symptom, affected object, supported observations and justified action current. If the object or repair remains unknown, retain the observation and the question needed to recover it. Missing documentation alone does not invalidate a known action. After a repair, examine whether it resolved the failure before retiring the active cue; preserve useful history. A changed object reopens the affected use. Use `A.6.P` or `E.10` when the case is only source-expression recovery, `C.32` when candidate repair is current, `C.32.MLAO` or `C.32.CONWAY` when their residual or correspondence repair is current, and the named pattern for the next question when a stronger downstream claim is current.

