---
chunk_kind: "child"
pattern_id: "C.40.OP"
pattern_title: "Maintain Opportunities and Stepping Stones"
section_id: "C.40.OP:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/C.40.OP/C.40.OP__012_sota-echoing.md"
commit_sha: "4d7650afcd350a22dce87d42393b9429ebf96001"
heading_path:
  - "C.40.OP — Maintain Opportunities and Stepping Stones"
  - "C.40.OP:11 — SoTA-Echoing"
line_start: 97539
line_end: 97554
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

**Serious alternative and trade-off.** Retaining only the current front is useful when immediate comparison is the whole question. It loses a presently weaker candidate whose supported enabling relation matters to a later use. Keeping an unrestricted backlog avoids that loss but hides retention costs and defeated premises. At the modest effort of the index case, adding a retention reason and a stage-specific increment exposes both the possible later use and the extra maintenance burden. The cost is reconsidering conditions that a static list ignores; comparative efficiency has not been measured.

**Choosing in advance what to make available later.** [Jannis Kurtz, *Bounding the optimal number of policies for robust K-Adaptability* (2026), §5, especially the construction following (9)](https://link.springer.com/article/10.1007/s10107-026-02329-1) shows how to cover a finite set of scenarios with policies prepared in advance. In problem (9), with no first-stage variable, a feasible policy can cover a scenario by costing no more in that scenario than the optimal worst-case value. Section 4.4.1 adapts that construction by asking what each case requires and what the chooser can distinguish. Requiring the cheapest way in each case can demand a different selection (§5.4). The test using shared services follows from the stated rule for losing a service.

**Retaining tests for a changing set of alternatives.** [Schrijver, *Combinatorial Optimization*, §77.6, Theorem 77.1](https://www.lamsade.dauphine.fr/~cornaz/Enseignement/M2_MODO/DATA/C8.PDF#page=5) recovers the inclusion-minimal edges of a hypergraph from its minimal covers. Section 4.4.1 uses the complement construction from that argument to exhibit a shortlist that passes a reduced test and fails the original one. The construction applies to the ways and cases actually covered. Keeping the result of every old comparison can still leave the next developer without the case needed to test a new way.

**Organization-specific source return.** [Proactive portfolio management in mission-oriented innovation policy, OECD, 2025](https://www.oecd.org/content/dam/oecd/en/publications/reports/2025/03/proactive-portfolio-management-in-mission-oriented-innovation-policy_6bc6df0e/1ee956a5-en.pdf), sections 2–4, supplies current guidance on complementary activities, development-stage dependencies, resource distribution, adaptation, and termination. This pattern **adapts** those interdependence and reconsideration concerns in `:4.1`, `:4.3`, and `:4.6`. The source's mission-management scope includes selection and funding; opportunity retention here supplies inputs to those separately authorized moves. It establishes neither a universal three-horizon rule nor a person- or AI-development mechanism.

**Limits and reopen.** The constructed cases show what must be distinguished; they do not demonstrate future option value or intervention effectiveness. This is not a complete comparison of investment-portfolio or real-options methods. Return such a specialist comparison when the receiving use requires valuation or allocation. Reopen the affected retention rule when a serious alternative preserves the needed possibilities at lower burden, the enabling evidence fails, or the governing use, source, horizon, or resource condition changes.

