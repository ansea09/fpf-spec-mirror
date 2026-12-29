---
chunk_kind: "child"
pattern_id: "A.15.PROD"
pattern_title: "Production Work, Entity-Identity Inception, and Production Completion Recovery"
section_id: "A.15.PROD:1"
section_title: "Problem Frame"
source_path: "FPF-Spec.md"
output_path: "by_section/A.15.PROD/A.15.PROD__002_problem-frame.md"
commit_sha: "471664ac441f48c38a36064dddaed493e9ed5740"
heading_path:
  - "A.15.PROD — Production Work, Entity-Identity Inception, and Production Completion Recovery"
  - "A.15.PROD:1 — Problem Frame"
line_start: 38362
line_end: 38405
dependencies:
  - "A.1"
  - "A.10"
  - "A.13"
  - "A.15.1"
  - "A.15.2"
  - "A.15.6"
  - "A.3.1"
  - "A.3.4"
  - "A.6.1"
  - "A.6.P.WMR"
  - "A.6.RCD"
  - "B.3"
  - "C.2.1"
  - "C.2.P"
  - "E.18.1"
  - "E.24.PUB"
  - "F.18"
  - "F.6"
  - "G.11"
keywords:
---

### A.15.PROD:1 - Problem Frame

**Use this when.** You **SHOULD** separate the claims behind “made”, “assembled”, “grew”, “generated” or “finished” when the distinction could change the answer, its grounds or a decision. Look especially for concurrent or nested work, a product identifiable before work ends, or a report of acceptance being used to date completion.

**EntityOfConcern by selected branch.** Production wording is the umbrella. A production-work-participation claim concerns `currentWork`; an entity-inception claim concerns `producedEntity` after inception. Completion needs two claims when Work closure is asserted: the state-satisfaction claim concerns `completionSubject`, while the production-work-completion claim concerns `productionWork` and cites the separate closure governor.

Keep each in its own C.2.1 episteme when persisted; never manufacture a union concern.

**Working reader.** Anyone who must settle a production, identity or completion question in practice, from assembly and construction to research and audit.

**Viewpoint.** You **SHOULD** identify the `EntityOfConcern` for each answer you need and stop once you can give that answer or explain what prevents it.

**First useful move.** You **SHOULD** ask what needs establishing and what any further decision depends on.

1. Is this dated Work the whole production Work for this use, or a declared proper part of it?
2. Under the applicable identity rule, when did this entity first exist? If the recipient also asks which Work brought it into existence, establish how that Work changed the conditions in the rule.
3. Which subject state satisfies the applicable completion criterion, and which declared predicate or local claim makes that satisfaction close the production Work at this boundary?

The practitioner **MUST NOT** substitute one branch's conclusion for another branch's answer. Shared facts may support more than one branch only through each branch's own predicate and applicability.

**What goes wrong if missed.** The first observation becomes the date of creation. A timestamp alone is taken to prove which Work made the change. A later rejection appears to undo earlier completion.

**What this buys.** Identify the contribution of a finishing operation on a product that already existed. Keep the date of completion when deciding whether damage calls for rework.

**Cross-domain recognition test.** Try the questions on these reports.

| Recognition situation | First current question | Blocked overread |
| --- | --- | --- |
| A fastening step is said to have "produced Car 42". | Is the step whole production work or a proper part, did Car 42 already exist, and which completion criterion applies at the boundary? | The last visible step establishes neither first existence nor completion by narrative order. |
| A culture run or spontaneous biological process is said to have "produced Batch B17". | Does the user need the first time the batch existed, the time it met a state criterion, or attribution to particular Work? For attribution, apply the performer and Work route in section 4.2. | Growth or reaction may ground a transformation, while production through Work requires independently admitted Work and its own attribution basis. |
| A build pipeline is said to have "produced ReleaseBinary 12". | Which dated build work and governed effects first established the artifact identity, or satisfied the build-completion criterion? | Build success, publication, release, deployment, and availability remain different claims. |

**First worked replay — Car 42.** Apply the common performer/Work route in section 4.2 to `FasteningCell-7`, `NutFasteningWork-42`, and their enacted fastening Method. The named Work-to-change predicate, finishing-state criterion, and separate closure rule establish that the Work completed the required fastening; Car 42 already existed. A missing Work-to-change or Work-closure governor returns the blocker shown in case 5.1 while preserving the independently established Work, transformation, or state-satisfaction claim.

**So-what adoption test.** If the distinction changes what you can schedule, accept, release, audit or reopen, you **SHOULD** recover the separate answers.

**Not this pattern when.** For a single adjacent question you **SHOULD** go straight to its source. Use A.15.1 for the work performed, A.3.4 for the change, A.3.1 for the Method and the subject pattern for identity. Evaluation, evidence, assurance, delivery, acceptance, release, publication and availability each have their own grounds.

For example, to establish use of a tool, trace its contribution to the operation (A.15:4). Date first use only if its boundary is at or before every other qualifying use in the history. Several uses can share that date.

**Local claim and ontology boundary.** This pattern introduces neither a production-Work U-kind nor universal production, inception or completion relation kinds. The default result is a local compound claim under A.6.RCD disposition 2; identify its C.2.1 episteme when a receiving use needs that separate identity.

A reusable predicate-definition episteme is justified when its parameterized participant meanings serve a named use. Consider a derived relation-kind candidate when a named use needs an obtaining occurrence as a participant, comparison object or otherwise identified relation; A.6.RCD and later admission govern that continuation.

