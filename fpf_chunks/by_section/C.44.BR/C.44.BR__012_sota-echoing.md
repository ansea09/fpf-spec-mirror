---
chunk_kind: "child"
pattern_id: "C.44.BR"
pattern_title: "Decide What Can Wait Until You Return"
section_id: "C.44.BR:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/C.44.BR/C.44.BR__012_sota-echoing.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.44.BR — Decide What Can Wait Until You Return"
  - "C.44.BR:11 — SoTA-Echoing"
line_start: 112669
line_end: 112678
dependencies:
  - "A.15.10"
  - "A.15.7"
  - "C.26.3.OR"
  - "C.27.RTA"
  - "C.44"
keywords:
---

### C.44.BR:11 - SoTA-Echoing

**Should I wait for a lighter moment?** [Salvucci and Bogunovich](https://doi.org/10.1145/1753326.1753340) found a preference for switching at lower workload when deferral was possible. Adopt that moment as a candidate in §4.5. Reject the inference that choosing for yourself must make return quicker. In [Katidioti, Borst and Taatgen's comparison](https://www.jelmerborst.nl/pubs/Katidioti2014.pdf#page=16) at low workload, resumption took longer after voluntary switches. [Powers and colleagues](https://pubmed.ncbi.nlm.nih.gov/43179233/) also found slower resumption under participant control than with interruptions scheduled at coarse task boundaries. Check the time to resume under the actual form of control. None of these tasks supplies a general delay for another performer.

**Which job could a plan for returning help?** In §4.5 include preparing a return among the ways of switching. Adapt [Leroy and Glomb's finding](https://experts.umn.edu/en/publications/tasks-interrupted-how-anticipating-time-pressure-on-resumption-of/) that planning the return could reduce the cost to the **interrupting** work of anticipating pressure on return. Counting only minutes lost on the original job can miss that effect. In §§4.5–6 compare both performances and include the time to plan. Check again with a different deadline or a performer who can leave the unfinished state intact outside their own memory.

**Which combinations must we try?** Adapt the relation between [minimal conflicts and minimal corrections, Bleukx and colleagues, Proposition 5](https://www.bartbogaerts.eu/articles/2025/002-AAAI-SymmetryMUS/SymmetryForMUSComputation.pdf#page=5). In §4.3 keep the obligations fixed and relax only restrictions on early action. This rules out whole families of deferrals that separate deadline checks would admit. For one request, testing the proposal directly often suffices. The reduction depends on being able to leave a restored option unused.

**Can we decide faster for divisible work?** Adapt the [Moore–Hodgson algorithm and exchange argument, Cheriyan, Ravi and Skutella, §2](https://arxiv.org/pdf/2104.06210#page=2). Their single machine may finish some jobs late. Here all jobs must finish on time. Section 4.4.1 first establishes when the work before and after the break can meet that requirement together. Only then do we use the algorithm to maximise the number left untouched. If a break loses progress or a job cannot be split, return to §§4.2 and 4.5.

