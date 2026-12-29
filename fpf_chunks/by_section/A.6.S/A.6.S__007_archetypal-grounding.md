---
chunk_kind: "child"
pattern_id: "A.6.S"
pattern_title: "TargetSignature and optional ConstructorSignature - demand-driven signature engineering"
section_id: "A.6.S:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.S/A.6.S__007_archetypal-grounding.md"
commit_sha: "471664ac441f48c38a36064dddaed493e9ed5740"
heading_path:
  - "A.6.S — TargetSignature and optional ConstructorSignature - demand-driven signature engineering"
  - "A.6.S:5 — Archetypal Grounding"
line_start: 29520
line_end: 29580
dependencies:
  - "A.15"
  - "A.15.1"
  - "A.15.2"
  - "A.2"
  - "A.2.1"
  - "A.3.1"
  - "A.3.2"
  - "A.6"
  - "A.6.0"
  - "A.6.2-A.6.6"
  - "A.6.5"
  - "A.6.6"
  - "A.6.B"
  - "A.7"
  - "C.2.1"
  - "E.10"
  - "E.17"
  - "E.17.0"
  - "E.18"
  - "F.6"
keywords:
  - "appear"
  - "quadrant classification is governed by A.6.B)"
---

### A.6.S:5 - Archetypal Grounding

**When one revision suffices.** An editor adds the law `Refund does not increase net balance` to `PaymentBoundarySignature` and issues edition 4. The changed ClaimGraph identifies a new signature episteme. The edition or continuity relation and the editor's Work are stated only when the receiving claim uses them. If nobody needs reusable constructor vocabulary, stop ([§4.1](https://fpf.tools/A.6.S:4.1)). No ConstructorSignature or pair object is created.

#### A.6.S:5.1 - Repeated engineering of a service boundary

**Working situation.** Several client teams and two authoring Systems will revise and republish the same payments boundary over multiple editions. They need one reusable account of the allowed authoring operations.

**TargetSignature:** `PaymentBoundarySignature` declares operations such as `Authorize`, `Charge`, and `Refund`; the participant meanings and ref modes reused in any relation declaration; laws such as idempotent charging; and the external-API applicability boundary. Keep operation arguments and results under A.6.1; A.6.5 governs participant positions only in a RelationSignature.

