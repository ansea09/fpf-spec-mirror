---
chunk_kind: "child"
pattern_id: "C.40.OP"
pattern_title: "Maintain Opportunities and Stepping Stones"
section_id: "C.40.OP:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/C.40.OP/C.40.OP__012_sota-echoing.md"
commit_sha: "471664ac441f48c38a36064dddaed493e9ed5740"
heading_path:
  - "C.40.OP — Maintain Opportunities and Stepping Stones"
  - "C.40.OP:11 — SoTA-Echoing"
line_start: 106968
line_end: 106983
dependencies:
  - "A.15.9"
  - "C.11.CRC"
  - "C.18"
  - "C.19"
  - "C.38"
  - "C.39"
  - "C.40.DC"
  - "C.40.JF"
  - "C.40.PC"
  - "C.40.RQ"
keywords:
---

### C.40.OP:11 - SoTA-Echoing

**Practice question.** How can opportunity inquiry retain later possibilities and useful intermediate steps without forcing a current winner or disguising an unqualified sequence as a programme?

**Best-known line for this use.** Retain candidates for an explicit later use, while comparing each finite step from its own inherited configuration. This pattern **adapts** C.18's distinction between archive exploration/stepping-stone value and current-front non-domination in `:4.1`–`:4.2` and `:4.5`. It **adopts** C.11.CRC's finite comparison and option-effect discipline in `:4.3`. C.19 supplies live-pool treatment, not a local next-probe choice.

**Serious alternative and trade-off.** Retaining only the current front is useful when immediate comparison is the whole question. It loses a presently weaker candidate whose supported enabling relation matters to a later use. Keeping an unrestricted backlog avoids that loss but hides retention costs and defeated premises. Give the reason for keeping the option and what each stage adds to its maintenance burden. Compare that burden with the value of the choices it protects.

**Which guarantee must the prepared alternatives preserve?** **Adapt** [Jannis Kurtz, *Bounding the optimal number of policies for robust K-Adaptability* (2026), §5, construction following (9)](https://link.springer.com/article/10.1007/s10107-026-02329-1). With finite scenarios, no further first-stage decision and the scenario known when choosing, cover each scenario with a feasible policy costing at most the optimal worst-case value. To retain the cheapest service in each situation we need the individual minima instead. In §4.4.1 a dispatcher may have less information. Cover each group by a plan acceptable throughout it. When we pay for readiness too, compare the cost of keeping the choices with what we pay to use them (§5.4). The calculation for one dispatch and the test for losing a shared service depend on the terms specified there.

**Retaining tests for a changing set of alternatives.** [Schrijver, *Combinatorial Optimization*, §77.6, Theorem 77.1](https://www.lamsade.dauphine.fr/~cornaz/Enseignement/M2_MODO/DATA/C8.PDF#page=5) recovers the inclusion-minimal edges of a hypergraph from its minimal covers. In §4.4.1 **adapt** the complement construction from that argument to exhibit a shortlist that passes a reduced test and fails the original one. The witness must itself be an allowed shortlist. When choice is restricted, work from the actual failures of permitted lists instead. Keeping the result of every old comparison can still leave the next developer without the case needed to test a new way.

**Which activities must be kept in step?** **Adapt** [OECD, *Proactive portfolio management in mission-oriented innovation policy* (2025), §§2–4, especially pp. 16–17](https://www.oecd.org/content/dam/oecd/en/publications/reports/2025/03/proactive-portfolio-management-in-mission-oriented-innovation-policy_6bc6df0e/1ee956a5-en.pdf#page=16). Sharing resources can economise on upkeep. Complementary work can also depend on a result from another stage while a decision is still open. In §§4.1, 4.3 and 4.6 establish which contribution could change the other, how to keep it available and when to retire the claim (§5.1). A list of active projects can conceal that the occasion for using one result has passed. Choosing and funding a mission portfolio remain separate decisions. The report supplies no universal division into horizons or account of how a person or AI system develops.

**Limits and reopen.** This is not a complete comparison of investment-portfolio or real-options methods. Return such a specialist comparison when the receiving use requires valuation or allocation. Reopen the affected retention rule when a serious alternative preserves the needed possibilities at lower burden, the enabling evidence fails, or the governing use, source, horizon, or resource condition changes.

