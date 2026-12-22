---
chunk_kind: "child"
pattern_id: "C.37"
pattern_title: "Select and Use Representations for One Action"
section_id: "C.37:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.37/C.37__005_solution.md"
commit_sha: "4f2ece17f0a03994781037126715cf2840540941"
heading_path:
  - "C.37 — Select and Use Representations for One Action"
  - "C.37:4 — Solution"
line_start: 88102
line_end: 88239
dependencies:
  - "A.10"
  - "A.2.4"
  - "A.22"
  - "A.6.3.RT"
  - "C.11"
  - "C.13"
  - "C.2.1"
  - "C.2.P.DR"
  - "C.29"
  - "E.17.0"
  - "E.24.PUB"
keywords:
  - "co-use"
  - "diagram"
  - "exposure"
  - "loss"
  - "model"
  - "plan"
  - "receiving action"
  - "record"
  - "representation selection"
---

### C.37:4 - Solution

Use one action spine:

1. name the receiving System and action or decision;
2. recover each candidate and its direct subject result;
3. separate the direct subject result, optional first-use classification, bounded reliance, receiving conditions and result when needed, and auxiliary facts;
4. state what the candidate exposes or preserves and what it withholds, loses, transforms, or leaves uncertain;
5. mark the row `select`, `decline`, or `unresolved` for the named use and give its return trigger;
6. for representations used in one action, connect the claims the receiver will rely on and establish that they concern compatible subjects and conditions.

**Local mantra.** *Who must decide or act? Which fact settles what they can do? Where does that fact come from? What remains open? Which change would make us decide again?*

Use the questions to recall what to check. The governing decision or authorization rule determines the receiving result.

#### C.37:4.1 - Fix the receiving use before inspecting candidates

Write one sentence:

```text
<receiving System> must <take this action or make this decision>.
```

For a given rule, connect the available facts to what it admits, rules out or leaves for comparison. To develop a rule, find the cases it has to distinguish and why. If you are still looking for the question, start with A.6.3.RT.OE §4.1.1.

The fact explaining a proposal may play no part in choosing it. Could the answer change if that fact were unknown or different? Hold the rest fixed where possible and vary linked facts together where required. Seek the check that would settle a consequential difference. If the answer holds throughout, give it now.

A second independent source can replace the first for a shared premise. A requirement for two independent observations or specific authority is itself a premise. Where it matters, distinguish the sources actually used, the ones required and those answering another question.

Keep each account to one receiver and action. Selecting a Method edition and later adapting it from the same diagram are different uses. Reuse facts that carry over. When a direct pattern already settles the choice and its limits, use it.

#### C.37:4.2 - Recover each row through five separate layers

Open only the layers required by the attempted use.

| Layer | What must be recoverable | What it does not establish |
| --- | --- | --- |
| Direct subject result | The candidate's independently governed kind or result, its subject, and any representation, conformance, correspondence, transition, structure, collection, mathematical, plan, Work, or domain relation on which the selected claim depends. | Intended evidence use, reliance, receiving decision, permission, gate passage, or authorization. |
| Optional A.2.4 first-use classification | When the candidate episteme is being used as evidence or as a status carrier, the episteme, target claim or status, polarity or value, intended use, and any scope or window that changes that use. | Provenance, sufficiency, `RelianceDisposition`, assurance, permission, or receiving action. |
| Bounded reliance and a needed A.10 account | For a proposed use, the claim, source and grounds that make it suitable. To say a receiver actually relied on it, establish the use relation. When the source-to-use account remains implicit or must be replayable, use A.10's path and `RelianceDisposition`. Retain currentness, a live challenge, a locally plausible unsupported use, and a reopen or stop condition when they affect this reliance. | Claim truth, selector outcome, gate result, approval, permission, assurance, or Work authorization. |
| Receiving conditions and result | The entry conditions imposed by the rule governing this contribution, including any required gate, permission or authorization. Obtain the choice, acceptance, task or domain result when that result is itself required by the receiving work. Qualified inputs may be used to construct it. | Candidate identity or evidence merely by mentioning the row. |
| Auxiliary facts | Lens, publication, form, carrier, repair, provenance, source, or rendering facts needed to interpret or recover the row. | Any missing positive subject result, reliance, or receiving result. |

Decline the proposed use when a required condition fails. Apply the governing rule for uncertainty, which may require withholding the action. If a missing premise could still change the disposition, mark the use unresolved and identify what would settle it. Preserve independent grounds.

Use ready qualified inputs in the receiving comparison or construction; an unfinished choice or task result does not by itself create a missing input-admission result. Any action that depends on that later result still waits for its grounds.

#### C.37:4.3 - State exposure, loss, and the row disposition

For each candidate record what affects the choice, its grounds or permission to act.

