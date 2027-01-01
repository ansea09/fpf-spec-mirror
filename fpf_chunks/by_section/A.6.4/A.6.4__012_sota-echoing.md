---
chunk_kind: "child"
pattern_id: "A.6.4"
pattern_title: "EntityOfConcern Retargeting: Judge a Bounded Use Across Different Entities"
section_id: "A.6.4:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.4/A.6.4__012_sota-echoing.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "A.6.4 — EntityOfConcern Retargeting: Judge a Bounded Use Across Different Entities"
  - "A.6.4:11 — SoTA-Echoing"
line_start: 24916
line_end: 24930
dependencies:
  - "A.10"
  - "A.15"
  - "A.20"
  - "A.6.0"
  - "A.6.1"
  - "A.6.2"
  - "A.6.3"
  - "A.6.3.RT"
  - "A.6.5"
  - "A.7"
  - "B.3"
  - "C.2"
  - "C.2.1"
  - "C.29"
  - "C.29.PO"
  - "C.3"
  - "E.10.D2"
  - "E.17"
  - "E.24.PUB"
  - "F.9"
keywords:
---

### A.6.4:11 - SoTA-Echoing

**Practice question.** How can a transformation definition, its execution and a correctness claim remain separate, and which independent test establishes that the source and receiving epistemes concern different entities?

| Source or practice | Contribution | Limit |
| --- | --- | --- |
| [Zhao et al., *KBX: Verified Model Synchronization via Formal Bidirectional Transformation* (2024)](https://arxiv.org/abs/2404.18771) | KBX separates formal bidirectional-transformation definitions, generation of a synchronizer, and consistency verification. | This supports the declaration, application, and use-claim split. KBX synchronizes models; it does not decide FPF EntityOfConcern identity or make one bounded use sound. |
| [He and Zan, *BIT: A template-based approach to incremental and bidirectional model-to-text transformation* (2024)](https://doi.org/10.1016/j.jss.2024.112148) | BIT distinguishes a usable surface language, a formally defined core, executable printer/parser behavior, round-trip properties, and empirical cases. | This supports keeping readable first use, formal declaration, execution, and well-behavedness evidence distinct. BIT's model/text synchronization does not decide whether two FPF epistemes concern different entities. |
| [Abadi and Lamport, *The Existence of Refinement Mappings* (1991), §2.4, R1–R4](https://lamport.azurewebsites.net/pubs/abadi-existence.pdf#page=17) | Preserve observations, initial states and permitted steps. Check progress conditions on whole behaviours. | ER-6 adapts this proof direction. A local match can leave progress open. |
| [Howard et al., *Smart Casual Verification of the Confidential Consortium Framework* (2025), §6.2](https://www.microsoft.com/en-us/research/uploads/prod/2024/07/nsdi25spring-final392.pdf#page=7) | Check whether an implementation trace is consistent with at least one behaviour of the specification. | A matching behaviour leaves open what an incomplete trace omitted and what other executions could do. |
| FPF C.2.1, C.29, and A.6.3.RT | C.2.1 identifies each episteme and EntityOfConcern; C.29 bounds the mathematical lens; A.6.3.RT handles representation change with preserved EntityOfConcern. | These are the direct identity and routing rules. |
| Fibrations, cospans, Fourier transforms, and data/model mappings | These provide mathematical lineage and stress cases for endpoints, composition, invariants, and loss. | None proves that the EntityOfConcern changed or that a receiving use is sound. |

The A.6.4 split among r, q, and any application occurrence is a bounded FPF synthesis from these distinctions, not an externally established retargeting ontology.

