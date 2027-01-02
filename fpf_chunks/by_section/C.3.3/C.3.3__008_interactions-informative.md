---
chunk_kind: "child"
pattern_id: "C.3.3"
pattern_title: "KindBridge and CL^k — Correspondence between Distinct Kinds"
section_id: "C.3.3:7"
section_title: "Interactions (informative)"
source_path: "FPF-Spec.md"
output_path: "by_section/C.3.3/C.3.3__008_interactions-informative.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.3.3 — KindBridge and CL^k — Correspondence between Distinct Kinds"
  - "C.3.3:7 — Interactions (informative)"
line_start: 63830
line_end: 63863
dependencies:
  - "A.2.6"
  - "A.6.REL"
  - "C.2.1"
  - "C.2.2"
  - "C.3.1"
  - "C.3.2"
  - "F.9"
keywords:
---

### C.3.3:7 - Interactions (informative)

#### C.3.3:7.1 - With Scope and Sense Relations

A receiving use may need none, one, or several independent relations:

- an A.2.6 scope relation when the claim's admitted extent is translated or compared;
- a C.3.3 `KindBridge` when two distinct kinds are directionally related; and
- an F.9 relation when distinct local senses are related for a bounded use.

Open only the channels the receiving claim consumes. Keep their definedness, losses, and R consequences separate.

#### C.3.3:7.2 - With Receiving Classification

For a named candidate apply KB-04 under the receiving `KindSignature`. Author a new signature separately if the mapping calls for one.

**Who else could qualify?** Which members of the receiving kind could the supplier miss? Find out how each needed candidate could reach you (C.3 §5). Suppose the supplier only releases whole groups. If there is one partition, request each group that could contain a required case. With two partitions, you may be able to pay less.

* There are finitely many batches. Each case belongs to one row and one column. Its record comes with either batch and bears the same identity in both. These are the only sources. You must obtain every required record. Choose once, before learning which cases occur. All requests can be met together at fixed additive nonnegative fees.
* Mark each crossing where a required case can occur, even if some cannot occur together. Request rows and columns covering every mark, counting duplicate deliveries once. An uncovered mark allows a missing case. Establish that the source itself would receive the case.
* For equal fees use [matching and cover](https://fpf.tools/C.39.SMS:4.3.3). For unequal fees use the [minimum cut in C.40 §4.11.2](https://fpf.tools/C.40:4.11.2). Give each source-to-row and column-to-sink arrow capacity equal to its fee. At each mark draw a row-to-column arrow of capacity greater than all fees combined. **Buy rows on the sink side and columns on the source side.** A row-to-column arrow crosses forward exactly at a missed mark. Buying all rows costs less than one such arrow. Thus every minimum cut gives a cheapest cover and every cover yields a cut at its price.

**What if we do not know all the crossings?** Start with those shown possible, even in different admissible situations. Find a cheapest cover for those marks. Its price is a lower bound. Try to construct a required case with both groups unbought. If successful, add that mark and choose again before ordering. Each return adds a new crossing. Ruling out all such cases proves optimality. An unsuccessful search alone leaves it open. For a sufficient order cover the known marks and all crossings still in doubt. If its price meets the lower bound, stop. If the least price is required, close any gap or report it. For optional inquiry, compare its burden with the saving still possible.

If a source cannot supply a missing candidate at all, change where you look or what you can generate (C.40 §§4.2.1, 4.11). If only counts are available, [C.3.2 §7](https://fpf.tools/C.3.2:7) examines what can still be inferred. Inferring membership cannot meet an order for an original record.

#### C.3.3:7.3 - With Kind-use Adaptations

For the same kind, select the receiving C.3.4 declaration. When it is applied to a candidate, establish the result under its constraints using KB-04. For distinct kinds, recover the obtaining `KindBridge`, its assertion, the receiving adaptation declaration, and any correspondence needed for differences in constraints or bindings. Check what the source adaptation result warrants under those conditions.

#### C.3.3:7.4 - With Guards

A typed receiving guard first determines whether the same kind continues or a distinct-kind bridge is current. When the guard's use is candidate-bearing, it checks receiving admissibility and, when admissible, the judgment under the receiving criterion. It independently checks any scope or sense relation the claim consumes and applies only justified consequences to R. `not-applicable`, `unknown`, absent bridge, and guard refusal remain different results.

