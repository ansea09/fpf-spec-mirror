---
chunk_kind: "child"
pattern_id: "A.14"
pattern_title: "Mereology: Components, Portions, Aspects & Phases"
section_id: "A.14:5"
section_title: "Formal cores (normative semantics)"
source_path: "FPF-Spec.md"
output_path: "by_section/A.14/A.14__006_formal-cores-normative-semantics.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.14 — Mereology: Components, Portions, Aspects & Phases"
  - "A.14:5 — Formal cores (normative semantics)"
line_start: 34104
line_end: 34199
dependencies:
  - "A.1"
  - "A.15"
  - "A.15.1"
  - "A.19"
  - "A.2"
  - "A.2.1"
  - "A.3.1"
  - "A.3.2"
  - "A.3.4"
  - "A.6.5"
  - "A.7"
  - "B.1"
  - "B.1.1"
  - "B.2"
  - "B.3.5"
  - "C.13"
  - "C.16"
  - "C.27.TA"
  - "C.29"
  - "C.3"
  - "E.17"
  - "E.17.0"
  - "E.17.1"
keywords:
  - "AspectOf"
  - "ComponentOf"
  - "ConstituentOf"
  - "PhaseOf"
  - "PortionOf"
  - "aspect"
  - "belongs to"
  - "component"
  - "constituent"
  - "member"
  - "part"
  - "phase"
  - "portion"
---

### A.14:5 - Formal cores (normative semantics)

#### A.14:5.1 - PortionOf — metrical part of a measurable whole

**Intent.** Capture “some of the same stuff/extent”, governed by a measure that adds up.

**Applicability.** Any `U.Holon` that carries an **extensive** measure μ on the chosen scope
(examples: mass, volume, length‑of‑text, byte size, wall‑time budget).

Several expressions of one episteme can have different text lengths, pagination or encoded sizes. Attach the measure to the selected expression or carrier state, using C.2.1 and E.24.PUB to keep its identity separate from the episteme. An A.14 `PortionOf` claim additionally requires independently admitted part and whole holons. Ordinary counting within an expression can use that expression domain's rules directly.

**Primitive.** `PortionOf(x, y)` means: *x is a measured part of y of the same kind of stuff/content, allowing x = y; the strict case is ProperPortionOf under POR-2*.

**Axioms (A14‑POR‑\*)**

* **POR‑1 (Partial order).** PortionOf is reflexive, antisymmetric, transitive on its domain.
* **POR‑2 (Metrical dominance).** If `x ProperPortionOf y` then `0 < μ(x) < μ(y)` for the agreed μ.
* **POR‑3 (Additivity on disjoint portions).** Suppose `PortionOf(x,y)` and `PortionOf(z,y)` with `x ⟂ z` (no overlap). For a join admitted under the same additive measure and boundary rule, `μ(x ⊔ z) = μ(x)+μ(z)`. To admit that join as a portion, establish its holon identity and parthood. Either it is `y` itself or it must also satisfy POR‑2. Equal measures alone leave open a nonempty remainder of zero measure.
* **POR‑4 (Kind integrity).** x and y must share the same **measure kind** and **unit** (or a declared conversion).
* **POR‑5 (Boundary compatibility).** For physical wholes, the whole’s boundary encloses the union of its portions; cross‑boundary “leaks” are interactions, not portions.

Check POR-2 separately for the chosen measure. To test a proposed portion, delimit x and the remainder r independently of the amount sought. Establish that they cover y without overlap and that the measure adds over this division (C.13 §4.1.1). This gives `μ(y) = μ(x) + μ(r)` even before deciding which measured parts qualify as portions. A nonnegative remainder gives `μ(x) ≤ μ(y)`. If `μ(y)` is finite and both terms are positive, this proves `0 < μ(x) < μ(y)`. Where the decomposition is unavailable, justify the comparison separately.

If a proposed proper part has zero measure or the same measure as the whole, use a measure that distinguishes the portion and remainder, or retain the separately justified part relation under its own pattern.

**Didactic tests.**

- ✔ A 5 kg region of a 20 kg billet — PortionOf while the region and billet are admitted holons within that boundary.
- ✔ Take two such disjoint regions of the same billet. If their union is also admitted as a holon and part of the billet, its mass is 10 kg. It meets POR‑2.
- ✔ “The report text rendered on pages 1–10” — measure the span within the selected expression under fixed pagination. For a count in tokens, segment the whole once and assign each token to one span under a common boundary rule. Use PortionOf when the span and whole text are independently admitted holons and satisfy the same-content, measure and boundary rules.
- ✘ “The pump module of the plant” as an integrated structural part — use **ComponentOf** for that claim, not PortionOf.
- ✘ “The Methods section of the paper” as a conceptual part of its argument — use **ConstituentOf** for that claim, not PortionOf.

