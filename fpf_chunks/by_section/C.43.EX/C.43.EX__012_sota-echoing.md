---
chunk_kind: "child"
pattern_id: "C.43.EX"
pattern_title: "Explain a Control Response"
section_id: "C.43.EX:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/C.43.EX/C.43.EX__012_sota-echoing.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "C.43.EX — Explain a Control Response"
  - "C.43.EX:11 — SoTA-Echoing"
line_start: 111627
line_end: 111636
dependencies:
  - "C.28.CM"
  - "C.28.MR"
  - "C.30.LCA"
  - "C.32.LCA"
  - "C.43"
  - "C.43.CT"
keywords:
---

### C.43.EX:11 - SoTA-Echoing

**What is controlled?** [Marken’s model comparison in pursuit tracking](https://pubmed.ncbi.nlm.nih.gov/24101345/) uses a change in task geometry to separate two accounts of what the participant perceives and controls. Sections 4.1 and 4.4 adopt the change in sensitivity that can separate even two accounts predicting the same direction of correction. The proportional rules in §5.2 illustrate that contrast, not a fit to the participants. [Parker and colleagues’ review](https://pubmed.ncbi.nlm.nih.gov/32092312/) identifies limits in the tracking conditions studied. Recover the candidate quantities and individual references anew for another task. The comparison does not establish how participants learnt them.

**What can return internally?** [Li, Sarma, Sejnowski and Doyle, Fig. 3](https://arxiv.org/pdf/2211.05922) derive a return from actuation in a control model with delayed sensing. Adapt their one-step delayed model in §4.3. We derive two ways of making the same correction. Recompute it if execution fails or the measurement schedule changes. In [Fig. 9 and Eq. (16)](https://arxiv.org/pdf/2211.05922#page=7) the slow path helps select the part of the scene the fast path reports. Section 4.3 uses that dependence to explain a response. The advantage of the combination in Fig. 10 depends on the assumed motion, delays and resolution.

[Roy and Cullen, Discussion](https://www.cns.nyu.edu/csh/csh04/Articles/roy_and_cullen.pdf) report conditions in which a cancellation signal depended on the match between predicted and actual sensory input during head movement in rhesus monkeys. Adapt their comparison of matching and conflicting returns, not a general rule of sensory cancellation. Section 4.4 asks how the command and the resulting motion can diverge before attributing a response to either. A useful model of delay compensation does not by itself identify the mechanism in an organism.

**How much identification is needed?** With the same records, [causal comparison](https://fpf.tools/C.28.CM:4.5) may already settle the issue. Use it directly when the differences in response and their observability are known. Sections 4.2–4.5 recover them when several corrections intervene between reports. For a transfer function in a specified linear dynamic network, use [Shi, Cheng and Van den Hof, §§IV–VII](https://pure.tudelft.nl/ws/portalfiles/portal/142819836/Single_Module_Identifiability_in_Linear_Dynamic_Networks_With_Partial_Excitation_and_Measurement.pdf#page=13) for sufficient tests and the choice of measurement and excitation points (§4.5). For Case 2 we follow [Theorem 3](https://pure.tudelft.nl/ws/portalfiles/portal/142819836/Single_Module_Identifiability_in_Linear_Dynamic_Networks_With_Partial_Excitation_and_Measurement.pdf#page=11), which excludes the module output from the competing neighbours. The sentence about indirect measurement before Theorem 6 instead excludes the input. That reading would block the required observation path. Check the model and excitation assumptions again after any change in connections. That stronger result needs information about the network and signal sources. With only timing bounds and a record of commands, one can still exclude a late path or locate a missing observation.

