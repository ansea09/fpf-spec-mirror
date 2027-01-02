---
chunk_kind: "child"
pattern_id: "A.6.3"
pattern_title: "Episteme viewing - EntityOfConcern-preserving episteme construction"
section_id: "A.6.3:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.3/A.6.3__005_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.6.3 — Episteme viewing - EntityOfConcern-preserving episteme construction"
  - "A.6.3:4 — Solution"
line_start: 21994
line_end: 22120
dependencies:
  - "A.13"
  - "A.15.1"
  - "A.15.PROD"
  - "A.6.0"
  - "A.6.2"
  - "A.6.3.CR"
  - "A.6.3.RT"
  - "A.6.4"
  - "C.2.1"
  - "C.29"
  - "E.17"
  - "E.17.0"
  - "E.18"
  - "E.24.PUB"
keywords:
---

### A.6.3:4 - Solution

**Local mantra.** Start with the receiving use. Keep the EntityOfConcern fixed. Construct the required claims from the sources or examine the proposed result. Identify X and Y, the rule that connects them, and the losses that matter for the use. Include correspondence dependencies where the rule relies on them. Test `U.View` membership under E.17.0 when that is part of the question.

#### A.6.3:4.1 - Identify both epistemes independently

When Y is still to be written, identify X, its subject and the reading under which its claims hold. Start with a question the recipient must answer or a step they must perform. What must they know to answer it or take that step? Look in X for a fact, rule or explanation that could supply all or part of that knowledge. Trace the claim back to its inputs, conditions and links to other claims. To try a first contrast, take a condition on one claim and compare a case where it holds with one where it fails, if both are possible. Or vary the inputs and their connections as the source and the task permit. What could the recipient still establish or do in each case, given what else they will know in time? Select or combine premises that preserve the distinctions they need. Before using claims from different sources together, establish the correspondence their joint use needs. Two claims about one system can describe different configurations. Where alternatives remain possible, keep them distinct if they give different answers. Formulate Y with the conditions its claims inherit. If the sources can support only part of the requested result, return that part and the distinction still needed.

