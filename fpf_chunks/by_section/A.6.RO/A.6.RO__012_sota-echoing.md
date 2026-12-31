---
chunk_kind: "child"
pattern_id: "A.6.RO"
pattern_title: "Choose Which Reporting Options to Offer Together"
section_id: "A.6.RO:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.RO/A.6.RO__012_sota-echoing.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "A.6.RO — Choose Which Reporting Options to Offer Together"
  - "A.6.RO:11 — SoTA-Echoing"
line_start: 19418
line_end: 19425
dependencies:
  - "A.4"
  - "A.6"
  - "A.6.C"
  - "C.32.LCA"
keywords:
---

### A.6.RO:11 - SoTA-Echoing

**What must the remaining supplier provide?** [Íncer Romeo and colleagues, *Quotient for Assume-Guarantee Contracts*, §3.1, Theorem 3.5](https://eskang.github.io/assets/papers/memocode18.pdf) derive a contract for a missing component from the required whole and the component already supplied. [Incer and colleagues, *Pacti*, Algorithm 2 and Theorem 4.2](https://deepblue.lib.umich.edu/bitstream/handle/2027.42/198157/3704736.pdf?isAllowed=y&sequence=1#page=10) compute a refinement of a quotient for input/output contracts. [A.6.C §4.3.1](https://fpf.tools/A.6.C:4.3.1) gives the test on the joint behaviour and the direction in which to refine it. Section 4.4 adapts the question to one supplier's reporting choices. What matters here is whether the recipient can still give an answer across performances. Two individually adequate offers can conflict. Instead of accepting their union we check what the recipient can tell when the choice is hidden. There may be several lists that admit no further addition and no single adequate list containing them all. Reconsider those conflicts when a choice becomes visible or the required answer changes.

**Where could we observe the difference?** [Rosich, *Sensor Placement for Fault Detection and Isolation based on Structural Models*, §§4.3–4.4, equations 15–16 and Algorithms 2–3](https://orbilu.uni.lu/bitstream/10993/4479/1/0161.pdf#page=4) computes minimal sets of sensors covering the required fault pairs in a structural model. The step from individual sensors to their combined coverage relies on [Theorem 5](https://orbilu.uni.lu/bitstream/10993/4479/1/0161.pdf#page=3), which assumes the model has no underdetermined part. Where detection is required too, the sensors already chosen for it enter the model for isolation. Section 4.3 adapts the cover to sources with independent choices of report. We count only distinctions surviving **every** offered replacement. The proof needs predictable delivery and identification of each contribution and its version in time. Where the selection changes even which faults are possible, redo §4.2 with those faults. Neither calculation establishes what a sensor actually delivered.

**When do we need more than pairs?** [Basu, Seo and Varshney, *Hypergraph-based Source Codes for Function Computation Under Maximal Distortion*, Definitions 3–4](https://arxiv.org/pdf/2204.02586#page=4) group inputs by whether, for each possible value of the receiver's side information, the required outputs on compatible inputs fit in a ball of the allowed radius. We adapt that test in §§4.2 and 4.6 to any permitted responses. Checking pairs alone can admit a group with no common response. For one reliable notice we derive the smallest number of distinct signals by covering the sender's possible observations. For the authors' rate for coding blocks with side information see [§III.B, Theorem 3](https://arxiv.org/pdf/2204.02586#page=6). Their Theorem 1 concerns the case without that information. Neither rate gives the number of notices for a single decision. Section 4.5 instead works back from a failing group to the withdrawals that would remove it. Reopen that choice if interventions change the work that remains or the recipient's evidence.

