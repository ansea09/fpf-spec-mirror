---
chunk_kind: "child"
pattern_id: "A.2.6"
pattern_title: "Unified Scope Mechanism (USM): Test Scope Membership and Combine Scopes"
section_id: "A.2.6:19"
section_title: "Annexes (informative)"
source_path: "FPF-Spec.md"
output_path: "by_section/A.2.6/A.2.6__020_annexes-informative.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "A.2.6 — Unified Scope Mechanism (USM): Test Scope Membership and Combine Scopes"
  - "A.2.6:19 — Annexes (informative)"
line_start: 8846
line_end: 8895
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

### A.2.6:19 - Annexes (informative)

#### A.2.6:19.1 - Source wording -> USM dictionary

| Source wording                      | USM term                                                 |
| ----------------------------------- | -------------------------------------------------------- |
| applicability (of a claim)          | **Claim scope (G)**                                      |
| envelope (of a requirement/spec) | **Claim scope** where it delimits the cases to which a particular assertion applies. For a holder’s qualified ability, use **Work scope** for the jobs covered. Keep the performance target separate (§6). |
| generality G                        | **Claim scope (G)**                                      |
| capability envelope                 | **Work scope**                                           |
| validity (when it denotes a scope condition) | **Claim scope** or **Work scope**, according to the receiving use |
| operational applicability | **Work scope** for the jobs covered by a qualified ability claim. For the operating situations to which a statement applies, use **Claim scope**. |
| publication or view applicability      | **Publication scope**                                    |

Interpret these source terms in their own use. In a guard or conformance claim, identify the exact FPF scope kind and membership predicate.

#### A.2.6:19.2 - Minimal data model hints

**ContextSlice tuple (suggested keys):**
`effectiveReferenceScheme`, one exact `declaredSelectorSchema`, the values of every selector in that schema, and optional selector families such as `exactLocalSenseRefs`, `standardOrInterfaceEditions`, `environmentOrPlatformSelectors`, `cohortOrJurisdictionSelectors`, and `gammaTime` when that selector belongs to the declared schema. A scope predicate declares which projection it inspects; it does not define the tuple's identity.

**Claim-scope predicate block:**
`assumptions`, `cohorts`, `platformOrStandardEditions`, `environmentSelectors`, `exactLocalSenseRefs?`, and `gammaTime?` when time changes membership.

**Work-scope predicate block:**
`environmentSelectors`, `platformOrStandardEditions`, `resourceRegimeSelectors`, `exactLocalSenseRefs?`, and `gammaTime?` when time changes membership.

**Publication-scope predicate block:**
the exact audience, interface, availability, and other selectors that restrict publication use, always within the underlying claim or work scope established under the applicable composition rule in §7.

**Separate use-time guard:**
work-measure targets, qualification windows, evidence freshness, and any decision threshold. These are not fields of the scope value.

The specification does not mandate a concrete serialization.

#### A.2.6:19.3 - Pseudocode membership evaluation (illustrative)

```python
def evaluate_membership(scope, target_slice, interpretation_basis):
    known = interpretation_basis.resolved_values_for(scope, target_slice)
    remaining = scope.predicate.simplify(target_slice, known)
    if remaining.is_constant():
        return TRUE if remaining.value else FALSE
    if remaining.needs_missing_resolution():
        return UNKNOWN
    raise IncompleteEvaluation
```

Bind all three arguments first (§6.0). Resolve selector designations and translation inputs under that basis. Simplify with the predicate’s decision rules for this scope and the values obtained. A constant result here means the rules settle the truth value. For a conjunction, one failed requirement returns `FALSE` and joint satisfaction returns `TRUE`. Use any established dependencies too. Use this sketch where the rules can decide the residual conditions or identify which missing resolutions still prevent a decision. Failure to complete a calculation is no membership result. In §11.1 the unresolved rig token matters at 140 °C. At 160 °C temperature alone excludes the slice. The evaluation does not alter the slice or the bivalent membership predicate.

