---
chunk_kind: "child"
pattern_id: "C.26"
pattern_title: "Quantum-Like Modeling Lens"
section_id: "C.26:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.26/C.26__005_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.26 — Quantum-Like Modeling Lens"
  - "C.26:4 — Solution"
line_start: 74756
line_end: 75001
dependencies:
  - "A.10"
  - "A.15"
  - "A.19"
  - "A.3"
  - "A.6"
  - "A.6.3.CSC"
  - "A.6.3.RT"
  - "A.6.P"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.18"
  - "C.19"
  - "C.25"
  - "C.26.1"
  - "C.26.1-C.26.3"
  - "C.26.2"
  - "C.26.3"
  - "E.17"
  - "E.17.EFP"
  - "E.24.PUB"
  - "E.8"
  - "E.9"
  - "F.9"
keywords:
  - "QL-NQ"
  - "QL-lite"
  - "QQ equality"
  - "incompatible probes"
  - "instrument update"
  - "minimal admissible output"
  - "order effect"
  - "probe frame"
  - "quantum-like"
  - "source-loss coarsening"
  - "state export"
---

### C.26:4 - Solution

Start with the ordinary subject question and the account already available. Identify the claim, its subject and the conditions that affect its meaning. Examine only the remaining contextual-model question that can change the receiving answer.

Keep local probe results in their own algebras unless a justified comparison or joint construction is available. A supported ordinary answer finishes without QL; a named obstruction can justify a bounded QL contribution under the conditions below.

Application sequence:

1. Name the ordinary FPF pattern that already carries the baseline question.
2. Recover the subject, reference scheme, scope and relevant probe/model and comparison frames. Use an exact episteme, scope object, grounding relation or viewpoint only where the claim depends on that distinction.
3. State the proposed inference. Which premise about the original state, simultaneous outcomes, transfer or reduction of detail would make it valid? Identify the unsupported or contested part.
4. Test the premise with available observations, procedures or formal objects. For a proposed law on a finite set of joint outcomes, look for a bound on the number of local events that can hold together. If at most `m` can hold on any one joint outcome, their probabilities sum to at most `m`. The sum is the expected count. For shared binary answers on a closed chain, changes of answer must come in even numbers to return to the starting value. On an odd chain at least one neighbouring pair must agree (§5.1). Before combining tables, trace each variable you propose to treat as shared to the operation, subject and time it refers to. Check which cases entered each table. If B follows A in one table but comes first in another, check what A can change. Treat the assumption that B would give the same answer either way as a premise to examine. In general assign a nonnegative weight to each admissible joint outcome. The weights must sum to one and, summed over extensions of each local outcome, reproduce its probability. A feasible assignment supplies one joint law. Inconsistency rules it out. Use this linear test directly when the joint representation is affordable. A failed search leaves existence open. For probe effects reconstruct the procedure and timing (C.26.1). For another obstruction use its definition.
5. Return the supported result: an adequate ordinary account, an unresolved premise, or a named obstruction and its consequence. A QL-lite note can carry the last result in ordinary prose; the vocabulary alone supplies no argument.
6. Identify what the result will be used to establish. Keep a short local explanation when it prevents a false reading. A mathematical consequence needs its definitions, assumptions and argument. A prediction, model adoption or comparative advantage needs the evidence appropriate to that use (§§4.3, 4.5 and 12b).

**Could the choice still depend on what the separate accounts leave open?** For exact local probabilities on finite outcome sets, take the feasible weights in step 4. For a required event, sum the weights of joint outcomes where it occurs. Minimize and maximize this sum over those same constraints. The feasible set, if nonempty, is closed and bounded, so both extremes are attainable. Equality determines the event probability even when the joint law remains open. For a decision at a threshold, it can suffice that both extremes give the same decision.

