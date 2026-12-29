---
chunk_kind: "child"
pattern_id: "A.6"
pattern_title: "Signature Stack: Classify and Place Boundary Claims"
section_id: "A.6:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6/A.6__012_sota-echoing.md"
commit_sha: "471664ac441f48c38a36064dddaed493e9ed5740"
heading_path:
  - "A.6 — Signature Stack: Classify and Place Boundary Claims"
  - "A.6:11 — SoTA-Echoing"
line_start: 16365
line_end: 16390
dependencies:
  - "A.10"
  - "A.15"
  - "A.2.8.PER"
  - "A.4"
  - "A.6"
  - "A.6.0"
  - "A.6.1"
  - "A.6.3"
  - "A.6.5"
  - "A.6.6"
  - "A.6.B"
  - "A.6.C"
  - "A.6.P"
  - "A.7"
  - "B.3"
  - "C.26"
  - "C.28"
  - "E.10.D2"
  - "E.17"
  - "E.17.0"
  - "E.19"
  - "E.8"
  - "F.18"
  - "F.9"
keywords:
  - "Confuses deontics with mathematical admissibility"
  - "Rewrite as declarative predicate"
  - "Work versus non-Work effect"
  - "acceptance"
  - "actual occurrence"
  - "and evidence"
  - "atomic L/A/D/E claims"
  - "delivery"
  - "in invariants"
  - "publication face"
  - "reference predicates by ID or canonical location from CC when needed"
  - "separate result"
  - "signature and mechanism declarations"
  - "six-way authority-word branch"
  - "undermines auditability"
  - "“MUST” is used as an obligation operator inside a Definition: block"
---

### A.6:11 - SoTA-Echoing

> **Informative.** The sources below supply distinct techniques for declaration, substitution, interaction and observation. The L/A/D/E organization is FPF's authoring choice for keeping their boundary claims and dependencies recoverable. Historical foundations retain their stated scope; current documentation is identified where used.

