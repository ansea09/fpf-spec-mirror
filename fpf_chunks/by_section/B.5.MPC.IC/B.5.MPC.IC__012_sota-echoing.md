---
chunk_kind: "child"
pattern_id: "B.5.MPC.IC"
pattern_title: "Choose Indications and Commands for a Required Physical Effect"
section_id: "B.5.MPC.IC:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.MPC.IC/B.5.MPC.IC__012_sota-echoing.md"
commit_sha: "b3afa1ddf451abe2dcc66e17bc6af88a787ced43"
heading_path:
  - "B.5.MPC.IC — Choose Indications and Commands for a Required Physical Effect"
  - "B.5.MPC.IC:11 — SoTA-Echoing"
line_start: 53008
line_end: 53015
dependencies:
  - "B.5.MPC"
  - "B.5.MPC.R"
  - "C.16.IR"
  - "C.16.MR"
  - "C.29.3"
  - "C.43.CT"
keywords:
---

### B.5.MPC.IC:11 - SoTA-Echoing

**Must we reconstruct the physical state?** [Sakcak, Weinstein, Timperi and LaValle, *Minimally sufficient structures for information-feedback policies*, Theorem 3](https://arxiv.org/pdf/2502.13852#page=13) relate a sufficient sensor for a reactive policy to the decisions it must distinguish. Sections 4.1–4.2 **adapt** that test to look for a workable command before commissioning state recovery. Retain the richer estimate when other decisions or a required explanation need it. If the same reading calls for different actions at different stages, check what history the controller must keep.

**How small a report can we use?** [Wang and Javed, §3.2, Proposition 2](https://www.mdpi.com/1424-8220/26/23/7745) cover observation histories by feasible final control sequences. Section 4.3 **adopts** that minimum for freely assignable signals, with one remaining command here. In their §5.7, Figure 7b, three distinct messages suffice for recovery in two comparisons at the known calibration phase `1/8` with the same earlier control policy. Both use the latest temperature bin to select the message. When the choice also uses the exact actuator state reconstructed from the applied commands given the initial state and actuator response time, a fourth option increases the attainable margin. With just one optimally chosen threshold bit about that state alongside the bin, it does not. The same bit need not suffice at another phase. To find how many signals a specified margin requires, use the same distinction here. Repeat the cover at the tighter tolerance, keeping open every form of command the operator may choose (§§4.2–3, 5.1). Using one code per observed history may be simpler but can retain irrelevant distinctions. For the two exact command forms, §4.4.1 **adapts** this construction, turning the search into the row and column problem in [Goemans, Theorem 1 and its construction](https://math.mit.edu/~goemans/18433S07/matching-notes.pdf#page=2). That shortcut relies on a single row or column for each command. Reopen it when tolerances widen or the equipment couples the choices.

**What if we owe the operator a choice?** [McFassel and Shell, *Reactivity and statefulness*, Definition 13](https://cse-robotics.engr.tamu.edu/dshell/papers/ijrr2022abs.pdf#page=12) allow an observation to offer a set of actions, each of which can make progress. Section 4.2 **adapts** this idea to a promised choice of command forms. Instead of choosing one feasible action, find a setting for every promised form on the same report. For the exact move in §5.1, leaving the operator both forms takes five signals instead of the two that let the sender choose the form. Recompute the offer if using a mode changes the next observation or the remaining work.

