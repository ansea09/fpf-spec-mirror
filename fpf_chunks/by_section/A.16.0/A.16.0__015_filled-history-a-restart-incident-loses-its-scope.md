---
chunk_kind: "child"
pattern_id: "A.16.0"
pattern_title: "Keep an Episteme's Language-State and Publication History Recoverable"
section_id: "A.16.0:14"
section_title: "Filled history: a restart incident loses its scope"
source_path: "FPF-Spec.md"
output_path: "by_section/A.16.0/A.16.0__015_filled-history-a-restart-incident-loses-its-scope.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.16.0 — Keep an Episteme's Language-State and Publication History Recoverable"
  - "A.16.0:14 — Filled history: a restart incident loses its scope"
line_start: 40194
line_end: 40209
dependencies:
  - "A.16"
  - "A.16.1"
  - "A.16.2"
  - "A.19"
  - "A.6.A"
  - "A.6.P"
  - "B.4.1"
  - "B.5.2"
  - "B.5.2.0"
  - "C.16.Q"
  - "C.2.1"
  - "C.2.2a"
  - "C.2.LS"
  - "E.10.MOVE"
  - "E.17"
  - "E.17.1"
  - "E.24.PUB"
  - "F.9"
  - "F.9.1"
keywords:
  - "LanguageStateMoveTrajectory"
  - "branch"
  - "history account"
  - "loss"
  - "next use"
  - "publication form"
  - "source edition"
---

### A.16.0:14 - Filled history: a restart incident loses its scope

A later briefing recommends adding capacity. Can the next shift rely on the original incident to justify that recommendation? Compare what was actually observed, for how long, and which explanations were still open with what the briefing now claims. Separately check which note it used if the question includes where the conclusion came from. This constructed incident concerns `CheckoutSystem-17`. All three notes below use `Incident17Scheme`, which fixes the System name, trace identifiers and time interpretation. History account H17 has source episteme S0 as its EntityOfConcern; the notes it describes have the checkout System as theirs.

Here an incident note continues S0 exactly when it uses S0, keeps that System and scheme, retains the observation window and observations and marks any change of diagnosis or next question. Apply this local continuity rule to distinct contents under C.2.1. For C.2.4 and C.2.5 ask two questions. How explicit is the proposed response to the incident (AE)? How far has the choice of diagnosis closed (CD)? The team can reconsider a diagnosis in routine review. None spells out the conditions needed to carry out the response.

| Entry and source use | Content and position needed here | History result and receiving action |
|---|---|---|
| S0, the initial incident note, grounded in trace T17 | Three timeouts occurred during 09:00–09:02 after restart. The 09:04 request succeeded. From a wider field the team shortlists cold-cache and database-pool startup. The note suggests investigating startup but leaves the next inquiry unclear. | This gives `ValueSet(AE)={AE2}` and `ValueSet(CD)={CD2}`. Preserve the window, later success and both rivals. The note establishes no permanent capacity shortage. |
| S1, a briefing composed from S0 | “Checkout is permanently undersized; add replicas.” The note specifies the intervention (AE3) and settles for now on one diagnosis (CD3). It omits both the restart window and the later success, and drops the rival explanations. | S1 has changed claim content and fails the stated edition-continuity rule. Record that failed continuation claim rather than linking it as the next valid edition. Its polish and closure establish no stronger warrant. |
| S2, a corrected note composed directly from S0 after S1's loss is found | Retains both observations and rivals. It asks “What could explain the three timeouts after this restart? Which observation would distinguish the two proposed explanations?” It withdraws the permanent-shortage conclusion. Its explicit diagnostic structure gives `ValueSet(AE)={AE3}`; restored rivals give `ValueSet(CD)={CD2}`. | C.2.1 continuation from S0 to S2 obtains: distinct content, actual source use, same System/scheme, retained observations and an explicitly changed question satisfy the stated rule. Do not infer continuation from S1. |

Recovering S0 exposes the lost scope and discarded rivals. This warrants reopening the diagnosis under A.16. Here a note at AE2 or above that preserves both rivals and the observation window suffices to start framing the diagnostic question under B.5.2.0. S2 qualifies. To see how a reader could proceed, trace where each account predicts a delay. For each affected request look for a cache miss and time spent waiting for a database connection. If a miss leads to a query, both can occur. Did the wait for a connection even begin before that request timed out? If the records cannot tell, plan to capture the timings on a comparable restart. Keep the diagnosis of the original incident open where those observations cannot settle it. Check B.5.2.0 separately before claiming a `U.AbductivePrompt`. Plan and perform any further measurement the inquiry needs under its own rule. Admit distinct Work when claimed. No authority to add replicas follows.

**Who omitted the alternatives?** S0 and S1 locate the loss between notes. Suppose an editor prepared S1 from a draft based on S0. Both rivals could already be missing from the draft. Compare the draft as delivered with the editor's changes. S0 already gives the shortlist. S2 supplies a question as well. To learn who first saw a need to investigate, look at the work before that selection. S0 alone lets the next shift reopen both explanations even if the editor's part remains unknown. If one local note already answers the receiving question, stop there (§4.3). No successor publication, fork, responsibility transfer or history of H17 is needed.

