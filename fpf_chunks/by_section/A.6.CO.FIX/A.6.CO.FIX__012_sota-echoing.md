---
chunk_kind: "child"
pattern_id: "A.6.CO.FIX"
pattern_title: "Make Local Corrections Work Together"
section_id: "A.6.CO.FIX:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.CO.FIX/A.6.CO.FIX__012_sota-echoing.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "A.6.CO.FIX — Make Local Corrections Work Together"
  - "A.6.CO.FIX:11 — SoTA-Echoing"
line_start: 19073
line_end: 19078
dependencies:
  - "A.3.3.TR"
  - "A.6.CO"
  - "C.31"
  - "C.39"
  - "C.43"
keywords:
  - "convergence"
  - "fairness"
  - "idempotence"
  - "potential games"
  - "self-stabilisation"
---

### A.6.CO.FIX:11 - SoTA-Echoing

[Burgess, §VI.H, (60)–(61)](https://arxiv.org/html/2604.10505v1) treats restoration to a desired state. His [Theorems 2 and 4](https://markburgess.org/papers/immune.pdf#page=10) distinguish failure of composition and convergence of self-ordering operations. [Couch and Sun, pp. 3–7](https://www.cs.tufts.edu/~couch/publications/dsom-03.pdf#page=3) study the algebra of repair actions. The proof by exchanging acts in §4.2 gives a sufficient condition for a single round. Determine what the policy actually does: [CFEngine’s action policy](https://docs.cfengine.com/docs/lts/reference/promise-types/) can call for a warning alone.

[Monderer and Shapley, Lemmas 2.3 and 2.5](https://people.csail.mit.edu/jrennie/trg/papers/monderer-potential-96.pdf#page=5) connect termination of every path of strict unilateral improvement in a finite game to a generalised ordinal potential. [Apt and Simon](https://arxiv.org/pdf/1206.0130) examine games with *some* such path to equilibrium from each start. The distinction matters when agents choose for themselves. [Dijkstra’s self-stabilisation](https://www.cs.utexas.edu/~EWD/transcriptions/EWD04xx/EWD426.html) allows continuing work in legitimate states. Section 4.3 derives the test for the stated turn rules, which need not be those of these systems.

