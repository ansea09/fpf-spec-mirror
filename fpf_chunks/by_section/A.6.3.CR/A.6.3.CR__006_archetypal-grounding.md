---
chunk_kind: "child"
pattern_id: "A.6.3.CR"
pattern_title: "ConservativeRetextualization: EntityOfConcern-Preserving Textual Re-Expression"
section_id: "A.6.3.CR:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.3.CR/A.6.3.CR__006_archetypal-grounding.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "A.6.3.CR — ConservativeRetextualization: EntityOfConcern-Preserving Textual Re-Expression"
  - "A.6.3.CR:5 — Archetypal Grounding"
line_start: 22619
line_end: 22712
dependencies:
  - "A.15"
  - "A.3.2.DE"
  - "A.6.2"
  - "A.6.3"
  - "A.6.3.CSC"
  - "A.6.3.RT"
  - "A.6.4"
  - "A.7"
  - "B.5.2"
  - "C.40"
  - "E.10"
  - "E.10.D2"
  - "E.17"
  - "E.17.0"
  - "E.17.EFP"
  - "E.17.ID.CR"
  - "F.18"
  - "F.9"
keywords:
---

### A.6.3.CR:5 - Archetypal Grounding

#### A.6.3.CR:5.1 - Same-EntityOfConcern report rewrite

Compare the latency note with the report to see what a rewrite must preserve for two readers: one reports a threshold crossing, the other chooses a cause to investigate.
**Source note slice.** `Service S exceeded the latency threshold in the evening batch window. Trace T-44 and dashboard pin D-17 show the spike. We have little confidence in either of the two remaining hypotheses, a queue at the database or a delay in the network.`

**Published report slice.** `Service S exceeded the threshold for evening-batch latency (T-44, D-17). The source note lists two tentative explanations.`

For a reader reporting whether Service S exceeded the evening threshold, the rewrite preserves the occurrence, subject, time window and references to its grounds. If the reader must inspect those grounds, check that the identifiers resolve to records the reader can actually consult in time. If the reader must choose an investigation, the two competing hypotheses and their low confidence may change that choice. Include them or make them recoverable in time for the reader’s decision. Acknowledging the omission alone would leave that reader without the needed comparison. Try the same rewrite if the source said only “Two low-confidence hypotheses remain open.” You could report their number and confidence. To promise that the reader will find both explanations there, first check that the note actually names them.

#### A.6.3.CR:5.1.a - Ordinary inherited-pin summary
**Pinned source cluster.** `In this example, N-14 is the source note in §5.1; N-14, trace T-44, and dashboard card D-17 are already published together under one incident review bundle.`

**Published stand-up slice.** `Evening-batch latency exceeded the threshold for Service S. See N-14 / T-44 / D-17 for the pinned source cluster.`

For reporting the threshold exceedance, this short slice may inherit the published pins and omit the proposed causes because this audience only needs to know whether the threshold was crossed. A causal decision would need the hypotheses and their qualifications from N-14. The source remains reachable to the reader.

#### A.6.3.CR:5.1.b - Benign omission that stays ordinary
**Source note N-8.** `Service S exceeded the latency threshold in the evening batch window. Trace T-44 and dashboard pin D-17 show the spike. The note also lists two low-confidence hypotheses for separate investigation.`

**Published stand-up slice.** `Evening-batch latency for Service S exceeded the threshold (T-44, D-17). Two tentative explanations remain in note N-8.`

This stays ordinary `ConservativeRetextualization` because the omission is declared, the same EntityOfConcern remains visible, and no separate narrower admissible use, non-admissible downstream use, or source-bearing return is needed to justify the omission. Ordinary omission alone is not controlled semantic coarsening.

#### A.6.3.CR:5.1.c - Functional-description textual summary

**Source note slice.** `The principle scheme says to choose method family MF-2 for small-batch mixing when material X remains below threshold T. For this batch the selected method M-2 belongs to MF-2 and requires work plan WP-17 and result measurement RM-4.`

**Published summary slice.** `For small batches with X remaining below T, the scheme specifies the mixing family MF-2. M-2 from this family was selected for this batch. It requires plan WP-17 and measurement RM-4.`

Try “The scheme selects M-2.” Could a planner have picked M-2 from several methods in MF-2? The source leaves that possibility open. Restore the family rule and the batch selection separately. The note does not say who selected M-2 or whether anyone followed WP-17 and took the measurement. For someone assigned to carry out M-2, keep the instructions for following WP-17 and measuring the result by RM-4 available.

A shorter summary used only to select a method family may leave out the instructions for performing M-2 when that omission does not mislead the reader about the summary's scope or make M-2 appear ready for execution.

If material loss is admissible only with a narrower use and return to the source, use `A.6.3.CSC Controlled Semantic Coarsening` with that narrower admissible use, forbidden stronger use, and source-bearing return. For stronger use, recover the omitted conditions and check them against the current facts.

#### A.6.3.CR:5.1.d - Generated-summary source-relation variant

A generated summary follows the same source, EntityOfConcern and conservativity conditions as any other rewrite. A model-produced paragraph over an inspection or method-selection note is not an explanation merely because it was generated. Restated claims, material omissions and use conditions must be recoverable. Use the distinctions below when a source-use or support question affects reuse, citation or reliance.

