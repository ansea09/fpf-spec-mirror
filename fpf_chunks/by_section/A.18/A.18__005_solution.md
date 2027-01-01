---
chunk_kind: "child"
pattern_id: "A.18"
pattern_title: "CSLC in Kernel (Characteristic ⟷ Scale ⟷ Level ⟷ Coordinate) (A.CSLC‑KERNEL)"
section_id: "A.18:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/A.18/A.18__005_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "A.18 — CSLC in Kernel (Characteristic ⟷ Scale ⟷ Level ⟷ Coordinate) (A.CSLC‑KERNEL)"
  - "A.18:4 — Solution"
line_start: 40635
line_end: 40684
dependencies:
  - "A.17"
  - "A.19"
  - "A.19.CHR"
  - "A.19.CN"
  - "B.3"
  - "C.16"
  - "G.0"
keywords:
  - "CSLC"
  - "Characteristic"
  - "Coordinate"
  - "Level"
  - "Scale"
  - "lawful comparability"
  - "measurement interpretability"
  - "no illegal averaging"
  - "one-characteristic-one-scale rule"
  - "ordinal vs cardinal scale"
  - "scale order"
  - "use-dependent preference"
---

### A.18:4 - Solution

**Bind each measurement template to one Characteristic and one Scale.** A Coordinate is one value on that Scale; a named Level is optional when the Scale supplies discrete categories or tiers. A performed measurement may attribute one value or a set of values, with uncertainty and measurement conditions under C.16. CSLC types those values; it does not require every observation to determine one Coordinate.

> **Exactly one Characteristic + exactly one Scale; each reported Coordinate belongs to that Scale, with an optional named Level.**

The parts of this clause are defined as follows:

- **Characteristic:** the aspect being measured, such as Distance, Temperature or a defined quality or reliability aspect. It answers “What are we measuring?”

-   **Scale:** the organized set of possible values that the Characteristic can take, including the type of scale (_nominal_, _ordinal_, _interval_, or _ratio_), the measurement **Unit** (if applicable), and any bounds or structure. The Scale defines “_How are values represented, and which operations does the Scale permit?_” – e.g. “meters on a linear scale from 0 up to 1000” or “ratings 1 through 5 with ordering only”.

- **Coordinate:** one value in the declared Scale's value domain, numeric or categorical. A measurement result may attribute one Coordinate or a set of admissible Coordinates to its subject; C.16 supplies the model, uncertainty and conditions for that attribution. Examples of Coordinates are 7.4 on a meter Scale or Expert on the declared expertise Scale.

- **Level (optional):** a named tier or category within a Scale, such as _Low, Medium, High_ on an ordinal Scale. When a continuous measurement is categorized, define the category boundaries; an uncategorized continuous Scale needs no Level labels.

Keep distinct reported Characteristics in separate templates. A quantity calculation or ScoringMethod may combine input values under §4.2; keep each reported output's Characteristic, Scale and governing relation recoverable.



#### A.18:4.1 - Characteristic-space support must stay declared

When a comparison uses a declared space, make the subject kind and CharacteristicSpace recoverable. Use `SpaceRef` when its identity matters. Different questions about the same subjects may use different spaces; a shared display or atlas label does not determine which one applies.

Trace what you can vary during the search, how each proposal is described and what implementing it can produce. Two settings in a search can generate the same instructions. The same instructions can in turn give different results on different machines. Keep the spaces of search settings, representations and outcomes distinct where the difference matters. Use the space the question calls for. Use `OutcomeMapRef` only when the receiving use needs a declared map from a set result into an outcome or effect space. Identify that source result and target space together; the map supplements the view's interpretation rather than selecting a universal space for it.

#### A.18:4.2 - Scale order, preference and calculation

