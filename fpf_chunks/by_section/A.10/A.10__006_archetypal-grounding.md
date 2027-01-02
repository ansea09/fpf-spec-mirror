---
chunk_kind: "child"
pattern_id: "A.10"
pattern_title: "Evidence Graph Referring: Claim-Bound Evidence and Provenance Graph"
section_id: "A.10:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.10/A.10__006_archetypal-grounding.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.10 — Evidence Graph Referring: Claim-Bound Evidence and Provenance Graph"
  - "A.10:5 — Archetypal Grounding"
line_start: 32446
line_end: 32478
dependencies:
  - "A.10"
  - "A.13"
  - "A.15.1"
  - "A.15.PROD"
  - "A.19"
  - "A.2-family"
  - "A.2.4"
  - "A.21"
  - "A.6.1"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.2.1"
  - "C.28"
  - "C.29"
  - "E.10.ROLE"
  - "E.17"
  - "E.24.PUB"
  - "F.6"
  - "G.11"
  - "G.4"
keywords:
  - "RelianceDisposition"
  - "actual-use relation"
  - "bounded use"
  - "carrier"
  - "claim/result episteme"
  - "currentness"
  - "dated work"
  - "direct relation"
  - "evidence-provenance path"
  - "relied-on claim"
  - "rival explanation"
  - "source publication"
  - "unsupported overread"
---

### A.10:5 - Archetypal Grounding

**Runtime acceptance from a measurement result.** Can a supervisor report what the inspector concluded, or do they need to accept the batch? For the first question, look for the result of the applicable evaluation on this batch. For the second, find out whether the measured pressure, including its uncertainty, meets the acceptance clause. An inspection that found the pressure inconclusive can give a well-grounded answer to the first question. In this case C.16 dated measurement work obtains a pressure measurement result with uncertainty under a named model and calibration; a distinct C.2.1 episteme states it. If the claim that this Work first constituted that episteme is current, A.15.PROD recovers one local entity-inception claim. Separate evaluation work applies the declared G.4 pressure clause through A.6.1 bindings and obtains `unknown`; another C.2.1 episteme states that verdict. Later C.11 decision work uses the verdict episteme as a premise and defers.

A.10 can trace the source publications, calibration and measurement work, result episteme, evaluation work, clause declaration, bindings, provenance, and any currentness or live rival that affects reliance.

The reporting question is clear. To rely on the report we still need the evidence linking the stated verdict to this batch and the applicable clause. Neither G.4 `unknown` nor C.11 deferral settles that A.10 question. A ledger entry alone establishes none of the work, verdict or uses.

**Complete the bounded classification.** Continue the constructed case with claim C in Verdict-e7: “The evaluation of PressureClause-v3 for Batch-B17 returned unknown.” The intended use U is to report that clause verdict for Batch-B17. Stipulate that Verdict-e7 and the current clause are recoverable, the independently checked evaluation bindings select that batch and return `unknown`, their source and provenance relations hold, and the relevant window covers this use. No unresolved rival changes that reporting claim. These facts supply the missing basis; they are not inferred merely from the word `unknown`. A.10 returns `RelianceDisposition=pass` for reporting C within U. The pressure-acceptance verdict remains G.4 `unknown`, and the separately established C.11 deferral remains unchanged. A pass for reporting the verdict does not authorize acceptance of the batch.

**Meta-analysis.** Source study publications, datasets, analysis code, inclusion work, statistical method, and synthesis work are recovered by their direct relations. The application of the statistical method and the result relation establish the pooled estimate and uncertainty; the relied-on claim in the result's C.2.1 episteme states that pooled estimate and uncertainty. A.10 records source identity, transformations, coverage, provenance, currentness, and the bounded clinical or policy use, not a generic `validatedBy` relation.

**Credential display.** A credential view can support credential currentness when the issuer or trust-root object and relation, verifier, relying use, and applicable verification facts are recoverable and the required checks establish currentness. Retain validity limits when present or required, status-source/register and revocation facts when the mechanism is present or the selected verification/use policy requires them, and holder binding when that claim or regime requires it. A bearer credential need not identify its holder, and a holder need not be the credential subject; neither case relaxes the selected policy.

Permission remains with A.2.8.PER, commitment with A.2.8, an issuing act with A.2.9, and a system-role-assignment occurrence with A.2.1. A status assertion requires its status pattern; an entry predicate requires its defining pattern and A.6.B boundary classification; gate passage remains with A.21. Display presence creates none of them.

**Two displays (§4.6a).** A genuine credential badge still shows yesterday’s status. A new entry in the governing register has already superseded it. An authentic copy of an approval names a different service. In the first case check which entry was effective at the time of use. In the second compare the approved scope with the service in question. Neither display settles the proposed use.

**Which fault was found?** A repair team receives a report about one fault and finds a second fault in the same material. Was it present in the version the checker saw? Suppose it was. An independently verified record of the checker’s original findings, matched to this check, records both faults. The report sent to the team lists only the first. Under [§4.6b](https://fpf.tools/A.10:4.6b) we can establish detection of both. If we had only the report and it could have been shortened, detection of the second would remain open.

Suppose the team used the report to identify the item and independently worked out how to fix it. The report helped select the item. Who devised the fix is a different question (§4.6). Did fixing the first fault also remedy the second? In [the catalogue example](https://fpf.tools/C.41.QC:5), checking the stored identifier and trying to retrieve the item answer different questions.

**What could the recipient rely on (§4.6b)?**

| Situation | What the evidence supports or calls for | What would still need grounds |
| --- | --- | --- |
| Software supply-chain attestation is cited near a release conversation. | The attestation may evidence its named bounded origin, build-method, or production-trace claim. Recover the verifier-rule, holder, and currentness facts that this claim or its verification/use regime requires. | Runtime safety, release approval, gate passage, or assurance unless `B.3`, `A.21`, or another relation that carries the asserted use is established for that use. |
| A verified provenance credential, watermark, or authenticity mark appears on a publication face. | The mark may evidence where the carrier, signature, assertion, or manifest came from under the verifier regime. | Truth of the represented world-state, safety, permission, or adequacy by provenance alone. |
| A confidence interval or calibration result is used for one reversible act. | State the act, context, calibration condition, and bounded evidence use, with the applicable window, unsupported-use boundary, and stop condition. | Global readiness, trust, safety, release reliance, or engineering justification. |
| A generated explanation or summary says a result is reliable. | Keep source-finding or explanation use until the operative claim has a recovered source basis or independently established inference/result under its rule and bounded A.10 reliance. | Evidence, approval, gate passage, Work or assurance inferred from fluent wording alone. |
| Contest or redress is claimed after a source relation, selected source `U.Episteme`, publication occurrence, publication form, or evidence carrier is challenged. | State the disputed claim, affected use or harm, available challenge or redress relation, allowed challenge evidence, possible disposition change, outcome route, and reopen trigger. Add future-review responsibility only when that stronger claim is current. | Claim truth, compliance proof, completed redress, or social-effect acceptance by appeal-channel presence. |
| A party offers evidence that might change a finding and receives only the reply “insufficient evidence”. | The reply alone leaves open whether and how the challenge was resolved. Apply the evidence rule. If anything is missing, name the kind of evidence and the decision point. Identify how the party can challenge the finding and which disposition could change. If the challenge defeats the earlier grounds, reopen the affected use under §4.6b. Assess what evidence is still needed separately. | Neither a final refusal nor a finding that the earlier grounds have been defeated follows from the reply alone. |