* **Algebraic effects and handlers / effect systems.** [Leijen (2017)](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/12/algeff.pdf) and [Hillerström and Lindley (2018)](https://www.pure.ed.ac.uk/ws/files/76099718/shallow_effect_handlers.pdf) distinguish declared operations, effect typing and handler semantics. Adapt their distinction in §4.7 to follow the remaining computation, including which handler will process the next effect. [OCaml 5.4, §§12.24.4–6](https://ocaml.org/manual/5.4/effects.html) guards at run time against a second resumption but does not ensure a first or statically exclude unhandled effects. Recheck both the handling discipline and the operation's promised effects when changing realisations (§5.2). Neither supplies a provider's duty.

* **Contracts and behavioral substitution.** [Meyer, *Applying “Design by Contract”* (1992)](https://www.kth.se/social/files/59526bfb56be5b4f17000807/meyer-92-contracts.pdf), pp. 40–42 and 46–49, develops preconditions, postconditions, invariants and optional runtime monitoring. [Liskov and Wing, *A Behavioral Notion of Subtyping* (1994)](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf), §§1–2 and 5.2, adds preservation of invariant and history properties under a stated abstraction. Adapt the call conditions and the constraint approach in §4.7. Check the earlier promise across changes by other users too. A check at return can miss a later violation. Reopen this comparison when adding an operation, even one the old client never calls. Their formal conclusions apply under their computational assumptions; an API replacement also needs its interaction and receiving-use conditions.

* **Session types for protocol boundaries.** [Scalas and Yoshida (2019)](https://www.doc.ic.ac.uk/~ascalas/papers/scalas-yoshida-popl19.pdf) connects global protocols, participant types and process properties under explicit conditions. [Hou, Yoshida and Kuhn (2026)](https://mrg.cs.ox.ac.uk/publications/less_is_more_revisited_association_with_global_protocols_and_multiparty_sessions/main.pdf) revisits the association and liveness reasoning. In particular, their Definitions 3.10–11 distinguish an enabled communication from a pending choice and require progress along fair paths. Adapt the distinction in §4.7. Eventual transmission between the indicated parties can leave open which message gets through. Recheck the model before transferring the result to queued communication, losses or retries. Safety, deadlock-freedom and liveness have different conditions; a protocol theorem supplies only its stated property. The finite check for indefinite postponement in §4.7 assumes unrestricted scheduling; it does not apply a session typing theorem.

* **What may an editor promise?** [Barbosa et al., *Matching Lenses* (2010), p. 1](https://natefoster.org/papers/matching-lenses.pdf) distinguish reading back an update from leaving the source unchanged when the view is returned unedited. Adopt those two tests in §4.3 when both promises apply. A one-way projection can suffice for publication. Reconsider what must be retained on admitting edits. The laws alone do not supply a correspondence across contexts, a publication face or `U.View` membership.

* **Views and viewpoints.** [ISO/IEC/IEEE 42010:2022](https://www.iso.org/standard/74393.html), particularly its concepts in §5, distinguishes an architecture, its description, viewpoints, views and correspondences. Adapt the comparison in §4.3: check the correspondence needed for each concern on changing what a reader receives. Even separately conforming views can lose a required connection (§5.3). FPF's stack and face rules are additional choices. Query and projection operations can construct candidate epistemes and make omissions inspectable; E.17.0 supplies the separate FPF test against the exact viewpoint episteme.

* **Where does a translation matter?** [Evans, *Domain-Driven Design Reference*, Context Map, p. 29](https://www.domainlanguage.com/wp-content/uploads/2016/05/DDD_Reference_2015-03.pdf#page=36) locates the actual contacts between models, the translation and the direction of influence. Adopt that inquiry in §4.3 instead of inferring agreement from a common name. Recheck the receiving use whenever a local meaning changes. The L/A/D/E split and the justification of what may be lost for that use are additional FPF work.

* **Observability as evidence discipline.** [OpenTelemetry Trace API](https://opentelemetry.io/docs/specs/otel/trace/api/) and the [Trace SDK recording table](https://opentelemetry.io/docs/specs/otel/trace/sdk/#recording-sampled-reaction-table) distinguish span identity, recording and export; sampling or dropped records can limit available observations. The [Metrics Data Model](https://opentelemetry.io/docs/specs/otel/metrics/data-model/) (Summary) warns that quantile summaries need not combine. Adopt these distinctions in §§4.1.1 and 5.6 before inferring coverage or compliance from a report. These are current specification contributions, not proof of a payment result. [Google SRE, *Monitoring Distributed Systems* (2016)](https://sre.google/sre-book/monitoring-distributed-systems/) distinguishes a successful response status from correct service content under “Errors”. Check the service content where that difference affects the decision. Revisit the inference when the selection, delivery path or aggregation changes. A.10 connects the chosen observations to the claim and use; retention and exposure prescriptions belong to their own D claims.

* **Choosing what must remain distinguishable.** In [*Sensor Placement for Fault Detection and Isolation based on Structural Models*, §4.3, equations 15–16](https://orbilu.uni.lu/bitstream/10993/4479/1/0161.pdf#page=4), Rosich selects sensors that together distinguish the required fault pairs under structural assumptions (Theorem 5 excludes an underdetermined part). Establish detectability first. Section 4.7.1 adapts the comparison of cases to find evidence a replacement might lose. [A.6.RO §4.3](https://fpf.tools/A.6.RO:4.3) gives the argument for independent version choices and its limits.

* **Zero Trust, dynamic authorization, and policy as code.** Authorization practice separates policy, API, or schema text from a decision over subject, requested policy operation or work class, affected resource or work target, context, policy or gate version, decision source, and evidence. [Cedar's authorization semantics](https://docs.cedarpolicy.com/auth/authorization.html) separates a request's principal, action, resource and context from policies and entity data, policy evaluation, and the combined `Allow` or `Deny` response with diagnostics. A satisfied prohibition overrides a permit, no satisfied permit means denial, and a policy that errors is skipped and reported. Adopt the comparison of inputs and grounds in §4.2.1, not those specific resolution rules for other policies. The architecture in [NIST SP 800-207 (2020), §2.1 and §3](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-207.pdf) also distinguishes the policy decision from administration and enforcement, using policy and observable state as inputs. Adapt that separation when the party applying the decision changes. An institutional grant used by an FPF gate retains its own obtaining conditions. A.6 keeps the corresponding L/A/D/E claims connected; use A.15.4 when appearance leaves an action prerequisite unrecovered, and A.15 for enactment alignment.

* **Relation-based authorization and consistent evaluation.** The Zanzibar design, described by [Pang et al. (2019), §§2.1–2.3 and 2.4.4](https://www.usenix.org/system/files/atc19-pang.pdf), combines relation tuples with configured rules to determine effective permissions. Its access checks use a consistent snapshot constrained by the relevant content version. Adapt that test in §4.2.1 after a change in access relations or content (§5.7). The snapshot bound in this design need not be every service’s rule. The relation definitions, stored tuples, evaluation and returned decision make different contributions to that judgement.

* **Does the model locate a physical boundary?** [Bruineberg et al., *The Emperor’s New Markov Blankets*, §§3–4](https://doi.org/10.1017/S0140525X21002351) dispute the move from a statistical separation to a physical demarcation. Adopt the distinction in §4.2 without deciding between accounts of agency. Recheck the separation if the variables or distribution change. Neither that separation nor a name for a boundary supplies an admission rule, an invariant or an obligation.

