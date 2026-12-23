---
chunk_kind: "child"
pattern_id: "B.5.RC"
pattern_title: "Recover a Construction from Its Description"
section_id: "B.5.RC:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.RC/B.5.RC__012_sota-echoing.md"
commit_sha: "760d0c01aff92ffc95d8926d197f55f120b5b4d2"
heading_path:
  - "B.5.RC — Recover a Construction from Its Description"
  - "B.5.RC:11 — SoTA-Echoing"
line_start: 51093
line_end: 51104
dependencies:
  - "A.6.3.RT"
  - "B.5"
  - "B.5.RA"
  - "C.29.1"
  - "C.29.2"
  - "C.39"
keywords:
---

### B.5.RC:11 - SoTA-Echoing

**Constructive and propositional accounts.** Rodin's [One Mathematic(s) or Many? Foundations of Mathematics in Today's Mathematical Practice](https://arxiv.org/html/2301.08131v1), especially its discussion of Euclid's operations and problems, treats object-forming procedures and reasoning about their properties as connected contributions to mathematical practice. This pattern adopts that connection in :4.2–:4.5. It leaves the choice of mathematical foundations to the account being used. A propositional existence result remains sufficient when that is the required result; obtaining an instance calls for the corresponding construction.

**Problem reduction.** Rodin's [Kolmogorov's Calculus of Problems and Its Legacy](https://philomatica.org/wp-content/uploads/2023/07/kolmoeng.pdf), in the 2023 author manuscript's discussion of reductions among problems, supplies an earlier account of solving one problem through solutions to others. The present method uses that idea for prerequisite recovery, including joint and alternative contributions. It does not require the reader to adopt intuitionistic logic for every subject.

**One call, several possible replies.** In [*Weihrauch Complexity in Computable Analysis*, Definition 3.1 and Figure 1](https://arxiv.org/pdf/1707.03202#page=8), Vasco Brattka, Guido Gherardi and Arno Pauly distinguish two ways to solve a computational problem with one use of another. The computation that turns the reply into a solution may have access to the original input. In the strong version it receives only the reply. The construction must work with any function that maps each valid input representation to a representation of a permitted answer (a *realizer*). In [*Guarded commands, non-determinacy and formal derivation of programs*, §3](https://www.cs.utexas.edu/~EWD/transcriptions/EWD04xx/EWD472.html), Edsger W. Dijkstra derives requirements for proper termination with the desired result under any enabled choice. Section 4.4.1 draws on both arguments. Its questions about delivery, authority to alter a request and the information available to the recipient concern the actual arrangement of work. The triangle example fixes what the service receives. Its counterexample concerns that arrangement, leaving other encodings of a request open.

**Recovering a construction.** For a compressed account, work back from what the recipient must construct to the prerequisites that must hold together. Work forward through the permitted results of the operations (§§4.3–4.4). A supplier may settle a prerequisite yet leave the recipient unable to continue with some replies. Use the later operation to decide how to narrow the request or transform the reply (§4.4.1). If the source already supplies an executable construction the reader understands, use it directly.

Reconsider this method when another supplies the missing operation more reliably at comparable effort for the same unfamiliar construction and reader preparation.

