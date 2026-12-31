---
chunk_kind: "child"
pattern_id: "C.32.ACE"
pattern_title: "Architecture Characteristic Eval Programs"
section_id: "C.32.ACE:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/C.32.ACE/C.32.ACE__012_sota-echoing.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "C.32.ACE — Architecture Characteristic Eval Programs"
  - "C.32.ACE:11 — SoTA-Echoing"
line_start: 90105
line_end: 90122
dependencies:
  - "A.10"
  - "A.15.1"
  - "A.15.2"
  - "A.19"
  - "A.19.CPM"
  - "A.2.6"
  - "A.3.1"
  - "A.3.2"
  - "A.6.1"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.16.P"
  - "C.25"
  - "C.32"
  - "C.32.ACS"
  - "C.32.HCS"
  - "C.32.MLAO"
  - "C.32.PAD"
  - "E.13"
  - "E.22"
  - "E.23"
  - "G.5"
keywords:
  - "architectural fitness functions"
  - "architecture-characteristic eval program"
  - "comparison input"
  - "current-architecture evaluation"
  - "eval result"
  - "measurement boundary"
  - "missing-data policy"
  - "monitoring"
  - "parity frame"
  - "proxy risk"
---

### C.32.ACE:11 - SoTA-Echoing

**How can a team notice a loss while it can still revise the design?** Compare checking the arrangement with observing the consequence it was meant to secure. Each can reveal a failure the other misses.

| Source to inspect | Why this source is load-bearing here | Transfer into ACE | Blocked overread |
|---|---|---|---|
| Anatoly Levenchuk, *A Mistake Is Not an Alternative!* (Russian seminar, 22 March 2026), slides 3–4 and 10 | Distinguish a variant, its prototype, admission to comparison, allocation of resources and the choice for implementation. Separate comparing alternatives from looking for errors. | Use §4 to state what the comparison should yield. Retain what a losing design taught us (§5). | One test can settle a stated question. Losing a comparison alone establishes neither a violation nor unplanned rework. |
| Ford, Parsons, Kua and Sadalage, `Building Evolutionary Architectures`, 2nd ed. (`https://www.oreilly.com/library/view/building-evolutionary-architectures/9781492097532/`), [fitness function-driven development](https://www.thoughtworks.com/en-gb/insights/articles/fitness-function-driven-development) and Levenchuk, *Systems Engineering* (R8), ch. 5 | Fitness functions let designers evaluate an architectural aim as the system changes. R8 considers a narrowing margin while performance is still acceptable, a departure from the design and a mistaken prediction. | Adopt evaluation alongside functional tests. In §4 steps 6–9, investigate a threatened loss in time and distinguish its possible causes before choosing a repair. | A loss need not identify a unique cause. Recheck the use and the measurement. |
| [Shopify’s app rewrite](https://shopify.engineering/shopify-app-rebuild) | The team checks its rules for cross-platform consistency in continuous integration and can test the same merchant activity on both platforms. | Adapt the two questions in §§4–5. A check on structure can expose a departure early. Exercise the operation too where the expected performance remains uncertain. | Matching implementations can share a defect. |
| [Shopify, enforcing modularity with Packwerk](https://shopify.engineering/enforcing-modularity-rails-apps-packwerk), [Packwerk limitations](https://github.com/Shopify/packwerk#limitations) and [ArchUnit §8.6](https://www.archunit.org/userguide/html/000_Index.html#_freezing_arch_rules) | Shopify records existing exceptions and checks new references. ArchUnit can forget repaired violations so a recurrence is reported. | In §§4–5 compare each violation with the exceptions that still cover it. | Check what the analyser recognises. Packwerk follows static constant references. That leaves method calls through objects passed at runtime outside its check. |
| [Netflix, Safe Updates of Client Applications](https://netflixtechblog.com/safe-updates-of-client-applications-at-netflix-1d01c71a930c) | During a staged app store rollout Netflix matched comparison devices to profiles of devices receiving the update. | In §4 steps 4 and 6 check which devices entered each group, when and under what conditions. Live comparisons take time and expose users to change. | Concurrent observation and matching on selected features can leave other consequential differences. |
| `Software Architecture Metrics` (`https://www.oreilly.com/library/view/software-architecture-metrics/9781098112226/`) | Practitioner source for metric categories and governance practice after quality goals are named. | Carry metric-cadence distinctions as eval-program fields, not as criteria rows. | A metric, dashboard, rank, or score is not a project criterion, selected architecture, or architecture decision. |
| Ford, Richards, Sadalage, and Dehghani, `Software Architecture: The Hard Parts` (`https://www.oreilly.com/library/view/software-architecture-the/9781492086888/`) | Mature practitioner source for objective definitions, trade-off analysis, and least-worst choices under competing characteristics. | Require declared criteria and the protection needed for material counter-losses before synthesis, comparison or selection relies on eval results. | A better reading or rank does not authorize comparison, selection, choice, G.5 selected-set result declaration, actual publication, or decision by itself. |
| Goodhart and proxy-risk line, plus current FPF `E.13` | Optimized proxies can detach from the declared architecture concern. | Keep proxy repair in E.13 while ACE records the risk before result use. | An eval result cannot replace the declared architecture concern. |
| Current FPF `C.16`, `C.25`, `E.23`, `A.19.CPM`, `A.19.SelectorMechanism`, `G.5`, `E.17`, `E.24.PUB`, and `C.11` | Existing patterns for the next questions for measurement, Q-Bundles, repeated improvement, comparison, selection, selected-set result declaration, publication, and local choice. | Keep ACE as the eval-program framing and typed-result dispatch boundary. | ACE does not validate measurement, define every eval result, define Q-Bundles, compare, select, declare a selected-set result under G.5, publish it to an audience, choose, or decide. |

**Reopen the comparison** if a new use, change in traffic or way of observing can invalidate the inference, or if a source revision changes the practice relied on. An earlier, cheaper check can replace a later one if it warrants the same conclusion under the conditions that matter and the later check is not itself required.