**ConstructorSignature:** The teams need to revise `Refund` without revising `Charge`. A change that allows an identical in-scope retry to charge twice would exceed that remit, even if all refund checks passed. Declare preservation of charging idempotence over its original scope as a law of this edit. They check that the revised operation still permits the required refunds under this restriction ([§4.2](https://fpf.tools/A.6.S:4.2)). The teams reuse this rule in `PaymentSignatureEngineering`. Other operations they can declare as needed include

* a by-value law revision and a reference-retargeting operation when those distinctions are reused; apply A.6.5 only if the move concerns a SlotSpec in a RelationSignature, keeping ordinary law-content revision under its declaration rule and operation arguments/results under A.6.1;
* a direct calibration, provenance, or other relation assertion under its own pattern, with an A.6.6 declaration-change label only when a receiver tracks its represented history; and
* an E.17 publication operation for the repeated Plain, Tech, and interoperability publications, with a reusable view-producing operation only when needed and any A.6.3 construction identified separately.

`PaymentSignatureEngineeringPipeline`, if admitted as a System, may apply the described operations. Any claimed dated authoring or publication Work requires its complete A.13 performer core and independent A.15.1 admission as in §4.0. The ConstructorSignature does not act. Add the separate F.6 Work-assignment relation only for precise attribution through that same obtaining assignment; state an application binding, carrier, evidence relation, or additional classification or assignment only when its own claim is current.

To test `Charges are recorded in Ledger L for the external API`, identify the charges in scope independently of L. Match them to entries under the recording rule and check coverage, including unresolved matches. Establish any duty to record separately. A.6.6 can preserve the history of this assertion when later comparison requires it.

**Can the caller still choose the charge?** Suppose two charges qualify. The caller may pick either for a refund and the service must refund the one chosen. A revision makes the service always refund the first and report exactly what it did. The report is accurate even when the caller chose the second. To [preserve the choice](https://fpf.tools/A.6.S:4.1), carry the selected charge through to the posting and [check the effect for each admitted request](https://fpf.tools/A.6:4.7). A display of the selection before posting cannot establish which charge was refunded.

**One partial refund or two?** The same caller can request two equal partial refunds on one charge with enough left for both. A retry after a lost reply should produce no extra refund. The charge and amount alone cannot distinguish these cases.

Let the caller choose a fresh identifier for each intended refund and reuse it for retries. Suppose one ledger controls the whole posting. Enforce uniqueness of the pair (caller, identifier). Only one transaction can claim it and commit. Make the claim, posting and recording of terms and result atomic. A competing attempt must wait for that transaction to finish or try again later. After a commit, reject a mismatch of terms and return the recorded result on a match. After a rollback the pair is available again. Retain the record throughout the promised retry period. After expiry this rule alone cannot protect a late retry. Separately check [what happens if a reply never comes](https://fpf.tools/A.6:4.7).

**Which changes can both publishers offer?** Now the client auditing a single refund needs to identify the charge from the reports alone. The ledger and the receipts service each report both charges in time. Each marks the refunded charge with the same refund identifier. Either team wants to omit the identifier when the other supplies it. The client can distinguish the two rows but has no record of the caller’s choice. Switch the refund from one charge to the other. In each report only the location of the identifier changes. With either omission alone the other report answers the question. With both omissions, changing which charge was refunded leaves all the evidence unchanged. At least one service has to preserve the link. Allowing each publisher to drop it independently would defeat [the declared use](https://fpf.tools/A.6.S:4.1). The teams can agree which publisher must keep the link or coordinate each change before it takes effect. Verify actual delivery separately.

Now require **exactly one** publisher to show the identifier. The ledger chooses first and may choose either way. If the receipts service has the same information at issue time after either choice, it has two incompatible instructions for the same situation. Always including the identifier would suffice under the earlier rule. Under the new one, the teams can let the ledger choose freely if it can tell the receipts service in time which way it chose. The service then takes the other action ([§4.1](https://fpf.tools/A.6.S:4.1)). [Telling the auditor later](https://fpf.tools/A.6.RO:4.6) would leave the service unable to choose.

Suppose a further term requires exactly one notice for each completed refund. A handler that resumes the caller twice with the same successful reply could cause two notices if the caller sends one on every resumption. Preserving the balance alone would miss the violation. The teams could require one resumption on success or arrange for the dispatcher to deliver just one notice per refund. Either proposal still needs a check for missed notices and retries.

The publication faces are faithful forms over the TargetSignature edition for their bounded readers and uses. Any claim that the selected episteme is a `U.View` requires its own E.17.0 conformance under §4.4. `Guarantees idempotency` is unpacked into the law, any separate mechanism admission condition, deontic commitment, and evidence-use claim; the word *contract* creates none of them.

#### A.6.S:5.2 - Repeated engineering of a model-correspondence signature

**Working situation.** A research group maintains a correspondence signature across several model editions and publishes mathematical and engineering views. A second group must reproduce the same revisions.

`ModelCorrespondenceSignature` is the TargetSignature. Its vocabulary, laws, and applicability state the correspondence claim and the schemes in which it is interpreted. Cite an F.9 Bridge only when its direct predicate obtains between the F.17 local senses. State a separate bounded-use claim when a receiving use of that Bridge is claimed.

`CorrespondenceSignatureEngineering` is an optional ConstructorSignature because the second group reuses its declared revision and view-production vocabulary. A reference-retargeting operation may identify a new model edition. An A.6.2 arrow may compare source and receiving signature epistemes and any named neighboring facts; it changes none of those facts. The actual application, authoring System, Work, resulting episteme, and publications remain separate.

The mathematical view shows which inlet, A or B, corresponds to a flow variable. The source also specifies whether the engineering view must label that correspondence on the drawing. Both labelling choices are allowed with either inlet. An editor changes the inlet as requested and clears the label requirement only when the inlet changes.

Reading back gives the requested inlet. Reapplying the current inlet leaves everything intact. Yet starting with A and a required label, writing B and then A removes the requirement. Writing A directly keeps it. If the second group needs only the last setting to count, one remedy is to preserve the label requirement when changing the inlet. The source then agrees on both fields after either route ([§4.2](https://fpf.tools/A.6.S:4.2)).

If the project only changes one reference dataset window once, state that direct revision and any needed Work or successor edition, then stop. Do not create the ConstructorSignature merely to host `retime`. Return to [§4.2](https://fpf.tools/A.6.S:4.2) if another group needs to repeat and assess the operation.

#### A.6.S:5.3 - Should the expected answer change?

In [the test at 10](https://fpf.tools/A.6.RCD:5.6), a team configures a service to generate tests from a selected rule. Its test expects acceptance at 10 under the inclusive rule. A runner tries the test on a version that rejects 10. The reviewer checks the discrepancy against the applicable rule. Who may [stop the change](https://fpf.tools/A.6:4.2.1) on that finding?

* Change the declared lower bound from inclusive to exclusive. The same generator now expects rejection at 10.
* Keep the inclusive rule. The team changes the generator to copy the output of the very version under test. For a deterministic function with the same inputs, the runner now finds agreement even for an erroneous rejection. A reviewer with the actual response and the independent rule can still detect the error.

[Which operation changed](https://fpf.tools/A.6.S:4.1)? The generator builds the test. Being authorised to revise the law gives no authority by itself to change that generator.

Now two maintainers may change the bound for future orders. Each earlier order must retain its original rule. Before changing a shared default, find which earlier orders depend on it. Keep the old editions accessible and preserve the resolution of protected references. Where the original edition is unknown and only these two rules are possible, the expected answers at 9 and 11 are still known. [At 10 the choice of edition matters](https://fpf.tools/A.6.0:4.10.1).

To repeat this change, the maintainers declare which references they may retarget and which must still resolve as before. An edit that redirects an earlier order breaks this [law of revision](https://fpf.tools/A.6.S:4.2) even if all the tests for future orders pass. A reviewer can identify that breach without permission to edit the declaration.

