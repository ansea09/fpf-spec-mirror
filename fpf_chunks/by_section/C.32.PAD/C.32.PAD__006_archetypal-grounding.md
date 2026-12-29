---
chunk_kind: "child"
pattern_id: "C.32.PAD"
pattern_title: "Project Architecture Decision After Candidate Synthesis"
section_id: "C.32.PAD:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.32.PAD/C.32.PAD__006_archetypal-grounding.md"
commit_sha: "471664ac441f48c38a36064dddaed493e9ed5740"
heading_path:
  - "C.32.PAD — Project Architecture Decision After Candidate Synthesis"
  - "C.32.PAD:5 — Archetypal Grounding"
line_start: 92648
line_end: 92664
dependencies:
  - "A.1.STM"
  - "A.10"
  - "A.15"
  - "A.15.6"
  - "A.19.CPM"
  - "A.19.SelectorMechanism"
  - "A.2"
  - "A.2.1"
  - "A.21"
  - "B.2"
  - "B.2.P"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.25"
  - "C.29"
  - "C.30"
  - "C.30.AD"
  - "C.30.ASV"
  - "C.30.TFS-REL"
  - "C.31"
  - "C.31.ASAP"
  - "C.32"
  - "C.32.ACE"
  - "C.32.ACS"
  - "C.32.ADA"
  - "C.32.ADR"
  - "C.32.CONWAY"
  - "C.32.FAIL"
  - "C.32.MLAO"
  - "C.32.P2S"
  - "E.11.PUR"
  - "E.17"
  - "E.18.NET"
  - "E.24.PUB"
  - "E.8"
  - "G.5"
keywords:
  - "ArchitectureDecisionRelation@Project"
  - "accepted loss"
  - "affected selected structure"
  - "architect-developer split"
  - "architecture-characteristic trade-off"
  - "method-use instruction"
  - "project architecture decision"
  - "reopen condition"
  - "selected architecture option"
---

### C.32.PAD:5 - Archetypal Grounding


**Software service architecture.** To decide what to fix across teams, trace which exchanges can wait and which decisions depend on a reply. In the order system, fulfilment can receive an order event later, but the seller has agreed to confirm payment authorization before accepting an order. The platform team compares synchronous calls, event delivery and a shared kernel. It wants to replace a fulfilment service without changing the order service. Under the Q3 charter it chooses a stable order event for the handoff, keeps the payment check on the acceptance path and adopts the joint review in §4.3. Teams can choose internal implementations that preserve those agreements. The platform team accepts the extra work of coordinating schema versions and reopens the payment design if payment volume leaves the assessed range or the measured delay exceeds the agreed limit. See §4.3 for the decision and its effect on later choices.

**Manufacturing fixture architecture.** To decide which products can share a fixture, trace how each part will be held and which surfaces the tool has to reach. An adapter can locate a part accurately and still block the tool. The architect compares dedicated fixtures, one base with interchangeable adapters and a mixed cell. The decision uses the common base where the adapters preserve location accuracy and tool access together within the setup time available. Products outside that range keep dedicated fixtures. Sharing the base avoids buying a dedicated fixture for each product that can use it. In exchange, the architect accepts extra setup time within the production schedule and asks cell designers to check location and tool access together. They can choose the adapter design. If adapter complexity exceeds the agreed limit or additional adjustment or maintenance of a more complex adapter takes the cell beyond its available time, reopen the choice between a shared base and a dedicated fixture for that product.

