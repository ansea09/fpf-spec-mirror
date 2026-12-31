---
chunk_kind: "child"
pattern_id: "A.1.1"
pattern_title: "Bounded Model-Use Structure: Applicability, Use and Expression Coherence (DDD Bounded Context)"
section_id: "A.1.1:0"
section_title: "Practitioner entry"
source_path: "FPF-Spec.md"
output_path: "by_section/A.1.1/A.1.1__002_practitioner-entry.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "A.1.1 — Bounded Model-Use Structure: Applicability, Use and Expression Coherence (DDD Bounded Context)"
  - "A.1.1:0 — Practitioner entry"
line_start: 3950
line_end: 3985
dependencies:
  - "A.1"
  - "A.14"
  - "A.15.1"
  - "A.15.PROD"
  - "A.2"
  - "A.2.1"
  - "A.2.6"
  - "A.22"
  - "A.3.1"
  - "A.3.4"
  - "A.6.0"
  - "A.6.5"
  - "A.6.REL"
  - "C.2.1"
  - "C.2.P"
  - "C.29"
  - "E.17.0"
  - "E.24.PUB"
  - "F.17"
  - "F.18"
  - "F.9"
keywords:
---

### A.1.1:0 - Practitioner entry

**Working reader and current decision.** Use this pattern when deciding whether to treat several facts about one model together. What is the model applicable to, who actually uses it under which assignment, and which expressions still agree with it? A decision about one use can depend on just one of those facts. A decision about changing the model, releasing a new expression, assigning ownership or coordinating different uses can depend on how they fit together. Try tracing a proposed conclusion back to the model, its use or an expression of it. Which finding would make you reconsider?

**Governed object in plain language.** A.1.1 governs the selected organization of where one model applies, how it is actually used in assigned Work, and whether concrete expressions still agree with it. The Tech name is `BoundedModelUseStructure`; the familiar Plain retrieval name is **bounded context**. It is a `U.Structure`, not a container for systems, teams, Work, documents, or publications.

**First useful move — take the smallest branch.**

1. With only a map, use its legend or ask its maker what a link stands for. If it concerns messages, trace a message and the rule for interpreting it separately. If you cannot tell which side depends on which, compare the two sides’ instructions for producing and using that message (§4.6). With code, trace an input through a calculation or test to the result. To check what a recipient could decide from the result, trace the decision back to an input it depends on. Try varying that input within the permitted range, adjusting any others bound to it. Does the result still let the recipient decide correctly? Identify the model edition and the subject of the decision where the grounds permit. For a proposed application, state the intended use and conditions. For a claim of actual use, identify where the model entered the activity in question.
2. Ask what the present decision needs.
   - If applicability alone answers it, recover `ModelApplicabilityRelation` and stop.
   - If the question is whether the model was actually used, look for its contribution to that activity. A calculation trace can establish which model the program applied even if the commissioning assignment is unknown. For a claim of assignment-bound use, recover the performer under A.13, admit the Work under A.15.1 and establish F.6 for the assignment. These grounds and actual use concerning the named holon support `ModelUseRelation`.
   - If maintained expression content is current, recover the fixed model content, fixed expression content, declared coherence predicate, and comparison scheme, then decide `ModelExpressionCoherenceRelation` and stop.
3. Recover the remaining direct relations only when their joint organization matters to the decision. To select `BoundedModelUseStructure`, establish all its constituents, obtaining relations, applied constraints and selection-use frame. To decide whether that selection is available, check whether the grounds exclude any required relation or their coexistence in the same selection-use frame. Either finding rules out the structure. If joint satisfaction remains open, a decision requiring positive grounds can still be deferred.
4. Keep every boundary crossing separate. A proposed source, target, direction, required fit, permitted loss, and claim scope is useful planning content, but it is not an occurrence and cannot identify either endpoint structure.

**Which facts belong in the review?** Check what the decision requires, including any rule for making it. If the findings each held, but concerned different editions, subjects or occasions, could you still reach the same conclusion? If the pairing matters, check which findings hold together for the use in question (§4.1).

Where the decision calls for all three, establish applicability, actual use in the assigned work and agreement of the expression with the model. Include the constraints on their joint use. [Section 5.1](https://fpf.tools/A.1.1:5.1) shows which findings about a controller still hold after a code change. Establish any authority to release the change separately.

If applicability alone settles the question, stop there. A rule may require a joint review. Even without such a rule, the decision itself can depend on how the findings fit together. A crossing needs its own grounds (§4.2).

**Three quick recognition situations.**

| Situation | First direct result | When the structure becomes current |
|---|---|---|
| Industrial control | Applicability, assigned-Work use, or fixed-content coherence for one control model and machine. | Their exact three-relation organization, exact applied constraint claims, and a filled selection-use frame change an engineering decision. |
| Clinical and billing terminology | Separate F.6 attributions, A.1.1 use occurrences, and A.2.6 scopes for diagnosis and billing Work. | Each positive structure has its own complete three-relation organization, applied constraints, and selection-use frame; a shared model does not merge them. |
| Published classification model | Use of the published model in assigned work to classify an establishment (§5). | Applicability, use, coherence, constraints, and one classification-use frame jointly change the classification decision; publication alone is insufficient. |

**Short glosses.** A **model episteme** is one claim-bearing model edition. A **model-use holon** is one already admitted holon, such as a system, a performed Work occurrence or an episteme, about which the model applies or is used; it is not a context container. **Work** (`U.Work`) is one exact dated doing, not its method, plan, or result. A **claim scope** (`U.ClaimScope`) is the set-valued boundary of context slices for one claim. A **relation occurrence** is a world-side relation actually obtaining under its predicate. A **reference scheme** is the interpretation basis for claim content. A **structure** here is a selected organization of already governed constituents, obtaining relations, applied constraints, and one exact selection-use frame; it is not another whole.

**Adoption test.** What does the receiving rule allow on the established facts? For a positive selection, identify the exact organization and what difference it makes. When a necessary condition fails or remains unresolved, state which selection that affects and which decisions the established direct relations can still support.

**Names for retrieval.** The Plain label is **bounded context** and the Tech label is `BoundedModelUseStructure`. Use F.18 for designation settlement and lineage, and F.17 for the public terminology row and its refresh evidence; A.1.1 keeps only the names needed to apply this pattern. Authors **MUST NOT** publish `U.BoundedContext` as a U-kind.