**Could any permitted summary serve the next decision?** Consider one report delivered in time under a fixed rule. Reporting leaves the available actions, rights and other evidence unchanged. Which cases must yield the same report? Link cases the author cannot distinguish in time. Also link cases whenever the terms require identical reports. Follow the links in either direction. Equality carries along a chain even if the author can tell its ends apart ([A.15.11 §4.3](https://fpf.tools/A.15.11:4.3)).

Inside each connected group, separate cases by what the recipient will know independently. If one suitable action suffices, find one that works and is both available and permitted in every case left together. If the recipient must keep every choice, [compare the full sets of actions](https://fpf.tools/F.19:4.3.1), including who can make each choice and which choices can be combined. For an exact answer, check that all those cases require the same answer. If the required test fails, even identifying the group would leave the recipient short of what the task requires. Trace the links responsible. Which observation could the author obtain earlier? What could the recipient check directly?

If the test passes, try to express each group distinctly using claims supported throughout it (§4.3). Take what the recipient needs to distinguish and compare the members. Where values differ, report the alternatives, bound their range or use a condition all meet. Try combining such claims. For each permitted report, use only what the recipient can know in time about its meaning and how it was chosen. Which groups could have produced it? A true claim sent for one group may hold in another. If the reporting rule is known and gives each group a distinct report, reverse the assignment to identify the group. Otherwise repeat the recipient’s test on the union of the groups still possible. Show how to obtain the agreed answer, suitable action or full choice there with the information and means available in time. For finite lists try assigning each group a report the author can produce in time. Check the terms and support for the whole assignment. Trying all such assignments covers every deterministic reporting rule because each must give one report per group. With several recipients of the same report, one assignment must serve them all. For interdependent actions [check the choices together](https://fpf.tools/C.32.LCA:4.4). If the message itself changes what the recipient may do, [rebuild the choices under its actual terms](https://fpf.tools/A.6.B:4.5).

For a proposed viewing with both endpoints available, identify each episteme under C.2.1 by its

- claim content;
- EntityOfConcern;
- effective interpretation rules, identified under C.2.1:4.1.1 (`ReferenceScheme`).

X and Y are separate epistemes whenever one of those identity discriminators differs. A filename, table, diagram, query result, `viewpointRef`, or publication form is not a substitute for either identity.

Identifying Y, including its effective reference scheme, provides one endpoint for the assessment. To assert a viewing, identify X as well and establish the construction and its laws in §§4.2–4.3. If the candidate leaves its claims or their subject unclear, identify what remains to construct or recover. A different EntityOfConcern calls for A.6.4 retargeting.

#### A.6.3:4.2 - Declare the viewing construction

A.6.3 viewing is a preserve-mode specialization of A.6.2's local effect-free arrow class, subject to the viewing construction and laws below. In the selected formal substrate, one viewing arrow is written `v : X -> Y` and has source episteme X and receiving episteme Y.

The reusable A.6.0 declaration describes the admitted local arrow family, rather than turning one arrow or endpoint pair into a kind:

```text
SubjectKind      = local A.6.2 EpMorphism type restricted to preserve-mode viewing arrows
RangedValueKind = admitted ordered-pair range over U.Episteme values satisfying the declared endpoint-kind constraints
ResultKind       = omitted; v is the declared subject and Y is its receiving endpoint
Applicability    = selected formal substrate, admitted endpoint kinds, viewing-rule conditions, and preserve mode
```

`EpMorphism` is a local mathematical type in the selected substrate, not a durable FPF U-kind. The arrow records the declared construction from X to Y. Section 4.6 separately governs an account of its execution.

A viewing declaration states:

1. X and Y;
2. that `EntityOfConcern(X)=EntityOfConcern(Y)`;
3. the claim-content construction from X and any additional named sources to Y;
4. how the source and receiving reference schemes are related;
5. preserved claim components, admitted omissions or losses, and prohibited strengthening;
6. applicability conditions and any fixed configuration needed for replay.

A separate assertion says whether this arrow supports one named receiving use and states any use-specific loss or conditions. If the current use needs an account of a query, rewrite, model, or other method being applied, identify that application and any admitted Work separately; `v : X -> Y` alone does not assert that they occurred.

#### A.6.3:4.3 - Apply the same-EntityOfConcern and conservativity laws

For every admitted `v : X -> Y`:

1. **Same EntityOfConcern.** X and Y designate the same EntityOfConcern. Similar labels, bridge claims, or one shared project do not establish this equality.
2. **No unsupported strengthening.** Every claim in Y is recoverable as a consequence, conservative re-expression, or explicitly admitted aggregation of claims in the identified sources under the declared reference and representation semantics. This includes claims about the EntityOfConcern and any asserted correspondence, evidence or evaluation facts.
3. **Declared loss.** Every omitted concern or claim family that affects receiving use is named, together with the condition under which the loss is admitted.
4. **Reference discipline.** A changed effective reference scheme is explicit. If the change alters available operations or representation semantics, use A.6.3.RT; apply C.29 when the transition uses a declared mathematical lens. Do not call such a change formatting.
5. **No hidden retargeting.** Subsystem-to-system, method-to-work, model-to-modeled-system, or episteme-to-publication changes are not same-EntityOfConcern viewing.

For a lightweight check, take each claim in Y—or each group covered by one rule—and point to the source claims and the selection, rewriting or aggregation rule that licenses it. Identify omitted claim groups where their loss affects the receiving use. An order for a full inventory calls for checking the whole source. If support cannot be established, leave that claim's admissibility in the viewing unresolved; if the rule demonstrably introduces an unsupported claim, the proposed construction fails the viewing law. A structural or domain check used as an approximation states what it cannot establish. Add a proof when disagreement, risk or the receiving use requires one.

Truth of source claims is a separate evaluation. Conservativity says what Y is licensed to claim from the sources; it does not establish that those claims are true in the world or adequate for a decision.

#### A.6.3:4.4 - Keep optional viewpoint selection and view membership separate

For the current use of receiving episteme Y, name the describing use and viewpoint P only when that selection changes what the receiver reads or checks. Keep Y, its EntityOfConcern, the use, and P distinct. Selecting P is outside C.2.1 identity and does not make E.17.0 conformance obtain.

After Y is identified, apply E.17.0 only when the current use needs `U.View` membership:

```text
EpistemeViewpointConformanceRelation(Y,P) obtains
  -> the same episteme Y is a U.View
```

Directly authored Y can qualify as a view without establishing an A.6.3 source-to-Y construction. Conversely, a valid A.6.3 construction can yield Y that fails P's concern-coverage or semantic-form rules and therefore is not a view under P.

#### A.6.3:4.5 - Distinguish direct and correspondence-mediated construction

**Direct viewing.** Y is constructed from X and fixed configuration only. The declaration names the claim selection or rewriting rule and any loss. No generic correspondence object is required.

**Correspondence-mediated viewing.** Y depends on several source epistemes or on relations between their claim-bearing contents. Take a claim you want to include. Check what it concerns in its source and in Y. Now examine each inference that combines claims from several sources. Which entities, conditions or versions would it need to match? Trace each claim back to what it describes and test the proposed match. Recover each direct correspondence, realization, trace, equivalence, or consistency relation under its governing pattern before using it. Then identify the C.2.1 episteme that states or describes those relations if the construction must cite it.

Plain `correspondence model` may name that claim-bearing episteme. It is not a public `U.CorrespondenceModel` kind. A graph edge or table cell may state or support a correspondence claim; its presence does not establish that the relation obtains. Judge the content and any evidence under the relation's governor and A.10. If a needed relation lacks a governor, return the missing-relation blocker or use A.6.RCD.

The viewing declaration cites the source epistemes and correspondence claims on which Y depends. If Y asserts facts about a correspondence episteme, evidence, or evaluation result, those assertions belong to Y's claim content and follow C.2.1's identity rule. The cited objects remain independently identified, and the assertions still require the support specified by the viewing law.

**What must be the same across several claims?** Suppose a reader needs one configuration that meets several criteria. Check what each link establishes. If it identifies only a design element, trace that element into the configurations that use it. Establish from the design or from evidence of operation which of those complete configurations meet the criterion under the conditions in question. Check what else has to be the same across the tests. If one setting must serve throughout, compare configuration and setting together. If each test permits a fresh setting, check that the performer can select and apply it with the information and time then available. Can those choices be made independently? Where they share a limit or an earlier choice affects a later one, take each candidate to include a single way of setting up and responding through all the tests. Extend the possible arrangements one test at a time, keeping every continuation still possible under the earlier choices ([C.37.MM §4.2](https://fpf.tools/C.37.MM:4.2)). Where the same evidence must guide a decision, try the same response across those possibilities (§4.1). Start with the candidates shown to meet the first criterion. For each further criterion keep only those shown to meet it too. Any survivor meets them together. A missing link can leave a candidate’s eligibility open. To establish that none qualifies, cover all possible candidates and show that each fails at least one criterion (C.37.MM §4.2).

**What if we have only totals?** Decide what counts as one candidate. For tests of the configurations themselves, count each configuration once. If one setting must pass every test of a configuration, count each permitted configuration–setting pair once instead. The bounds then count pairs. To count the configurations for which some setting works throughout, group the successful pairs by configuration and count each group once. Totals alone can leave this grouping unknown. Totals that allow a fresh setting for each test may not answer the question. Among the same `N` distinct candidates, `nᵢ` meet criterion `i`. How many meet them all?

`max(0, N − Σᵢ(N − nᵢ)) ≤ number meeting all ≤ minᵢ nᵢ`.

Each criterion rules out `N − nᵢ`. Together the exclusions can remove at most their sum. The smallest group meeting any one criterion limits the total. With only these totals, both bounds are attainable. For the lower bound, work through the criteria. For each, exclude distinct candidates, starting with those that have survived so far. For the upper bound, use one fixed list. Let its first `nᵢ` meet criterion `i`. Known links can tighten either bound. See FPF.Reference §16.7.2 for a decision from trial counts.

**Which combinations can we promise?** Suppose a catalogue covers a finite nonempty set of fixed configurations. It lists each criterion met by at least one of them. A configuration qualifies for a request exactly when it meets every criterion in that request. What will be known when it must be chosen?

If the supplier learns the request first, each permitted request can use a different configuration. In a finite family, test the requests that no other strictly contains (C.29.PO §4.2.1). Their solutions cover their subsets. One failure defeats the promise. For a choice in advance, test the union of all possible requests. With partial notice test the union still possible on each signal. One configuration must cover that whole union since it must work whichever request follows. A proof of coverage may leave the supplier unable to name a configuration. To supply one, keep or recover the links that let the chooser identify it in time (§§4.1, 5.5).

#### A.6.3:4.6 - Keep mathematical construction, work, production, and publication distinct

Describe querying, rewriting, modeling or rendering in ordinary practitioner terms. When the account claims a dated `U.Work` occurrence, establish its A.13 basis and A.15.1 admission; identify the system that performed the work and the method it used. The source epistemes, parameters, tools, and receiving entities participate only through their direct relations or A.6.1 operation bindings.

If that work first constitutes episteme Y and the identity-inception claim matters, A.15.PROD governs the local work/change/identity claim. Neither work nor inception establishes conservativity or E.17.0 conformance.

If Y is made available, E.24.PUB separately identifies the publication occurrence, expression, any selected reusable publication form, and independently identified carrier whose state or realization yields that expression. Publication neither creates the A.6.3 construction nor grants `U.View` membership.

#### A.6.3:4.7 - Preserve composition and replay

The selected formal substrate supplies the identities, admitted compositions, and arrow equivalence. For fixed source epistemes, rules, reference semantics, correspondence dependencies, and configuration:

- identity viewing preserves the same C.2.1 episteme;
- composing `f : X -> Y` with `g : Y -> Z` gives the admitted composite `compose(g,f) : X -> Z` under A.6.2 P3;
- if a separately declared construction operation is deterministic, replay with the same admitted inputs yields the same receiving C.2.1 identity discriminators;
- random seeds, model editions, external service state, or timing that can change Y are explicit inputs to the work or declaration;
- a normalization repeat claim identifies `n_X : X -> Y` and the next arrow `n_Y : Y -> Z`, establishes `Z = Y` under C.2.1, and witnesses `compose(n_Y,n_X) ≃ n_X` under the declared arrow equivalence. One `X -> Y` arrow is self-composable only when X = Y.

A composition requires the middle episteme to match. A claim that two routes yield the same receiving episteme requires equality of all three C.2.1 identity discriminators; representation equivalence alone does not establish that identity. The repeat claim requires a witness covering the arrows claimed (A.6.2 P4).

#### A.6.3:4.8 - Stop at the lightest sufficient statement

For ordinary use, this can be enough:

> State what the recipient needs to recover about the same subject. Give the source, the rule for selecting or combining its claims and any other grounds used. Keep the conditions each retained claim depends on. Check what the source warrants in the summary. Then work back from what the recipient needs. Trace each needed conclusion back to its premises. Where the reader must choose, try the choice with just the summary and what else the reader will know in time. Keep a required item visible even if a related entry is missing. State any relevant loss and when it is acceptable (§§4.1–4.3).

Add a reusable declaration, explicit mathematical arrow, correspondence episteme, evaluation result, work occurrence, production claim, or publication objects only when a named receiving work or decision depends on that object.

