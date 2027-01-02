---
chunk_kind: "child"
pattern_id: "F.3"
pattern_title: "Source-Local Sense Clustering"
section_id: "F.3:6"
section_title: "Solution — how to think about clustering"
source_path: "FPF-Spec.md"
output_path: "by_section/F.3/F.3__007_solution-how-to-think-about-clustering.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "F.3 — Source-Local Sense Clustering"
  - "F.3:6 — Solution — how to think about clustering"
line_start: 149706
line_end: 149739
dependencies:
  - "A.11"
  - "A.7"
  - "E.10.D1"
  - "F.1"
  - "F.17"
  - "F.2"
  - "F.4"
  - "F.7"
  - "F.8"
  - "F.9"
keywords:
  - "LocalSenseClaim"
  - "alias consolidation"
  - "counterexample"
  - "effective ReferenceScheme"
  - "optional SchemeSenseCell"
  - "source expression"
---

### F.3:6 - Solution — how to think about clustering

#### F.3:6.1 - Consolidate aliases supported by source usage

If spelling variants, abbreviations, or explicit synonyms are interchangeable in the relevant passages and do not change a conclusion, let one LocalSenseClaim cover them.

*Example:* ITIL’s *service-level objective* and *SLO* may support one local claim when the cited edition uses them interchangeably.

#### F.3:6.2 - Split incompatible argument patterns

Find what the source asserts about the item and what it relates to. This can include what someone can do with it or what it can do. Identify the part each participant plays and try a participant from one passage in that place in the other. Check what kind of participant the source requires there (§9). Split when the required roles, kinds or uses in the source’s propositions differ materially. Changing only the participant need not change the meaning.

For the difference between what a symbol depicts and what a practitioner can do to the symbol, see §12.1. For two names of one class, see §12.2.

#### F.3:6.3 - Split divergent entailments

Hold the facts and other premises fixed. Split if the expression itself requires an occurrence in one passage and a design or capability in another. If the difference follows from the surrounding predicates, check whether the same meaning works in both (§6.4).

*Example:* a PROV *activity* is a time-bounded occurrence; that claim does not describe a static algorithmic capability.

#### F.3:6.4 - Prefer the coarsest adequate partition

Merge candidates when the recovered source uses establish that they are interchangeable for the receiving question and preserve every relevant conclusion. A failed attempt to find a distinction is insufficient when the source basis is too weak to decide. State which comparison remains unresolved. Test the proposed grouping across all the uses it would cover. If it admits a counterexample, narrow the claim or split the uses where the source supports distinct meanings.

Two distinct meanings can support the same action today. Ask whether, under the source’s own rules, one expression could correctly occupy the other’s place in the claim. Keep the participants, occasion and other arguments the same on both readings. Vary the facts as the source allows. Can the answers come apart? Try changing one quantity while keeping the other fixed (§12.3). If they have to change together, use the rule that connects them. It may preserve equality only at particular values. A difference due solely to applying the same expression to different arguments leaves its meaning intact.

#### F.3:6.5 - Keep labels honest

When the receiving use needs an additional label, keep the Tech designation in the source’s idiom. Add a Plain designation for a stated didactic use, explaining the same claim. Neither label is the value being described, and neither may widen the claim.

#### F.3:6.6 - Address only when needed

Ordinary prose may cite the source, expression, and claim directly. Create an F.17 cell when reuse, comparison or traceability needs a stable address for the local meaning.

