---
chunk_kind: "child"
pattern_id: "B.2.5"
pattern_title: "Supervisor-Subholon Feedback Relation"
section_id: "B.2.5:10"
section_title: "SoTA-Echoing — establish the feedback claimed for this interval"
source_path: "FPF-Spec.md"
output_path: "by_section/B.2.5/B.2.5__013_sota-echoing-establish-the-feedback-claimed-for-this-interval.md"
commit_sha: "c908946d226420652e76fedf91c15df0fa47c439"
heading_path:
  - "B.2.5 — Supervisor-Subholon Feedback Relation"
  - "B.2.5:10 — SoTA-Echoing — establish the feedback claimed for this interval"
line_start: 47847
line_end: 47862
dependencies:
  - "A.1"
  - "A.10"
  - "A.12"
  - "A.14"
  - "A.15.1"
  - "A.2.1"
  - "A.20"
  - "A.21"
  - "A.3.3"
  - "A.3.4"
  - "A.6.M"
  - "A.6.RCD"
  - "B.1"
  - "B.2"
  - "B.2.P"
  - "B.3"
  - "C.13"
  - "C.2.1"
  - "C.27"
  - "C.28"
  - "C.29"
  - "C.30.LCA"
  - "E.10"
  - "F.19"
  - "G.6"
keywords:
---

### B.2.5:10 - SoTA-Echoing — establish the feedback claimed for this interval

**Practice question.** When does a control diagram suffice, and what more establishes feedback during a specified interval?

[Åström and Murray's Feedback Systems, Chapter 1 summary](https://fbswiki.org/wiki/index.php/Introduction) supplies the selected control-theoretic line: feedback involves reciprocal influence, and sensing, computation and actuation form the basic control loop. The source treats stability and useful closed-loop behavior as further design questions.

**Adapt** reciprocal influence into the three propositions in §4, retaining each domain's coupling rule. This supports a descriptive assertion, not an import of continuous-time dynamics into organizational or episteme examples.

The [STPA Handbook, MIT-STAMP-001, March 2018, Chapter 2, pp. 22–25 and 45–48](https://psas.scripts.mit.edu/home/get_file.php?name=STPA_Handbook.pdf) supplies the control-structure comparator and failure analysis. It distinguishes a functional structure of possible information flow from physical structure, and examines missing, delayed or incorrectly used feedback.

**Adopt** those distinctions for §4.4 and the interruptions in §5.1. A functional description can settle a design question. At ticks 10–14 the diagram can stay unchanged through an unrelated broadcast, an absent command and a broken link. §4.1 and `CC-B2.5-2–3` add the cost of checking the relevant observation and return against the rule. When the trace runs out, a claim about one tick may remain unresolved even after another tick rules out uninterrupted feedback.

Use a dynamics model or STPA analysis for the further questions that call for one. The exchange alone cannot certify safety.

Reopen when the coupling rule, interval or member set changes, or a receiving use needs to reidentify one feedback occurrence across interruptions. These sources do not supply that new occurrence's identity rule or establish the FPF Holon classification of an organizational example.

