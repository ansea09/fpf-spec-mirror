---
chunk_kind: "child"
pattern_id: "B.5.1"
pattern_title: "Coordinate Development States: Explore → Shape → Evidence → Operate"
section_id: "B.5.1:3"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.1/B.5.1__004_solution.md"
commit_sha: "5da65e6986f79fc64e5fa4a797f26996c0a24ac1"
heading_path:
  - "B.5.1 — Coordinate Development States: Explore → Shape → Evidence → Operate"
  - "B.5.1:3 — Solution"
line_start: 53071
line_end: 53097
dependencies:
  - "B.3.3"
  - "B.4"
  - "B.5"
  - "B.5.2"
keywords:
---

### B.5.1:3 - **Solution**

Use the four development states to name the current focus for the episteme or system under development. For an intended transition, identify the design, evidence and operational conditions that need to hold. The Canonical Reasoning Cycle (B.5) can supply the reasoning contributions; the state names do not prescribe an assurance ladder.

Start with the project decision. For a report on which components actually serve users, use evidence of their operation during the period. A current development-state record can suffice when its meaning establishes that use. To decide whether the service they form can begin operating, identify the configuration to be used and the conditions it must sustain. If you choose which constituents to examine, follow the ones whose state or interaction could change that decision. A qualification covering the intended arrangement can already settle the performance condition for that transition.

**The Four Development States:**

| State | Core Activity | Manager's View: What It Means | Possible reasoning contributions | What the state leaves to the receiving claim and use |
| :--- | :--- | :--- | :--- | :--- |
| **1. Exploration** | **Generating possibilities.** Frame the problem and compare candidate explanations or designs. | "We are looking for a plausible direction and keeping the serious alternatives visible." | **Candidate construction; abduction for explanatory conjectures** (B.5.2) | A qualified conjecture may be sufficient for the present question. |
| **2. Shaping** | **Defining a coherent form.** Develop the selected direction and derive its relevant consequences. | "We are making the design and its implications clear enough for the next intended use." | **Construction and deduction** | Logical support concerns the consequence under its premises. A coherent design alone does not establish actual performance. |
| **3. Evidence** | **Evaluating the relevant claims.** Use applicable empirical or formal results and obtain missing evidence when it is required and feasible. | "We are deciding whether the needed claims are supported in the intended conditions." | **Empirical evaluation and formal reasoning** | Existing support can be sufficient. |
| **4. Operation** | **Using in a live environment.** Check the conditions and authority to start or continue, including required protection. Monitor actual use. | "This configuration is in use. Which operating conditions hold?" | **Reasoning about operating observations and needed changes** | Report actual use and any breach separately. Establish permission and readiness under the applicable conditions. |

B.3.3 governs any assurance conclusion about the claim and receiving use. Retain a domain profile, proof obligation or validation requirement where that use requires it. Existing results count only when they cover the conditions; a missing required result can block the intended transition. A proposal to improve an excessive requirement does not waive a binding condition.

> **For Managers: Aligning States with Your Project Plan**
>
> Exploration can describe discovery, Shaping design, Evidence evaluation, and Operation live use and maintenance. Name the subject and the intended transition so that the team can tell what remains to be done. Completing a useful answer during Exploration does not mean that the developed system has entered Operation, nor that the answer must wait for every later project state.

**Worked case.** A service team completes B.5.2's latency-spike inquiry with a qualified backup-interaction conjecture and live rivals. The possible causal probe is unavailable, so the explanatory result remains limited. An existing operational qualification supports a permitted diversion to a spare instance for this traffic and interval. The team can use that basis for the diversion without declaring the explanation validated or advancing a new design through Evidence.

If the team instead proposes a new deployment whose required load test is missing, that deployment remains blocked; the useful conjecture does not supply the missing qualification.

Suppose two live services each qualify to divert to the same spare. Can both divert together? If their traffic rates add and the spare is qualified for both traffic types together at every permitted mix up to the sum of their peak rates, its capacity covers the diversion. If the sum of the peaks exceeds the spare’s capacity, determine whether any permitted simultaneous mix exceeds its capacity for that mix. One such mix defeats a guarantee covering every permitted mix. Diversion during a particular interval may still work. For a report confined to use today, evidence of that use can settle the question.

