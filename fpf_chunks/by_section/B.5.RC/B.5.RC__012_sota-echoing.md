---
chunk_kind: "child"
pattern_id: "B.5.RC"
pattern_title: "Recover a Construction from Its Description"
section_id: "B.5.RC:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.RC/B.5.RC__012_sota-echoing.md"
commit_sha: "b3afa1ddf451abe2dcc66e17bc6af88a787ced43"
heading_path:
  - "B.5.RC — Recover a Construction from Its Description"
  - "B.5.RC:11 — SoTA-Echoing"
line_start: 53239
line_end: 53252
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

**Which problem can we solve by solving another?** Adapt the direction of reduction in Rodin's [*Kolmogorov's Calculus of Problems and Its Legacy*, §2.1, pp. 6–7](https://philomatica.org/wp-content/uploads/2023/07/kolmoeng.pdf) (2023 manuscript). Even if the two existence claims imply one another, the recipient may need an operation to obtain one solution from the other. Recover that operation at each dependency (§4.3).

**One call, several possible replies.** In [*Weihrauch Complexity in Computable Analysis*, Definition 3.1 and Figure 1](https://arxiv.org/pdf/1707.03202#page=8), Vasco Brattka, Guido Gherardi and Arno Pauly distinguish two ways to solve a computational problem with one use of another. The first computation prepares the query. The computation that turns the reply into a solution may have access to the original input. In the strong version it receives only the reply. The construction must work with any function that maps each valid input representation to a representation of a permitted answer (a *realizer*). We adapt the two tests in §4.4.1. A failure with one request can suggest a different one (§5.1). The triangle construction assumes exact comparisons where stated. It makes no general computability claim about arbitrary real coordinates.

**What could go wrong on repetition?** In [*Guarded commands, non-determinacy and formal derivation of programs*, §3](https://www.cs.utexas.edu/~EWD/transcriptions/EWD04xx/EWD472.html), Edsger W. Dijkstra derives requirements for proper termination with the desired result under any enabled choice. Adapt the bound on repetitions in §3.3. In §4.4.1 the performer may also choose the step before the service chooses an outcome. A successful trial can conceal an endless series of failures. Examining the possible outcomes takes additional work when a guarantee matters.

**Recovering a construction.** For a compressed account, work back from what the recipient must construct to the prerequisites that must hold together. Work forward through the permitted results of the operations (§§4.3–4.4). A supplier may settle a prerequisite yet leave the recipient unable to continue with some replies. Use the later operation to decide how to narrow the request or transform the reply (§4.4.1). If the source already supplies an executable construction the reader understands, use it directly.

Reconsider this method when another supplies the missing operation more reliably at comparable effort for the same unfamiliar construction and reader preparation.

