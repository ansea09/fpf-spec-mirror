---
chunk_kind: "child"
pattern_id: "F.9"
pattern_title: "Relate Local Meanings across Contexts (Alignment and Bridge)"
section_id: "F.9:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/F.9/F.9__006_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "F.9 — Relate Local Meanings across Contexts (Alignment and Bridge)"
  - "F.9:4 — Solution"
line_start: 151722
line_end: 151807
dependencies:
  - "A.10"
  - "A.13"
  - "A.15.1"
  - "A.2"
  - "A.2.1"
  - "A.6.3.CSC"
  - "A.6.5"
  - "A.6.9"
  - "A.6.REL"
  - "B.3"
  - "C.2.1"
  - "C.26.1"
  - "C.26.2"
  - "C.29"
  - "C.3"
  - "E.10.ROLE"
  - "E.17.ID.CR"
  - "E.24.PUB"
  - "F.0.1"
  - "F.10"
  - "F.17"
  - "F.18"
  - "F.4"
  - "F.5"
  - "F.6"
  - "F.7"
  - "F.8"
  - "F.9.1"
keywords:
  - "A.10/B.3 reliance"
  - "LocalSenseClaim> projections"
  - "different <ReferenceScheme"
  - "exact F.17 SchemeSenseCell endpoints"
  - "inverse/composition checks"
  - "obtaining Bridge"
  - "optional CL evidence-strength shorthand"
  - "optional card"
  - "quantum/coarsening exit"
  - "relation-semantic profile"
  - "separate C.2.1 bounded-use claim"
---

### F.9:4 - Solution

Identify the conclusion for which the meanings matter. For a question about their semantic relation, choose the two senses whose correspondence would settle it. For a question about the practice they describe, follow each contribution to the result the recipient needs. One may supply information to the other, or independently produced findings may both have to apply to the same case. Which distinction would change what the recipient can conclude? A semantic relation can supply a premise. Establish the connection in the practice when the conclusion depends on it. If the inquiry needs a Bridge, resolve its two local senses as exact F.17 `SchemeSenseCell` coordinates:

```text
<ReferenceScheme by value, LocalExpression, LocalSenseClaim>
```

For F.9, **semantic bounded context** is a Plain practice name for the local interpretation basis recovered from one exact cell's `<ReferenceScheme, LocalSenseClaim>` projection. It names this interpretation basis, not a separate FPF entity, relation participant, or selected model-use Structure.

Two expressions under the same projection remain with ordinary designation and scope operations. Different projections make a Bridge question possible but do not make a Bridge obtain.