| Source-relation question | CR-local meaning |
| --- | --- |
| source pointer present | The summary points to the source slice or source bundle it claims to restate. |
| source actually used | Identify the contribution in question. Was the source used to write a claim, to select it or to check and retain it? Trace that choice to the relevant stage of generation or revision. Which edition reached the writer or system in time? What in the notes, working record or argument shows that the named source contributed to this claim? A source in the input alone can leave that open. If that historical relation is unavailable, leave it unresolved and block only claims or uses that require it. Retain independently established claim support and uses for which the available grounds still suffice. |
| claim recoverable from source | Each summary assertion can be recovered from the source claims or admitted correspondence witness under the declared rule. |
| claim merely plausible | A sentence sounds likely but is not recoverable from the source. Do not present it as source-backed: retain only a justified source-finding or orientation pointer, or explicitly separate the unsupported proposition and repair it or handle it under the pattern for the new claim. |
| omission or loss | Relevant omitted qualifiers, alternatives, caveats, uncertainty, or conditions are visible enough for the admissible use. |
| claim widening | The summary does not turn possibility, hypothesis, bounded scope, or low-confidence wording into a wider commitment. |
| added linkage | New causal, bridge, comparison, work, gate, evidence, or explanation links are not introduced as if they were in the source. |

When the generated-summary case needs shared vocabulary, use only the `E.17:5.1b` source-relation or bounded-use distinction that changes the present use. Keep claim recoverability from the source separate from admissibility for that use, and an unknown relation separate from one known absent. The same source governs independent-verification claims and reopen conditions.

The summary may expose or cite the source slice it restates. It does not become that source slice by fluency, brevity, translation, layout, generated form, or reuse. If the needed source content, governing requirement, or case relation is missing, a repair request or source-gap note is only prospective: it neither establishes earlier source use nor supplies the missing claim support or use condition.

If the generated summary is source-pointer-only, merely plausible, claim-widened, or carrying added linkage, do not treat it as a conservative source-equivalent summary. For source-finding or orientation, retain only the justified pointer and separate any unsupported or new proposition from the source-backed account. Repair the claim against the source, or apply A.6.3.CSC, ExplanationFaithfulnessProfile, RepresentationTransition, E.17.ID.CR, A.15, A.10, or another pattern that defines, constrains, or tests the claim. An orientation or coarsening label alone does not make an unsupported claim source-faithful.

#### A.6.3.CR:5.2 - Same-EntityOfConcern rewrite via declared correspondence

**Source design slice.** `For configuration K at standard operating demand, CL-2 keeps the temperature at its return sensor in design band D-7.`

**Source safety slice.** `For configuration K at standard operating demand, HC-7 requires the temperature at monitoring point H to stay in safety band S-3.`

**Correspondence used.** CM-12 identifies H as the return sensor for K. At standard demand both bands use the same readings, units and averaging windows. Every value D-7 permits, including permitted endpoints, lies within S-3.

**Published joint-review slice.** `For configuration K at standard demand, the design claims to maintain the temperature required by HC-7 at the return sensor. CM-12 identifies the common monitoring point and shows that the design band lies within the safety band.`

By inclusion, maintaining the design band would meet this safety requirement under the stated conditions. An observation of actual operation would need its own basis. If CM-12 identifies only the sensor, report separately the band required by HC-7 and the band the design claims to maintain. Their relation remains to be established if the reader needs a conclusion about compliance.

#### A.6.3.CR:5.2.b - Cross-language re-expression without hidden bridge work
**Source slice.** `The backup controller stays in passive watch mode until the primary loop fails two consecutive heartbeat checks.`

**Published slice.** `Резервный контроллер остаётся в режиме пассивного наблюдения, пока основной контур не провалит две последовательные проверки heartbeat.`

**English reader gloss (comprehension aid only).** `The backup controller remains in passive observation mode until the primary loop fails two consecutive heartbeat checks.`

Russian *пока … не* uses a negative particle where English *until the primary loop fails* has none. In both versions the backup continues to watch until the primary has failed two checks in a row. Omitting the second failure or reversing the condition changes the event up to which passive watching is required. The gloss helps an English-only reader follow this difference. It is a comprehension aid, not a second source or verification of the Russian translation. A conservativity claim still requires suitable language competence or other evidence for the same-claim, same-EntityOfConcern, and hidden-bridge tests.

This remains in `ConservativeRetextualization` only if the translation is tethered to the same source claim, preserves the same EntityOfConcern, and adds no claim beyond the source. Apply F.9 only when a semantic Bridge between local senses or a proposed bounded use of that Bridge is claimed.

#### A.6.3.CR:5.2.c - Boundary to controlled coarsening
**Source slice.** `Vendor bulletin VB-7 requires rollback when pressure drift exceeds 2.5%, and it keeps two equipment-specific exceptions in the pinned annex.`

**Published coarsened slice.** `VB-7 has a rollback rule for pressure drift above 2.5%. Consult VB-7 and its annex for the two equipment-specific exceptions before deciding whether to roll back.`

Use this note to locate the applicable rule. It cannot tell an operator whether a particular unit qualifies for an exception. A reader who encounters drift above the threshold can tell when to retrieve the full rule. For an operating decision, the bulletin and annex must still be available in time (A.6.3.CSC §4.5.1). Calling the threshold a “warning condition in the bulletin” would add a classification the source never gave. Even for orientation, remove that addition.

#### A.6.3.CR:5.3 - Boundary to explanation-facing renderings

A text is rewritten not mainly to restate the same source, but to explain why it matters, simplify reasoning for a learner, or narrate a mechanism. That move should leave `ConservativeRetextualization` and be reviewed under `ExplanationFaithfulnessProfile`.

#### A.6.3.CR:5.4 - Boundary to representation transition
A reader can need the same events aligned by component to compare recurrences. The event descriptions can stay in the same language while their arrangement makes that comparison practical. A change of representation language can also make an operation possible. Use `RepresentationTransition` when that change is the point of the work.

