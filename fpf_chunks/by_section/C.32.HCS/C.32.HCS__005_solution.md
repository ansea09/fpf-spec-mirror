---
chunk_kind: "child"
pattern_id: "C.32.HCS"
pattern_title: "Architecture-Bearing Family Characteristic Starter Packs"
section_id: "C.32.HCS:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.32.HCS/C.32.HCS__005_solution.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "C.32.HCS — Architecture-Bearing Family Characteristic Starter Packs"
  - "C.32.HCS:4 — Solution"
line_start: 89464
line_end: 89519
dependencies:
  - "A.19"
  - "C.11"
  - "C.16"
  - "C.25"
  - "C.30"
  - "C.30.ASV"
  - "C.31"
  - "C.32"
  - "C.32.ACE"
  - "C.32.ACS"
  - "C.32.PAD"
  - "E.10.ROLE"
  - "E.13"
  - "G.5"
keywords:
  - "Method"
  - "System"
  - "Work"
  - "architecture-bearing family"
  - "domain transfer"
  - "starter characteristics"
---

### C.32.HCS:4 - Solution

Identify the entity whose organization might affect the result. If there is a starter pack for that kind of entity, use it to find candidate characteristics. To develop one, start from the work as in §4.1. For each one, ask how a change in that characteristic could alter what the recipient obtains. Carry the questions with a plausible connection into `C.32.ACS` to specify the project criteria.

#### C.32.HCS:4.1 - Starter pack construction

Build or use a starter pack in this order:

1. Name the admitted holon family or recovered architecture-bearing family. If the source label is method, role, practice, culture, tradition, style, or evidence practice, recover the bearer before choosing heads. A Method admitted by A.3.1 is itself a non-agentive holon; its description, a Work occurrence under A.15.1, and the performing System remain separate. When the label is only a description-side family, name the source-bearing episteme or publication context. Record only the recovery patterns used.
2. For a single project, follow a task the recipient needs to perform. Who or what supplies each required contribution (C.30 §4.5)? Try varying a connection or a shared limit. What property of the arrangement could explain a resulting difference in the work? Propose it as a characteristic. To recommend a question across a family, show how the same dependence could affect the work across the intended projects, identify an applicable rule that calls for the assessment throughout, or give evidence of its usefulness across that range. A locally useful characteristic can remain a candidate for wider use.
3. For each head, name the likely bearer or selected structure.
4. Record likely C.25 Q-Bundle boundaries when a head is usually composite.
5. Turn the possible effect in step 2 into a question for this project. Ask what the arrangement has to permit or how much of a burden it would impose, and under which conditions. If the evidence allows different answers, try two. Take the characteristic to `C.32.ACS` if the difference could affect a design, a required assessment or its grounds. Include characteristics the project must document even if the answer is already known.
6. Hand the resulting starter heads to `C.32.ACS`; do not optimize or measure inside HCS.

Choose with four distinct considerations: the common characterization method, the bearer kind, the domain or practice, and the concrete use and interests. These considerations intersect. A software-development Method and an instructional Method share a bearer kind but serve different work; a biological system and Work performed in the same project share a domain but have different bearers. Neither domain membership nor a shared quality name supplies the missing structure, value meaning or observation.

#### C.32.HCS:4.2 - Built-in starter packs

| Architecture-bearing family or recovered source label | Structures and related values to inspect | Starter heads to inspect first | Likely C.25 boundary |
|---|---|---|---|
| Engineered system, product family, or built asset | module, component, placement, deployment, maintenance access, control, information, evidence, manufacture, operation | reliability, availability, maintainability, safety, latency, locality, access, substitutability, evidence reuse, source-return cost, scale amenability | availability, safety, maintainability, resilience, security |
| Method admitted by A.3.1, including a source "practice" when recovery establishes that bearer | Method parts and their input/result, ordering, guard, feedback, refinement and substitution relations; C.30.ASV:4.5a distinguishes these from description, performer and Work structures | repeatability under stated conditions, transferability, exception growth, evidence reuse, change reach and enactment burden; first ask which relation changes the attainable work result | teachability, review quality, reliability of enactment |
| Work occurrence admitted by A.15.1, or a family of such occurrences | constituent performances, their obtaining connections, time and resource conditions, required contributions and observed results; keep a WorkPlan and the reusable Method separate | completion of needed contributions, coordination delay, recovery or rework, resource burden and result adequacy; first ask what happened in the occurrence and which structural difference could matter for a later one | delivery reliability, cost of useful completion, robustness of coordinated performance |
| Role-word, team, organization, or changing-holon case after the applicable recovery | Use `E.10.ROLE` only for unresolved claim-bearing *role* wording; A.2/C.3 and A.2.7 only for a local system-role kind, a separate System-classification judgment, or a relation among kinds; A.2.1 only for an assignment species or occurrence; A.14 only when a changing-holon question is current. Otherwise use the relation, architecture, organization, representation, function, responsibility, availability, staffing, Work-coverage, or ordinary non-use route recovered. | Carry the head recovered for that question into ACS, marking any provisional interpretation as such: for example coordination load, independent change, testability, deployability, control separation, decision latency, evidence custody, kind substitutability, assignment continuity, holder replacement, staffing, Work coverage, availability, or responsibility. Infer no branch from another. | team performance, organizational effectiveness, reliability of service delivery |
| Discipline or cultural-evolution case after C.20/C.36 recovery | discipline holon, collective systems, method and work families, local system-role kinds and assignments, canon or memory epistemes, publication structures, review records, evidence relations, succession of systems in assignments, recognition and selection regimes | norm transfer, correction latency, coherence of enacted methods and work, evidence reuse, learning reach, variant containment, source-return cost, continuity of needed contributions | cultural quality, discipline health, trustworthiness |
| AI-agent setup, model-supported workflow, or information system | model boundary, tool boundary, retrieval service, supervisor relation, evidence refresh relation, deployment placement, action interface | function-bearer fit, observability, evidence refresh, policy controllability, latency, resource load, interface grammar burden, rollback, benchmark transfer risk | safety, trustworthiness, robustness, usefulness |
| Evidence-bearing assurance or certification work arrangement after A.10/A.15 recovery | evidence packages, claim scopes, audit trails, inspection work, certification mechanisms, evidence-provenance entries, source-currentness relation records, method descriptions, system-role assignments, responsibility relations | evidence reuse, traceability, source-return cost, inspection latency, certification burden, scope stability, mechanism visibility, change reach | assurance-case quality, certification-work quality, compliance-work quality |

