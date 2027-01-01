---
chunk_kind: "child"
pattern_id: "B.1.5"
pattern_title: "Gamma_method - Order-Sensitive Method Composition and Work Enactment"
section_id: "B.1.5:1"
section_title: "Problem Frame"
source_path: "FPF-Spec.md"
output_path: "by_section/B.1.5/B.1.5__002_problem-frame.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "B.1.5 — Gamma_method - Order-Sensitive Method Composition and Work Enactment"
  - "B.1.5:1 — Problem Frame"
line_start: 48384
line_end: 48416
dependencies:
  - "A.1"
  - "A.15"
  - "A.15.1"
  - "A.15.2"
  - "A.2"
  - "A.2.1"
  - "A.22"
  - "A.22.CGUS"
  - "A.3.1"
  - "A.3.2"
  - "A.6.0"
  - "A.6.RCD"
  - "A.6.REL"
  - "B.1"
  - "B.1.4"
  - "B.1.5"
  - "B.1.6"
  - "B.2"
  - "B.3"
  - "C.13"
  - "C.2.1"
  - "E.10"
  - "E.24"
  - "E.24.PUB"
  - "E.24.UK"
  - "F.6"
  - "U.Signature"
  - "U.Work"
keywords:
  - "A.6.RCD claim disposition"
  - "assurance hooks"
  - "capability continuity"
  - "composite-Method boundary account"
  - "method composition"
  - "method relation structure"
  - "method/work granularity"
  - "methodPartOf"
  - "order-sensitive method"
  - "submethod"
  - "typed join"
  - "work enactment"
---

### B.1.5:1 - Problem Frame

Use this pattern when you need to decide whether identified Methods constitute one reusable Method, or to find which larger Methods, if any, include a known operation. Their contributions may depend on order, guards, joins, shared constraints or what each part must supply for the whole to work. If the recipient must devise the arrangement, begin with B.1.5.CM and use the qualification below on the resulting proposal.

A change of order can invalidate a protocol. A caller can depend on an interaction the implementer meant to hide. A “first–then” list may include contributions needed together. Look for the joins, adapters, cutsets or exposed interfaces on which the result depends.

**Primary EntityOfConcern.** When qualifying a proposed composition, take one candidate `U.Method` identified under A.3.1. Whether its part Methods and whole-forming facts qualify it as composite is a further claim. A C.2.1 episteme can carry that claim in its ClaimGraph with the candidate Method as its EntityOfConcern under the effective ReferenceScheme. An inquiry that starts with a known operation takes its search range from the question. Within that range it can identify several encompassing Methods or establish that none includes the operation.

**First useful move.** For a proposed whole, trace one proposed operation to the contribution the whole needs. Does the rule require or allow performing that operation? The whole may use only its result (§4.1). To find the wholes that include a known operation, follow its uses (§4.1). For construction use B.1.5.CM.

**What goes wrong if missed.** A flowchart becomes the method, a plan item a submethod, a log proof of enactment, an order edge a part, or a registry of alternatives a composite. A successor may then receive test reports without the means to test a revision.

**What this buys.** Decide which operations belong to each Method and what a successor must be able to obtain. Retain a useful description, plan, structure or selector result even if composition is unresolved. Use A.15.4 for reliance on appearances.

**Not this pattern when.**

- If the claim concerns one semantic way of doing and its composition is outside the question, use `A.3.1`.
- If the claim is a claim-bearing episteme that describes a method or relations among methods, use `A.3.2` and `C.2.1`.
- If the claim is intended work, use `A.15.2`.
- If the claim is a dated occurrence, use `A.15.1`.
- If the claim is structural component parthood, use `A.14`; use `C.13` for a needed construction account and `B.3.5` only when its additional assurance profile is elected.
- For a local selector or fallback, check which methods it admits under which conditions ([§4.6](https://fpf.tools/B.1.5:4.6)). Use `G.5` to register a Method family or establish which candidates to pass on. Use `A.22` when the organization of the Methods itself needs explaining.

#### B.1.5:1.1 - Composition Question And Object Boundaries

`U.Method` is a non-agentive holon kind. A Method can have submethods and belong to several larger Methods.

Given independently identified Methods, which `methodPartOf` occurrences, claims and constraints qualify a candidate as composite? Which commitments let a practitioner identify, reidentify and enact the whole?

The whole method is not the diagram, code, schedule, event log, card, or work history that may describe, plan, record, or evidence it. Work enacts the method; the method does not perform work. An A.22-selected `U.Structure` may organize several methods and obtaining relations for one use without constructing another method.

`Gamma_method` names this method-composition discipline. Use the patterns above for related objects and B.1.6 for resource accounting.

