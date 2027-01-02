---
chunk_kind: "child"
pattern_id: "E.17"
pattern_title: "Multi‑View Publication Kit"
section_id: "E.17:6"
section_title: "Rules and Invariants (normative)"
source_path: "FPF-Spec.md"
output_path: "by_section/E.17/E.17__007_rules-and-invariants-normative.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "E.17 — Multi‑View Publication Kit"
  - "E.17:6 — Rules and Invariants (normative)"
line_start: 136780
line_end: 136813
dependencies:
  - "A.10"
  - "A.15.4"
  - "A.20"
  - "A.21"
  - "A.22"
  - "A.6.2"
  - "A.6.3"
  - "A.6.3.RT"
  - "A.6.3.RT.OE"
  - "A.6.4"
  - "A.6.9"
  - "A.7"
  - "B.3"
  - "C.2.1"
  - "C.2.P"
  - "C.29"
  - "E.10"
  - "E.10.D2"
  - "E.17.0"
  - "E.17.1"
  - "E.17.2"
  - "E.17.AUD"
  - "E.17.EFP"
  - "E.17.ID.CR"
  - "E.24.PUB"
  - "E.8"
  - "F.9"
  - "F.9.1"
  - "U.View"
keywords:
---

### E.17:6 - Rules and Invariants (normative)

**Local publication-composition test.** For a claim about specified objects, arrows and forms, check the applicable local properties. For a law over a category, use the domain-wide conditions below.

1. `identity`: `Emit_s(id_X)` is the identity face morphism for `FaceObj_s(X)`;
2. `composition witness`: compare the face for `g o f` with the composition of the faces for f and g under the selected equality. A verified match supports this pair. A failed comparison leaves the composition claim unavailable for this pair.
3. `no-new-claim diff`: compare the meaning and conditions of the face with the selected source episteme, including any paraphrase, pin or conservative construction.
4. `monotone promotion`: a richer face adds fields, pins, or typing without retracting or strengthening the source claim;
5. `scope non-widening`: `U.PublicationScope` stays within the claim or work scope used by the selected description.

For the optional formal profile, declare the source objects and arrows in scope, the target face category for each form `s`, and the equality used there. Give the rule that sends each object X to `FaceObj_s(X)` and each source arrow `f : X -> Y` to an arrow `Emit_s(f) : FaceObj_s(X) -> FaceObj_s(Y)`. Specify its action on the information retained by the face. For a function on represented inputs, put two source inputs in the same group exactly when they have the same representation on the face. If the required represented output is constant in each group, send each represented input to that common output. Distinct required outputs in one group defeat this construction (C.29.1:4.4).

**When do the identity and composition laws follow from the construction?** Suppose the objects are sets and the arrows are functions on both sides, with ordinary composition and equality on all inputs. Use one fixed function to represent the values of each source set. Suppose every face value represents at least one source value and the construction works for every arrow. Then the identity leaves each represented input unchanged. For two successive steps choose any source input with the given representation. Applying the first arrow on the face gives the representation of the first source result. The next arrow on the face can use that very source result as representative, so it gives the representation of the composite result. This proves both laws. If the face admits additional inputs, also specify what each total function does there and check the laws there. Other constraints on the arrows need their own checks. The laws alone could hold even if each nonempty source set were represented by a single value. The only function between two such one-value sets preserves all the required compositions while telling the reader nothing about distinctions within either set. Apply §5.6 to the reader’s task.

1. **Functoriality and typing per face.**
   * For each object X in the claimed domain, `Emit_s(id_X) = id_{FaceObj_s(X)}`.
   * For every composable pair `X -f-> Y -g-> Z` in that domain, `Emit_s(g o f) = Emit_s(g) o Emit_s(f)`. Derive the laws from the action on arrows, check the identities and all pairs of a finite domain, or define the action on a generating presentation and show that it respects its defining relations and extends to the specified action. A use concerning one composite can end at its verified equality.
   * If `f : X -> Y`, then `Emit_s(f) : FaceObj_s(X) -> FaceObj_s(Y)` is total in the selected formal substrate. An ill-typed composite blocks that formal claim. Weakening conformance does not repair it.