* What does the representation reveal, emphasise or preserve? What does it withhold, transform or leave uncertain? A [demonstration sorted by the editor](https://fpf.tools/Library.Reference:9.3.2.2) can show the selected answer. With no original positions retained, decline it as evidence that the author always chose the first alternative. To study the effect on a learner, the edited order may itself be what you need.
* For which claim? Identify the direct result and grounds for reliance, including the A.10 disposition where needed.
* What would send you back to the source or reopen the choice?

Use exactly these ordinary row dispositions:

| Disposition | Use |
| --- | --- |
| `select` | The required subject identity and relations are established, the reliance basis supports the bounded claim, and the conditions imposed on its use by the receiving rule hold. Use the claim in the receiving operation; obtain its eventual result there. An A.10 `degrade` disposition narrows the selected claim. |
| `decline` | The fact has no part in this decision, the receiving rule excludes its use, or the candidate cannot support the claim attempted. State another use the fact supports when that matters to a recipient. |
| `unresolved` | A required identity, relation, currentness fact, reliance path, disposition, or receiving result is missing or ambiguous and could still change the disposition. Name what would reopen the row. |

Selection is use-bounded. It does not make the candidate true, complete, current, published, conforming, relied on, assured, or authorized outside the claim and action stated in the row.

#### C.37:4.4 - Use the smallest complete account

Use this shape when the result must be retained:

```text
Use-bounded representation-selection account:
  Receiving System and action or decision:
  Receiving rule, required entry conditions, and result when needed:
  Candidate rows:
    - Candidate and direct subject result:
      Claim used:
      Intended first evidence use, if at issue:
      A.10 path, direct use relation, and RelianceDisposition, if at issue:
      Exposed or preserved:
      Withheld, lost, transformed, or uncertain:
      Disposition: select | decline | unresolved
      Return or reconsideration trigger:
  Action supported, declined, or blocked under the combined limits:
```

C.37 may use a single row when it still adds a needed layer separation. If the pattern governing the candidate already supplies the same complete one-result/one-use answer, use that result instead.

This is a logical claim group, not a universal record kind, `U.Representation`, `RepresentationOf` relation, taxonomy, manifest, view family, collection, or structure. Do not give it another schema merely because several domains use the same questions.

#### C.37:4.5 - Realize the result once

First determine whether a later receiving use needs the selection basis retained. An immediate sufficient selection can finish with its grounds, material loss and receiving conditions, without a new record.

When retention is needed:

1. If an owning domain result already carries the same receiving use, embed the complete needed claim group and action boundary there.
2. Otherwise retain that basis as one ordinary C.2.1 episteme.
3. Create no embedded and standalone duplicate for the same use.

A later reader who must reconstruct the selection receives its complete basis; a bare verdict or locator is insufficient for that use.

Retention preserves the needed separation: direct subject result, optional A.2.4 classification, reliance basis and any required A.10 account, receiving conditions and result when needed, exposure and loss, disposition and return. An immediate answer preserves the same substantive limits without instantiating every form field. A cross-use ensemble may later relate accounts under its own direct pattern; C.37 does not perform that organization.

#### C.37:4.6 - Keep co-use local to one action

A receiver **co-uses** representations when they rely on claims from two or more of them for one action. Show how those claims work together. They can establish different premises or independently corroborate the same one. A list of documents that the receiver consulted leaves this question unanswered. Each source keeps its own limits and the conditions under which it must be checked again.

Co-use does not establish:

- one collection or selected structure;
- one multi-view family or mutual conformance;
- one integrated model or coherent world account;
- one constructional whole or composition relation;
- one shared representation language, graph, or correspondence;
- one assurance result or authorization.

For an additional claim, open `C.13`, `A.22`, `E.17.0`, `C.29`, a domain integration pattern, or another governing pattern only when the receiving action depends on that claim.

Use C.37.MM when the decision requires an inference across models or a successor must recover their governing conventions and the methods by which their results were obtained. A straightforward use of several sources can end here.

#### C.37:4.7 - Recognition, reliance, assurance, and action remain separate

Recognition asks what the candidate is and which direct result or relation obtains. A.2.4 may add its first evidence-use or status-use classification. Relied-on claims need the source, support and use conditions that warrant them; A.10 develops the source-to-use account when it remains implicit or must be replayable.

Use `B.3` only when the question concerns a named assurance claim; consequence or reuse alone does not require an assurance package. The receiving pattern owns the action result.

Use an already adequate source-to-use account. A new A.10 path or disposition is unnecessary when the claim and its warranted use are already explicit and no further replayable account is needed. A source gap, stale consumed premise or unsupported use still blocks the conclusion that depends on it; narrow the use, obtain the required support, or stop. Reuse an applicable A.10 disposition when one already supplies this boundary.

#### C.37:4.8 - Direct exits and boundary cases

| Case | C.37 disposition |
| --- | --- |
| One direct domain Method already selects one representation–operation configuration for the same one use and returns its limits, as in rhythmic-representation choice. | Use that Method and result; do not invoke C.37 for a duplicate account. |
| A candidate is called a view but `EpistemeViewpointConformanceRelation(E,P)` fails or cannot be evaluated. | Decline the view-dependent use on failure. If the test cannot be completed, mark it unresolved. C.37 cannot grant `U.View` membership. Another independently positive direct basis may support a different row and claim. |
| A candidate is a mathematical graph or other mathematical object. | Identify the object and the subject relations on which the claim depends. Use an adequate domain result; use `C.29` when a separate mathematical representation, transfer, or reliance question remains. C.37 neither admits the object nor makes the mapping obtain. |
| A candidate is an ordinary non-graph diagram. | Identify its episteme and subject. Require the conformance, representation, correspondence or domain grounds needed for the selected claim. Preserve its evidence and reliance basis; use A.10 for a still-implicit or required replayable source-to-use account. Publication, carrier, provenance or C.2.P.DR repair supplies no missing subject or action ground. |
| Several project, process or case viewpoints concern one Work. | Co-use their claims when each supplies or corroborates grounds for the same action about that Work. A view for another action has its own use account. |

