---
chunk_kind: "child"
pattern_id: "E.4"
pattern_title: "FPF Ecosystem Architecture: Framework Families, Products and DPF Suites"
section_id: "E.4:8"
section_title: "Common Anti-Patterns and How to Avoid Them"
source_path: "FPF-Spec.md"
output_path: "by_section/E.4/E.4__009_common-anti-patterns-and-how-to-avoid-them.md"
commit_sha: "e63a5140c4c2a88a604bbf739677adb742bd0ecc"
heading_path:
  - "E.4 — FPF Ecosystem Architecture: Framework Families, Products and DPF Suites"
  - "E.4:8 — Common Anti-Patterns and How to Avoid Them"
line_start: 115784
line_end: 115800
dependencies:
  - "C.20"
  - "C.33"
  - "C.34"
  - "C.35"
  - "C.39"
  - "E.1"
  - "E.11"
  - "E.11.DSG"
  - "E.11.PFP"
  - "E.11.PUR"
  - "E.17"
  - "E.19"
  - "E.2"
  - "E.2.DA"
  - "E.21"
  - "E.23"
  - "E.24.PUB"
  - "E.4.CM"
  - "E.4.DPF"
  - "E.4.DPF.DA"
  - "E.4.FPF"
  - "E.4.PFAD"
  - "E.4.PFR"
  - "E.5.3"
  - "E.9"
  - "F.18"
  - "G.11"
  - "G.2"
  - "G.5"
keywords:
---

### E.4:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | What fails | Repair |
| --- | --- | --- |
| Placement decided from usefulness alone | Useful domain Methods are absorbed into Core, or general Methods are left in an arbitrary DPF because their applications have familiar domain names. | Test the premises and construction: domain-specific contributions belong in the relevant DPF; transdisciplinary distinctions and Methods can belong in Core. Broad usefulness alone settles neither choice. |
| File tree or package manifest as architecture | A folder layout, package descriptor, or manifest is read as the ecosystem architecture. | Use the file or manifest as a carrier and recover the direct architecture, relation, dependency, source-return, publication, access, quality, and currentness claims needed for the question. |
| Publication-only architecture | A table of contents or all-in-one carrier is used as the architecture description. | State the selected structures and source return directly; open an ecosystem-architecture record only for durable architecture or later reliance, and use `E.11` for entry, `E.17` for presentation and `E.24.PUB` for availability. |
| Ontology or talk guide as framework | A framework names domain entities, terms, or conversation moves but does not identify recurring domain problems, known failure modes, SoTA solution moves or how to correct the failures. | Keep the ontology, glossary, or communication guide as support material; create or repair the framework around problem situations, solution moves, grounds for choosing them and quality routes. |
| Relation flattening | Every cross-reference is treated as the same relation. | State the predicate and the pattern that defines it. If two patterns appear to define it, use `E.4.PFR` §3.1 to decide which would govern a correction. Add a record only when a named maintenance task needs one. |
| Outside the pattern set means another product | A Preface, coverage account, or refresh note is given a separate product identity although it shares the framework edition's readers, access, and change rule. | Keep it as a named support publication unit unless an independent use or change rule justifies another product. Maintenance may distinguish the products only when it separately obtains and changes use. |
| Product label used as an object kind | A guide, service, programme, registry, System, or episteme is asserted to be the same kind because each is managed as a product. | Keep *product* as Plain management wording. Name each subject the product decision makes a claim about and the relation used for identity, current state, provision, or maintenance; return an unresolved-kind question when needed. |
| Shared carrier or shared use means one product | A cross-framework registry or service is absorbed into one DPF, or a combined carrier merges a framework and catalogue. | Decide each product boundary from its direct subjects, use, identity, and change rule; keep a pointer to each identified constituent and let the outer carrier remain neutral. State maintenance only when it separately obtains. |
| Service or publication scheme used as universal architecture | A full service-management system, bibliographic entity model, or content-management process is imposed on every framework unit, programme, guide, or tool. | Reuse only the distinction that answers the current boundary question; keep service, publication, content, and programme claims under their own subject patterns. |
| DPF list presented as a Suite | A co-list or publisher's inclusion decision replaces a composite discipline and its pattern language. | Establish the C.20 whole and describe it under E.4:4.2; otherwise retain a useful library index, reading route or other publication without the Suite claim. |
| Use inflated into Suite membership | A needed result, similar audience or general Method makes an entire supplier DPF appear to be a constituent discipline. | Test the direct part relation, specialization and use separately. Put transdisciplinary Methods in Core and keep independently useful supplier DPFs outside the Suite unless their disciplinary parthood is established. |
| Source-carrier authority | A summary, graph, or generated candidate set is treated as authoritative. | Identify and admit the generated or discovered result for its intended architecture use through `C.35` or record preservation through `C.33` and `C.34` before use. |

