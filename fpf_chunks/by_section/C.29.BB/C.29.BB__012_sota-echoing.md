---
chunk_kind: "child"
pattern_id: "C.29.BB"
pattern_title: "Construct a Balance across a Boundary"
section_id: "C.29.BB:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/C.29.BB/C.29.BB__012_sota-echoing.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "C.29.BB — Construct a Balance across a Boundary"
  - "C.29.BB:11 — SoTA-Echoing"
line_start: 81722
line_end: 81735
dependencies:
  - "A.3.3.TR"
  - "C.11.DUA"
  - "C.29.1"
  - "C.29.2"
  - "E.18.2"
keywords:
---

### C.29.BB:11 - SoTA-Echoing

[OpenStax, University Physics Volume 1, §14.5](https://openstax.org/books/university-physics-volume-1/pages/14-5-fluid-dynamics) derives fluid continuity from mass flow and uses constant density to pass to volume flow. In §5.1 one constant density makes volume proportional to mass throughout. Retain any change in storage when comparing the two flows (§§4.1–4.3).

[Sonin, On Choosing and Using Control Volumes (2001), Methods 1–6](https://ocw.mit.edu/courses/2-25-advanced-fluid-mechanics-fall-2013/1657c64b3737c8d35e5905ea21702c6b_MIT2_25F13_On_Choo_and_Usi.pdf) compares fixed and moving boundaries for the same piston-driven flow. The constructions obtain the same exit speed while changing accumulation and crossing terms. A boundary through the piston makes one formulation require a density-discontinuity treatment. We **adopt** the relative normal speed for advection in §4.3. For the mass of one species, [MIT, Transport Processes in the Environment, §2, equation 4](https://ocw.mit.edu/courses/1-061-transport-processes-in-the-environment-fall-2008/5536a0bf7f3bd0b21fde2169b93a4b5a_lec_02.pdf#page=4) separates advection and diffusion. On moving the control surface, adjust the velocity in the first term. The second still measures transport relative to the fluid. When the available data are transfers over an interval, the finite sum also works for counts and computational updates.

[Ketcheson, LeVeque and del Razo, Riemann Problems and Jupyter Solutions, “Finite volume methods”](https://www.clawpack.org/riemann_book/html/Approximate_solvers.html#Finite-volume-methods) obtains aggregate conservation by weighting cell averages and canceling neighboring fluxes. We **adopt** that shared transfer in §4.6. In §5.3 both updates can agree on the wrong amount. The book's approximate-solver construction supplies transport and approximation methods beyond this balance test.

**Which boundary saves work?** If the two crossings are available, the smaller balance can settle the question without observing the intervening store. If only the outside exchanges and the store are known, expand the boundary and recover the smaller total by subtraction (§§4.4, 5.1). Either route can save a measurement. An end balance alone can miss a peak that changes the required capacity (§§4.3, 5.2).

**Change the boundary, keep the exchange.** Cancel matching internal transfers in an additive balance. For material in transit include its store or keep the two crossings distinct (§4.2). To recover the smaller total subtract the added stores at the same instant. In a numerical update use the same transfer on both sides (§§4.3–4.6). The balance leaves the rates of transport, reaction or processing to their subject Methods.

Reconsider the quantity, boundary or balance form when membership changes, needed storage information is unavailable, boundary motion changes the crossing law, or a cheaper adequate construction becomes available.