When the two cells are from different semantic contexts, [identify whether the senses belong to the same family and which relation to test](https://fpf.tools/F.9:6), declare one relation-semantic `BridgePredicateProfile` and test it against their current meanings. Shared spelling, different schemes, a mapping implementation, a card, a registry entry, evidence, an assessment score, or publication establishes none of those facts by itself.

#### F.9:4.1 - Direct Bridge relation

`Bridge` is a direct species of `U.Relation`. Its reusable `RelationSignature` has exactly two participant meanings:

| SlotKind | ValueKind | refMode | Participant meaning |
| --- | --- | --- | --- |
| `SourceSenseCellSlot` | F.17 `SchemeSenseCell` coordinate | `SenseCellAddressRef` | The exact source local sense, resolving its by-value reference scheme, local expression, and local-sense claim. |
| `ReceivingSenseCellSlot` | F.17 `SchemeSenseCell` coordinate | `SenseCellAddressRef` | The exact receiving local sense used by the claimed semantic relation. |

Only the two endpoint meanings are RelationSignature participants. `CL`, Loss Notes, `U.ClaimScope`, an admitted-use qualifier, evidence, counterexamples, policy, time or as-of values, `BoundedModelUseStructure`, description, Card, publication, registry identifier, form, and carrier are qualifiers or neighboring objects. No proposed-use field, use direction, use-specific rule, permitted-loss tolerance, assertion, or reliance result is a third participant.

The reusable Bridge declaration is one independently constituted C.2.1 episteme whose exact EntityOfConcern is the direct `Bridge` relation kind. The same declaration episteme is used relation-facing as the compatible `RelationSignature`; its two SlotSpecs declare participant meanings but create neither endpoint nor occurrence.

The relation kind, declaration episteme, RelationSignature use, SlotSpecs, actual cells, obtaining occurrence, assertion, occurrence-description episteme, Card, and publication remain distinct.

An F.9-local `BridgePredicateProfile` is a by-value predicate declaration, not a U-kind, participant, card, claim, or evaluation result. Direction is stated in the Bridge kind and endpoint orientation when the predicate is asymmetric. Its identity-bearing content is only:

1. the `BridgeKind` and its kind-defined symmetry or endpoint orientation;
2. the exact source and receiving endpoint-sense readings, including their `senseFamily` readings where material;
3. the relation-kind-specific congruence, difference, or loss condition, distinct from observed Loss Notes and a proposed use's permitted-loss tolerance;
4. the applicability and as-of basis for testing that condition;
5. the Boolean truth condition; and
6. every stop dependency whose absence prevents a truthful result.

The profile contains no proposed-use field, use direction, use-specific correspondence rule, permitted-loss tolerance, bounded-use proposition, assertion polarity, evidence-reliance classification, assurance claim, authorization, or receiving object.

`Bridge(SourceSenseCell, ReceivingSenseCell; BridgePredicateProfile)` obtains exactly when:

- both endpoint references resolve to exact F.17 `SchemeSenseCell` values;
- their semantic-context projections differ;
- the profile applies to those endpoint readings at its stated as-of basis;
- the current endpoint meanings satisfy its kind-specific correspondence or difference condition and Boolean truth condition; and
- every required dependency is present.

If the profile excludes the case or date, state where its applicability ends and leave the relation for that case to a profile that covers it. If an endpoint is unresolved, the projections are the same, a dependency is missing, or the predicate is false or unresolved, assert no positive occurrence and state the exact exit: ordinary designation, `unresolved SenseCell endpoint`, `same semantic context`, `missing Bridge dependency`, `Bridge predicate false`, or `Bridge predicate unresolved`.

**Admitted-use qualifier.** The Bridge declaration admits this relation only as the semantic-correspondence or semantic-difference premise for a comparison, explanation, translation, naming, or other bounded-use claim. The nearest non-use is substitution on the strength of the Bridge alone. The Bridge creates no scope result, model-use crossing, local system-role kind, assignment occurrence, Work, evidence authority, status transfer, U-kind admission, publication, or other subject relation. This use boundary is a declaration or description qualifier; it is neither a participant nor profile identity and grants no specific use.

**Non-optional occurrence identity and recurrence rule.** `BridgeOccurrenceIdentityRule` identifies the occurrence by the exact endpoint cells together with the exact profile. For an asymmetric kind, the ordered source-to-receiving tuple is identity-bearing and an inverse relation requires another profile and directed occurrence. For a symmetric kind, swapping only the readable presentation of the same canonical endpoint pair does not create another occurrence. A changed endpoint or changed relation-semantic profile identifies another candidate.

A Bridge is non-recurrent for one fixed canonical endpoint tuple and exact profile: at most one occurrence has that identity. Repeated tests, assertions, descriptions, Cards, registry rows, or publications neither split nor repeat it.

A later applicability or as-of basis changes the profile and therefore opens another occurrence candidate. If a claimed lapse and resumption cannot be represented by an endpoint or profile change, stop at `missing Bridge recurrence basis` rather than inventing two occurrences with one identity. Changed proposed use, direction, rule, tolerance, evidence path, reliance disposition, assurance claim, Card, registry entry, publication, form, or carrier never reidentifies or recurs the fixed Bridge.

#### F.9:4.2 - Judge a bounded use separately

When the question is whether an established Bridge `b` suits a particular use, work back from the recipient’s intended inference or action. Take a step the recipient must justify. Trace the distinctions it needs back to the source. Use the agreed limits on error or omission. To propose a tolerance, try dropping or blurring one of those distinctions. Which cases could then look alike to the recipient? Check losses together. When larger losses can only remove information, look for a bound within which the step remains justified. Otherwise specify which combinations it tolerates. Keep any proposed limit separate from one already accepted. Group source cases by what the recipient can tell at that step from the translation and any other information the use allows. For a guarantee in every case, take each group in turn. Does the proposed rule give an answer that meets the agreed tolerance throughout that group? The answer can differ between groups. When devising a rule for that guarantee, strike out each answer that would exceed the tolerance in even one case in the group. Among those still possible, look for a choice the recipient can make in time. If the use restricts which rules are possible, check that one permitted rule can deliver suitable choices in all the groups. If the recipient must retain a later choice, work back from each promised option to the preparation it needs. Can the recipient keep them all available together until the choice is due? If the agreement instead limits the share of errors, apply the same proposed rule throughout and compare the resulting share over the agreed population with that limit. To devise a rule for a fixed, nonempty finite population with one equally weighted decision per case, count how many errors each available answer would cause in its group. Where the groups partition the population and you can choose independently from complete finite lists, minimise the total by choosing an answer with the fewest errors in each group. The counts add and no other choice can reduce any of them. Where choices are linked, compare the totals for permitted combinations. Where a check fails, preserve the distinction, restrict the use to a range for which the rule works, or reject that use. Name the finding that must survive translation. One counterexample can refute a universal guarantee. To warrant it show how the rule preserves the finding over the stated range. Leave suitability open where neither conclusion follows.

**Which answer can you infer in each direction?** Suppose every case that passes a narrower test also passes a broader one. A pass on the narrower test entails a pass on the broader one. A definite failure on the broader test therefore rules out a pass on the narrower one. If some cases pass both tests and others pass only the broader one, a pass on the broader test alone leaves the narrower result open. Apply these rules to the same case under the conditions that warrant the inclusion. To rule out the property itself, establish that every case with that property would have passed the broader test. Check also that a reported failure was an actual negative result. For a missing report, ask which outcome would necessarily have left a report visible here by now. Its absence rules out that outcome under those conditions. If both outcomes allow silence, the absence alone leaves both open. If neither does and these are the only outcomes, check your assumptions. Judge each inference as a separate use. The orientation of the Bridge stays the same.

**Describe each use separately.** Give the following particulars in the bounded-use claim.

- `u`: what the reader proposes to compare, substitute, translate, publish, or otherwise do;
- `d`: the exact source-to-receiving direction for that use;
- `r`: the use-specific correspondence rule;
- `t`: the semantic-loss tolerance for that use; and
- whether the claim is affirmative or negative.

**Check the judgement you can actually recover.** Take the proposed transfer back to the step the recipient has to justify. Suppose the proposed correspondence rule would lose a distinction the recipient needs, exceeding the agreed tolerance. Could the assertion in the record still be true? Someone could have *proposed* that transfer. The assertion that the Bridge *suits* this use would then be false. What wording or convention supplies that difference? If both readings fit, leave the attribution open. Where the task is to decide suitability now, use the reasoning above even if nobody recorded a judgement.

For a judgement of suitability, the C.2.1 claim concerns the exact Bridge `b` (its EntityOfConcern). Its ClaimGraph affirms or denies that `b` suits `u` in direction `d` under rule `r` with tolerance `t`. Its effective ReferenceScheme makes that assertion interpretable. That C.2.1 triple identifies the claim episteme. Changing `u`, `d`, `r`, `t` or polarity changes the claim, not the Bridge.

An affirmative claim is one premise for the proposed use. It is not a permission, authorization, evidence-provenance relation, reliance classification, assurance claim, decision, or occurrence of that use. A negative claim says that the Bridge is not suitable for the named use; it does not make the Bridge cease to obtain.

For ordinary evidence reliance, recover the descriptive A.10 evidence-provenance path, the independently established direct relations it cites, and local `RelianceDisposition` for the same bounded use. Only `pass` supports reliance on the affirmative claim for that use; `degrade` supports only its named narrower use, while `abstain`, `reopen`, `evidence-needed`, `assurance-needed`, or `blocked-current-use` supplies no passing classification.

Use B.3 only when an actual named assurance claim about the proposed use is current. Require its result for the same bounded assurance use; a non-positive disposition stops or narrows that use. If a domain rule requires an assurance claim and none is current, report the need or block the use (§17.2). The Bridge, display, consequence or A.10 disposition creates no assurance claim.

Neither an A.10 passing disposition nor a B.3 `AssuranceResult` with `disposition=supported-for-use` is legal, policy, or deontic authorization. If authorization is needed, recover it under its direct pattern.

If a later claim says the use happened, recover the actual Work, assertion episteme, publication occurrence, direct relation, operation application, or other object under its own pattern; the `u` designation in the ClaimGraph names the proposed use and is not that occurrence.

