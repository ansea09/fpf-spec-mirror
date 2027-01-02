---
chunk_kind: "child"
pattern_id: "A.8"
pattern_title: "Universal Core Principle: Test a U-Kind Across Domains"
section_id: "A.8:3"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/A.8/A.8__006_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.8 — Universal Core Principle: Test a U-Kind Across Domains"
  - "A.8:3 — Solution"
line_start: 31861
line_end: 31900
dependencies:
  - "A.11"
  - "C.3"
  - "C.3.1"
  - "E.24.UK"
  - "F.18"
  - "F.8"
keywords:
  - "domain-agnostic"
  - "kernel-level U-kind admission"
  - "transdisciplinary"
  - "universality"
---

### A.8:3 - Solution

Recover the basis for the three-domain falsification test through `E.24.UK`:

- **Already admitted kind.** Use its applicable accepted admission result and the candidate facts it establishes. Reconsider kernel placement at the claimed scope; an unchanged, still-applicable admission does not need to be repeated.
- **New admission proposal.** Use the independent candidate inputs of the shared decision in `E.24:4.0a`: governed individuals, proposed membership or identity rule, intended extent, nearest non-member and receiving use.

  Complete the A.8 test alongside the other applicable admission tests, before E.24.UK closes the decision. The projections provide evidence for the core-placement claim; the complete E.24.UK test decides admission.

In either case, the candidate description and the domain evidence must support the comparison independently of the conclusion being sought.

**Which domains could expose a hidden local condition?** State what the proposed kind lets someone identify, infer or do. Separate that contribution from the way the home discipline recognises an instance, establishes a claim about it or permits its use. Look for a field within scope where one of those grounds changes or is unavailable. Find a task in that field where the distinction would matter. How does a practitioner handle it? Try making the distinction on the field’s own materials, even if nobody there has made it before. Vary the proposed member independently of the thing it is most easily confused with, wherever their own rules permit. Check both against the proposed distinction. Can the field still make the proposed distinction? If it can, trace what supplies it there. If it cannot, determine whether the proposal fails, the correspondence is mistaken or the evidence is missing.

For each proposed comparison, ask what could go wrong here even if all the others succeeded. Look for a different dependence on identity, warrant or use when an additional field merely repeats a test. If a local condition can vary without losing the common contribution, leave that condition with the field that needs it. If the contribution itself fails in a supported case, revise the claim and reconsider the uses that needed the stronger version.

The candidate passes A.8 only when all four conditions hold:

1. **Distinct domain families.** At least three projections come from foundationally different domain families.
2. **Same abstract contribution.** Each projection shows the same kernel contribution, not merely a similar word.
3. **Non-trivial diversity.** Each projection supplies a distinct test of the contribution, with facts or correspondence evidence not subsumed by the other projections.
4. **Recorded losses.** Differences, losses and comparison risks are visible enough to distinguish the shared contribution from local conditions. An F.9 Bridge is needed only for the semantic-correspondence claim governed by that pattern.

Use the following fields to make each projection inspectable. Equivalent prose or a shared table is sufficient when it preserves these values:

```text
UniversalCoreProjection:
  CandidateUKind:
  UKindAdmissionResultRef: accepted E.24.UK output, when available; follow it to the shared decision only when common inputs or decision mode are needed.
  DomainFamily:
  DomainTerm:
  LocalEoC:
  SameAbstractContribution:
  DifferenceOrLoss:
  EvidenceRef:
```

For a new proposal, `CandidateUKind` identifies the candidate under consideration. Keep its projection findings with the shared decision's ClaimGraph. Supply `UKindAdmissionResultRef` when an applicable accepted result exists; a pending decision reference is not an accepted-result reference. The other projection values can be supplied and tested before that result exists.

Three supported projections are the minimum for this admission decision. Extend the inquiry when an unexamined difference could defeat the claim. A single supported counterexample in scope refutes it. To establish the claim throughout a class, derive the contribution from conditions that hold throughout that class.