For two actions with a known payoff on each joint outcome, apply the calculation to their expected difference, using **the same weights for both**. Extremes for the two actions taken separately may require different laws. If opposite preferences are attainable, compare the two supporting assignments. Find joint outcomes to which the assignments give different weights. Which of these outcomes could an observation tell apart while leaving the alternatives, their payoffs and the process being compared unchanged? When the joint outcome determines the reading, sum the weights for each observable result under each assignment. Otherwise use the observation model to predict the readings. Do the predicted probabilities still differ? Different predicted frequencies can still allow the same single reading. After any new evidence, repeat the comparison over all laws still compatible with it. For evidence gathered after an intervention, trace the possible starts through that intervention to the reading (C.26.1 §4.4). Distinguish learning which law applies from learning about this particular case. For a new draw under the same setup, use each remaining law’s original probabilities if, under that law, the evidence so far gives no further information about the new outcome. Check what the reading covers. It may concern several draws together. For the observed case, or for another case the evidence bears on, use the joint model of that case and the reading. In a finite table, take each law that gives the reading positive probability. Under that law divide the joint probability of each history and the reading by the probability of the reading (C.28.MR §5.1). If no law qualifies, revisit the model and evidence. Compare actions for this case using the resulting conditional weights. To test whether the first action is at least as good throughout, try this shortcut when the reading and payoffs are specified on the joint outcomes. Check that the largest possible probability of the reading is positive. Set the payoff difference (first minus second) to zero outside that event and minimize its weighted sum over the original feasible laws. A negative sum gives a law allowing this reading under which the second action is better. Otherwise the first is at least as good whenever the reading is possible. Division by its positive probability preserves the sign. Could the actions tie? Restrict the calculation to laws giving a sum of zero. If none exist, a tie is impossible. Otherwise maximize the probability of the reading over those laws. A tie on that reading is possible exactly when this maximum is positive. Follow each history back to the earlier state for a claim about it, or forward to the state left by the intervention for a choice there. With estimated probabilities account for joint uncertainty before excluding a law or claiming a preference. When order changes the subject, recover the observation process first ([C.26.1 §4.4.1](https://fpf.tools/C.26.1:4.4.1)). See §5.1 for a choice left open by complete agreement on every pair.

**When checking the explanation**, try to recover the result with the ordinary account. Where it suffices, use it directly. Where it fails, identify the specific construction that fails and what the alternative supplies. Neither unfamiliar language nor a feedback loop settles that question. A conditional result may need a proof and still need no empirical claim.

Cluster maxim: retain the support adequate for the receiving question. Add assurance work when a consequential unresolved premise requires it; reuse, publication or a formal notation alone does not change what has to be established.

Use a cited pattern for the contribution needed by the claim you are making. A citation to `C.26` opens the lens only for the residual contextual-model obstruction. `C.26.1`, `C.26.2` and `C.26.3` can instead supply their ordinary probe, evidence or envelope result without QL. The citing pattern's action guidance remains primary; neither citation requires every field or every child pattern.

**Model-use structure and crossing boundary.** Select a `BoundedModelUseStructure` only when the organization of one exact model episteme, admitted model-use holons, obtaining applicability/use/coherence relations, applied constraints, invariants, and one named receiving use changes the decision. Compare two such structures only after each is independently selected on that basis. Assert a subject crossing only when an exact direct governor makes one direction-sensitive crossing occurrence obtain among those exact structures. When the direct governor is absent, return the missing-governor blocker.

For the appropriate subject method see §4.2. A QL-lite note can keep the obstruction and its consequence together. For a quality ascription or a model claim, keep the identity and use boundary with it.

The following questions can organize a retained QL use in ordinary prose or a record. Include the identity, grounding and viewpoint distinctions only where the claim or receiving use consumes them.

| Field | Question |
| --- | --- |
| Claim-bearing subject and scheme | What exact quality bearer and ascription, or exact C.2.1 model-claim episteme and EntityOfConcern, is at issue under which effective reference scheme? |
| Claim-use boundary | Which exact probe or model frame, comparison frame, and `U.ClaimScope` govern this use? |
| Grounding and viewpoint, when used | For an empirical-grounding assertion, which covered claims and direct mappings establish an obtaining relation under C.2.1:4.3? Distinguish known nonobtaining from unresolved support; purely formal claims do not require that empirical relation. If viewpoint matters, identify the viewpoint used. If dated evaluation Work is claimed, retain its actual performer and independent Work-admission basis. |
| Ordinary FPF pattern | Which FPF pattern already carries the baseline question? |
| QL cue or formal cue | Which named contextual-model obstruction survives the ordinary account, under which assumptions, and how does it change the admissible reading? The cue families below help locate that question; a cue alone does not establish the obstruction. |
| Representational payoff | What mistake does the lens prevent, or what cheaper representation does it support? |
| Minimal admissible output | What may be concluded or done now? |
| Practical consequence | What conclusion or action changes because of the result? |
| Remaining limit or question, if any | Which live use exceeds that result, and what subject work could resolve the gap? |

**Which conclusion depends on the disputed premise?** Separate what was recorded, what the work established and what a decision requires. Locate the first step where applying the ordinary account would change the proposed reading. Follow both readings through the same decision rule. If the rule requires every condition to hold, one established breach suffices to refuse. Confirm fulfilment only when all the conditions hold together at the required times. Where both verdicts remain possible, identify the missing distinction while the evidence is still available (§5).

**When can I stop?** A corrected reading, an unresolved premise with its consequence or a mathematical result may finish the job. Use C.11 if a choice remains. Weigh an optional inquiry against what its attainable result could change (C.11.DUA §4.2). A separate obligation to measure or report still stands. Drop QL wording when the ordinary account suffices.

Retain the lens when **both** conditions hold. The argument identifies a remaining obstruction, such as incompatible probe algebras, no global section or an order-sensitive instrument result under the specified model. And the obstruction changes a permissible inference or action. A Bridge loss, feedback, locality, complexity, a graph or a short description alone establishes neither.

Keep local results in their own algebras pending a justified comparison or joint construction. Before ranking outputs, recover what each measures and establish a common basis for the ranking. A shared name or diagram supplies no automatic grounding, joint probability space or crossing between structures.

#### C.26:4.1 - Inherited QL boundary

Invariant `QL-NQ`: within FPF, `quantum-like` is a detached mathematical and representational modeling lens. It may use quantum-theory-derived structures such as contextual probability, Hilbert-like state spaces, non-Boolean logic, instruments, operator-like update, order effects, open-system descriptions, or incompatible probes.

`Quantum-like` does not assert physical quantum substrate, microscopic quantum process, qubits, quantum computation, physical entanglement, nonlocal causality, literal collapse, mystical observer effects, social substance, or collective mind. A physical-quantum claim is a different claim and needs separate physical or empirical support outside this pattern cluster.

Child patterns inherit `QL-NQ`. They should not restate the global boundary as local guidance unless they are repairing a specific confused phrase.

#### C.26:4.2 - Pattern selector
##### C.26:4.2.1 - Causal-use exit before QL retention

Before retaining `QL-lite`, `QL-NQ`, or a quantum-like framing for a claim being made, check whether the question is intervention, counterfactual comparison, causal effect, causal fairness, causal policy, off-policy causal evaluation, or realizability of counterfactual-rung data. If so, redirect the claim or question to `C.28` before any quantum-like retention.

```text
CC-C26-CAUSAL-EXIT:
If the question under repair is intervention, counterfactual comparison,
causal effect, causal fairness, causal policy, off-policy causal evaluation, or realizability of counterfactual-rung data,
redirect the claim or question to C.28 before retaining QL-lite or QL-NQ.
```

What changes in practice: apply the relevant causality-ladder rung declaration, causal identification, causal evidence support basis, and counterfactual sampling realizability requirements to the causal-use claim.

`C.26` keeps quantum-like modeling discipline; `C.28` governs causal-use support, including counterfactual material.

Use this as a diagnostic sequence before retaining QL wording. DDD, microservice domain analysis, and direct boundary, model-use, local-sense, and Bridge subject patterns stay first for service cuts, integration points, and exported meaning. Retain QL only when one named contextual-model obstruction survives those subject patterns and changes what can admissibly be inferred.

1. Use `A.15` for a Method or its use in Work, `C.16` for measurement, `A.10` for evidence use and `B.3` for a named assurance claim.
2. Bridge, translation, publication availability, rendering, or exported-loss question goes first to its applicable subject pattern: `F.9` for an exact SenseCell Bridge; `E.24.PUB` for publication occurrence, form, and carrier; `E.17` only for a current multi-view publication form or face; and `E.17.EFP` only for a current explanation-faithfulness claim.
3. A causal intervention, command, or routine question goes first to its pattern.

   For precise Work enactment, recover each actual performer System through A.13 and let A.15.1 independently admit the dated Work with its enacted Method. Cite the same obtaining A.13 assignment occurrence, its declared species, and F.6 only when the account or its receiving use expressly consumes precise assignment-bound attribution; F.6 identifies neither assignment nor performer, and missing or failed F.6 attribution alone leaves the Work intact while its independent A.13/A.15.1 grounds still hold. A non-performing relation participant stays with its relation and position.
4. Boundary or interface wording, service-interface typing, bridge endpoint, relation precision, or lexeme-collision question goes first to the subject pattern:
   - `A.1` for holon delimitation or boundary crossing;
   - `A.6.P` for relation precision or service/access recovery;
   - `A.6.0` or `A.6.5` for signature or slot claims;
   - `A.6.M` for module-interface claims;
   - `A.6.F` for functional ports or elements;
   - `A.6.C` only when recovered contract, SLA, protocol, or agreement-like wording bundles promise, utterance or publication, governance, Work or consequence, or evidence claims;
   - `A.6.B` only for L, A, D, or E statement classification inside a boundary package;
   - `A.7`, `E.10`, or `F.18` for wording-use repair.
5. Use `C.25` for a quality claim, `C.26.3` for viability under disturbance, `A.3.3` for state and change, and `C.16` for the measurements they need.
6. If an option seems to be missing, ask whether anyone could construct it, whether the search produced it and what excluded it. Use `B.5.2` for competing explanations and `C.40` to change available material and test a variant. Use `C.18` for evidence of which options were produced or retained and `C.19` for how to divide effort among live options. For a plateau or a change of basin, check the coordinates and state predicates under `A.19`. Which changes can the team make while keeping the present architecture? To look beyond them, identify a commitment common to the present options and try another way of supplying its contribution. A first design can perform worse now and still make a later design reachable. Follow the transitions from each start. Which intermediate forms meet the conditions for exploration, and which meet the conditions for service? Check what has to keep working during the move and what it costs to get there (`C.40.JF`). Compare reachable results on the terms the user needs. Reject a first design that violates a binding condition. Where a lower initial score is allowed, check what the design would make possible before discarding it.
7. Retain QL only when the remaining cue identifies a contextual-model obstruction under :4 and changes the admissible inference or action.

When the readings use different comparison frames or lack an agreed basis for a joint comparison, check whether the contextual obstruction in §4 remains. Use the applicable construction method for missing options and `C.11` to choose among eligible options and assess the decision.

The last column locates a possible remaining modeling question. Apply the :4 activation test to it; an ordinary probe effect, missing comparison or export loss alone is insufficient.

| If the question under repair is mainly... | First FPF pattern | Remaining question to examine |
| --- | --- | --- |
| Choice, comparison, or question order | `C.26.1` §4.4.1 to interpret observations in different orders, `C.11` to choose among available options | incompatible probes, order effects, non-shared comparison frames, or no declared admissible joint comparison route change the choice-state reading. |
| Boundary interaction or interface reading | Use the subject pattern selected by step 4 above. In particular, use `A.6.C` only when recovered contract, SLA, protocol, or agreement-like wording bundles several contract-side claims, and use `A.6.B` only for L/A/D/E boundary-package classification. | the probe or interaction changes the represented state, export validity, or viability decision. |
| Bridge between exact local senses or publication/export | `F.9`; `E.24.PUB`; `E.17` or `E.17.EFP` only for the separately current multi-view or explanation-faithfulness question | one named probe/export obstruction survives the exact Bridge, publication, representation, and loss account and changes the admitted receiving use. |
| Work enactment or coordinated behavior | `A.15` for Work and `C.26.2` for a claim about how an identified collective system acted, with `A.10` for evidence use and `B.3` for a named assurance claim | coordinated work evidences a low-recoverability distributed-state reading not faithfully exportable as one representation. |
| Measurement, metric, score, or dashboard | `C.16`, `A.10`, `B.3` | the measurement regime, publication act, or operational use functions as a probe interaction that updates the represented state. |
| Viability or quality bundle | `C.25` for quality, `C.26.3` for viability, `A.3.3`, `A.6` or `A.15` for the underlying dynamics, boundary or Work | envelope regulation depends on probe, boundary condition, actuator, export, or coarsened state representation. |
| Candidate generation or option-menu suspicion | `B.5.2` for explanations, `C.40` for varying candidates, `C.18` for what was generated or kept, `C.19` for search policy, `A.19` for the space of possibilities | the frame still affects which options can be distinguished or compared, and the contextual obstruction in §4 changes the inference or action. |
| Representation shortcut | CSC, RT, ordinary abstraction, representation learning, POMDP, search-space pruning | the shortcut depends on contextual probability, incompatible probes, instrument-like update, open-information-system update rule, probe-frame, or export-admissibility cue, or lossy state export. |

#### C.26:4.3 - Escalation by evidence or authority demand

| Claim-use class | Use | Required basis |
| --- | --- | --- |
| Ordinary FPF pattern | QL is not needed. | Use the ordinary FPF pattern plainly. |
| QL-lite note | Local diagnosis, model note, or worked recognition. | Supply the short note and, for a quality ascription or model claim, its one-line identity/use boundary. |
| Reusable pattern prose | A pattern, example, or neighboring note will repeat the move. | Preserve the assumptions, explanation and limits needed to recover it. Add typed fields, source support or anti-cases only for a further unresolved use question; reuse alone does not require them. |
| Decision or assurance use | A receiving decision relies on model adequacy or another conclusion not established by a conditional explanation. | Supply the comparison, evidence and applicable subject account needed by that conclusion under :12b; reuse adequate support and retain relevant loss limits. |
| Ontology or physical claim | A physical substrate, new ontology, or empirical superiority is asserted. | This pattern does not support the claim; use a separate physical or empirical support outside this pattern cluster. |

When a conclusion relies on QL model adequacy or advantage, compare the relevant rival explanations. Failure of a simple Bayesian or passive-read model does not establish QL necessity. The following families supply alternatives when they address the same question; a conditional mathematical consequence does not require empirical comparison with every family.

| Rival family | Use first | Keep QL active only when |
| --- | --- | --- |
| Classical Bayesian, nonparametric Bayesian, or ordinary probabilistic update | `C.11`, measurement and evidence patterns, and model-expansion patterns | incompatible sample spaces, contextual probability, order-sensitive query structure, or failure of ordinary total-probability composition remains active. |
| Causal intervention or ordinary world-state change model | `C.28` for causal use; `A.15`, boundary patterns and evidence patterns for their respective claims | A named contextual-model obstruction remains; an intervention also being used as a read is only a question to examine. |
| Performative prediction, strategic response or dashboard-induced behavior | The ordinary behavior and measurement account, with `C.26.1` for an unresolved probe reading | The supported effect leaves a specific obstruction in the needed joint, comparison or representation construction. |
| POMDP, active sensing, active inference or experimental design | The applicable state, observation, action and cost model | Its ordinary account leaves a named obstruction rather than merely partial observability or costly sensing. |
| State abstraction, representation learning, surrogate modeling, sketching or compression | The adequate abstraction or representation account | A specific contextual-model obstruction remains after its mapping, approximation and use conditions are stated. |
| Causal abstraction or approximate causal abstraction | `C.28` when preserving an intervention or causal consequence is the live question | The stated abstraction leaves a further contextual-model obstruction that affects the receiving inference. |

Math reveal sequence:

| Mathematical-formality class | Use | Form |
| --- | --- | --- |
| M0 - no math | Everyday FPF use. | State which inference is at issue, what it assumes about the observations and what the ordinary account settles. In a QL-lite note explain which construction fails under those assumptions and what follows for the intended use. Retain a QL-lite conclusion only on the grounds in §4. |
| M1 - structural sketch | A reader needs to see why ordinary comparison or export fails. | Diagram or table: probes, frames, carriers, export loss, unsupported comparison. |
| M2 - small formal construction | Work a conditional consequence or examine a disputed step on a small model. | A finite-state, matrix or instrument-like construction, with the conclusion and assumptions it establishes. |
| M3 - decision-bearing formal model | A decision relies on a model's adequacy beyond the small conditional construction. | The assumptions, alternatives and validation needed by that decision, with their failure conditions. |
| M4 - formal assurance or research claim | The requested assurance or research conclusion requires a fuller formal account. | The reconstruction, proof or data comparison needed for the named claim, including its assumptions and limitations. |

Use the least formal account that establishes the needed result; a mathematical consequence may require M2 even when it needs no empirical assurance.

Mathematical formality and evidence use are separate choices.

Select the evidence-use class from the question the result must answer. `QLP-0` and `QLP-1` cover recognition and working support. `QLP-2` and `QLP-3` supply the additional comparison or assurance needed by a receiving decision. The classes identify useful contributions; reuse an adequate available account.

Evidence-use class scales by use:

| Level | Use | Required content |
| --- | --- | --- |
| `QLP-0` recognition | Example, teaching case, or local recognition prompt. | Claim, applicable ordinary FPF pattern, suspected obstruction and where the inquiry stops. Illustrate a step the reader may have trouble recognising. To retain a QL conclusion, establish the obstruction and its consequence (§4). |
| `QLP-1` local working use | Local architecture discussion, triage or provisional design reasoning. | The construction and support needed for the bounded result; empirical observations retain their carriers, relevant time and uncertainty. |
| `QLP-2` decision-bearing use | A boundary, export, viability, work or representation decision relies on the result. | The applicable premises, support and use limits; compare serious rivals and recover loss or further subject grounds when that decision depends on them. |
| `QLP-3` assurance use | A named receiving question requires an assurance conclusion about the QL claim, its empirical adequacy or comparative advantage. | Retain the applicable `QLP-2` comparison and use the `A.10` and `B.3` support needed for that conclusion. Add a `C.16` measurement relation or a Bridge/loss account where the conclusion relies on it. Existing adequate support remains usable; state the limits that affect its use. |

#### C.26:4.4 - Recognition case matrix

| Situation to investigate | First applicable pattern | Possible effect to establish before testing for a residual QL obstruction | Where to stop |
| --- | --- | --- | --- |
| Negotiating a proposed boundary | Direct boundary/Work patterns, then `F.9` for exact cross-local-sense interpretation and `C.26.1` only for a surviving probe obstruction | Did the workshop change the recommendation, alignment or local sense it was meant to reveal? | Do not replace DDD or direct relation law with QL; keep exact claim scope, reference scheme, local-sense endpoint, and bridge/export loss visible. |
| Same label in different semantic localities | `F.9`, designation, and direct scope or model-use patterns | An admitted probe or export changes operational state, or the carried expression loses load-bearing local sense. | Same spelling is not same sense and does not establish a Bridge, grounding relation, joint algebra, or subject crossing. |
| Organization acts from a latent decision | `A.15`, `A.10`, `B.3`, `C.26.2` | Which assignments and traces connect the participants’ actions? Did their accounts lose that connection? | Do not infer a group mind or timeless culture. |
| Survey, dashboard, policy, or API read of culture | `C.16`, `A.10`, `F.9`, `C.26.1`, `C.26.2` | Trace the practice from before the first possible effect of the enquiry or display. Check which differences the report would reveal. For example, use incident records to compare who took charge before and after a survey. Could asking about responsibility have prompted action? | Identify the probe, its output and what carried the output. Which state does it support (C.26.1 §4.6)? |
| Service boundary under load | `C.25`, `A.6`, `A.15`, `C.26.3` | Viability depends on changing caching, throttling, routing, staffing, protocol, Bridge, or selected model-use boundary. | Do not reduce viability to one green metric. |
| Choosing an action to obtain an observation | active or embodied inference accounts, C.11.DUA §4.2 for the value of an inquiry and C.26 §4.5 for any loss from a coarser representation | Which observations would the action make possible? What resources would it consume and what could it change before the reading? | Do not call ordinary sensing or active inference quantum-like without a QL cue. |
| Glass memory / hysteresis | `C.26.1`, `C.26.3`, `U.Dynamics` | Prior state constrains current response; state history or retained trace changes admissible reading. | Include dynamics variables only when the claim depends on them. |
| Cell-like service or access analogy | `A.6.P:4.11a`, then only the exact boundary, interaction, Work, viability, repair, or other subject pattern needed by the claim | Cell-like criteria may suggest questions about boundary, controlled exchange, protected invariants, repair, state-continuity, or a resource analogue; they do not make those claims obtain together. | An analogy can suggest what to check. Use QL only if §4 establishes a further obstruction that changes the inference or action. |
| Suspect option menu | `B.5.2`, `C.40`, `C.18`, `C.19`, `A.19` | Current options may be products of the current measurement frame. | Recover what the measurement frame excludes. If needed, vary it and test which options become distinguishable. A QL use also requires the result in §4. |

#### C.26:4.5 - State-representation coarsening card

Use this section when a fuller state representation is too costly or detailed for the work and you need to establish what a coarser representation can still explain or support. Begin with the ordinary account of the reduction. Use the QL lens if the remaining obstruction meets the conditions in section 4.

Use A.6.3.CR for ordinary rewording. For an account of the same subject intended for a narrower use, with controlled loss and a way back to the source, use A.6.3.CSC. For a change of representation language or reasoning medium with the same selected entity, use A.6.3.RT. When comparing a more abstract model with a more concrete one, use B.5.MR §§4.2–4.3 to establish what the concrete model preserves and which alternatives it excludes. Use A.19 for the characteristic space and A.3.3 for dynamics. Add QL only when the obstruction tested in §4 changes an inference or action.

Recover the measured quantity under C.16, its evidence and time window under A.10 and any assurance under B.3. For a transfer between exact local senses use F.9, with F.9.1 only for an optional stance note. For other exports use the applicable subject method. For pruning and missing options use §4.2, step 6. Keep the preserved and lost state distinctions here.

To decide from a coarser reading, identify what detailed states or histories could produce it under the model. If none can, check the reading and the model before using them together. Trace each history through the production and use of the reading to the time of action. If every compatible history then permits the proposed action, the missing detail cannot rule out that action. For a guarantee with later choices, look for one move that keeps completion possible across the histories the performer cannot yet distinguish. At each later choice, bring together all histories the next performer still cannot tell apart and check that one response will work for the group (C.11.DUA §4.1, C.24 §4.1 for a call plan). A shared reading may still leave open which action is best. If one compatible history permits an action and another rules it out, recover what distinguishes them before relying on the reading for that choice. For a decision based on probability or expected value, use the applicable probability model and its evidence.

When the commission is to explain a result, follow the proposed explanation through the histories that the coarser representation treats alike. Different mechanisms can warrant the same immediate action. A common ground for the result may explain it across all those histories. If the recipient needs to know which mechanism operated on this occasion, recover the distinguishing relation or report the alternatives the evidence still supports.

Where the use requires a more detailed account, preserve the following distinctions.

| Question | What to establish |
| --- | --- |
| What did we replace and how? | Identify the fuller model, traces, measurement scheme or dynamics, the reduced representation and the map between them. A projection, rough-set approximation, finite aggregation and low-bit implementation may each discard different information. |
| What must the recipient still be able to do? | Derive the required distinctions, accuracy and grounds from the explanation, comparison or action. |
| What did we lose? | Compare actual losses of precision, uncertainty, traceability, compatibility, causal or cross-context relations against that need. Identify which uses still work and which claims, audits or actions lose support. |
| Why trust the shortcut? | Give the model, observation, experiment or proof. Check whether ordinary abstraction, aggregation, learning, compression or partial observation already accounts for it (§4.3). |
| When do we need more? | Locate the change in use, drift, threshold, dispute or assurance demand that requires the omitted detail. Recover it from the source or re-establish the claim. |

**Can we compute with just the shorter state?** Declaring a temperature to be real-valued still leaves a continuum of values. To try a finite description, choose distinctions the action needs and group states accordingly. For an exact deterministic update, hold the group, time and input fixed. Can the full states in that group lead to different next groups? If so, the proposed inputs cannot determine the next group. Split the group, recover more information or use a bound sufficient for the decision. If the input is available throughout the group and every update is defined and agrees on the next group, use that next group. If availability depends on which state applies, the group alone cannot tell you whether you may use that input. To guarantee the required effect, look for an input that is available and works throughout, or obtain the missing distinction in time. After any further check, repeat the comparison for the states it leaves possible. For a probabilistic update valid from every start, check availability in the same way and compare the distributions over next groups (A.3.3). Check that the operation can be carried out with the available means. Count the cost of obtaining the distinctions, including any change of observation needed to make them visible.

For a linearity claim, identify the operator or equation, its domain and the argument establishing linearity. A proof of the required property can finish that question; any performance advantage needs a separate comparison.

For a comparative speed, cost, compression, stability or tractability claim, identify the baseline and proposed representations or routes, the operation and quantity being compared, and the conditions under which the comparison holds.

Preserve the meaning of the compared quantity and any resource or cost basis it uses, such as execution time, memory use, measurement or coordination effort, energy use, risk, cognitive load or privacy loss.

Supply the mathematical or empirical grounds for the claimed difference. Explain and support a mechanism when it forms part of the claim.

Retain any actual loss or error that matters to the comparison or intended use, with the applicable budget and use limits. Compare other serious alternatives and state return conditions when they can change the conclusion or decision. Reuse an adequate existing account.

If the shortcut carries a transition-speed, stabilization or control claim, supply the dynamics distinctions on which that claim relies:

| Dynamics field | Question |
| --- | --- |
| Rate or acceleration | Which transition, inference, recovery, sensing, routing, or stabilization rate matters? |
| Inertia | What makes the represented state, work routine, boundary condition, or model slow to change? |
| Damping or resistance | What absorbs, slows, filters, or resists the transition? |
| Effort or actuator capacity | Which action, probe, resource, or authority relation can change the transition fast enough? |
| Evidence | Which trace, model, experiment, or operational observation supports the dynamic reading? |

#### C.26:4.6 - What can reversing two questions predict?

If the first question can change the answer to the second, a single table of fixed answers may fail (C.26.1 §4.4.1). An ordinary model can draw the first answer, remember the question and answer, then draw the next answer according to that history. With unrestricted conditional probabilities it can fit any two such ordered tables. **Which observation could show that a more specific account is wrong?**

**Change from counts on the same cases to probabilities.** Consider two consecutive binary questions A and B. Use the same initial state or mixture for either order. Keep the questions and their coding fixed, with no intervening information or evolution. In the [projective model of Wang and colleagues](https://jbusemey.pages.iu.edu/quantum/PNAS2014.pdf#page=5), each answer projects the state onto its answer subspace, with the usual squared-length probability and normalization. The **QQ equality** predicts the same probability of disagreement in both orders. Individual answer probabilities and the probability of two yeses may change.

To derive it, let P and Q be the orthogonal projectors for yes to A and B respectively. With a unit initial vector, the probability of yes then no is the squared length left after applying P then I−Q. Add the probability of no then yes. The operator whose expectation gives the sum is

    P(I−Q)P + (I−P)Q(I−P) = P + Q − PQ − QP.

Interchanging P and Q leaves it unchanged. Averaging over the same mixture preserves the equality. The calculation needs no physical quantum device. More general instruments can change the update and lose this prediction.

**What if questioning stopped at the first no?** Write a and b for the respective first-yes probabilities in AB and BA, and u and v for the probabilities of two yeses among all starts. If the second answer after a first yes is always known, disagreement in AB lies between a−u and 1−u. The missing contribution comes from the first no, of probability 1−a. Likewise BA gives [b−v, 1−v]. Use this argument for a proposed complete questioning procedure only if continuing after no would preserve the observations you used. Disjoint intervals rule out the equality. Their overlap gives the possible common values under this equality alone. Other requirements of the model can restrict them further.

For a proposed common disagreement probability `s`, the missing probability of no then yes in BA must be `s − (b − v)`. Among those answering no to B first, the predicted share answering yes to A is therefore `(s − b + v)/(1 − b)` if `b < 1`. Apply the formula at both ends of the overlap to retain the entire range. When B always receives yes first, BA already supplies its disagreement probability and there is no such group to question.

**Would a respondent give the same answer again?** Two accounts can agree on every pair and on the QQ equality. Keep the same initial preparation, questions and projective update for a third question. Consider ABA and BAB with **all** answers retained, even after a no. Derive the restrictions on both sequences before deciding whether to ask again. Let eₐ and eᵦ be the probabilities, over all starts in the respective orders, of changing the answer to the repeated question. For any particular pair of answers let x and y be their probabilities in AB and BA. Match answers **by question** when reversing the order. Under these assumptions,

    2(√x − √y)² ≤ eₐ = eᵦ ≤ 2s(1 − s) ≤ 1/2.

Here is how to obtain the test. For a unit starting vector ψ, a change from yes on A to no on A through yes on B has probability equal to the squared length of (I−P)QPψ. Through no on B the vector changes sign, giving the same probability. For the opposite change on A the corresponding vector is PQ(I−P)ψ. These two vectors are orthogonal. Their difference is (QP−PQ)ψ. Adding the four probabilities therefore gives twice its squared length. Exchanging the questions changes only its sign.

For two yeses, √x and √y are the lengths of QPψ and PQψ. Their difference in length cannot exceed the length of the difference. Complementing either projector to test another answer pair changes at most the sign of QP−PQ.

**Use disagreement to tighten the upper bound.** Put R = (P−Q)². This is exactly the operator above whose expectation is s. Put T = P+Q−I. Direct multiplication gives T² = I−R and T(P−Q) = QP−PQ. Thus the squared length of (QP−PQ)ψ is the expectation of (P−Q)(I−R)(P−Q) = R−R². The expectation of R² is at least s² because the squared length of (R−sI)ψ is nonnegative. Double the resulting bound s−s² to obtain the stated upper limit. For a mixture, stack the vectors for its components, each scaled by the square root of its weight. Squared lengths then give the mixture probabilities and the same argument applies.

If only an interval for s is available, use its point closest to 1/2 for the largest possible upper bound. The expression 2s(1 − s) equals 1/2 − 2(s − 1/2)². Compare that bound with every available lower bound **before** seeking another answer. A contradiction rules out this projective account. Overlap need not imply a fit.

**Choose the next observation.** A bound from a single pair can suffice, even when the other pairs were screened out. A pair whose probability changes on reversal requires some failures to repeat under this projective update. An ordinary rule can use the same tables for the first two answers and simply recall the first when asked again. Decide whether to recover an omitted second answer or to observe a third by comparing what these procedures would distinguish (§5.2). If the third question changes expectations from the outset, first establish which earlier probabilities still apply.

For an empirical comparison, first check existing records for comparable starts, order assigned independently of preparation and the answers the test needs. If a further observation can still change the conclusion, arrange comparable fresh starts, assign order independently of preparation and complete the chosen sequences when feasible. Check the effects of the announced procedure, nonresponse and sampling uncertainty before comparing the predicted rates with observations. If continuation would itself change the earlier answers, test the new procedure on its own terms. Agreement leaves other mechanisms possible, including classical instruments (§11.1). Use §12b for reliance on the model and C.28 for a claim about the effect of changing the procedure.

