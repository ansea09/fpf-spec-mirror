---
chunk_kind: "child"
pattern_id: "C.39.RP"
pattern_title: "Organize a Repertoire for Method Development"
section_id: "C.39.RP:5"
section_title: "Archetypal Grounding — Can we start, and which ways of preparing and checking evidence work together?"
source_path: "FPF-Spec.md"
output_path: "by_section/C.39.RP/C.39.RP__007_archetypal-grounding-can-we-start-and-which-ways-of-preparing-and-checking-evidence-work-together.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.39.RP — Organize a Repertoire for Method Development"
  - "C.39.RP:5 — Archetypal Grounding — Can we start, and which ways of preparing and checking evidence work together?"
line_start: 102310
line_end: 102357
dependencies:
  - "A.3.1.DR"
  - "A.3.1.MR"
  - "C.39.MF"
  - "F.0.1"
  - "G.11"
  - "G.5"
keywords:
---

### C.39.RP:5 - Archetypal Grounding — Can we start, and which ways of preparing and checking evidence work together?

The EC-417 project must compare ways of coordinating evidence for a controller release. Trace the release decision back to what must have been verified, what must have been integrated, whose approval applies, and how conflicting editions are reconciled. For each needed result look for an established way of obtaining it or an account someone proposes to try. A document can lead the search to either.

The resulting relevance criterion is narrow: an entry must contribute to verification, integration, supplier evidence, release authority, or evidence reconciliation for this release. The identifiers and editions below are local scenario records.

| Subject and status | Claim-bearing basis and edition | Supported relations or lineage | Use limit or missing position |
| --- | --- | --- | --- |
| `M-HW-Verify`, identified Method | existing `A.3.1` identity result; hardware-verification procedure `HV-6`; EC-417 verification records | its verification result is an established input to release authorization for this use | no supported lineage to another Method and no general effectiveness claim beyond the cited use window |
| `M-SW-Integrate`, identified Method | existing `A.3.1` identity result; firmware-integration procedure `FI-4.8`; integration records | description edition `FI-4.8` succeeds `FI-4.7`; this is document-edition lineage, not a claim that the Method became a different or better Method | transfer beyond controller firmware `4.8` and the named toolchain is untested |
| `M-Supplier-Approve`, identified Method | existing `A.3.1` identity result; supplier pinout-approval procedure `H17-3`; signed approvals and missing-approval stops | signed or explicitly missing approval supplies an input/stop to the release decision; `H17-3` documents an adaptation from `H17-2` | whether the documented adaptation changed Method identity is unresolved |
| `M-Release-Authorize`, identified Method | existing `A.3.1` identity result; release checklist `RC-17.3`; named authorization results | uses the verification result, the status of the evidence and the basis for the decision maker’s authority for EC-417 | no family relation with the other three Methods is established |
| `C-Evidence-Reconcile-Internal`, candidate Method account | eight internal cases in evidence dossier `ER-EC417-12+1` | documented derivation from the eight internal occurrences and their artifact traces | `A.3.1` identity and transfer to supplier-originated changes remain open |
| `C-Evidence-Reconcile-Supplier`, candidate Method account | four supplier-originated cases plus the held-out thirteenth case in `ER-EC417-12+1` | the first four supplied the account and its prediction that supplier-originated geometry would require the signed-evidence branch. The held-out team waited for signed evidence and completed the work. To establish that closure required this route, recover the applicable rule or evidence excluding all permitted alternatives | `A.3.1` identity, population scope, and relation to the internal account remain open |
| `C-AI-Trace-Review`, human-governed candidate Method account | AI trace prompt `ATP-2`, confidentiality rule, human-decision record set `HDR-TraceAcceptReject-17`, and decision-result set `RES-TraceAcceptReject-17` | `ATP-2` contributes prompt-and-guard description content to the candidate account; `HDR-TraceAcceptReject-17` evidences the bounded human Work set `W-TraceAcceptReject-17` performed by `TraceReviewer-17`, with the A.13 assignment basis and independent A.15.1 Work admission established for those occurrences, and links each occurrence to its corresponding result in `RES-TraceAcceptReject-17`; the candidate account is documented as derived from `ATP-2`, `HDR-TraceAcceptReject-17`, and `RES-TraceAcceptReject-17`; the AI provider remains a separate System | no evidence of autonomous authority, effectiveness, or transfer outside the named information boundary; none of these relations establishes Method identity, family membership, causation, superiority, applicability, or composition |

