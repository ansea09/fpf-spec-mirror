---
chunk_kind: "child"
pattern_id: "A.10.1"
pattern_title: "Revalidate Affected Uses When a Relied-on Source Changes"
section_id: "A.10.1:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/A.10.1/A.10.1__012_sota-echoing.md"
commit_sha: "b3afa1ddf451abe2dcc66e17bc6af88a787ced43"
heading_path:
  - "A.10.1 — Revalidate Affected Uses When a Relied-on Source Changes"
  - "A.10.1:11 — SoTA-Echoing"
line_start: 31253
line_end: 31262
dependencies:
  - "A.10"
  - "A.10.1"
  - "A.11"
  - "B.3"
  - "C.2.1"
  - "E.15"
  - "G.11"
  - "G.6"
keywords:
---

### A.10.1:11 - SoTA-Echoing

| Problem-solving claim | Practice and source | A.10.1 alignment and working implication | Adoption |
| --- | --- | --- | --- |
| What allows a practitioner to stop tracing a change? | [Bazel](https://bazel.build/concepts/dependencies) distinguishes actual and declared dependencies. [Skyframe](https://bazel.build/reference/skyframe) can prune further work when rebuilding restores the old value. [Li, Chen, Huang and Ding](https://doi.org/10.1002/smr.2626) test reuse for a particular temporal property of a concurrent program. | In §§4.3–4.6 ask what the next use requires. A program can consume just the value. A decision can also depend on the source, its validity or a specific test. | **Adapt.** Reuse the answer where justified. Carry forward its current grounds so a later change can still be traced. |
| What if the search starts from incomplete links? | [Wu and colleagues](https://doi.org/10.1016/j.aei.2025.103490) connect changes across versions of heterogeneous engineering models. [Lee and colleagues, §§2–3](https://arxiv.org/pdf/1701.05699#page=3) explain missing answers to database queries by examining failed derivations over specified domains. | In §§4.3–4.4 follow traces and recover inputs to the first affected selection. A trace can save inspection work. Replaying a rule on the old inputs leaves open whether different candidates would have come forward. | **Adapt.** Find uses and exclusions. Leave engineering judgement to the engineers ([SYSE.19](https://fpf.tools/SYSE.19)). |
| What can a short notice establish? | [Green, Karvounarakis and Tannen, Definition 3.2](https://www.cs.ucdavis.edu/~green/papers/pods07.pdf#page=3) distinguish contributions joined in a derivation from alternative contributions in positive relational algebra. [Cochrane §4.6.2](https://www.cochrane.org/authors/handbooks-and-manuals/handbook/current/chapter-04) distinguishes studies from reports of them. | Trace shared premises even where either argument would suffice. In §4.4 different losses can yield the same notice. A conclusion by cases may suffice for one use and fail to identify the evidence another needs. | **Adapt** the distinctions between joint and alternative contributions and between studies and reports. We derive the test in §4.4 from what the recipient must establish. For a guarantee, the chosen action must work throughout the cases the recipient cannot distinguish. |

If a small, known set of uses can be checked more cheaply in full, check it. A broad correction or a prescribed test can also justify a full rerun. Repeating the known work alone cannot discover a missing use. Compare the cost of following dependencies with the cost of a fresh check over the same scope. Reconsider the search when you find a use it missed or a less costly way to attain the same coverage. Reconsider the stopping point when an unchanged answer conceals a change in the grounds, permission or follow-up needed by a recipient.

