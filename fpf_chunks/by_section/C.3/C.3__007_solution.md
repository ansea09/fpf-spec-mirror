---
chunk_kind: "child"
pattern_id: "C.3"
pattern_title: "Kinds, Intent and Extent, and Typed Reasoning"
section_id: "C.3:5"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.3/C.3__007_solution.md"
commit_sha: "a1ed050288356d765c1c80dc576692cf127b65a8"
heading_path:
  - "C.3 — Kinds, Intent and Extent, and Typed Reasoning"
  - "C.3:5 — Solution"
line_start: 57819
line_end: 57840
dependencies:
  - "A.1"
  - "A.11"
  - "A.2.6"
  - "A.22"
  - "A.22.CGUS"
  - "A.6.0"
  - "A.7.1"
  - "A.8"
  - "B.3.5"
  - "C.2.1"
  - "C.29"
  - "C.3.1"
  - "C.3.2"
  - "C.3.3"
  - "C.3.5"
  - "C.3.A"
  - "E.24.UK"
  - "F.18"
  - "F.8"
  - "F.9"
keywords:
  - "KindSignature"
  - "SubkindOf preorder"
  - "admissibility"
  - "admitted U.Kind individual"
  - "distinct-kind KindBridge"
  - "membership distinction"
  - "optional extension"
  - "true/false/unknown judgment"
---

### C.3:5 - Solution

Use the lightest object that answers the current typed-reasoning question.

Identify what the term must pick out for the work the recipient is doing. “Repair this stool” designates an individual item. For this catalogue, a stool is a seat designed for one person, with neither back nor arms. Those features settle classification under the agreed rule. For a delivery count, establish what counts as one delivered unit. If a complete delivery contains ten seats and exactly two fall outside the stool criterion, the total is eight. Naming those eight also requires grounds for their identities. A furniture specification can concern a design used for many units. A product family groups models on a stated basis. An individual, a design and a kind have different identity criteria. A catalogue row or a plural noun may refer to any of them. Establish what it denotes before using it as evidence of membership.

When a field uses “is a” for two different claims, try the sentence with an actual member of the kind being discussed. Suppose a furniture survey says both “a stool is a seat” and “stool is a furniture category.” Take the stool by the door. The survey’s definition of a stool makes this stool, and every other stool in scope, a seat. The survey counts *stool* itself as one of its furniture categories. Ten stools recorded under that one category contribute ten seats to the stock count and one category to the count of kinds represented.

To resolve an unfamiliar claim, ask what the speaker or the form classifies. If it classifies the kind itself, apply the receiving criterion to that kind. If it classifies the members, look for the rule that covers them, or check all the relevant members when the question concerns a closed inventory. One member that fits can make the reading intelligible. A member of the narrower kind that fails the broader criterion can rule out inclusion within the claimed scope. The recipient’s question tells you which claim needs support. To establish what the speaker meant, consult the source’s rule, an example that distinguishes the readings, or the speaker. If the reading stays open, carry forward only the conclusions the supported readings share.

When choosing the classification is your task, work back from the receiving use. A buyer ordering replacement fittings may need to distinguish two catalogue stools that take different fittings and group a compatible chair with one of them. Try cases on both sides of the proposed distinction. Keep the conditions that change the order or its required justification. Use the existing catalogue kind directly for a request stated in its terms. F.19:4.3.1 explains how to retain the distinction in working prose.

1. **Recover the kind.** Name the candidate domain and the operative membership distinction: what an intended member must satisfy and what separates a relevant non-member. Record the continuity rule used when that distinction changes. Keep practice/source provenance as a cue to compare definitions, not as an automatic identity key. Do not store the current use, ClaimScope, context slice, or reference scheme on the kind.
2. **Use C.3.1 for subkind and continuity.** A `U.SubkindOf` fact obtains through exact criterion entailment under an aligned interpretation or through exhaustive evaluation over a deliberately closed finite domain. The facts form a preorder. Opposite facts between distinct kinds may express classification equivalence for that applicability; a consumer may order the resulting equivalence groups without identifying the kinds.
3. **Use C.3.2 for declaration and admissible judgment.** A repeated condition may justify a `KindSignature`. First check candidate `ValueKind` and applicability. Only an admissible application returns `true`, `false`, or `unknown`.
4. **Let the governed criterion condition decide.** A direct quality, relation, construction, episteme, registration, certification, publication occurrence, legal status, or other governed condition makes the criterion hold when the criterion names it. An observation, record, or source used merely as evidence does not constitute an independently governed condition. Use each condition's direct pattern.
5. **Keep four outcomes distinct.** `not-applicable` means the judgment should not be formed. For an admissible candidate, a satisfied criterion gives `true`, a known failed criterion gives `false`, and an unsettled criterion gives `unknown`. Missing facts elsewhere in a compound criterion leave an independently settled result intact. A guard may decline use without rewriting any of these results.
6. **Materialize an extension only for use.** A query, quantification, comparison, or review may need `KindExtension(k, slice)`. It represents admissible candidates judged `true`; notation, rows, or set membership do not create an ontic collection or classification relation.
7. **Keep scope, formality, Work, and publication separate.** Formality characterizes the declaration episteme. Scope belongs to claims or capabilities. `U.Work` is a kind and `W : U.Work` is one independently grounded dated work occurrence. Plans, logs, cards, field bundles, carriers, and rows remain their own objects.

Typed reasoning composes with F-G-R and USM in this order: recover kind compatibility; check claim-scope coverage; when the receiving use is candidate-bearing, check classification admissibility and, when admissible, the exact judgment; then apply support, assurance, freshness, and any justified bridge consequence required by the receiver.

