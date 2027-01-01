---
chunk_kind: "child"
pattern_id: "A.6.S"
pattern_title: "TargetSignature and optional ConstructorSignature - demand-driven signature engineering"
section_id: "A.6.S:intro"
section_title: "Intro"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.S/A.6.S__001_intro.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "A.6.S — TargetSignature and optional ConstructorSignature - demand-driven signature engineering"
  - "A.6.S:intro — Intro"
line_start: 29959
line_end: 29977
dependencies:
  - "A.15"
  - "A.15.1"
  - "A.15.2"
  - "A.2"
  - "A.2.1"
  - "A.3.1"
  - "A.3.2"
  - "A.6"
  - "A.6.0"
  - "A.6.2-A.6.6"
  - "A.6.5"
  - "A.6.6"
  - "A.6.B"
  - "A.7"
  - "C.2.1"
  - "E.10"
  - "E.17"
  - "E.17.0"
  - "E.18"
  - "F.6"
keywords:
  - "appear"
  - "quadrant classification is governed by A.6.B)"
---

## A.6.S - TargetSignature and optional ConstructorSignature - demand-driven signature engineering

> **Type:** Architectural (A)
> **Status:** Stable
> **Normativity:** Mixed (normative where RFC 2119 keywords appear; quadrant classification is governed by A.6.B)
> **One-liner:** To construct or revise a declaration, try a choice the user must retain. Follow it through the proposed rules to what the user could obtain (§4.1). For a question about an existing assertion, relation, application or Work, start there. Add a separate ConstructorSignature only when a named receiving use needs reusable constructor vocabulary, laws, and applicability. Keep an operation description, any mathematical arrow, its application, performed Work, and publication faces distinct.

**Object boundary.** A.6.S admits no `U.SignatureEngineeringPair` kind or durable arrangement individual. The spelling is retired. `TargetSignature` and `ConstructorSignature` are use-specific designations for two independently identified `U.Signature` epistemes; neither designation adds another kind, constitution relation, or identity discriminator. Merely pairing two documents or naming both signatures establishes no relation between them.

**Use this pattern when** you need to decide how to construct a declaration or which revisions to allow. What must remain possible for its users? Will you or someone else need the same rule to construct or check further declarations or revisions? [§4.1](https://fpf.tools/A.6.S:4.1) helps decide whether the operations themselves need a stable declaration across applications, editions or publishers.

**Do not use this pattern** merely because an edit, direct assertion, view or carrier write occurred. Apply its direct rule. A single revision alone gives no reason to add a ConstructorSignature.

**First useful move.** Say what to construct or change in ordinary language (§§4.0–4.1, illustrated in [§5](https://fpf.tools/A.6.S:5)). Identify the signature at issue and any change in what it declares. Distinguish the operation application, System, Work, result or edition relation when they matter to that account. Then ask who needs a reusable declaration of the constructor operations.

**What goes wrong if missed.** At one extreme, the signature, the operation description, and the Work that changes or publishes it collapse into one “contract/editing” story. At the other, every small edit acquires a second signature, a pair object, two operation lexicons, and a full attribution package.

**What this buys.** The light path stays light. Where repeatable constructor language has users, the ConstructorSignature can preserve that language while the TargetSignature, operation description, A.6.2 arrow, application, Work, assignment, carrier, and publication view keep their own identities and direct relations.

