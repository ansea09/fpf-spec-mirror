---
chunk_kind: "child"
pattern_id: "C.3.5"
pattern_title: "KindAT — Intentional Abstraction Facet for Kinds (K0…K3)"
section_id: "C.3.5:3"
section_title: "Anchors K0…K3 (informative)"
source_path: "FPF-Spec.md"
output_path: "by_section/C.3.5/C.3.5__004_anchors-k0-k3-informative.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "C.3.5 — KindAT — Intentional Abstraction Facet for Kinds (K0…K3)"
  - "C.3.5:3 — Anchors K0…K3 (informative)"
line_start: 63403
line_end: 63446
dependencies:
  - "A.2.6"
  - "C.2.2"
  - "C.2.3"
  - "C.3"
  - "C.3.1"
  - "C.3.2"
  - "C.3.3"
  - "C.3.4"
  - "C.3.A"
keywords:
  - "K0-K3"
  - "KindAT"
  - "assurance planning"
  - "declaration planning"
  - "editorial facet"
---

### C.3.5:3 - Anchors K0…K3 (informative)

#### C.3.5:3.1 - K0 — Instance-level

**Intent.** The local kind is used for named exemplars or a curated cohort.

**Cues.** The reusable criterion, when one is needed, relies mainly on direct identity features or an enumerated bounded candidate domain.

**Non-example.** A stable invariant-bearing distinction belongs nearer K2 even if few candidates are currently known.

**Planning.** Prefer slice-bound judgments and assurance over the current candidate domain. When reuse depends on matching named candidates, make that correspondence explicit. Any KindBridge assessment follows the actual distinct-kind correspondence and its preservation evidence.

#### C.3.5:3.2 - K1 — Behavioral pattern

**Intent.** The local kind is recognized through repeatable behavior or role-like performance rather than a mature formal invariant set.

**Cues.** A `KindSignature` may use controlled prose, behavioral obligations, or executable acceptance predicates.

**Non-example.** If the planned work depends on explicit conditions that every member must meet and on the relation to narrower or broader kinds, consult K2 as well. An executable test of behaviour alone can still serve K1.

**Planning.** Make the signature criterion evaluable. Identify what must still hold under the admitted variations in behaviour and check it across those variations. When action depends on incomplete information, vary what could already have happened by the time the performer has to act while keeping the available information the same (§9, K1). For a bridge that compares behavioral distinctions, its assertion states the demonstrated preservation and loss.

#### C.3.5:3.3 - K2 — Formal kind/class

**Intent.** The local kind has explicit invariants, relations, and a reviewed position in a local kind order.

**Cues.** A reusable `KindSignature` declaration episteme pins predicate-like criteria, dependencies, and reference scheme; judgments are replayable under editions.

**Non-example.** An informal cohort or role cue does not become K2 merely because it is stored in a schema.

**Planning.** Develop the expression properties the receiving use needs under C.2.3; plan assurance across relevant subkinds and boundary cases. For each added invariant, ask whether it could fail even when the broader criterion holds. If it concerns intermediate states, check the allowed sequences, including those with the same final result (§9, K2). KindBridge assertions may support medium or high `CL^k` only from demonstrated signature/order preservation.

#### C.3.5:3.4 - K3 — Up-to-Iso

**Intent.** The kind's governed criterion is invariant under a declared isomorphism or equivalence notion.

**Cues.** Structural equivalence, rather than individual identity, is load-bearing in the signature and receiving use.

**Non-example.** A class whose candidate identity matters beyond the declared structure is not K3.

**Planning.** Start with the membership rule and the job for which one representative will stand in for another. What must the recipient inspect or be able to change? Identify the parts, connections and designated positions this work depends on (§9). State which of these the correspondence must match. Show the correspondence and establish that the recipient accepts it for this use. Does the membership verdict survive the substitution? If the use also depends on particular conditions of the criterion, check each of those separately. A changed condition can leave the verdict intact. High `CL^k` requires grounds that the obtaining bridge preserves the relevant equivalence structure.

**Will the recipient keep working on the result?** Recover the permitted operations on each representative. Include which parts the agent can select and change. Match each permitted choice to one that leaves corresponding results **with the rights and means for the next choice**. Can the agent identify and carry out a matching choice with the information available then? Before cases can be distinguished, one choice must work across them. If every step preserves the correspondence on these terms, repeat the match to carry across any finite sequence. For interchangeability check both directions on the same corresponding pairs. If a match fails, identify the property or permission on which it turned. Require that too in choosing a representative, restore the option separately or limit what the substitution promises. A fixed goal may still be reachable. For the case where the agent chooses the operation but cannot select its result, see [C.40 §4.12.1](https://fpf.tools/C.40:4.12.1).

