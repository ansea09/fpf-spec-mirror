---
chunk_kind: "child"
pattern_id: "E.10.ROLE"
pattern_title: "Recover What “Role” Means in This Claim"
section_id: "E.10.ROLE:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/E.10.ROLE/E.10.ROLE__006_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "E.10.ROLE — Recover What “Role” Means in This Claim"
  - "E.10.ROLE:4 — Solution"
line_start: 128512
line_end: 128549
dependencies:
  - "A.2"
  - "A.2.1"
  - "A.6.5"
  - "A.6.RSIR"
  - "E.10"
  - "E.10.ARCH"
  - "F.18"
  - "F.19"
keywords:
  - "ambiguous role wording"
  - "assignment"
  - "declaration slot"
  - "interface place"
  - "ordinary wording"
  - "relation participant"
  - "representation position"
  - "responsibility"
  - "system-role kind"
---

### E.10.ROLE:4 - Solution

Use the sentence's intended claim, not the trigger word, to select the result.

1. Quote or locate the bounded phrase only when its source identity matters.
2. Trace the claim to what the reader wants to find out or do. Try the readings in the table that fit the context. Keep what the sentence actually says fixed and vary what it leaves open, such as who did the work if you know only who was appointed. Write the ordinary sentence naming the object and action or relation the intended use requires. When the wording still [allows several readings](https://fpf.tools/F.0.1:4.1), state what follows on each. Use their common consequence if it settles the question. Otherwise identify the fact or passage needed to distinguish them.
3. Select one branch below from that recovered claim. The examples are non-exhaustive; they illustrate result families and do not define a new role taxonomy.
4. Apply the selected pattern only as far as the receiving claim needs. Add a Tech designation, occurrence identity, predicate, assertion, reference, evidence, or assurance only when omitting it would change truth, action, reuse, or reliance.
5. For one recovered claim, stop when you have selected its particular object or relation and the applicable pattern. Otherwise identify the claim that lacks a governing rule (`missing-governor`), state what information is missing, or return the quote-only or ordinary-non-use result.

The same phrase can carry several claims. Give each its direct rule and keep the connection the reader needs. For a claim of work under an assignment, check that the assignment covers that performer, task and occasion ([§5.1](https://fpf.tools/E.10.ROLE:5.1)). Ambiguity alone leaves it open which claim is meant.

Use A.6.C **Contract Unpacking for Boundaries** only when its contract-like boundary-language trigger holds; otherwise apply the direct rule for each recovered claim. Do not create a multi-claim record or an umbrella role object.

| Current claim recovered from the wording | Required result and next action |
|---|---|
| One exact local work-facing system-role kind, or a technical claim that one admitted system counts under it | For kind recovery, use C.3 and A.2 to identify one exact local system-role kind through its candidate domain, membership distinction and continuity rule; a durable local designation normally ends in `...SystemRole`, for example `ReviewerSystemRole`. For a current classification judgment, use A.2 and C.3.2 and keep the admitted candidate system, exact kind, current `KindSignature` edition, context slice, and `true` \| `false` \| `unknown` result recoverable. Kind admission is not the classification judgment. |
| One obtaining assignment of an admitted system to that kind | Recover one occurrence of an exact direct species under `U.SystemRoleAssignment` through A.2.1. Assignment creates neither system admission, another classification, capability, participation, responsibility, nor Work. |
| “The system as reviewer” or similar readable designation | Keep the readable actor designation when it carries the needed ordinary claim. Recover exact system identity, a separately obtaining classification, or an assignment only when the receiving claim uses that distinction. Create no `SystemInRole` individual. |
| Participant meaning or actual participant of a direct relation | Use the pattern for that direct relation. Use `A.6.RSIR` only while the participation or its rule remains unclear. State what participation means. Identify the actual participant when the claim concerns one. A proposed position may still be open. |
| One place in a declaration, for example a source-named field, argument, result, endpoint, slot, or port | Use A.6.5, A.6.1, or the applicable interface rule for the recovered declaration. Use `A.6.RSIR` only for a remaining ambiguity. Recover the `SlotKind`, `SlotSpec`, argument or result declaration, or interface term that the claim needs. |
| One position in a representation, for example a tuple component, formula argument, graph endpoint, diagram place, schema field, or call position | Use the pattern for the selected representation; use C.29 for a mathematical-lens correspondence when that use is current. The position is neither participant meaning nor system-role kind. |
| Another object or relation, for example participation, functioning, capability, Method, Work, obligation, permission, access, authority, responsibility, position, result, or status | Use the direct pattern and relation for that claim. If no direct predicate suffices for the stated participants, try a justified combination under A.6.RCD §4.7 before returning `missing-governor`. |
| A use of an episteme, for example when a report, standard, dataset, description, model, or publication “plays a role” | Recover the exact evidence-use, source-use, description-use, publication-use, reliance, status-use, or other direct relation. The episteme does not become a system-role holder. |
| Ordinary or quoted wording carrying no FPF claim | Retain it as ordinary or source wording. Create no Tech token, kind, assignment, or repair record. |

#### E.10.ROLE:4.1 - Boundary with A.6.RSIR

`E.10.ROLE` starts from the ambiguous word and recovers the sentence's work-facing or use-facing object. Use `A.6.RSIR` for the narrower question of direct-relation participation, reusable declaration, interface, operation declaration or binding, and representation position.

If the recovered claim leaves a direct-participation, reusable-declaration, interface, operation-declaration-or-binding, or representation-position question unanswered, apply `A.6.RSIR` to that question. If it recovers a system-role kind, assignment, capability, Work, deontic relation, evidence use, another direct object, or ordinary non-use, apply that object's direct rule and do not apply RSIR. Neither pattern duplicates the other's subject rules.

#### E.10.ROLE:4.2 - The Ordinary Wording as a Result

Use ordinary wording as soon as it conveys the supported claim. For a use of an episteme, recover the relation at issue (§4). If someone is said to have relied on it, establish which content they used, for what purpose and whose use the evidence supports. A statement that someone relied on a claim leaves open whether its grounds were adequate ([§5.2](https://fpf.tools/E.10.ROLE:5.2)). Include a `blocked overread` only when independent local evidence makes that reading plausible and the boundary changes the receiving use.

No separate repair record is required unless another named use must inspect or reuse the decision.