Either object may also support a separate PortionOf claim when it satisfies the same-stuff/extent, measure and boundary conditions above.

#### A.14:5.2 - PhaseOf — temporal part of the same holon

**Intent.** Capture “the same holon during a sub‑interval”, preserving identity through change.

**Applicability.** An enduring `U.Holon` with a recognised **holon identity** whose rule admits this restriction. Exclude Methods and use A.15.1 for Work (CC‑PHA‑5).

**Primitive.** `PhaseOf(x, y)` means: *x is y itself restricted to a proper time interval*. Identify that temporal part of the holon; a time-limited use of y or a claim about y retains its own applicability rule.

**Axioms (A14‑PHA‑\*)**

* **PHA‑1 (Strict temporal parthood).** `PhaseOf` is irreflexive, asymmetric, and transitive on proper temporal restrictions of one continuing holon. In particular, `PhaseOf(y,y)` is false: a whole-lifetime or self-reference is not a proper temporal part.
* **PHA‑2 (Proper interval and same holon).** `PhaseOf(x,y)` requires the interval of x to be a proper sub-interval of y's interval and the holon-identity rule to hold throughout both. It does not require x to be a maximal cell of a partition.
* **PHA‑3 (Nesting and overlap are allowed).** Temporal restrictions of the same holon may nest or overlap. A week may be part of a year-long phase, and a diagnostic window may overlap a calibration window. Those facts are not contradictions and do not by themselves select an aspect or partition.
* **PHA‑4 (Selected partition is an additional claim).** When a use needs exhaustive non-overlapping cells, declare one holon, one interval to be covered, one analysis aspect or partition rule, and the selected family of `PhaseOf` values. Only cells of that same explicitly selected partition must be pairwise non-overlapping and jointly cover the declared interval. Another aspect or rule may select a different, overlapping family.
* **PHA‑5 (Identity through change).** Properties may vary between phases while the holon's complete identity rule holds continuously. For an episteme, this includes its unchanged C.2.1 identity triple; a stable name or theorem statement alone does not establish that identity.
* **PHA‑6 (Identity failure).** If the holon-identity criterion fails, do not assert **PhaseOf** across that boundary. Apply the subject's identity and continuation rules; use **B.2** only for a whole-reidentification claim and declare MHT only after its conditions hold.

**Didactic tests.**

- ✔ “PumpUnit\#3 restricted to a proper interval **before** calibration” — PhaseOf(Pump\#3\_pre, Pump\#3).
- ✔ If `PhaseOf(Pump#3@week-32, Pump#3@2026)` and `PhaseOf(Pump#3@2026, Pump#3)`, transitivity also gives `PhaseOf(Pump#3@week-32, Pump#3)`. A high-vibration diagnostic window may overlap a calibration window for the same pump; neither is thereby a cell of one selected partition.
- ✔ “Specification episteme E during τ₂” — PhaseOf(E@τ₂, E) when E@τ₂ is identified as a proper temporal restriction of E itself and the C.2.1 identity triple remains unchanged. ✘ “Spec v2” — if a C.2.1 discriminator changed, identify another episteme and test `EpistemeEditionRelation(E_v1,E_v2)` separately; the label proves neither identity nor continuity.
- ✘ “Shift 1 of the same batch run” — use A.15.1 `TemporalPartOf_work`, `EpisodeOf_work`, `OperationalPartOf_work`, or another Work-part or occurrence relation whose predicate obtains.
- ✘ “Prototype vs. production unit” — identify each holon and any separately established relation. The labels alone select neither **PhaseOf**, **ComponentOf**, **ConstituentOf**, nor MHT.

#### A.14:5.3 - AspectOf — bearer-dependent structural part under one named facet rule

**Intent.** State that one identified bearer-dependent structural part is an aspect of its bearer under a named facet rule.

**Participants and qualifier.** `x` and `y` occupy the `U.Holon` parthood domain: `x` is the aspect and `y` its bearer. Each must already satisfy its applicable holon-kind and identity rule; `AspectOf` does not grant systemness, agency, or independent-whole status. The qualifier `f` names the facet rule used in this occurrence; it does not introduce a universal `U.Facet` kind.

**Primitive.** `AspectOf(x, y; f)` means: *x is the bearer-dependent structural part of y distinguished under facet rule f*. The notation shows the required qualifier; the public sentence may remain “x is an aspect of y under the f rule.”

**Obtaining conditions and properties (A14-ASP-*).**

