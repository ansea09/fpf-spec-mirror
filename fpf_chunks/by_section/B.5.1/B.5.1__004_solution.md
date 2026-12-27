---
chunk_kind: "child"
pattern_id: "B.5.1"
pattern_title: "Coordinate Development States: Explore → Shape → Evidence → Operate"
section_id: "B.5.1:3"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.1/B.5.1__004_solution.md"
commit_sha: "b3afa1ddf451abe2dcc66e17bc6af88a787ced43"
heading_path:
  - "B.5.1 — Coordinate Development States: Explore → Shape → Evidence → Operate"
  - "B.5.1:3 — Solution"
line_start: 55330
line_end: 55358
dependencies:
  - "B.3.3"
  - "B.4"
  - "B.5"
  - "B.5.2"
keywords:
---

### B.5.1:3 - **Solution**

Use the four development states to name the current focus for the episteme or system under development. For an intended transition, identify the design, evidence and operational conditions that need to hold. The Canonical Reasoning Cycle (B.5) can supply the reasoning contributions; the state names do not prescribe an assurance ladder.

Start with the project decision. For a report on actual use, obtain evidence of operation during the period. A current state record can suffice when its meaning establishes that use. For a proposed transition, identify the configuration and the conditions it must sustain. Reuse a qualification that covers this arrangement.

Where the available results concern the parts, follow each part to the others it relies on. Which demands can coincide? Compare what they require together with what the shared means can supply under those same conditions ([C.43 §4.1.1](https://fpf.tools/C.43:4.1.1)). A single permitted combination beyond the limit defeats a guarantee for the range. Adding separate peaks can overstate the need if they cannot coincide. Return a predicted shortfall while the configuration or commitments can still change.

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
> Work back from the intended start of operation. When must the evidence be available for the last decision it could change? Which design choices would make it impossible to obtain that evidence in time? Report those consequences during planning. A supported answer can settle another decision even while the project is still exploring designs.

**Worked case.** A service team completes B.5.2's latency-spike inquiry with a qualified backup-interaction conjecture and live rivals. The possible causal probe is unavailable, so the explanatory result remains limited. An existing operational qualification supports a permitted diversion to a spare instance for this traffic and interval. The team can use that basis for the diversion without declaring the explanation validated or advancing a new design through Evidence.

If the team instead proposes a new deployment whose required load test is missing, that deployment remains blocked; the useful conjecture does not supply the missing qualification.

Two live services may each qualify to divert to the same spare. If traffic rates add, a qualification for every permitted mix up to the sum of their peaks covers their joint load. If the sum exceeds capacity, find whether a permitted simultaneous mix actually exceeds the capacity for that mix. A particular diversion can remain feasible even when the general guarantee fails.

