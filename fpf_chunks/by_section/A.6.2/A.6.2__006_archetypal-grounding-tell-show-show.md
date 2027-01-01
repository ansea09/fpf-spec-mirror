---
chunk_kind: "child"
pattern_id: "A.6.2"
pattern_title: "Effect-Free Episteme Morphing: Laws for Mathematical Relations Between Epistemes"
section_id: "A.6.2:5"
section_title: "Archetypal Grounding (Tell–Show–Show)"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.2/A.6.2__006_archetypal-grounding-tell-show-show.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "A.6.2 — Effect-Free Episteme Morphing: Laws for Mathematical Relations Between Epistemes"
  - "A.6.2:5 — Archetypal Grounding (Tell–Show–Show)"
line_start: 21576
line_end: 21672
dependencies:
  - "A.6.0"
  - "A.6.1"
  - "A.6.3"
  - "A.6.4"
  - "A.6.5"
  - "C.2.1"
  - "C.29"
  - "C.3"
  - "C.6"
  - "E.10.D2"
  - "E.17"
  - "E.17.0"
  - "E.18"
  - "F.9"
  - "U.Mechanism"
  - "U.Signature"
keywords:
---

### A.6.2:5 - Archetypal Grounding (Tell–Show–Show)

The examples below show how EFEM is intended to be used across the EntityOfConcern and Description-episteme boundary, specification use, and Viewpoint/MVPK publication lanes.

#### A.6.2:5.1 - Conservative arrow to an episteme used as a specification: `Specify_DescEp_SpecDesc`

*Context.* You have a `U.MethodDescription` for a safety check and want a more formal description of the same Method for a named specification use, with checkable constraints or test-harness obligations. Before calling the relation conservative, identify the claims that already support those constraints.

*Shape.*

* Domain: episteme `X : U.MethodDescription` with `entityOfConcernRef(X) : U.MethodRef`, its complete content `content_D = content(X)`, and effective rules `scheme_D = referenceScheme(X)`; when the named engineering validation use selects viewpoint P, identify that selection separately.
* Codomain: episteme Y concerning the same Method and admitted for the named specification use, with `content_S = content(Y)` and `scheme_S = referenceScheme(Y)`. Recover whether the effective rules stay the same or change; writing an existing rule more explicitly does not itself change it. If the same named validation use continues, it preserves its selected viewpoint P separately.

The suffixes D and S distinguish these endpoint values. They declare no constituent kinds. Judge endpoint admissibility under the relevant description and specification-use criteria, compare complete identity under C.2.1, and test P2 separately. A testable limit on the Method’s result can make Y suitable for the intended check. If the limit adds an unsupported claim, the content changes and the proposed arrow fails P2.

`Specify_DescEp_SpecDesc` is a species of EFEM only when all of these hold:

* `entityOfConcernChangeMode(Specify_DescEp_SpecDesc) = preserve`. The shared Method establishes endpoint EntityOfConcern equality; the Method entity itself is not a logical premise.
* P1 — effect-free: it is the declared arrow between the two epistemes; any operation application that produces Y is separate.
* P2 — conservative: every assertion in Y, including behavioral claims, constraints, and test obligations, traces to claims in X, an additional named source episteme, or an independently current fact under its named relation and effective scheme.
* P3-P5 — category structure and scope: the declared arrows compose only when their endpoints and P3 mappings agree. P5 includes the named engineering scope, operating conditions, effective scheme, or selected viewpoint in the formal domain only insofar as the arrow law depends on them. Keep separately any such condition or viewpoint that changes the named validation or receiving-use claim.

Check the basis of each threshold and acceptance rule the author adds. If Y also says someone must provide a test harness, check the source of that duty separately. Any assertion without support in the admitted sources and facts defeats P2. Identify the unsupported assertion in Y. To establish where it came from, identify the application or Work that introduced it and the production relation when these are known. To decide whether the new test is stricter, compare the cases that pass. A stricter test rejects some cases that passed before and admits no new ones. A replacement can also change decisions in both directions.

**Example of a restriction supplied by another part of the method.** Consider the design check in C.40 §4.2.1. Under X a drawing for a light load passes with standard or high-rated fittings. For a heavy load it passes with high-rated fittings and fails with standard ones. Suppose the generator offers the same drawing for light loads alone. Two authors specify the check on these offers differently. Their rules are “Pass every drawing” and “Pass exactly the drawings for light loads.” Both give the required decisions on this input range. To justify either rule from X on these offers, include the restriction on the generator among the premises. Which new cases would require a change if the next developer applied the same wording to a wider range?

