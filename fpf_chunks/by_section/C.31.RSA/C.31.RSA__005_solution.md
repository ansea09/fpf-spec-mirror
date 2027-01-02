---
chunk_kind: "child"
pattern_id: "C.31.RSA"
pattern_title: "Reusable Structure Accounting"
section_id: "C.31.RSA:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.31.RSA/C.31.RSA__005_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.31.RSA — Reusable Structure Accounting"
  - "C.31.RSA:4 — Solution"
line_start: 87674
line_end: 87822
dependencies:
  - "A.10"
  - "A.19"
  - "A.6.M"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.27"
  - "C.28"
  - "C.29"
  - "C.30"
  - "C.30.ASV"
  - "C.31"
  - "C.31.ASAP"
  - "G.5"
  - "G.6"
keywords:
  - "accounting basis"
  - "bespoke residue"
  - "refactoring opportunity"
  - "report-only share"
  - "reusable share"
  - "reusable-structure accounting"
  - "source return"
---

### C.31.RSA:4 - Solution

C.31.RSA governs reusable-structure accounting over declared structures and structural aspects. Use an adequate existing account directly. When reuse and residue have not yet been distinguished, recover them from the available instances below. The triage and accounting forms can retain the answer; a quantitative account still needs its declared basis.

#### C.31.RSA:4.0 - Recover reuse and residue from instances

What crossed from one delivery to another? For a past use, start with a feature of the delivery. Look for the operation that supplied it and the design, procedure, result or article that operation used. Compare with the earlier work and identify any local change. A common feature can suggest where to look. Establish actual use from the job instructions and the work as done, including which versions were available in time. Two products can meet the same test by independent designs. To credit a design choice, establish what was still open after the instructions, settings and assistance already supplied, who chose and on what grounds. Earlier completion can rule out a particular copy as a source. Check how else its content could have reached the work before excluding the design itself (§5.1). To commission another design, compare the choices and help involved with those for which the performer has demonstrated the necessary judgement (§5.1).

