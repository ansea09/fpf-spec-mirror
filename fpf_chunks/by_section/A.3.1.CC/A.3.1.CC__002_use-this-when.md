---
chunk_kind: "child"
pattern_id: "A.3.1.CC"
pattern_title: "Check the Coherence of a Method Claim"
section_id: "A.3.1.CC:0"
section_title: "Use This When"
source_path: "FPF-Spec.md"
output_path: "by_section/A.3.1.CC/A.3.1.CC__002_use-this-when.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "A.3.1.CC — Check the Coherence of a Method Claim"
  - "A.3.1.CC:0 — Use This When"
line_start: 12458
line_end: 12480
dependencies:
  - "A.10"
  - "A.15.8.MS"
  - "A.3.1"
  - "A.3.2"
  - "C.37"
keywords:
---

### A.3.1.CC:0 - Use This When

Use this pattern when Method construction commitments, a MethodDescription, a selected representation, an enactment-support result, or trial evidence may conflict or leave a common gap in a named use. Try the part of the recipient’s task that each account is supposed to support. Trace any difference to the action, answer or grounds it would change. Compare what that step needs with what each account supplies. Agreement alone can leave a needed step missing (§4).

The first useful result is a bounded coherence finding. It names the claim being checked, its maintained owner and edition, the comparison basis, the observed agreement or defect, and any correction or stop required. If you cannot trace a claim to the result that makes it, return `owner-not-recoverable`. If you know where each claim comes from but lack grounds for comparing them, report `missing-information` and specify the gap (`missing-comparison-basis`).

Here *coherence* is Plain practice wording for checking whether claims relied on for the declared use agree where they should. It is not a new FPF relation, Method admission, fit result, effectiveness result, or universal consistency proof.

Do not use this pattern to decide whether the Method fits another situation, transfers, is worth keeping, caused a result, or is preferable to alternatives. A.3.1.FT owns fit and transfer; C.11.MV owns practical worth. A favourable trial can supply evidence for A.3.1.CC without making its conclusion.

#### A.3.1.CC:0.1 - Working Distinctions

| Item | Working meaning here | Boundary |
| --- | --- | --- |
| construction commitment | A maintained B.1.5.CM claim about what the whole Method must achieve or keep within limits, component decision, operation declaration, or obtaining-relation claim about the Method under construction. | It is not a sentence in a later description merely because the sentence refers to it. |
| MethodDescription claim | A claim in one MethodDescription edition for a named use, including coverage, omission, correspondence, evidence limit, or stop. A.3.2.DE can construct or repair the description when needed. | Description agreement does not admit a Method or establish that Work occurred. |
| Method representation profile | A C.37.MP result for several unlike Method-related actions. It contains one complete C.37-bearing row per action and a separate cross-use result naming the shared Method source, correspondences, conflicting omissions, edition relations, keep-separate decisions, and changes that reopen several rows. | It does not select a representation for an arbitrary entity, make row colocation a composition result, or establish view, mathematical-lens, publication, or structure conformance by itself. |
| support claim | One A.15.8.MS task, configuration, A.22 proposal or selection position, collection, membership, edition, publication, direct-relation, test, or reliance claim. | A repository or successful tool task cannot repair a contradiction in another maintained result by being convenient. |
| trial evidence | A.3.1.WT occurrence-level observations and gaps qualified for a named later use. | An observation can bear on a claim. Any correction belongs in the maintained result that owns that claim. |
| coherence finding | A finding about one claim for a particular use. It reports agreement, contradiction, missing information, failure to meet a declared criterion, an outdated source or an untraceable owner. | “The Method is coherent” is too broad unless every claim relied on and its qualification window are in scope. |
| maintained owner | The maintained result whose claim is being checked and where any warranted correction belongs: B.1.5.CM, A.3.2.DE, C.37.MP, one A.15.8.MS result, or another named governor. | The file that displays a claim is not necessarily its owner. |
| declared conformance | A conformance claim with its named scheme, criteria, represented entity, use, and qualification window. | Passing description-side conformance does not establish Method fit, Work performance, or worth. |