* “Pass every drawing” would admit a heavy load with standard fittings. Excluding just that combination suffices.
* “Pass exactly the drawings for light loads” would exclude a heavy load with high-rated fittings. To support that new use, change the second rule.

Now allow all four combinations. If the checker can see only the rating on the same drawing, try the two loads with standard fittings. It must pass one and refuse the other. No change to the rule on ratings alone can do that. C.40 §4.2.1 shows how to change what reaches the checker.

**Back to the specification.** State where the rules agree and what keeps the inputs within that range. Check other obligations separately, including any required way of performing the test (A.3.1 §4.7). To locate the restriction, inspect the rules installed in the generator and the checker. To explain a particular run, trace what each received and did (§4.3.2). When only light loads reach the check, the accepted drawings alone cannot tell you which rule the checker used.

Keeping episteme identity, describing use, and production separate matches A.7 and E.10.D2. Under C.2.1, each Description episteme is identified by its complete claim content, its EntityOfConcern, and its effective ReferenceScheme. Identify each describing use or production relation separately.

`Specify_DescEp_SpecDesc` is an optional EFEM species under the conditions above. E.10.D2 governs the receiving specification use; the declared arrow relates the two independently identified epistemes. If the endpoints serve as models, B.5.MR separately tests a refinement or abstraction claim.

#### A.6.2:5.2 - Internal normalisation of a View (species of EFEM, `entityOfConcernChangeMode = preserve`)

*Context.* In MVPK you compute an engineering view `V` of a system description; you then normalise the view (sort, factor, put equations into normal form) without changing what it says.

Let `X = V_raw`, `Y = V_norm`. For this example, assume each episteme independently satisfies E.17.0's `U.View` membership condition. Compare the views as follows.

* In this example the same reference designates the system in both views. Resolve `entityOfConcernRef(X)` and `entityOfConcernRef(Y)` under their respective schemes. The resolved system must be the same even when the references differ.
* When grounding matters here, both views have the same grounding occurrence and grounding holon. This comparison describes the endpoints. It attributes no change in grounding to `NormalizeView`.
* If the normalization use selects a viewpoint, it selects the same P for both views. The selection is outside episteme identity.
* The source and receiving expressions selected for this comparison use the same representation language. Establish this by resolving each language reference under its applicable binding. One episteme may supply both endpoints and still be expressed in two different languages. Equal reference spellings alone do not establish equality of the two languages.

The EFEM `NormalizeView : X→Y`:

* has `entityOfConcernChangeMode(NormalizeView) = preserve`;
* has a source-to-receiving ClaimGraph difference consisting only of the declared normalization. If an `EpistemeEditionRelation` or another neighboring relation matters, name its predicate and participants on each side and compare the endpoint facts; `NormalizeView` does not change that occurrence. An assertion such as “normalised at edition E” is part of Y's ClaimGraph and must pass P2;
* is effect-free. A repeat check uses the next normalization arrow `n_Y : Y -> Z` under the fixed scheme and normalization rules. It must establish `Z = Y` under C.2.1 and `compose(n_Y, NormalizeView) ≃ NormalizeView` under the substrate's declared arrow equivalence, with a fixture for these arrows or a proof. In the identity fixture, the rule leaves already normalized Y unchanged and uses `n_Y = id_Y`; P3 then gives `compose(n_Y, NormalizeView) = NormalizeView`. The arrow `NormalizeView : X -> Y` is self-composable only when X = Y (P3-P4);
* is conservative (P2). To justify the stronger claim that the meaning is unchanged, recover the old assertions from the new ones as well. Before sorting, check whether position determined priority. When rewriting an equation, check both for allowed values lost and for extra solutions. Squaring both sides of x = 2 admits −2 unless you retain the sign condition.

MVPK can reuse the EFEM laws for these normalization arrows. Claim the relevant category and functor only when their mappings, unit laws, associativity and composition conditions are established under P3 and the selected MVPK profile.

#### A.6.2:5.3 - Retargeting sketch (`entityOfConcernChangeMode = retarget`)