**Project system-of-interest and network.** To decide which system the project serves, ask which product the participating organizations have agreed to change and sustain in use. To identify the work that can bring about that change, follow the contributions between the creators. A plant-modernization decision designates already admitted `PumpUnit-3 : U.System` as the project system-of-interest and cites exact composite `PumpUpgradeWork-7`. The source label `SystemOfInterestRole` is recovered through `E.10.ROLE`. In this constructed case, the operator, controller supplier and maintenance organization have agreed the alteration, provision and qualification responsibilities that organize their extended enterprise. The local `SystemOfInterestSystemRole` criterion selects the product System of that enterprise: the intended delivery use, designation, agents' decisions and agreed contributions are recoverable. Merely being under investigation would not satisfy that criterion. The kind is cited through `systemOfInterestKindRef`, and the separate judgment classifying `PumpUnit-3` under it is cited through `systemOfInterestClassificationRef`. This optional technical account serves a receiver that needs the classification; ordinary project reasoning need not introduce it. For this constructed case, the complete A.2.1 declaration of `PumpQualificationSystemOfInterestAssignment` is independently established: its assigned-kind domain contains `SystemOfInterestSystemRole`, and its predicate, applicability, participant meanings and occurrence-identity rule are settled. Case facts establish that predicate throughout the cited occurrence’s interval for `PumpUnit-3` as holder, the assigned kind and every other required participant. PAD cites the species and its obtaining occurrence `PumpUnit-3-QualificationAssignment-7` separately. A taxonomy or scheme is not an assignment participant, and neither kind, classification, nor assignment establishes Work, responsibility, or authority. Each Work-to-pump, Work-to-change, evaluation, production, or use fact keeps its own subject pattern. An independently selected E.18.NET network may connect production-system change, pump change, and qualification flows for the named project question. PAD cites that exact network, the optional C.2.1 selection judgment, and the C.30.TFS-REL architecture-use trace; it does not recreate network identity or infer cross-flow relations from a record or C.32.CONWAY pair row. If the decision needs a combined project-selection claim, apply A.15.6:4.1a to recover its local constructor semantics and required case facts. A separately materialized substrate is needed only under that pattern’s stated conditions. Return `missing-substrate[project-selection-conjunction]` only when the needed operator semantics are unavailable; distinguish unresolved case facts from an established failure of the claim.

**Method-family architecture.** In a review, what information has to survive a change of reviewer? A new reviewer needs to identify the edition examined and the evidence behind each unresolved finding. The team wants more peers to learn the method, so it chooses rotation with a shared record linking findings to passages and evidence. At handover, the incoming reviewer opens the cited edition and checks that the underlying evidence is still accessible. That extra work takes time but lets the reviewer pursue a disputed finding. It leaves local checklist design open while fixing what the next reviewer must be able to recover. For a disputed meaning of “reviewer”, use E.10.ROLE to distinguish a local kind, an assignment and who actually did the review.

**Can the modules be upgraded separately?** A tool always reinstalls both modules. If the project need only keep the version of B when upgrading A, check whether the tool can deliver that combination and whether the versions work together. If the agreement forbids reinstalling B, the present tool cannot do the job. Change the tool, provide another route or renegotiate the requirement. This production limit leaves open why the designers chose that module boundary. Could the groups responsible for the modules have proposed and tested a different boundary together ([C.32.CONWAY §4.1.1](https://fpf.tools/C.32.CONWAY:4.1.1))? In PAD record which dependency matters, which product structure the project chose, the intended systems, assignments and methods, and what finding would reopen the choice. To report an actual assignment, work on the tool or a change to the product, establish each on its own grounds.

**Digital-twin structural information loss.** To decide which detail can be left out of a view, test what the intended user could still establish or do without it (§4, step 7). A built-asset team publishes a 6D-style digital-twin decision view for construction planning. The view omits supplier agreements and temporary works. A planner deciding when a bay can be occupied retrieves the dates for removing temporary supports and the agreements governing their removal. A view of the finished bay alone leaves that choice open. C.32.PAD records the selected building, placement, schedule, cost, operation, and evidence structures that the decision uses; `C.30.AD` keeps the view correspondence and recoverable source structures explicit, and PAD states which accepted loss reopens the decision. Use `C.29` additionally when mathematical representation choice, transfer or reliance remains unresolved. The view count, file, and model do not become the decision authority.

**Workshop development and local completion.** The workshop and receiving organizations have agreed component-supply and acceptance obligations that organize their extended enterprise. During an admitted workshop-development project, the architect compares an additional machine, an integrated production-and-measurement arrangement and external machining for components with an agreed surface finish and order flow. The machine-only option lacks a qualified measurement Method and operator, so it cannot support the promised workshop capability. The selected option includes those contributions and material access, with capacity, cost and handover conditions checked for the affected products. The decision fixes the measurement and production interfaces, leaves detailed scheduling open within the capacity limit, and gives the responsible performers the corresponding work expectations under the independently established authority. Acceptance requires evidence that the combination can meet the agreed capability conditions; buying the machine alone closes only the acquisition result. The organizational project can finish before future components operate. A changed workload, loss of operator availability or failed product-use hypothesis can reopen the relevant decision. The components remain the product SoI throughout; the workshop's own architecture and acceptance remain explicit.