- **ASP-1 (Identified occurrence).** To look for x, start with the property or contribution at issue. Follow how y makes that contribution or comes to have that property. In thought, change a part or how the parts fit together. Trace the effect to locate a possible structural part x. Check how x depends on this bearer. Using the proposed facet rule, say what has to persist for x to continue. Where the bearer could remain the same through different changes, try to distinguish a change that would preserve this part from one that would end it (§5.3, ThermalEnvelope-7). Name x, y, f, the relation occurrence, and the aspect-identity rule. The facet rule states what distinguishes x from the rest of y and what change preserves or ends this aspect.
- **ASP-2 (Structural dependence).** `AspectOf(x,y;f)` implies `ut:StructPartOf(x,y)`, `x != y`, and asymmetry for that occurrence. It implies none of ComponentOf, ConstituentOf, PortionOf, PhaseOf, collection belonging, or independent systemhood.
- **ASP-3 (Facet-local and non-transitive).** An occurrence under f gives no occurrence under another facet. `AspectOf` is not assumed transitive through another bearer or facet; state every relied-on relation directly.
- **ASP-4 (Bearer and aspect identity).** If the bearer is reidentified, or f and the aspect-identity rule no longer identify x, the old occurrence ends. A changed view, diagram, name, or measurement does not by itself change the world-side occurrence.
- **ASP-5 (Neighbor boundary).** A measured quality routes to `C.16`/`A.19`; a viewpoint or view to `E.17.0`/`E.17.1`; a representation or projection to `C.29` or its direct projection pattern; a selected temporal window to `PhaseOf` or `C.27.TA`; a selected partition to the pattern governing that structure. None creates `AspectOf` by selection alone.

**Didactic tests.**

- ✓ To find what limits heat loss from Reactor-7, follow the paths heat can take across its boundary. Inspect what limits transfer along those paths and how the pieces fit together. In this constructed case, Reactor-7 and ThermalEnvelope-7 are independently admitted holons. Here the thermal-boundary rule requires an enclosure without gaps. It distinguishes ThermalEnvelope-7 as the enclosure of insulation panels, seals, and boundary interfaces that constrains heat transfer across the reactor boundary. `AspectOf(ThermalEnvelope-7, Reactor-7; thermal-boundary)` obtains while that enclosure and Reactor-7 continue. Compare two changes under that rule. If the enclosure remains gap-free throughout a panel replacement, the aspect persists even though the panel list changes. If a gap opens, that occurrence of the aspect relation ends even if the panels remain connected elsewhere and the gap is later closed. Dismantling the enclosure, replacing the facet rule with a different boundary or reidentifying Reactor-7 also ends it. A changed temperature reading or dashboard view does not.
- ✗ “Safety is an aspect of the design” when *safety* is only a Characteristic, concern, viewpoint, or heading. Recover that claim first.
- ✗ “Pump-7 during warm-up is its thermal aspect.” Use `PhaseOf` for the proper temporal restriction and `A.19` for a measured thermal Characteristic when those claims obtain.

#### A.14:5.4 - CT2R-LOG and Compose-CAL handshake

- A direct structural parthood claim is usable without this assurance handshake. For each assertion check whether B.3.5 is prescribed or someone with authority to choose it has done so. The terms can give that choice to the recipient. If the profile covers this claim, link the claim through `tv:groundedBy` to its applicable current C.2.1 `Γ_m.sum` or `Γ_m.slice` construction-trace episteme and declare `validationMode=axiomatic`.

  The direct relation pattern decides whether the occurrence obtains and how it is identified; the relevant entity pattern decides identity through change. The trace only reports that basis.
- **PortionOf** uses the measured-portion `slice` account in `C.13:4.1.1` when B.3.5 is elected: identify the portion and whole, delimiting boundary, same-stuff/content basis, extensive measure and compatible unit. The aspect profile of `slice` has different conditions.
- **AspectOf** uses one current `C.13 slice` trace when that assurance branch is elected. The trace names the aspect, bearer, facet rule, relation occurrence, and identity conditions.
- **PhaseOf** is temporal parthood and shall not be grounded through `Γ_m`. Its assurance follows the same-holon and proper-interval criteria, the separately declared selected-partition rule when one is claimed, and `Γ_time` ordering (`B.1.4`).
- A collection's own belongs-to relation remains distinct from constructive parthood (`CC-MEM-2`). State its participants, what makes it obtain, and whether later belonging is the same occurrence or a new one under the collection's pattern. A direct claim needs no B.3.5 fields.

  If B.3.5 covers the assertion of belonging, declare `validationMode=axiomatic` and link the assertion through `tv:groundedBy` to one current `C.13 set` trace that reports the relation that already obtains. The trace supports neither a ComponentOf inference nor a universal prohibition on separately grounded parthood.

Two identity tests apply before relying on a trace. The same listed constituents can form a different whole when their direct assembly relations or rule differ. Conversely, a permitted constituent replacement can preserve the same whole. An equal input list, a repeated trace, or `validationMode=axiomatic` decides neither case.

