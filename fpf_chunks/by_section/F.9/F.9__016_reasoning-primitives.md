---
chunk_kind: "child"
pattern_id: "F.9"
pattern_title: "Relate Local Meanings across Contexts (Alignment and Bridge)"
section_id: "F.9:14"
section_title: "Reasoning primitives"
source_path: "FPF-Spec.md"
output_path: "by_section/F.9/F.9__016_reasoning-primitives.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "F.9 — Relate Local Meanings across Contexts (Alignment and Bridge)"
  - "F.9:14 — Reasoning primitives"
line_start: 150751
line_end: 150842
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

### F.9:14 - Reasoning primitives

These conceptual judgements do not supply work-enactment, card-completion, registry, publication, permission, or authorization rules.

#### F.9:14.1 - Direct Bridge occurrence

```text
P = <kind, symmetry-or-orientation, endpoint-readings,
     relation-condition, applicability-and-as-of,
     Boolean-truth-condition, stop-dependencies>

Bridge(A, B; P) obtains
iff
  A and B resolve to exact F.17 SchemeSenseCell values,
  semanticContext(A) != semanticContext(B),
  applicable(P, A, B, asOfBasis),
  bridgePredicate(P, A, B) = true,
  and requiredDependencies(P) are present.
```

The proposed use, its direction, its rule and tolerated loss, the claim's polarity, the reliance result and the Card are outside `P`. An asymmetric relation retains its endpoint orientation in `P`.

#### F.9:14.2 - Bounded-use proposition

```text
Bridge(A,B;P) obtains as b
and C is a C.2.1 claim with
  EntityOfConcern = b,
  ClaimGraph affirming or denying that b suits use u in direction d under rule r with tolerance t,
  and an effective ReferenceScheme interpreting those designations
=> C is a bounded-use claim about b for <u,d,r,t> with that polarity.
```

Here and in §§14.3–14.5 an affirmative `C` asserts suitability. Try substituting “the transfer was proposed” for “the transfer is suitable”. Even with the same participants, direction, rule, tolerance and affirmative sign, the proposed use can still fail. To judge it, apply §4.2. Changing `u`, `d`, `r`, `t` or polarity changes `C` while `b` can stay fixed. Affirmative polarity is not evidence reliance, assurance, authorization, or occurrence.

#### F.9:14.3 - Ordinary A.10 reliance

```text
C is current and affirmative for <u,d,r,t>
and EP is the descriptive A.10 evidence-provenance path for C and u, citing independently established direct relations
and RelianceDisposition(EP,u,d,r,t) = pass
=> the reader may rely on C only for that bounded evidence use.
```

A non-passing or narrower disposition supplies no support for the attempted use. The disposition is a local A.10 classification statement, not a new result kind.

#### F.9:14.4 - B.3 assurance branch

```text
C is current and affirmative for <u,d,r,t>
and an actual named assurance claim about this use is current
and its B.3 AssuranceResult carries the same bounded assurance use
and disposition = supported-for-use
=> assurance supports only that bounded use.
```

A `narrowed` disposition supports only its stated narrower use. `abstain`, `evidence-needed`, `reopen`, or `blocked` stops the attempted use. If no assurance claim is current, do not open B.3. A consequence, display, or local threshold creates no assurance claim.

#### F.9:14.5 - Receiving occurrence stays separate

```text
Bridge b obtains
and C is affirmative for proposed use u
and current reliance supports C for u
=> these premises alone do not establish that anyone carried out the use through Work, an assertion, a publication, a relation or an operation application.
```

A claim about an actual receiving object needs the participants or arguments, obtaining or performance facts, and identity supplied by its subject pattern.

#### F.9:14.6 - Direction guard

Relation symmetry or orientation does not select `d`. Each proposed direction receives its own bounded-use claim. For inclusion, a broader-to-narrower use needs its own grounds. If it requires refined meanings, test their Bridge separately. A reverse use can be rejected while the original Bridge stands.

#### F.9:14.7 - Chained-use guard

```text
Bridge(A,B;P1) obtains
and Bridge(B,C;P2) obtains
=> no Bridge(A,C;P3) follows without showing that P3 applies and holds.
```

For a proposed use through both correspondences, follow the result of the first into the rule for the second. Judge the end result against the receiving tolerance over the admissible cases. Local losses may reinforce or offset one another. Where that distinction matters, preserve their dependence or use a justified bound for the combined loss. Cite each Bridge used and establish current reliance on this composite claim. If a direct A-to-C correspondence is needed, establish it under its own profile. The first two proofs may suffice. Two proper inclusions in the same direction over one domain with the same middle meaning give a proper inclusion from the first to the last. Two partial overlaps allow even disjoint ends.

#### F.9:14.8 - Candidate-card guard

```text
candidate or negative Bridge Card exists
=> no positive Bridge occurrence follows.
```

The card concerns the admitted direct Bridge relation kind and places proposed endpoints, profile, ClaimMode, and polarity in its ClaimGraph. It creates neither relation nor receiving occurrence.