2. **Face-promotion coherence.**
   * A more explicit form `t` may encode the same claims differently. Before composing arrows for `s <= t`, put both actions in a common target category, directly or via specified functors. Equality below concerns the translated actions. If translation merges outcomes, check that the recipient can treat them alike. To infer equality of the original arrows, show the translation reflects that equality.
   * For a natural promotion give a component `PromoteFace[s->t]_X : FaceObj_s(X) -> FaceObj_t(X)` for every object. For every arrow `f : X -> Y`, establish `PromoteFace[s->t]_Y o Emit_s(f) = Emit_t(f) o PromoteFace[s->t]_X`. Does the conversion supply the fuller card for that very source? Commuting with updates alone leaves this open. If the only update is the identity, every function between the two sets of cards commutes with it. Could one function of the short card alone recover the right fuller card? For the function construction above, group source values that give the same short card. If the fuller cards differ within a group, that conversion needs more information. Going back to the source can supply that information, but then the conversion has an additional input. If each group has one fuller card, send the short card to that common card. On represented inputs either order then gives the fuller card for the source result. To recover the shorter card from the fuller one, reverse the test. If two different full cards produce the same summary, this last recovery can still succeed when exact promotion cannot. For functors on the stated domain, checking the squares on generators suffices when they generate all arrows. For a claim about just one arrow, its square is sufficient.
   * For a coherent family in that common category require identity promotion for `s -> s` and equality of direct promotion `s -> u` with promotion via any admitted `s <= t <= u`. `AssuranceLane` stays outside the default chain.
3. **Source episteme and construction.**
   * Every `Emit_s` use names the source episteme edition. It resolves a `publicationViewpointRef` only when the selected episteme is claimed as a `U.View` or the formal operation's definition depends on that viewpoint.
   * Apply A.6.3 to viewing constructions preserving the EntityOfConcern. Test a change of subject under A.6.4. The face constructor is not a species of `U.EpistemicViewing`, and A.6.3 does not establish `U.View` membership.
   * Changed claim content, EntityOfConcern, or effective reference scheme identifies another episteme under C.2.1. Changed form, carrier, or publication occurrence does not by itself.
4. **Pin discipline.** Numeric or comparable claims used from a face retain the unit, scale, reference-plane, and edition pins required by the applicable characteristic and measurement patterns.
5. **Actual publication Work.** When reporting who built, rendered, uploaded or delivered a face, apply A.13 at the scale of the claimed contribution and A.15.1 to the actual Work. For precise assignment-bound attribution, relate each relevant contribution to that performer's own obtaining assignment under F.6. Missing attribution alone leaves an independently admitted publication Work intact.
6. **Publication and carrier separation.** E.24.PUB identifies the selected episteme edition, publication occurrence, expression, reusable form and carrier separately. A.10 supplies the evidence/provenance source-to-use path, G.6 supplies addressable path citation, slicing, and local refresh, and B.3 supplies any assurance claim.
7. **Cross-context and reference-plane use.** For a semantic crossing, recover the F.17 endpoint senses, F.9 Bridge, and separate bounded-use claim. For a plane-dependent value, retain the characteristic, selected `ReferencePlane`, and applicable transfer or comparison rule. Add A.10 or B.3 only when reliance is current; an optional F.9 `CL` summarizes evidence strength and never grants use. Visual juxtaposition and scheme difference alone establish none of these claims.
8. **PublicationScope discipline.** For a face use v selecting episteme E, `PublicationScope(v)` does not exceed the claim scope on which that publication relies. A capability description may also cite a work scope, but the publication scope does not grant work admissibility. `PromoteFace` does not widen either scope.

The equations are conceptual-form constraints on the optional morphism-publication profile. They do not turn face symbols, formulas, or diagrams into world-side relations, viewpoints, views, publication occurrences, or work.

