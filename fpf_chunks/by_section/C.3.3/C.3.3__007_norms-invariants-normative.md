---
chunk_kind: "child"
pattern_id: "C.3.3"
pattern_title: "KindBridge and CL^k — Correspondence between Distinct Kinds"
section_id: "C.3.3:6"
section_title: "Norms & Invariants (normative)"
source_path: "FPF-Spec.md"
output_path: "by_section/C.3.3/C.3.3__007_norms-invariants-normative.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "C.3.3 — KindBridge and CL^k — Correspondence between Distinct Kinds"
  - "C.3.3:6 — Norms & Invariants (normative)"
line_start: 62986
line_end: 63036
dependencies:
  - "A.2.6"
  - "A.6.REL"
  - "C.2.1"
  - "C.2.2"
  - "C.3.1"
  - "C.3.2"
  - "F.9"
keywords:
---

### C.3.3:6 - Norms & Invariants (normative)

> The **KB‑01…KB‑12** rules below govern kind correspondence.

#### C.3.3:6.1 - Direct Relation Subject and Scope

**KB-01 (Distinct participants and obtaining).** One `KindBridge` occurrence has exactly two ordered participants: an independently identified source kind and an independently identified distinct target kind. It obtains only when its directional correspondence predicate holds within declared definedness. A different locality, label, scheme, or extension supplies no bridge. Signatures, assertions, evidence, `CL^k`, loss notes, and slices are not participants.

**KB-02 (No Scope or sense substitution).** A `KindBridge` maps neither Claim/Work scope nor local wording. Scope translation uses A.2.6 when the receiving claim consumes it. An F.9 relation is added only for a current distinct-sense use. Neither channel is required merely because a kind bridge exists.

**No blended score.** Scope congruence, sense-relation loss, and kind congruence remain separate. Do not aggregate them into one interoperability score.

#### C.3.3:6.2 - Settlement, Assertion, and Identity

**KB-03 (Direct settlement).** The C.3.3 settlement SHALL make recoverable:

1. ordered source-kind and target-kind participants and the proof that they are distinct;
2. the directional correspondence predicate, applicability, and definedness; and
3. participant-determined occurrence identity for that ordered pair.

The separate bridge assertion states whether obtaining is affirmed, denied, or unresolved; only an affirmative assertion may designate an obtaining occurrence. It also names the declaration and scheme editions used to interpret the predicate, selected source and target subkind facts, preservation/collapse/non-preservation/unknown results, loss, evidence, and admitted use. Include `CL^k` when the consumed assurance or calibration account requires it.

Another assertion, mapping expression, card, signature, scheme edition, or publication does not create another relation occurrence. A changed interpretation prompts a renewed obtaining test. If the same ordered participants and correspondence continue, the same relation continues; if not, the prior obtaining claim is no longer current.

**KB-04 (Receiving classification).** Check admissibility for the receiving candidate, signature edition and slice. `not-applicable` forms no classification judgment. Unresolved admissibility leaves the check open (C.3.2 §6). For an admissible case, use `true`, `false`, or `unknown` under the receiving criterion. An earlier answer can settle that judgment when its conditions still hold, or when an established correspondence makes its result sufficient under the target criterion. If the target distinguishes cases that the earlier result leaves open, obtain the needed grounds or return `unknown`. An unavailable bridge limits conclusions that depend on it.

#### C.3.3:6.3 - Order & Monotonicity