*Context.* For this E.18 retargeting sketch, take the physical assembly `S₁` and functional network `S₂` as independently identified, different entities. The source episteme concerns `S₁`; the receiving episteme concerns `S₂`.

Inside EFEM, this becomes a species with `entityOfConcernChangeMode = retarget`:
* the source episteme describes the physical assembly `S₁`;
* the receiving episteme describes the independently identified functional network `S₂`;
* one arrow `r` relates the two endpoint epistemes under its declared formal rule; for a claimed receiving use, a separate A.6.4 assertion `q` states the invariant, visible loss, bounded receiving use, conditions, and polarity; when a current case is judged, its facts are tested against `q`;
* P2 checks only the formal consequence relation declared for `r`; when a current case is judged, the ordinary judgement tests its facts against `q`, and A.20 enters only when that proposition is an internal constraint.

The details belong to A.6.4 and E.18; EFEM provides the generic discipline.

#### A.6.2:5.4 - Worked endpoint-value and relation-read profile (engineering SystemDescription episteme kind)
*(informative)*

Suppose an engineer must decide whether two descriptions concern the same system and whether the second merely makes the first more precise. Establish what each description refers to under its own designation rules, then compare what each asserts. Two descriptions can identify the same system under different rules. If the second sets a limit on its behaviour, check whether that limit follows from the admitted sources and facts or adds an unsupported claim. The comparison below uses an engineering episteme of a dependent system-description kind whose EntityOfConcern is one `U.System`:

| Value named by the EFEM species | How it is identified | Use |
| --- | --- | --- |
| EntityOfConcern | `U.Entity` constrained to `U.System`; designated by `U.EntityRef` | identifies the system that the claims concern |
| claim content | the complete semantic content recovered under C.2.1:4.1.1 | carries the description or specification claims |
| effective ReferenceScheme | the operative designation and interpretation rules recovered under C.2.1:4.1.1 | makes the claims and their designations interpretable |

This table names the three values that identify an episteme; it is not a `RelationSignature` or SlotSpec table. C.2.1:4.2.1 supplies `EntityOfConcernSlot` when a receiving use needs a designation of kind `U.EntityRef` that resolves to a `U.Entity`. A claim-content or scheme comparison uses the values above; additional typed substitution needs its own independently governed range and SlotSpec.

An EFEM species states how the endpoint values compare. If its rule uses a selected viewpoint, empirical-grounding relation, or representation relation, it names the occurrence or use qualification separately and reads or compares the endpoint facts without changing the occurrence.

Two typical EFEM species over this kind are:
* `Specify_DescEp_SpecDesc_Sys : SystemDescription → SystemSpec` — an `EntityOfConcernChangeMode = preserve` species that:
  * relates independently identified source and receiving epistemes with the same EntityOfConcern, makes their effective ReferenceSchemes explicit, and cites any separately obtaining empirical-grounding relation or viewpoint selection only when the formal relation depends on it;
  * satisfies P2 only when every claim in the receiving specification is recoverable from source ClaimGraphs or independently current facts under named relations and schemes; the unchanged EntityOfConcern is an endpoint identity condition, not a proposition or additional premise;
  * satisfies C.2.1:7.1 by declaring its endpoint-value comparison, named relation-read profile, and change mode.

* `Normalize_EngView` — a family of view-normalisation EFEM arrows `n_X : X -> Y` between `U.View` epistemes (again with `EntityOfConcernChangeMode = preserve`) that:
  * states how the formal relation uses the three C.2.1 identity values and makes the source-to-receiving ClaimGraph difference explicit; any difference between separately obtaining endpoint facts that it compares is named by the predicate and participants, and any normalization application remains separate;
  * is effect-free. A repeat claim identifies the next arrow `n_Y : Y -> Z` under the same rules, establishes `Z = Y` under C.2.1, and witnesses `compose(n_Y, n_X) ≃ n_X` under the declared arrow equivalence, as in §5.2;
  * is conservative (P2): every assertion in Y is recoverable from the identified source ClaimGraphs and admitted facts under the declared schemes, including any assertion about edition, provenance, or evidence.

Concrete `A.6.3/A.6.4/E.17.*` patterns for engineering description and specification-use idioms state explicitly, under C.2.1:7.1 and `CC-EFEM.*`, which of the three C.2.1 endpoint values remain the same or differ and which separately obtaining relation occurrences their arrow rules read or compare.

