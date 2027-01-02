---
chunk_kind: "child"
pattern_id: "C.2.7"
pattern_title: "LanguageStateRepresentationFactorBundle — How Is the Representation Organized?"
section_id: "C.2.7:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.2.7/C.2.7__005_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.2.7 — LanguageStateRepresentationFactorBundle — How Is the Representation Organized?"
  - "C.2.7:4 — Solution"
line_start: 62270
line_end: 62312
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

**Which units carry the distinction?** If you need an exact answer about the cases represented, could two cases requiring different answers yield the very same codeword? If so, even a complete reading alone will fail. When devising a code for specified rules, group the cases by the answers those rules require. Try giving each group a distinguishable signal the sender can produce from the information available. Check what can actually be read. For the following test fix the code, unit order and decoder. Suppose the recipient must recover one specified function of the codeword from exact readings at preselected positions alone. Take any two admissible codewords that require different answers. Mark the positions where they differ. The selection must include at least one marked position for every such pair. This suffices too. Among codewords matching the readings, all then give the same answer. To prepare for several rules, include a pair whenever any one of the rules distinguishes it. If the source reports active addresses instead, compare what those messages distinguish. Finding an active unit and reading a preselected unit are different operations.

For a binary code with exactly *k* active units among *n* positions, the active fraction `k/n` says how many units are on. The pair test says where to look. To call the code sparse, state the local criterion. To interpret a symbolic report, identify what the symbols designate and how the decoder uses their combination. Apply these judgements to the representation being compared. A list of active positions and a full vector can describe the same code even when their written lengths differ. If the source chooses which active address to send, compare the codewords compatible with its selection rule. The choice itself can reveal more than the state of that one position ([§5](https://fpf.tools/C.2.7:5)).

##### C.2.7:4.1.1 - Why begin with these factors?

The three questions separate where to look, how many units are active and what rules give symbols their meaning. Use only the factors that matter (§16.1). They can vary separately without being statistically independent. To compare reconstruction errors, robustness or effects of interventions use the corresponding Characteristics directly. Add a factor under §4.3 if a further property of the representation matters.

##### C.2.7:4.1.2 - Which positions must we record before we know the rule?

Choose a fixed set of binary positions to record before a decision rule is selected. **How few positions will support every proposed rule on every admissible input?** Assume exactly *k* of the *n* positions are active, that every such combination is possible, that position readings are exact and that no other information about this input will be available.

Each rule asks whether at least *h* positions are active in a specified set *S*, for an integer *h*. Write *r* for the size of *S*. Its active count ranges from `max(0, k + r − n)` to `min(k, r)`. Fill the outside positions first to reach the lower end, the inside ones first for the upper. Ignore rules with constant answers.

**Start with all positions together. For each remaining rule split each group into positions inside and outside its set. With unrestricted selection, leave a largest final group unrecorded.** If its size is *b*, record the other `n − b` positions. Subtract their active count from *k*. This gives the count in the omitted group, which each rule includes in full or ignores. The splits take at most one membership test per position per rule. Verify that the chosen positions can be read together.

**Could fewer readings suffice?** Suppose two omitted positions fell on opposite sides of a split. Activate `h − 1` other positions inside that set and `k − h` others outside. Nonconstant means `max(0, k + r − n) < h ≤ min(k, r)`, so these counts fit even with the two positions set aside. Activate either omitted position. The recordings agree and the decisions differ. All omitted positions must therefore belong to one group. Any feasible selection of `n − b` positions meeting the rules is optimal. With access restrictions omit as many positions in one group as possible subject to reading all others together. If no such selection exists, the requested coverage is impossible.

**What if we learn the rule first?** With unrestricted access, a single nonconstant test splits the positions into just two groups. Record the smaller, using `min(r, n − r)` positions. If we can select positions after learning which test is required, the largest of these minima suffices and the most demanding test requires it. Constant answers need no readings.

**Can I change the rule after recording individual positions?** Under the same assumptions the split argument applies to any new nonconstant threshold. We can guarantee its verdict exactly when its set keeps all omitted positions together. For one recording we may know more. Let *b* count the positions omitted and *m* those active among them, found by subtraction from *k*. If the new set contains *u* omitted positions, add between `max(0, m + u − b)` and `min(m,u)` to the observed count inside the set. Both ends are possible by filling outside or inside first. If the answers agree, use that answer. Otherwise the recording leaves this case open. To compare the cost of recording fixed positions with that of receiving an answer from the supplier, [check what the supplier must observe and transmit](https://fpf.tools/C.2.7:5).

#### C.2.7:4.2 - Non-collapse rules

Representation organization, articulation and closure are assessed under their own Characteristics; source and use claims retain their direct predicates. A distributed code can be computed from an identified trace; a symbolic note can leave its meaning unclear; a sparse representation can express a claim that remains open. Assess each relevant facet on its own grounds. The representation factors alone establish neither evidence for the claim nor permission to act on it.

#### C.2.7:4.3 - Extension rule
Authors may add extra local representation factors only if the extension is published as a factor addition rather than as a new master factor that erases the core factor bundle.

