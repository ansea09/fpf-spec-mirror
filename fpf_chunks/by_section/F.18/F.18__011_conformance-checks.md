---
chunk_kind: "child"
pattern_id: "F.18"
pattern_title: "Local-First Unification Naming Protocol"
section_id: "F.18:9"
section_title: "Conformance Checks"
source_path: "FPF-Spec.md"
output_path: "by_section/F.18/F.18__011_conformance-checks.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "F.18 — Local-First Unification Naming Protocol"
  - "F.18:9 — Conformance Checks"
line_start: 154045
line_end: 154070
dependencies:
  - "A.10"
  - "A.15.1"
  - "A.19.DECLARED-SUBSTRATE-INTERPRETIVE-VIEW"
  - "A.6.P"
  - "A.6.P.WMR"
  - "A.6.RCD"
  - "A.6.REL"
  - "A.6.RSIR"
  - "B.3"
  - "C.2.1"
  - "E.10"
  - "E.10.ARCH"
  - "E.24.PUB"
  - "F.0.1"
  - "F.1"
  - "F.13"
  - "F.14"
  - "F.15"
  - "F.17"
  - "F.2"
  - "F.3"
  - "F.5"
  - "F.8"
  - "F.9"
  - "G.10"
  - "G.2"
  - "G.6"
keywords:
---

### F.18:9 - Conformance Checks

Use these checks before a durable name is reused in a pattern. If an F.17 row is current, run its own row checks after the section 4.4 gate; these F.18 checks neither create that row nor establish a publication occurrence for it.

| Check | Passing condition |
| --- | --- |
| Governed value | The named value is recoverable and belongs to a subject pattern. |
| Interpretation | The effective `EpistemeInterpretationScheme` value interprets the complete naming content and named local sense; model-use structure, claim scope, project work, and other locality relations remain separate. |
| Kind | The kind is not inferred from spelling, source, or practice. A system-role kind is already recoverable through its candidate domain, operative membership condition, intended member/non-member boundary, and continuity rule. |
| Candidate set | The comparison covers the live head families and plausible neighbouring-object readings that could change the choice. The retained label, including a standard-fixed label, fits the governed value and intended use. A time limit leaves an untested alternative open. Show any forced exception in `CandidateCoverage` and `RefreshCondition`. |
| System-role boundary | System-role kind, classification, assignment, holder, capability, Method, Work, evidence, status, participant meaning, declaration place, and representation position are not collapsed. |
| Relation-object boundary | Predicate-definition episteme, admitted relation kind, obtaining occurrence, representation element, and designator are named only after their separate settlements; relation slot, interface, port, and signature names cite the applicable direct patterns. |
| Public row | For public, Core-facing, durable-across-context or cross-context use, try the citation in F.17:6. Apply §4.4 before citing a row. The row lets readers recover the naming decision. Establish the named value and any publication occurrence separately. |
| Bridge and bounded use | Apply the F.9 predicate only to exact local senses whose `<ReferenceScheme, LocalSenseClaim>` projections differ. Same projection plus another expression is designation; same scheme plus another claim can open the F.9 question; scheme difference opens only the question; where no correspondence is needed, omit both the Bridge reference and the claim about its use. A separate C.2.1 claim says whether an obtaining Bridge suits the named naming use, and A.10 or B.3 supplies the reliance rule. None authorizes or proves that reuse occurred. |
| Local-plain non-use | A one-off claim about whether an exact Bridge suits a named use stays in ordinary wording. No `NameCard`, public claim kind, or durable CamelCase name is created unless an independent later reuse need reopens F.18. |
| Lineage and reopen | Rename, alias, split, merge, and retirement history is recorded under `F.13`, and the card names the change or repeated reader error that reopens this settlement. |
| Reader use | Trace the designation through the text and accessible rules to its referent, the limits on its use and the subject method needed for any further decision. Test a competing reading under §4.3.1. If a task calls for an independently chosen name, the evidence shows who selected it and what was fixed or supplied. Attribute development of the alternatives or of their distinguishing criteria separately when that contribution is in question. Check the recommendation on its own grounds before matching it to a case. For a name intended to carry a principle between a pattern and practice, use §4.3.1 to identify the type and the concrete subject in the same claim, and check the inference that survives a change of case. First derive the general inference without the example. Then reconstruct the field inference with the general relation, disciplinary subject and any decisive local condition present together. Point to the words that assign that type or role to that named subject. If the general inference needs an unstated local fact, supply its counterpart and grounds for the intended range or narrow the claim. If the author supplied only a general statement and an adjacent untyped example, return the missing connection to the example. |
| Work-name boundary | An action nominal remains a morphology cue: a hidden claim-bearing function-like use goes through A.6.F, while an already recovered value is named under its direct pattern. A WBS or Work Package label remains plan- or assignment-episteme content. A performed-Work name is accepted only for one independently grounded A.15.1 occurrence with the A.13 performer basis needed at the claimed scale. Add assignment and F.6 refs only when the naming record or receiving use expressly represents precise assignment-bound attribution; missing or failed attribution alone leaves independently admitted Work and its name intact, subject to the premise recheck in section 5.3. Neighbouring production claims, measurement results, evaluation results, decisions, delivery occurrences, and acceptance verdicts stay under their direct patterns. |

Regression checks:

- After a change of scheme, meaning or expression, compare the exact cells. A new expression for the same meaning under the same scheme needs no Bridge to the old expression. For any affected correspondence, check the exact pair, the proposed use and current reliance (F.15 §11.5). This includes using a renamed cell as an endpoint in a comparison with a third term. Preserve any still valid reference to the old cell.
- When a system-role-kind description changes in a way that may alter the C.3 candidate domain, membership distinction, member/non-member boundary, continuity, or the naming settlement's reader meaning, re-check the local kind name and any assignment name that depends on it. A provenance-only edit does not split the kind.
- When a subject pattern changes the named value or the interpretation of borrowed morphology, re-check the affected name.
- Reopen candidate comparison if the wording allows a reading that changes the work, or if actual readers repeatedly go astray even with one warranted reading. Compare the names in the instruction before adding aliases (§4.3.2).

