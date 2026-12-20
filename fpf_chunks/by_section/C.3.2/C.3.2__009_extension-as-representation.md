---
chunk_kind: "child"
pattern_id: "C.3.2"
pattern_title: "Kind Intent, Membership Judgment, and Extension"
section_id: "C.3.2:7"
section_title: "Extension as Representation"
source_path: "FPF-Spec.md"
output_path: "by_section/C.3.2/C.3.2__009_extension-as-representation.md"
commit_sha: "2786c31a715796ffa75f147e62516624684f0c21"
heading_path:
  - "C.3.2 — Kind Intent, Membership Judgment, and Extension"
  - "C.3.2:7 — Extension as Representation"
line_start: 59233
line_end: 59256
dependencies:
  - "A.14"
  - "A.2.6"
  - "A.6.0"
  - "C.2.1"
  - "C.2.3"
  - "C.29"
  - "C.3"
  - "C.3.1"
  - "C.3.3"
  - "C.3.4"
  - "E.24.UK"
keywords:
---

### C.3.2:7 - Extension as Representation

Materialize `KindExtension(k, slice)` only when a named query, quantification, comparison, review, or publication needs the current true-candidate set.

- Pin the signature edition even though the compact name shows only `k` and `slice`.
- State the candidate domain without inventing `U.EntitySet`.
- Include every admissible candidate judged `true`. This counts confirmations. Keep an inconclusive evaluation (`unknown`) distinct from an unevaluated case. An inadmissible request gives `not-applicable` without a judgement.
- Treat braces, rows, indexes, or database results as representations. They create neither a collection holon, A.14 membership occurrence, direct classification relation, nor criterion condition.
- Use C.29 when interpretation, preservation or transfer of the represented set leaves a separate mathematical question. Otherwise finish the local calculation under the kind and query rules.

Candidate state or a later slice can change an extension without changing the signature or kind. An extension row cannot repair an inconsistent declaration or subkind fact.

**Do you need the population total?** In a complete inventory, count the confirmed members for a lower bound. Add all others who might qualify for an upper bound. A population cap may bound even an incomplete inventory. Joint conditions can do better. If exactly one of two units qualifies, together they contribute one even if neither can be named. Stop when the bounds settle a requested threshold. For a complete list establish both coverage and identities.

**Who is missing after the rule changes?** Ask who supplied the candidates and what made each appear. A complete list of old confirmations can omit an unexamined case or an `unknown`. Neither means the case failed. On the common domain, if the new condition implies the old one, a known old failure still fails. If the old implies the new, an established old member still qualifies. Reuse only facts that still hold. Check new admissions separately (§8).

For example, a maintenance team needs the pumps that circulated coolant in the last 24 hours and have replaceable seals. If the old survey found every pump that circulated coolant then, check seals on the pumps it identified. But suppose the supplier checked only the day shift. A pump might circulate coolant only at night. Ask who can recover its night use. A fresh run might settle what it can do now without settling what it did last night.

**Can totals identify the members?** Suppose we know the identity of each pump, its circuit and its model. The supplier gives exact counts of pumps that circulated coolant, once by circuit and once by model, for those 24 hours. We already know which pumps have replaceable seals. Which of those circulated coolant?

* If a circuit has one pump, its count settles that pump. Subtract its contribution from the model count. Now a model may have just one pump left. Continue from either side.
* With two circuits, each containing one pump of each of two models, suppose all four counts are one. Make a table with circuits as rows and models as columns. Suppose the plant permits either pair of pumps on a diagonal to do the work. If only the two pumps on one diagonal have replaceable seals, either both ran or neither did. Recover one pump’s result for that interval to tell. Repeating a circuit count adds nothing.
* If only the pumps in the first circuit have replaceable seals, we know one ran but may not know which. [C.29.1 §4.4.1.1](https://fpf.tools/C.29.1:4.4.1.1) shows which individual readings to secure before losing access. If the reports count **confirmations**, the same calculation recovers confirmations. What would establish coverage of actual operation?

