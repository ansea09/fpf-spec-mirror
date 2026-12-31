---
chunk_kind: "child"
pattern_id: "D.3"
pattern_title: "Describe the Claims and Grounds of an Ethical Conflict"
section_id: "D.3:5"
section_title: "Archetypal Grounding (Worked Slices)"
source_path: "FPF-Spec.md"
output_path: "by_section/D.3/D.3__008_archetypal-grounding-worked-slices.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "D.3 — Describe the Claims and Grounds of an Ethical Conflict"
  - "D.3:5 — Archetypal Grounding (Worked Slices)"
line_start: 115217
line_end: 115247
dependencies:
  - "A.1"
  - "A.10"
  - "A.14"
  - "A.6.RCD"
  - "B.1"
  - "B.3"
  - "C.13"
  - "C.16"
  - "C.2.1"
  - "C.28"
  - "C.29"
  - "C.30.ILC"
  - "D.1"
  - "D.2"
  - "D.4"
  - "D.5"
  - "D.6"
  - "E.10.ROLE"
  - "E.17"
  - "E.24.PUB"
keywords:
  - "affected parties"
  - "competing claims"
  - "ethical conflict"
---

### D.3:5 - Archetypal Grounding (Worked Slices)

**First engineering description.** A consultant is asked to improve a surveillance project's effectiveness. Suppose the client has undertaken to reach people who request help.

```text
Case: whether to accept the named consulting plan
Scope: the proposed consulting work and the intended deployment it would enable
Side A: locating more of those who requested help could enable the client to serve them.
        value premise (client delivery edition 3): each requester has a claim to the help the client undertook to deliver.
        consequence and horizon: greater reach during operation under the proposed design.
Side B: the same capability risks disclosing the whereabouts of people who need protection
        value premise (project ethics edition 2): people at risk have a claim against revealing their location to those who could harm them.
        consequence and horizon: risk to rights and safety over the service life.
Tension: the capability that helps the client reach more requesters could also reveal protected locations. Trace who would receive each location or could infer it from the request or records. Try limiting disclosure to the responder on the call. Compare the people still reachable with those the client undertook to reach. Check who could still learn a location. If that disclosure itself poses the risk, could the responder reach the requester another way?
Use D.4 to compare declining the work with limiting whom the service locates or who learns each location. Use C.28 first if the harm claim needs causal support.
```

This description lets the parties begin mediation under D.4. If another reader must cite or revise the note, identify the `EthicalConflictDescription` and the decision it concerns, whether to undertake the proposed work in this setting. Cite the proposal for the terms it supplies. The proposal itself becomes the EntityOfConcern when the question is what work it offers or what its terms would require if accepted. For a claim about an existing obligation, establish which terms took effect.

If the account relies on a particular consulting Work, use A.13 and A.15.1 to establish that occurrence and its performer at the claimed scale. Evidence of a change affecting residents can already support the conflict description when its individual author is unknown. Add F.6 only if the note must also identify the assignment under which that Work was performed. Add agency or relation detail only when that claim changes the account, using its pattern and preserving its affirmative, negative, conditional or unresolved result.

If the consulting agreement explicitly excludes deployment decisions, it grants no authority for those decisions. If the agreement's scope is unavailable, leave that authority claim unresolved and identify the missing agreement. D.4 can use either result: a justified denial concerns this agreement, while an unavailable premise leaves a question to settle.

**Joint incompatibility.** Three neighborhoods each have a claim to a separate hour-long visit from the same mobile clinic at their own site, under a stated equal-access rule. One crew has 150 minutes, including travel and setup. Each two-site itinerary needs at most 30 minutes for travel and setup, so the crew can serve any pair. The three visits alone require 180 minutes. No itinerary can provide them all within the window. Choosing which visit to defer needs an ethical and decision basis. If a common session is proposed, establish whether it would count under the rule and whether residents from the affected sites could use it.

**Conditional collection record.** A fleet-wide maintenance change lowers cost but may raise failure risk for a small subfleet operating in harsh conditions. The description has a fleet-cost side and a harsh-service safety side, each with its affected entity, scope, value premise and any frame edition used, consequence, and horizon. Identify which vehicles belong to the fleet and which operate under those conditions during the period in question. For a proposed deployment, state what use you assume. Identify the reliability evidence and its grounds for this safety claim; use A.10 if the source-to-use relation is implicit or needs a replayable account. Return the causal question to C.28 if the risk claim depends on the proposed change.



**Episteme record.** A published architecture description normalizes an interface assumption that excludes an alternative implementation. The EntityOfConcern of the D.3 description is the exact supplier-selection situation, not the architecture-description file. Suppose the buyer must conserve a limited integration budget and give qualified suppliers a fair opportunity in this tender. A single interface could save integration work but exclude suppliers whose alternatives meet the stated need. To examine the claimed saving, separate the operations that must work together from the details of the single implementation. Compare integration work with and without the restriction, holding the intended operations and the other tender terms fixed. Include adaptation and tests for the buyer and suppliers. Check which suppliers could qualify and whose costs count against the budget. Check separately whether any feasible alternative would save as much as the restricted design. Even a costlier alternative within budget can refute the need for the restriction to meet the budget. Identify any value-frame edition used. Cite the architecture-description episteme and its publication or use only because that use carries the assumption into the decision. Use C.30.AD for description adequacy and E.24.PUB for the publication relation; D.3 records the ethical tension that remains.