In HCS, `source-return cost` is a starter head for a holon family when recovering the source could impose decision-relevant effort, delay or exposure, once or repeatedly. The return is from a derivative, coarsened, extracted, rendered, or reused publication or evidence carrier back to the named source expression, selected source `U.Episteme`, `EpistemePublicationRelation` occurrence when availability matters, source-bearing relation, evidence-provenance entry, evidence relation, transform record, or defining ClaimGraph needed for stronger reliance. It is not a generic source-quality name. Can the recipient reach the source in time? If access fails or remains uncertain, raise recoverability itself in `C.32.ACS`. A request to interpret a catalogue term can stop with its source meaning.

A commissioning team may need a single archived reading before releasing an installation. If recovering it would stop work for two days, its cost already matters. Frequency matters when the project decision depends on cumulative burden.

#### C.32.HCS:4.3 - Rebinding rule

When a starter head is reused at another bearer kind, composition scale, domain, or concrete use, rebind it. Identify the target bearer, relevant relations and receiving result. State what is known about the conditions, quality meaning and attainable observation; carry unanswered binding questions to ACS. If the source gives a way to judge the property, try it on the new subject. With just a name, use §4.1 to find a question about the new work. Trace what you would have to observe and what you could infer. Reuse the steps their grounds still support and propose replacements where those grounds fail. The reusable item is a candidate head, not an already valid project row.

For a claim about the Method, check what the Method requires and what its alternatives allow (§5). For access to its description, identify which participant needs which account, under what conditions and by when. The participant could obtain the description yet lack the means to perform the Method. For service availability, establish the service scope and time window. Test substitution of kinds under A.2.7. A change of holder calls for a separate check of whether the assignment and responsibility continue.

Refresh the starter pack when a change in the family, source, bearer or use changes which heads help a project establish its criteria. One project can expose a missing head or refute a claim that every eligible project needs a particular one. Several projects in one domain can justify narrowing the guidance for that domain. To move a question from the usual starting set to guidance for specialist projects, establish where asking it first helps and where it can wait. Keep the question available wherever it still matters. A claim that no eligible project needs the characteristic requires grounds covering the whole family. Retain project-specific criteria in C.32.ACS, measurements in C.16 and evaluation programs in C.32.ACE.

#### C.32.HCS:4.4 - ACS Criteria-Row Use

HCS stops with starter heads and first project questions. The next `C.32.ACS` use governs:

- whether C.32.ACS admits the head as a draft project criteria row;
- whether it is one characteristic or a C.25 Q-Bundle;
- whether the project uses it as an optimization indicator, monitored guardrail, or context-only row;
- which scale, reading, and pattern for the next question apply.

Before ACS criteria-row use, ask whether improving a visible catalogue, benchmark or dashboard value could hide a loss in the architecture concern. Retain a plausible action-changing risk; do not invent one to qualify the head. Carry a head when the architecture-bearing family, likely bearer, concern and first project question are recoverable. A likely scale or composite-quality boundary can remain an explicit question for ACS or C.25. Preserve the source item and relevant source-to-use connection for a borrowed head, or the inspection basis for a directly recovered one. Name formal source identity or publication availability when the receiving use depends on it. If no architecture concern can be recovered, keep the term as source vocabulary or remove it from the starter set.

**Stop condition.** Stop C.32.HCS when the family, plausible starter heads, likely bearers or selected structures, and first ACS questions are recoverable. Carry a suspected composite boundary or unresolved scale as a question for C.25 or ACS, and retain a caution only when it changes use. The next project criteria-row work belongs to `C.32.ACS`.

**Lowering condition.** Keep a term as source vocabulary, or remove it from this starter set, when its architecture-bearing family, likely bearer, concern or first project question cannot be recovered. Repeated rejection during ACS binding can justify narrowing or revising the family guidance; inspect why the head failed before excluding another use. An unresolved scale or composite boundary is a question to resolve before stronger reliance, not evidence that the head is irrelevant. Use C.25 for composite quality and ACS for project binding; measurement, evaluation, comparison and decisions retain their own conditions.