**KB-05 (Monotone order).** To claim that source fact `SubkindOfObtains(k1, k2; sourceRS)` survives transfer, identify its two target endpoints. For each endpoint that changes kind, establish the directional `KindBridge` from source to target. For an endpoint that remains the same kind, establish identity under the two declarations. Establish `SubkindOfObtains(k1', k2'; targetRS)` using the target criteria or its closed-domain test (C.3.1). If another claim relies on that order, check separately that the premises it needs survive the transfer. Identify a target `R_sub : U.SubkindOf` occurrence only when its identity matters to the receiving use.
**KB-06 (No inversions).** A bridge assertion MUST NOT state preservation when the mapped target order is inverted. If `SubkindOfObtains(k2', k1'; targetRS)` holds for distinct mapped kinds and the required forward fact `SubkindOfObtains(k1', k2'; targetRS)` is established not to hold, state non-preservation and the loss. If the required target order cannot be settled, state `unknown`; do not turn non-settlement into either preservation or inversion.
**KB-07 (Collapse semantics).** A bridge assertion may classify selected source subkind distinctions as collapsed when several source kinds correspond to one target kind. The assertion SHALL designate the affected obtaining `U.SubkindOf` relations and state the lost properties; the direct bridge relation does not alter either local order.

#### C.3.3:6.4 - Congruence & Assurance

**KB-08 (Kind congruence and KindAT neutrality).** For `CL^k`, state which properties and order relations the correspondence preserves for this use (§8.3). Establish the evidence separately. F.9’s CL rates support for a sense correspondence, so its numbers do not rate preservation of kind distinctions. The bridge-assertion episteme labels it kind-congruence. KindAT remains editorial under C.3.5 and independent of `CL^k`.
**KB-09 (Effect on R only).** After receiving admissibility has been checked and the receiving judgment for an admissible candidate has been established, a claim that relies on both that result and an obtaining KindBridge may apply only the bridge assertion's justified monotone `Ψ(CL^k)` consequence to R, alongside any independently established scope-relation consequence. A `not-applicable` candidate forms no judgment; `unknown` stays `unknown`; F and G do not change.
**KB-10 (Chaining).** A minimum over comparable link assessments reports the lowest link rank on their common scale and calibration question. It does not by itself assess the composed correspondence. For a receiving use that depends on preservation through the chain, recover the mappings and intermediate interpretations, establish their joint definedness, and check that the required source distinctions survive every link and the composition. Keep each obtaining KindBridge and its assertion distinct. Return the preserved structure and any losses. Identify what the recipient still cannot establish. Where an essential distinction is unavailable, use another correspondence, a narrower application or additional grounds.

**Where is the distinction lost?** Start with the exact question to be answered from the transferred information. Take two admissible source cases requiring different answers. Follow what the recipient could receive from each through the chain, including any information carried alongside the mapped kinds. Where can the two first give the same complete input to the next step? Any further step using only that input can give the same result in both cases. To recover the distinction, carry the deciding fact past that point or find an independent source the recipient can use in time. The latter can restore an answer without establishing that the chain preserved it.

For an exact answer, work backwards from each reachable final input. If all compatible cases require the same answer, the information determines it. To deliver it, try reconstructing one such case and applying the rule, or deriving the answer directly from the input. Allow time for the recipient to do this (§5 and C.3 §5). If compatible cases require different answers, the input cannot settle the question. Check which intermediate values the earlier mappings can actually produce. A later mapping can preserve differences elsewhere while erasing every difference in the range it receives.

For example, take the order `0 < 1 < 2`. Let each of two successive maps take 0 and 1 to 0, and 2 to 1. Each is monotone and preserves some distinction. The second receives only 0 and 1, so the composition is constant.

Conversely, an established composition that preserves the required common structure remains usable. A local law may derive a composition characteristic from a minimum when its domain and preservation argument justify that law; there is no universal chain-minimum rule. Any numerical consequence for R still requires the receiving model under C.2.2 and B.3.

#### C.3.3:6.5 - Loss Notes & Definedness

**KB-11 (Loss notes).** The bridge-assertion episteme SHALL state which `KindSignature` invariants are not preserved, which obtaining source `U.SubkindOf` relations are collapsed or not preserved, and any higher-equality caveats. These claims do not rewrite the source or target kinds.
**KB-12 (Definedness and guard use).** The bridge predicate and assertion SHALL state definedness. Outside it, a receiving guard declines that bridge use. Independently, receiving classification keeps `not-applicable` or its admissible `true`, `false`, or `unknown` result; bridge inapplicability rewrites none of them.

