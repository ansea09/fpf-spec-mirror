---
chunk_kind: "child"
pattern_id: "C.3.3"
pattern_title: "KindBridge and CL^k — Correspondence between Distinct Kinds"
section_id: "C.3.3:8"
section_title: "Authoring, Review & Rating Guidance (informative)"
source_path: "FPF-Spec.md"
output_path: "by_section/C.3.3/C.3.3__009_authoring-review-rating-guidance-informative.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.3.3 — KindBridge and CL^k — Correspondence between Distinct Kinds"
  - "C.3.3:8 — Authoring, Review & Rating Guidance (informative)"
line_start: 63401
line_end: 63424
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

### C.3.3:8 - Authoring, Review & Rating Guidance (informative)

#### C.3.3:8.1 - Authoring a KindBridge assertion

* Compare kind definitions first (§5). For distinct kinds prefer a suitable existing target. Author a needed new declaration before asserting the bridge.
* Name the relevant standards, editions and environmental conditions. Give the direction, the properties preserved, relaxed or lost and the order facts needed. Mark unresolved order claims `unknown`.
* Say what the loss changes. For example, “The catalogue groups electric vehicles with combustion vehicles. The import also drops battery readings, so we can no longer select by battery health from these data.”
* Show which target condition follows from which source facts. Justify any required `CL^k` against the chosen anchors using preserved properties and actual losses.

#### C.3.3:8.2 - Review prompts

1. **Identity checked first?** Same kind reused without a bridge, or two distinct kinds and the obtaining correspondence shown? Add Scope or F.9 relations only when the receiving use consumes them.
2. **Check the order claims.** Any `⊑` inversions? Collapses disclosed?
3. **Is the `CL^k` rating supported?** When rated, can you recover it from the anchors and the stated losses (§8.3)?
4. **Loss consequences clear?** Could two cases need different answers and give the same information after transfer (§6.4)? Could a required case be missing altogether (§7.2)? Do the losses change the justified inference, require more grounds or leave the intended use adequate?
5. **Definedness area clear?** Outside it, does the guard decline this bridge use while preserving the independent classification result?
6. **Reliance consequence justified?** Any numerical change to R needs its receiving model; F and G remain unchanged.

#### C.3.3:8.3 - Rating `CL^k` (rules of thumb)

* **High.** Equivalent signatures for the use, possibly up to isomorphism. Required order preserved, losses cosmetic.
* **Medium.** Some invariants relaxed or lost, some subkinds collapsed, required order facts preserved.
* **Low.** Properties diverge, order lost or only names match. A bare match of names still needs a correspondence predicate that holds (KB-01). Narrow the use or repair the correspondence if needed. For a numerical effect on R apply KB-09 and the receiving model (C.2.2, B.3).

