---
chunk_kind: "child"
pattern_id: "C.3.2"
pattern_title: "Kind Intent, Membership Judgment, and Extension"
section_id: "C.3.2:7"
section_title: "Extension as Representation"
source_path: "FPF-Spec.md"
output_path: "by_section/C.3.2/C.3.2__009_extension-as-representation.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.3.2 — Kind Intent, Membership Judgment, and Extension"
  - "C.3.2:7 — Extension as Representation"
line_start: 63362
line_end: 63383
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

**Do you need the population total?** Count distinct confirmed members for a lower bound. For a complete inventory add everyone else who might qualify to obtain an upper bound. For an incomplete inventory allow for omissions as well. A cap on the population bounds the number omitted once we know how many distinct candidates are listed. Check that the conditions allow at least one assignment. When separate allowances are too wide, try assigning membership to the unsettled candidates together. Rule out assignments that violate the totals, dependencies or eligibility rules (§9.1). In a finite inventory, count the members in each remaining assignment or bound those counts directly. If needed, find the smallest and largest attainable totals. Without a bound on omissions the upper limit can remain open. For an inclusive minimum, a lower bound reaching it suffices and an upper bound below it rules it out. To show that the answer is still open, establish a possible count on each side. To list the members, check which identities could change even at a fixed count.

**Who is missing after the rule changes?** Ask who supplied the candidates and what made each appear. A complete list of old confirmations can omit an unexamined case or an `unknown`. Neither means the case failed. On the common domain, if the new condition implies the old one, a known old failure still fails. If the old implies the new, an established old member still qualifies. Reuse only facts that still hold. Check new admissions separately (§8).

For a criterion about an earlier interval, compare the coverage of the surviving records with the times and candidates the criterion covers. Could a qualifying occurrence have gone unrecorded? Seek evidence from that interval or establish what the later evidence implies about it (C.2.6 §4.1.1). A present capability alone leaves past performance open (§9.1).

**Can totals identify the members?** Establish what was counted. If reports count confirmations, apply the reconstruction below to confirmations. What would establish coverage of actual membership? For two exact breakdowns of one finite inventory, check that each candidate occurs in exactly one group in each breakdown. Both reports must count the same yes-or-no result for that candidate over the same interval. Subtract each known contribution from both totals that include it. A group with one candidate left settles that candidate. Repeat from either grouping.

If this stops early, use [C.29.1 §4.4.1.1](https://fpf.tools/C.29.1:4.4.1.1) to construct a membership assignment consistent with the totals, or locate an inconsistency. Which candidates can exchange places while keeping every total fixed? A name is settled if it belongs in every admissible assignment or in none. For a new selection, look at how many of the qualifying candidates fall inside it. Exchanging two names can preserve this count. Check any further restrictions on who can qualify together before relying on an exchange. C.29.1 §4.4.1.1 also derives which individual results to keep **before** seeing the totals, when the choice must work for every possible report. See [§9.1](https://fpf.tools/C.3.2:9.1) for what the totals can settle about a selected group.