For the `D-21` through `D0` use window, the project relies on the contributions and conditions in the table.

**Could the release team start (§4.1)?** Try using just the instructions that concern signed evidence. Suppose the approval service needs the number of the revision to be signed. The proposed reconciliation instruction tells the team to take that number from the signed approval. Even if each document refers to the other, the team still has no way to obtain the first number. The integration record identifies the revision actually used. Check the agreement for how the revision to be signed is selected. If the integration record determines it, add the lookup, show how the numbers correspond and establish when the supplier may rely on it. Otherwise look for the designated record or obtain the number from whoever may choose the revision. If the number is still missing when approval must start, report what prevents the service from starting on time. Once approval arrives, check how the revision actually signed relates to the one used in integration. Apply the release rule to that pair. The lookup alone cannot settle release.

**Which entries can we offer together?** Now take one step in that comparison. Assume both records are present and each names a unique revision. The supplier can prepare an extract with both revision numbers (N), with both authenticated references to the underlying files (F), or with both kinds of identification (B). A number check needs the numbers and a file check needs the references. Each check can use B. There is no way to recover one kind of identification from the other in time. Suppose these are the only alternatives, and either check with the required inputs settles the same question about the two records.

One heading offering free choice from both lists would allow the number check with F. Two headings suffice to offer every working pair. List N and B with the number check, F and B with the file check. The supplier and checker must know which heading governs before choosing independently.

Suppose instead the supplier has already chosen an extract. The checker has to reserve the means for a check before receiving the extract. Only a timely, reliable message from the supplier can guide that decision. Either check can be reserved in time. To leave the checker every supported choice, the supplier needs three messages. N permits only the number check, F only the file check, and B both. To secure any one suitable check, two messages suffice. Tell the checker to reserve the number check for N or B and the file check for F. N and F have no common check. If the supplier must prepare a single extract before learning which check the recipient will insist on, only B works. These comparisons concern uses of records. They establish no new Method identity.

For a change of layout, follow the labels and references from each record to the revision it identifies. With the same access, skills and time, can the checker still find the two revisions, tell which is which and make the comparison? If timing in actual use remains decisive and uncertain, look for records of comparable checks before arranging another. If the comparison remains feasible and the relied-on claims, configuration, access and use remain the same, retain the repertoire without a new search, trial or renewal record for that change alone. If users can no longer make the comparison in time, reopen the affected use. Any separate duty to test or renew still applies (§4).

If `FI-4.8` instead loses coverage for a changed controller or toolchain, or a permission or qualification window ends, reopen or suspend that affected use even before the planned review date.

Revise the affected entry. Which checks, qualifications and release decisions used that coverage? Follow the change to them ([C.39 §4.6](https://fpf.tools/C.39:4.6)). Keep the earlier claim with its original conditions.

The existing project-local locator `LG-EC417-ReleaseMethods` contains only the four identified Methods for the bounded release comparison. Its criterion is contribution of a verification, integration, supplier-approval, or authorization result to EC-417.

The three candidate accounts remain adjacent repertoire entries with their statuses; a wider source-inspection list does not add them to the Method grouping. Family status remains unresolved. No family membership, fifth Method, or composite Method follows.

Description-side material stays separate. Existing `A.3.2` results identify `HV-6`, `FI-4.8`, `H17-3`, and `RC-17.3` as MethodDescriptions of the four already identified Methods.

The stage table, bundle records, AI prompt, and evidence grades remain other claim-bearing epistemes or artifacts. They are not additional Methods.

The two reconciliation records and the AI review record remain candidate accounts, so no `A.3.2` MethodDescription is asserted for them.

Proposed-whole account `C-EC-Release-v2` is recorded outside the repertoire membership table as an architecture subject. It cites contributions from the four Methods and three accounts, but that source relation establishes neither a whole Method nor `methodPartOf`.

The cited sources leave four questions open. They establish neither an encompassing Method family for all four identified Methods nor a Method-lineage relation among them. The two reconciliation accounts could describe the same Method or different Methods. Transfer and effectiveness of the AI account also remain open.

Those gaps do not prevent A.3.1.QM from qualifying individual subjects or C.32.MWA.PP from comparing named structures. The repertoire alone does not support family, ancestry, superiority or composite claims; a claim needed by the receiving use requires its basis.