For a magnitude comparison, interpret values under the Characteristic and Scale, including the meaning of their order and units. To guarantee an order despite uncertainty, establish that jointly possible values exist and that the order holds across them. For a probabilistic claim retain its basis and coverage. A bound may suffice. Linked errors may settle the order even when marginal ranges overlap ([C.16.IR §4.3](https://fpf.tools/C.16.IR:4.3)). To infer the probability of a joint outcome, keep the conditions common and [bound the overlap](https://fpf.tools/A.9:4.1) before relying on a particular dependence. For a judgement about which value is better, state the preference for that use: higher, lower, a target or range, or another declared rule. A nominal Scale supplies labels without an intrinsic order; a receiving use can still express a preference among them. A descriptive measurement needs no preferred direction.

A mathematical relation can combine quantities into another quantity, as a measurement model does in C.16. Identify that relation, its conditions and the Scale of the resulting quantity. A unit conversion expresses the same quantity on another compatible Scale. A ScoringMethod instead supplies a Score for a declared evaluation and follows A.17-R7's preference rule. For example, for an ohmic resistor under fixed conditions, resistance times current gives voltage. Ranking designs by cost and reliability requires a choice of preference.

An evaluation across characteristics can compare alternatives on each characteristic in its own Scale. Under a Pareto rule, an alternative that costs less but has lower reliability can be incomparable with the other. That result answers a dominance question directly. If the evaluation instead calls for a combined Score, the ScoringMethod declares how the inputs determine it, its Scale and its output range. Specify finite bounds when the method or receiving use requires boundedness (A.19.USCM).

**Could recoding ranks reverse a comparison of averages?** For two nonempty groups of ratings on the same finite ordinal Scale, compare the fractions above each cut between successive ranks. Build each code from the lowest one by adding the gaps it takes to reach that rank. In the group total, the lowest code counts once per rating. Each gap counts once per rating above its cut. Dividing by the group size gives the lowest code plus the sum of those gaps multiplied by their respective fractions. If different groups lead at different cuts, widen the gap at either such cut until the group leading there has the higher mean. Every rank stays in order. If one group matches or exceeds the other at every cut, no strictly increasing coding can put its mean below the other. The comparison can thus have an ordinal basis even when the numerical difference does not.

**Would the conclusion survive a change of units or origin?** Write the rule in the new values. Under one conversion `y = ax + b`, with `a > 0`, a weighted sum becomes `Σ wᵢ yᵢ = a Σ wᵢ xᵢ + b Σ wᵢ`. For the difference of two readings the weights are 1 and −1, so the shift cancels. A mean with weights summing to one converts like a single reading. Two weighted sums with the same total weight keep their order. With different totals, the shift can change it. A ratio of readings generally changes with the origin. Use these facts where the quantity and operation are defined. For a score tied to particular numbers, [convert its inputs back or adapt the rule](https://fpf.tools/C.16:5.6).

On the Celsius scale, 30 °C exceeds 20 °C by 10 °C. In kelvins the difference is 10 K. The numerical ratio changes from 30/20 to 303.15/293.15 because the Celsius zero is conventional. A reference to temperature in conversation can concern the quantity or its value. Name the scale when the allowable calculation depends on it. For a partially ordered set of values, say which pairs can be compared. C.29.PO distinguishes a pair known to be incomparable from a comparison still open. An interval or band can contain values that matter differently to the user. Part–whole relations can also order assemblies without measuring them.

#### A.18:4.3 - Preserve value meaning through change

A Scale is identified by its interpreted values and their domain, the equality or order structure it supplies, and, where applicable, its unit, reference and origin. A label or numeral alone supplies none of these. A Level denotes a value or declared category within that Scale; changing its spelling can preserve the Level, while moving a category boundary changes what it denotes. A Coordinate is a value of that Scale, not an independently measured object or the content that attributes the value to a subject. Keep the declared Scale recoverable when writing, comparing or passing Coordinates.

A measurement unit is an adopted reference for expressing quantities of the applicable kind. Its symbol is a representation of that reference. A change of unit can preserve the quantity through an established conversion while changing the Scale-specific Coordinate; an unchanged symbol does not establish that the unit, quantity kind or Scale is the same. A changed measurement model or calibration can change the attributed result without changing the Scale. Recover which interpretation or assertion changed before revising a dependent calculation.

For a proposed replacement, establish the required correspondence of Characteristics and Scales, then apply the conversion or evaluation rule used by the receiver. Being a Coordinate on some Scale is insufficient for filling a position on another Scale. Where no classification decision is needed, this declaration and correspondence suffice; recurring typed receivers can use the content and space ranges in C.16:5.5.1 and A.19:5.1.1.1. Membership in those ranges does not establish comparability or authorize arithmetic.

**Which boundaries must stay?** For an ordered report, try merging adjacent bands. For each possible combination of other evidence, check for an answer the recipient can use throughout the part of the merged band still possible on that evidence. For an exact report, the answer must be the same throughout that part. If none works, reject that merger. You may still be able to move the boundary. For several uses, [derive the fewest consecutive bands](https://fpf.tools/C.29.1:4.4) from what each recipient must establish or decide. Check which band the actual measurement can establish. A reading that straddles a boundary can leave the action settled even when the Level is uncertain.

