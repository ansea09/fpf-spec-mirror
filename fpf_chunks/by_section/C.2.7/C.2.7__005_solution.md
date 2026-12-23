---
chunk_kind: "child"
pattern_id: "C.2.7"
pattern_title: "LanguageStateRepresentationFactorBundle — How Is the Representation Organized?"
section_id: "C.2.7:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.2.7/C.2.7__005_solution.md"
commit_sha: "c908946d226420652e76fedf91c15df0fa47c439"
heading_path:
  - "C.2.7 — LanguageStateRepresentationFactorBundle — How Is the Representation Organized?"
  - "C.2.7:4 — Solution"
line_start: 57963
line_end: 58011
dependencies:
  - "A.16"
  - "A.16.0"
  - "A.16.1"
  - "A.18"
  - "A.19"
  - "B.4.1"
  - "B.5.2.0"
  - "C.2.2a"
  - "C.2.6"
  - "C.2.8"
  - "C.2.LS"
  - "F.9"
  - "F.9.1"
keywords:
  - "factor bundle"
  - "locality"
  - "representation factors"
  - "representation organization"
  - "sparsity"
  - "symbolicity"
---

### C.2.7:4 - Solution
Keep the factors of `LanguageStateRepresentationFactorBundle` separate. A local alias such as `EncodingBasis` shall identify the factors and readings it summarizes.

#### C.2.7:4.0a - Factors and their readings

Each factor has its own Characteristic and Scale, bound in the chart under A.18/A.19. Distinguish the representation being assessed from its factor readings and the form in which you publish them.

#### C.2.7:4.1 - Minimal factor readings
| Factor | Question it answers | Typical values |
|---|---|---|
| `LocalityDistribution` | Which units distinguish the represented value on the declared encoding basis? Are you given an active address or reading preselected units? What combination suffices? | local / mixed / distributed |
| `Sparsity` | What share of the declared units is active or used for the value being represented? | sparse / mixed / dense |
| `Symbolicity` | How explicit are the symbolic structures and tokens? | symbolic / mixed / subsymbolic |

Before comparing factors, identify the representation and the units being described. A model-side code and its written summary need not have the same factors.

For example, four lights can represent four states with one light on. Eight lights can represent 28 states with a different pair on for each state. The active fractions agree, `1/4 = 2/8`. Neither sets a universal sparsity threshold. One active address identifies the first code’s state. One fixed light read as off leaves three states open. In the second code you need both active addresses or equivalent information. Yet if you route alarms with light 2 on to one queue and all others to another, reading light 2 alone suffices. **Locality for which distinction?**

The list `{2,7}` and the vector `[0,1,0,0,0,0,1,0]` express the same pair. If decoder D1 assigns that pair to S and D2 assigns it to T, the interpretation changes even with the same list. Preserve access to the unit order and applicable decoder. Rewriting the vector as a list leaves the underlying code and its factors intact. Counting written marks would change the comparison.

##### C.2.7:4.1.1 - Why begin with these factors?

The three questions separate where to look, how many units are active and what rules give symbols their meaning. Use only the factors that matter (§16.1). They can vary separately without being statistically independent. To compare reconstruction errors, robustness or effects of interventions use the corresponding Characteristics directly. Add a factor under §4.3 if a further property of the representation matters.

##### C.2.7:4.1.2 - Which positions must we record before we know the rule?

The designer can wire a fixed selection of lights to a recorder. Later the operator will choose a routing rule. Which positions let the operator apply **any of the proposed rules** to a past alarm? Count exact on/off readings. Assume every set of *k* lights among *n* can occur, exactly *k* are on in each snapshot and there is no other source.

Each rule asks whether at least *h* lights are on in a specified set *S*, for a whole number *h*. For *r* positions in *S*, the count ranges from `max(0, k + r − n)` to `min(k, r)`. At most `n − r` lights can be on outside. Ignore rules with constant answers.

**Start with all positions together. For each remaining rule split each group into positions inside and outside its set. With free wiring, leave a largest final group unrecorded.** If its size is *b*, wire the other `n − b` positions. Subtract their active count from *k*. This gives the count in the omitted group, which each rule includes in full or ignores. The splits take at most one membership test per position per rule. Verify that the chosen positions can be read together.

**Could fewer readings suffice?** Suppose two omitted positions fell on opposite sides of a split. Turn on `h − 1` other lights inside that set and `k − h` others outside. The count bounds for a nonconstant rule ensure room on both sides. Turn on either omitted light. The recordings agree and the routes differ. So all omitted positions must belong to one group. Under wiring restrictions omit as many positions in one group as possible subject to reading all others together. If no such wiring exists, the requested coverage is impossible. A feasible wiring attaining `n − b` is already optimal.

With free wiring, if the designer learns the rule before wiring, a single nonconstant test splits the positions into just two groups. Record the smaller, using `min(r, n − r)` positions. To be equipped for whichever test comes first, allow the largest such minimum if you can choose the wiring then. Constant answers cost no readings.

For the pair code, take “any light in 1–4” and “any light in 3–6”. Either rule known in advance needs four fixed positions. Together they split the panel into four pairs. Record, for instance, positions 1–6. **Six** are necessary even though only two lights are on. If the supplier can instead send both active addresses, the operator can also try a rule outside this family. That changes the operation at the source. Compare its cost and availability before changing the recorder.

The supplier might send just the two verdicts. Together they tell us whether any light in 1–6 was on. Can we tell whether light 1 was on? A negative first answer rules it out. But “yes, no” fits both `{1,7}` and `{2,7}`.

**Can I change the rule after recording individual positions?** For the same code a new nonconstant threshold works on *all* recordings exactly when its set keeps the omitted positions together. Splitting 7 from 8 can lose an answer. Yet on one recording you may know both are off. Let *b* now count the positions actually omitted and *m* those lit among them. If the new set contains *u* omitted positions, add between `max(0, m + u − b)` and `min(m,u)` to the observed count inside the set. Both ends are possible by filling outside or inside first. If the answers agree, use that answer. Otherwise the recording leaves this case open.

#### C.2.7:4.2 - Non-collapse rules

Representation organization, articulation and closure are assessed under their own Characteristics; source and use claims retain their direct predicates. A distributed code can be computed from an identified trace; a symbolic note can leave its meaning unclear; a sparse representation can express a claim that remains open. Assess each relevant facet on its own grounds. The representation factors alone establish neither evidence for the claim nor permission to act on it.

#### C.2.7:4.3 - Extension rule
Authors may add extra local representation factors only if the extension is published as a factor addition rather than as a new master factor that erases the core factor bundle.

