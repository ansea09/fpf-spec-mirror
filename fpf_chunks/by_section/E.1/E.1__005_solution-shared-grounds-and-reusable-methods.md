---
chunk_kind: "child"
pattern_id: "E.1"
pattern_title: "Vision & Mission"
section_id: "E.1:4"
section_title: "Solution — Shared Grounds and Reusable Methods"
source_path: "FPF-Spec.md"
output_path: "by_section/E.1/E.1__005_solution-shared-grounds-and-reusable-methods.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "E.1 — Vision & Mission"
  - "E.1:4 — Solution — Shared Grounds and Reusable Methods"
line_start: 118466
line_end: 118489
dependencies:
  - "E.2"
keywords:
  - "first principles"
  - "goals"
  - "mission"
  - "non-goals"
  - "purpose"
  - "reusable methods"
  - "scope"
  - "shared grounds"
  - "vision"
---

### E.1:4 - Solution — Shared Grounds and Reusable Methods
FPF helps practitioners construct and revise ways of doing from explicit shared grounds. Its first principles are cross-domain starting commitments that govern the framework's architecture, use, evaluation and development, including the distinctions, inferences and grounds for claims used in reasoning. The constitutional and defining patterns explain these commitments and their scope. A premise introduced in one task model has the scope justified for that model; using it does not establish a framework-wide commitment. All eleven pillars in E.2 retain their role as FPF's constitutional first principles. For example, P-2 gives human comprehension priority over theoretical or tooling purity, and P-7 directs proofs, metrics and models towards real-world objectives.

The Kernel is the subset of Core content that defines admitted universal meta-concepts and their relations. The eleven pillars are constitutional requirements outside that subset; they govern the Kernel and other Core content. P-2 and P-7 therefore remain first principles without becoming Kernel definitions. Broader Core content also explains reusable methods. Describing a method does not establish that someone can perform it or has performed it. Practitioners use domain methods to perform the subject work; domain evidence supports bounded claims about the suitability of a method or its result for the intended use. These grounds and methods remain open to justified revision under the invariants below and E.2.

FPF expresses these shared grounds and reusable contributions through:

1. a **Kernel** of admitted universal meta-concepts and the rules that define their meanings and relations;
2. **patterns** that explain reusable methods, state their conditions and grounds, and apply or extend shared distinctions without replacing their governing meanings;
3. a **pattern language** (*Architectural* ► why/ how; *Definitional* ► what) with embedded **Conformance Checklist (CC)**;
4. **Design Rationale Records (DRRs)** that preserve the grounds for changes to FPF and make them available for audit;
5. three **core invariants** that every artefact must honour

   * **Evolvability** — change is expected and governed;
   * **Cross‑Scale Coherence** — keep the shared distinctions when reasoning about a part and its whole. For each rule of composition, identify the kinds of part and whole, what the parts contribute and how they interact. Derive the property of the whole. Show what someone who knows that result can still tell about the parts and how they interact, and which differences the rule hides;
   * **Didactic Transparency** — each element exposes its reasoning path.

Start with one affected use of a proposed rule or artifact. For a claim across uses, apply E.2 §4 to the other uses and the grounds they share.

1. Identify whose work the proposal would change, the finding, decision or action at issue, and the difficulty it addresses or the opportunity it opens. What would the practitioner do with the proposal that was previously difficult, unreliable or out of reach? If the intended benefit is a capability, say who could then do what, with which support.
2. For a normative rule, name at least one core invariant and explain the rule's contribution in that use. A copied invariant label is insufficient; if the contribution is unresolved, retain the proposal and return the missing argument or case before treating it as charter-conformant.
3. State the artifact's intended measurable benefit, its comparison basis and how it could be checked, or the reason a benefit statement is inapplicable. To find a measure, try the work with the proposed rule and with a feasible alternative. Find where they first differ for the intended beneficiary. Follow that difference through to the intended benefit. Try counting, timing or otherwise observing what improves and what it costs. Could the reading improve while the intended result gets worse? Distinguish an aim or supported prediction from an observed result. Withdraw an unsupported outcome claim or obtain the evidence needed by that claim; do not substitute conformance for benefit.
4. Apply only the additional feasibility and lexical conditions that the claim activates. State any remaining gap and the next useful action. A changed benefit basis or invariant argument reopens the affected claim, not unrelated conclusions.

