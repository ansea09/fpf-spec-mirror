---
chunk_kind: "child"
pattern_id: "F.0.2.OA"
pattern_title: "Build a Shared Ontology from Different Accounts"
section_id: "F.0.2.OA:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/F.0.2.OA/F.0.2.OA__012_sota-echoing.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "F.0.2.OA — Build a Shared Ontology from Different Accounts"
  - "F.0.2.OA:11 — SoTA-Echoing"
line_start: 148589
line_end: 148600
dependencies:
  - "A.6.REL"
  - "C.39.SC"
  - "C.39.SMS"
  - "C.39.SQ"
  - "E.24"
  - "F.0.2"
keywords:
---

### F.0.2.OA:11 - SoTA-Echoing

**How can we find a correspondence when the sources divide the subject differently?** With common instances, [Thiéblin and colleagues, CANARD](https://www.semantic-web-journal.net/system/files/swj3521.pdf) use a source question and the neighbourhood of its answers to look for an expression in another ontology. We **adapt** that search in §§4.1–4.2 to a step in a practitioner's argument. Without known shared instances we can still compare dependencies. We **adapt** [Sowa and Majumdar, §§3–4](https://www.jfsowa.com/pubs/analog.htm) on transformations and on joining references, and [Yan, Forbus and Gentner, p. 4](https://groups.psych.northwestern.edu/gentner/papers/YanForbusGentner03.pdf#page=4) on splitting and collecting entities. We spend the extra effort on changing the division when a match between the existing parts loses an inference. Return to the alternatives if a further use breaks the correspondence.

**Can a match found on a simplified representation carry the original claims?** We **adopt** the separation of candidate search from acceptance of a claim. [Nascimento, Lima and Trojahn, §3.1](https://ceur-ws.org/Vol-4370/om2026-LTpaper6.pdf#page=5) omit disjointness information in preparing graphs for matching. Compare [Prudhomme and colleagues, V14](https://www.nature.com/articles/s41597-025-04580-1), where alignment with BFO deliberately excludes a possibility of [PROV-DM §5.3.1](https://www.w3.org/TR/prov-dm/#term-agent), an activity that is also an agent. Our inference across these studies is to **reject** relying on a match alone where the removed distinction could change who can occupy both places. Section 4.3 restores it before substitution and allows a justified restriction. Reopen the decision if someone needs a case that was excluded.

**Which rules belong together?** We **adapt** the use of competency questions and neighbouring concepts in [Shimizu, Hammar and Hitzler, §§3.5–3.6](https://hammar.dev/downloads/shimizu2023modular.pdf) and the option of keeping local interpretations linked in [Kutz, Mossakowski and Codescu, §§3–5](https://www.inf.unibz.it/~okutz/resources/shapes.pdf). We **adapt** the distinction in [Botoeva and colleagues, §§5–6](https://arxiv.org/pdf/1804.07805#page=25) between preserving interpretations of a vocabulary and preserving answers to specified queries. For the latter, name the questions before deciding which distinctions to retain. A grouping suggested by the questions may still admit incompatible choices inside it. Our additional step in §§4.4–4.6 is to find which contributions one description can cover for **the questions the recipient has to answer** by looking for a completion that separates two contributions, then to recover the subject relation behind the difference. This gives up a claim to unrestricted reuse. Reconsider the boundary when a new question can tell two previously interchangeable answers apart.

**Can we reuse two successful translations in succession?** We **adapt** the need for a common intermediate interpretation in [Zimmermann and Euzenat, definitions 24–26](https://exmo.inria.fr/files/publications/zimmermann2006b.pdf#page=10). Checking each transfer alone leaves open whether the work allows one reading at their meeting point. In §4.7 we carry each possible reading through every use that needs it. We also check what follows where the proposed line of argument fails. Reopen the choice if a new use forces a different reading. A shared term alone cannot settle it.

**How much agreement suffices?** We **adopt** the distinction between existence and uniqueness of a common realisation from [DOL 1.0, Definition 11](https://www.omg.org/spec/DOL/1.0/PDF#page=91) and **adapt** the join tree result of [Beeri, Fagin, Maier and Yannakakis](https://cse.unl.edu/~choueiry/Documents/jacm83a.pdf) to the explicit choices in §4.5. For that case the construction replaces a search across all combinations. If the sources can impose another condition across branches, restore it and reconsider the tree. For an actual federated query we **adopt** the scope limit on blank node labels in [SPARQL 1.1 Federated Query, end of §4](https://www.w3.org/TR/sparql11-federated-query/). Section 4.4 asks who can still compare the participants. A new way of recognising them across replies can change where the comparison can take place.

