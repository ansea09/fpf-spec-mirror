---
chunk_kind: "child"
pattern_id: "C.32.ADA"
pattern_title: "Architecture Decision Adequacy Scales"
section_id: "C.32.ADA:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.32.ADA/C.32.ADA__006_archetypal-grounding.md"
commit_sha: "5da65e6986f79fc64e5fa4a797f26996c0a24ac1"
heading_path:
  - "C.32.ADA — Architecture Decision Adequacy Scales"
  - "C.32.ADA:5 — Archetypal Grounding"
line_start: 86711
line_end: 86722
dependencies:
  - "A.1.1"
  - "A.10"
  - "A.15"
  - "A.15.1"
  - "A.19"
  - "A.2.1"
  - "A.2.6"
  - "A.21"
  - "B.3"
  - "C.16"
  - "C.2.1"
  - "C.25"
  - "C.29"
  - "C.30.AD"
  - "C.30.ASV"
  - "C.32"
  - "C.32.ACE"
  - "C.32.ACS"
  - "C.32.ADR"
  - "C.32.CONWAY"
  - "C.32.FAIL"
  - "C.32.MLAO"
  - "C.32.P2S"
  - "C.32.PAD"
  - "E.13"
  - "E.17"
  - "E.21"
  - "E.22"
  - "E.24.PUB"
keywords:
  - "ArchitectureDecisionAdequacyEvaluation@Project"
  - "E.21 labels"
  - "architecture decision adequacy"
  - "complete coordinate set"
  - "declared use"
  - "method docking"
  - "no average"
  - "publication projection"
  - "repair target"
---

### C.32.ADA:5 - Archetypal Grounding

**How much work does the instruction enable?** If all developers can recover is “teams should use events”, the `MethodAndWorkDockingAdequacy` rating may reach only `1 namedOnly`. Identifying the messages and their consumers lets developers start designing the receiving interface. If they still cannot tell which versions can run together during deployment, this step can justify `2 partiallyExpressedForDeclaredUse` for implementation.

Now suppose the decision identifies the boundary, the range of messages each party agrees to handle and who can authorize an exception. If developers can use those limits to choose compatible implementations, leaving the method to them is a supported choice. If the decision prescribes a procedure, check that the team can recover it and its basis. For either arrangement, distinguish instructions for a future shift from readiness to start now. A future assignment may still be open. Starting now depends on who can and may do the work. For a report of actual Work or its performance under a particular assignment, establish those occurrences under A.13/A.15.1 and F.6 as applicable. Any claim of responsibility has its own domain predicate.

**ADR-publication readiness.** The manufacturing trade-study memo omits status and supersession, so its readers cannot establish which instruction is in force from this copy. They can still use the options and rationale to identify which design to check. That warrants `2 partiallyExpressedForDeclaredUse`, short of support for acting on the memo. Open the decision or another authoritative record if the task also asks how adequately the underlying decision sets out its reopen conditions. A complete decision with an incomplete memo and a decision that itself lacks those conditions require different repairs. Until the relevant decision content is available, leave its coordinate unresolved. When it is available, assess that content and repair the memo through C.32.ADR.

**Architecture review.** A method-family architecture decision requires a trade-off between review effort and error detection. The evaluators can inspect the full decision. It names the options and gives Method instructions but omits the characteristics and the required comparison. ADA gives `ArchitectureCharacteristicTradeoffAdequacy = 0 absent`. Recover the criteria (C.32.ACS or C.25), obtain comparable readings (C.32.ACE), compare the options under the applicable rule (A.19.CPM) and identify which loss the decision accepts (C.32.PAD).

**Governance enforcement.** Suppose a project proposes to constrain a team’s method because of how the team’s organization affects the product. Which relation between the team’s structure and the product’s structure would justify that constraint? Assess what the decision establishes about that relation under `TransformerTransformedCorrespondenceAdequacy`. Show why the organizational arrangement constrains the product and why this calls for the proposed restriction. An existing analysis can supply that explanation. If the relation itself is missing, recover its grounds under C.32.CONWAY. Authority to impose the constraint also depends on the applicable governance rule.