For a proposed reuse, follow the recipient’s task to the step the contribution would change. Compare what reaches them with what lets them carry out that step. If you have [acceptance tests](https://fpf.tools/SYSE.2:4.0), compare the situations and behaviour they cover with the intended use. Try continuing the task with exactly what would pass. If you still have to devise a test, take one intended use. Follow what the recipient would need to do or observe and work out what the part must supply then. Check whether the test would detect a shortfall. Which observations, expectations and grounds for using an earlier result still apply? A change can leave the procedure usable and call for another run. For each admitted delivery find which versions work with its interfaces and permitted adaptations, and what work those adaptations require. Separate demonstrated coverage, definite exclusions and the open cases. What observation would settle an open case that matters?

For one version across a nonempty family look for a version known to serve every member. Rule out that promise when every candidate fails somewhere. In between, try an unresolved combination that could save or eliminate a remaining candidate. If the version may vary, identify what stays common and when the permitted choice can be made. The person or system making it needs one workable choice across the deliveries it still cannot distinguish. Check shared commitments together. Keep the narrower uses even when the family claim fails (§5.1).

1. **Follow the same required result through the instances.** Use the available products, configurations, instructions, test and approval material, or actual work records to recover what supplies that result, what it receives, and the conditions of each connection. C.30.ASV helps recover the selected structure; C.32.MWA.PP:4.1 and :4.4 help trace performance and provision when those relations matter. Compare the relation or way of doing.
2. **Explain the differences that matter.** Which obligation, input, environment or local arrangement accounts for each difference? Where a step differs, try one delivery’s procedure in the other setting. If it fails, compare what it requires with what the performer had, could do and had to deliver. Where the original choice matters, establish who chose and why, even if only one procedure could succeed. For each competing explanation trace what it requires of the instructions, resources and work before delivery. Compare with the dated records or the provider’s account. The same operations and result can follow from an independent design or a supplied rule. Look for the proposed source and for evidence of its use before that choice (§4.0). Try a contrasting delivery or trial for a remaining question it can answer. A new trial may settle feasibility while leaving the original choice open. Preserve independently established reuse while investigating a difference.
3. **State the reusable rule and its permitted variation.** Try the same contribution in the next delivery. If a choice has to vary, find what each delivery allows. For deliveries still indistinguishable at that choice, look for one option they all permit (§4.0). Try using the differences you can detect in time to choose between options. Check the proposal back at the first site. Identify the shared steps, which values or operations may vary and under what conditions each variant can supply the result. For a claim about all deliveries check the full range (§4.0). A necessary customer-specific approval or local adaptation may remain bespoke. A repeated workaround may instead expose a missing parameter, interface condition or Method step. Actual substitution, evidence validity and assurance claims retain their subject rules; resemblance between instances does not establish those claims.
4. **Choose the next sufficient result.** The shared rule, its permitted changes and the remaining local work may finish the account. When considering a repair under :4.5, trace its consequences through an affected delivery, including who would take on the work moved elsewhere. C.32 can use the proposed change as a candidate. Record a relocation as accomplished when it has taken effect.
5. **Count when a count or share matters.** Select the population, unit and reuse test from the question (§§4.1–4.4). For a threshold, bound the result across the possible classifications. If both bounds settle the comparison in the same way, that answers the threshold question (§5.2). Keep any separate requirement to document the cases. If the comparison remains open, tighten the bounds or resolve the cases that could change it. Counted uses, valid evidence reuse and the ability to share a Method across deliveries require different grounds.

#### C.31.RSA:4.1 - Typed accounting description

```text
ReusableStructureAccountingDescription@Context:
  accountingBasisRef:
  structureRefs: FinSet(SelectedStructureReference)
  structuralAspectRefs: FinSet(StructuralAspectDescriptionRef)
  reusableStructureSlots:
  bespokeResidueSlots:
  hiddenOrResidualUncertaintySlots:
  slotBasisRefs?:
  admissibleAggregationRuleRef?:
  reportOnlyShares?:
  sourceReturnCondition?:
  admissibleUse:
  nonAdmissibleUse?:
```

`accountingBasisRef` states what counts as one unit, what qualifies and how overlaps and changes between deliveries affect the count (§§4.3–4.4).

Well-formedness: every slot is over declared `structureRefs`, declared `structuralAspectRefs`, and one declared accounting basis. Slot labels are explanatory; they are not root kinds and are not automatically commensurable.

#### C.31.RSA:4.2 - Explanatory slot labels

A local accounting description may use explanatory slot labels such as:

```text
S_function
S_flow
S_control
S_type
S_interface
S_scale
S_work
S_evidence
S_changePolicy
S_unique
S_crossScopeUnique
H_residual
```

These labels are local slots, not FPF ontology. `H_residual` is residual uncertainty or unmodelled variance under the accounting basis. Its value is not automatically commensurable with counts or other measures of interface grammars, work templates, evidence packages, or regulatory arguments.

#### C.31.RSA:4.3 - Report-only shares

```text
ReusableStructureShare:
  report-only share over declared structureRefs and structuralAspectRefs
  under accountingBasisRef; not an architecture amount

BespokeResidueShare:
  report-only share under accountingBasisRef

HiddenOrResidualShare:
  report-only uncertainty or residue interpretation under accountingBasisRef
```

For a share, identify the counted population, the scale and unit or unitless interpretation, the counting rule and a positive total. Count each eligible unit once or state how weights and overlaps are treated. For a count share, divide the qualifying count by the eligible count. For nonnegative weights additive on that basis (§4.4), divide the qualifying weight by the total eligible weight on the same basis.

A comparison or ranking additionally needs aligned bases, preference direction when relevant, and its applicable comparator, such as `CG-Spec`, `ComparatorSetRef` or a governing comparator reference. A gate or decision needs that comparator only if its rule relies on such a comparison; it retains its own other requirements.

A share with an established counting basis can remain a bounded local report when stronger reliance lacks grounds.

#### C.31.RSA:4.4 - Pseudo-sum boundary

An explanatory decomposition may be useful:

```text
total-described-structure under accountingBasisRef:
  reusable slots
  bespoke residue slots
  hidden or residual uncertainty slots
```

Add only contributions that the accounting rule makes additive. Trace entries in both views to the contributions being counted (§5.1). Establish what each identifier denotes and where it is unique. Match the contributions using evidence for the chosen unit, such as a work order and the performer’s time entries for hours of work. If both separate and shared work fit, bound the total over the possible matches. For ranking use the comparison rule in §4.3.

#### C.31.RSA:4.5 - Structure-relocation actions

RSA is useful because it points to relocation and repair actions:

| Situation | Repair direction |
| --- | --- |
| Repeated delivery work contains structure that is not explicit in the work or method description being used. | Identify who could reuse the rule and the work saved. Compare that gain with the cost of making it explicit, maintaining it and handling variations before changing a `MethodDescription` or work arrangement. |
| Repeated interface exceptions are handled one by one. | Trace what the two sides exchange in the affected installation. Identify what makes this exchange possible despite the mismatch. Trace what would fail without that local change, such as an adapter. Check any rules governing the connection. Keep a local adapter when it resolves the mismatch economically and its use is allowed. Consider a shared interface change when it would serve the affected configurations and its migration and conformance costs are justified. A.6.M governs the module-interface relation. |
| An undocumented dependency crosses module or view boundaries. | Try varying one choice. Trace which other parts or uses would then need a different choice, a fresh check or a change of work. Make the dependence explicit, move the boundary, relate the two descriptions or say when to return to the source. |
| Evidence is recreated for each instance. | Identify which claim, configuration and conditions the earlier evidence covers. Reuse the result where it still answers the question. Check separately which observations or trials are due for this instance. The same procedure may serve for these or for conditions the old evidence did not cover. |
| Regulatory or safety-case residue remains one-off. | Split reusable argument structure from context-specific exception; apply B.3 to the assurance claim, including a claim about safety-case support, and G.6 when a citable provenance path is needed. |
| Compression hides needed distinctions. | Take what the recipient has to establish or decide. Vary what the summary omits about the deliveries while keeping that summary fixed. If one choice suffices, look for a choice and justification that work across the remaining possibilities (§4.0). If the recipient needs the exact differences, or no such common choice will do, include the missing information or show how to retrieve it in time. Use C.29 when choosing or transferring the mathematical representation, or relying on its result, leaves an unresolved question. |
| Bespoke residue protects necessary local variation. | Keep it as a bounded exception with its use conditions and the limits on relying on it. |

Where would the work of accommodating a variation move, who would do it and what would that change for the recipient?

**What could we share when each user needs a different answer?** Trace the answers back to material prepared separately for each user. Do the preparations start from the same data? If so, try storing those data once. What work could we move to each request or do on the result that comes back? Derive how each user would still obtain an acceptable answer ([CMP.3 §4.2](https://fpf.tools/CMP.3:4.2)). Check which version each request would reach, who may see it and whether the shared supplier can serve the requests together in time. Compare storage and updates for the separate preparations with storage, transfers and work per request under the proposed arrangement across the intended range of use ([C.31.ASAP §4.3](https://fpf.tools/C.31.ASAP:4.3)).

After a relocation or reuse move, ask what got worse:

| Reuse move may improve | Check what may worsen |
| --- | --- |
| Template reuse | Loss of needed variation, hidden local exception, or stale source-return condition. |
| Interface grammar | Interface relation cost, conformance work, change cost, migration cost, or substitution constraint. |
| Work-method reuse | Context mismatch, extra handoff cost, slower local response, or hidden work exception. |
| Evidence-package reuse | Evidence decay, validity-window mismatch, missing context witness, or assurance overread. |
| Assurance-argument reuse | Weakest-link dependency, certification-window mismatch, or unexamined regulatory exception. |
| Compression or lens-backed accounting | Lost source distinction, observer-budget dependency, or C.29 stop-condition breach. |
| Bespoke-residue reduction | Reduced resilience, local-fit loss, or new hidden coupling. |

An RSA move identifies the reusable and residual loci, the basis needed for its accounting claim, and the warranted repair or retention. Inspect the possible costs and losses above; state those supported by the case and any condition that could change admissibility. Preserve an unresolved consequence as a question rather than inventing a loss or return condition.

#### C.31.RSA:4.6 - Triage and accounting use boundary

A qualitative account can be sufficient when the practitioner needs to locate reuse, residue and the next warranted repair. Use the triage form if it helps retain that answer.

Develop the accounting rule and structure references when the question depends on a numeric share, comparison of aspects or distinctions hidden by summarization. The fuller description can organize that content. Preserve source-return conditions when they change use. Publication of an adequate account does not require a new form; assurance, scale preference and decisions need the additional grounds of their own claims.

#### C.31.RSA:4.7 - Reopen and lowering conditions

An RSA result retains its declared scope, structure edition and accounting basis, together with source-return and comparator conditions on which its use depends. Reopen the triage or lower the admissible use when any of the following changes:

- a hidden source distinction becomes action-relevant;
- the accounting basis changes or proves heterogeneous;
- the selected structure, structural aspect, interface grammar, evidence package, work method, or assurance argument changes edition;
- a comparator set, CG-Spec, or outside-RSA use is added after a report-only share was recorded;
- downstream reliance uses the RSA result for outside-RSA evidence, assurance, gate, causal-use, scale-preference, or decision work that the RSA note did not admit;
- evidence validity, assurance window, or source-return condition decays;
- recurrence changes a bounded exception's cost, conditions or justification;
- a reuse move improves one locus while worsening interface cost, variation loss, evidence decay, assurance work, source-return cost, or hidden bespoke residue.

Block the dependent comparison or ranking when its required comparator or aligned basis is missing; preserve a valid bounded report. For another gate or decision, recover the missing premise under its own rule.

If the accounting basis is unknown, retain only the qualitative or source-only meaning supported. If reuse and residue cannot be distinguished at one locus, mark that part unresolved while preserving independently established parts.

