---
chunk_kind: "child"
pattern_id: "A.6.3.CSC"
pattern_title: "Controlled Semantic Coarsening: Shorten an Account for a Bounded Use"
section_id: "A.6.3.CSC:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.3.CSC/A.6.3.CSC__006_archetypal-grounding.md"
commit_sha: "2786c31a715796ffa75f147e62516624684f0c21"
heading_path:
  - "A.6.3.CSC — Controlled Semantic Coarsening: Shorten an Account for a Bounded Use"
  - "A.6.3.CSC:5 — Archetypal Grounding"
line_start: 20154
line_end: 20189
dependencies:
  - "A.15"
  - "A.20"
  - "A.21"
  - "A.6.3"
  - "A.6.3.CR"
  - "A.6.3.NAR"
  - "A.6.3.RT"
  - "A.6.4"
  - "C.2.1"
  - "E.17.EFP"
  - "E.17.ID.CR"
  - "E.24.PUB"
  - "F.9"
  - "F.9.1"
keywords:
---

### A.6.3.CSC:5 - Archetypal Grounding

Controlled semantic coarsening begins by comparing a shorter candidate with its source for the present use: it must neither lose a needed distinction nor add or strengthen anything the source does not support, while the effect of material loss, the limits on use and the return to source remain visible. When the result must travel independently or endpoint or construction identity matters to the receiving use, the exact account is `c : X -> Y` under same EntityOfConcern, declared loss, narrower use, prohibited strengthening, and return.

**Briefing about a system incident.** Incident episteme `IR-42-X` contains trace, confidence-band, and alternative-branch claims. Orientation episteme `IR-42-Manager-Y` carries a controlled subset. If the planner only needs to locate the incident already selected for discussion, a dashboard tile exposing `Y` can suffice. If the planner must choose which explanation to investigate, establish whether omitted alternatives or their uncertainty could change that choice. For release approval, audit closure, causal justification, or a Work order, return to `X` and apply the evidence, Work, or gate rule that governs that use; for an authority-looking claim, select the matching A.6 `A6-AW-*` row and follow its direct subject pattern.

**Finding a research review from a shorter entry.** Research-review episteme `ResearchReview-X` is used to construct retrieval episteme `RiskHandle-Y`. The visible handle is a form. Use it only to retrieve `X`; consult `X` for the evidence, alternatives, and source relations omitted from `Y`.

#### A.6.3.CSC:5.1 - Worked slices

**Direct text shortening (ordinary form).** The source paragraph says: `Release only after a current smoke-test pass; rollback must remain available; a designated approver must approve any exception. The deployment guide then gives six implementation details not needed by the current planner.` The practitioner marks the three decision conditions as must-retain and writes: `Release only after a current smoke-test pass; keep rollback available; every exception needs approval by a designated approver.` Comparison records the omitted implementation details, confirms that the candidate adds or strengthens no unsupported claim, keeps the stated preconditions separate from claims that they have been met or that release is approved, and points back to the paragraph on dispute or independent reuse.

A variant that keeps all three conditions but adds `therefore release is approved` is rejected at the same comparison: the source states preconditions and an exception rule, not current approval status.

Keep the faithful candidate with its linked source and discard the invented approval. The local comparison gives the team the release conditions. If the decision also requires a trace to the exact source edition, identify `X`, `Y`, and `c` and add the source, work, evidence, gate, or assurance relations required for that decision.

**Manager orientation summary.** Source episteme `IR-42-X` states trace, confidence-band, alternative-branch, and incident claims about incident `IR-42` under its effective incident-analysis scheme. Coarsened episteme `IR-42-Manager-Y` states the narrower cache-failover orientation claim about the same incident under its effective briefing scheme. For reporting which concern the source identifies as leading, `ManagerCoarsening : X -> Y` retains that claim with its original strength, omits confidence bands and alternatives, and points back to `X`. If omitting the uncertainty would turn a tentative lead into an established cause, retain the qualification in `Y`. A manager choosing between the alternatives also needs the distinctions on which that choice depends. A dashboard tile and its carrier expose `Y`.

**Redacted partner note.** Source episteme `IncidentDisclosure-X` and receiving episteme `PartnerDisclosure-Y` concern the same incident. Their declared coarsening omits actor identity and trace path for bounded disclosure, preserves coordination claims, and returns to `X` or the authority destination. The note form, redaction layout, and carrier are not either episteme.

**Redacted functional-description publication.** Source episteme `FunctionalArchitecture-X` states flow relations, method-selection limits, work-plan prerequisites, result-measurement requirements, and two exception claims about one system. Partner episteme `FunctionalPartner-Y` concerns the same system; `PartnerFunctionalCoarsening : X -> Y` preserves the main flow claim, removes exceptions and measurement detail, permits bounded coordination orientation, and returns to `X`. A partner table and carrier expose `Y` through E.24.PUB.

**Coarsened narrative briefing.** Use the decision record in A.6.3.NAR:5.2. For the question “Which candidate did D select for system S?”, the briefing can say “D selected C1.” It omits the sites, the measurements and the reason. A listener who asks why the team passed over C2 needs the reason back: the rule required processing at Plant P, and C2 would process at R, outside Plant P. C2 had lower measured median latency under the same workload W. Neither its speed nor the selection recorded in D supplies authorization to implement. For a choice under a new placement rule, return to the current rule and comparable measurements. NAR orders the explanation, while CSC establishes what the shorter answer can preserve for the stated use.

**Example of deciding which selection to revisit.** Keep the same two designs, workload and measurements. Prefer the eligible design with the lower measured median latency. Suppose each notice names one newly permitted site. Processing at Plant P remains permitted. The team wants to reconsider its selection whenever a design with lower measured latency becomes eligible. Consider the instruction “Reopen D if the faster design runs at the newly approved site.” A developer with only “D selected C1” and the name of the new site cannot tell where the faster design runs.

Which faster designs did the team exclude solely because of their sites? In the briefing, list those sites. Here only R matters. With the list and a reference to D, the developer can request D when the notice names R and skip notices naming other sites. Suppose notices say only “Placement rule changed.” Check each new rule while the notice could mean R is newly allowed. When R is admitted, revisit D. A custodian with the rules could do the comparison and send D. To credit someone with recognizing the occasion, trace who identified the affected decision.

**What can a change to the designs themselves reveal?** Suppose a site other than R becomes eligible and the developer can adapt C2 to run there. The old comparison covers C2 at R. To judge the proposed variant, the developer needs grounds for its performance at the new site. If those grounds require a trial, can the team still build and test the variant? See C.40 §4.2.

**Back to your own account.** When someone needs to develop a new alternative, what will they have to recover beyond the grounds for the old selection?

**Exceptional interop-facing simplification.** Source episteme `ExchangeComparison-X` states the bounded source-local claims and comparison or Bridge dependencies. Orientation episteme `ExchangeGloss-Y` states the narrower broader-than gloss about the same comparison EntityOfConcern. `InteropCoarsening : X -> Y` does not establish equivalence, projection, substitution, or a Bridge; establish the operative relation and support its bounded use under its governing pattern, or return to `X`. When the claim needs a Bridge between local senses with different interpretation bases, use F.9 and a separate bounded-use claim. An F.9.1 stance note may explain that claim but cannot replace it.

**Bad fit: hidden work authority.** `Deployment may proceed; see summary S-3.` The sentence claims permission to deploy on the basis of a summary. Select the matching `A.6` `A6-AW-*` row for that permission assertion and follow its direct subject pattern; use the applicable `A.15` pattern if a Work plan or Work is also claimed. Before relying on that deployment-permission claim, recover its governing source and the facts required by its direct predicate.

