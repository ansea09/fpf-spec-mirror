---
chunk_kind: "child"
pattern_id: "C.25"
pattern_title: "Q-Bundle: Express a Quality Claim as One Characteristic or a Structured Bundle"
section_id: "C.25:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.25/C.25__006_archetypal-grounding.md"
commit_sha: "e63a5140c4c2a88a604bbf739677adb742bd0ecc"
heading_path:
  - "C.25 — Q-Bundle: Express a Quality Claim as One Characteristic or a Structured Bundle"
  - "C.25:5 — Archetypal Grounding"
line_start: 73401
line_end: 73420
dependencies:
  - "A.15"
  - "A.18"
  - "A.2.6"
  - "A.6.1"
  - "B.3"
  - "C.16"
  - "C.16.Q"
  - "C.24"
  - "C.26.3"
keywords:
  - "failure mode"
  - "ility"
  - "mechanisms"
  - "proxy"
  - "quality bundle"
  - "quality family"
  - "scope"
  - "status"
  - "viability envelope"
  - "window"
---

### C.25:5 - Archetypal Grounding

**Minimal availability case.**

Under `ServiceQualityScheme-v4`, the claim says: *CheckoutAPI maintained at least 99.9% availability for customer-facing request handling over the rolling 30-day window.* Its exact bearer is the independently identified `CheckoutAPI` System. In this example the receiving use separately checks coverage of customer-facing requests and the rolling-window qualification as well as the ratio.

Its Q-Bundle has `Name: Availability`, `QualityBearer: CheckoutAPI`, `ClaimScope: customer-facing request handling`, `Measures: AvailabilityRatio[%] >= 99.9`, and `QualificationWindow: rolling 30 days`. The other slots do no work in this claim.

If evidence reliance, a failover prerequisite, or a gate later becomes current, add only the direct relation or slot that question needs. If the receiving question instead asks only for AvailabilityRatio under an already fixed scope and measurement window, the single-Characteristic branch is sufficient. A latency percentile over a fixed window can likewise settle a promise about that percentile ([§13.1](https://fpf.tools/C.25:13.1)).

**What did we count?** Suppose CheckoutAPI must also give at least 99 of 100 requests a reply both prompt and current. Each has one designated reply. One arrived late and one was stale. Of 200 checks, 198 passed. If both failures concerned one reply, 99 replies qualified. If they concerned two, 98 qualified. Both runs have a 99% pass rate across checks. For this decision ask whether the late reply was stale ([§4.4](https://fpf.tools/C.25:4.4), [§19.3](https://fpf.tools/C.25:19.3)).

Change the test route. Only the 99 prompt replies reach the freshness test. One fails it. Exactly 98 pass both. Change the service instead. If every request gets a quick stale reply and a late fresh one, every request has a prompt reply and every request has a fresh reply. None has both in the same reply. If the agreement accepts any two of promptness, freshness and a valid signature, a quick signed reply can qualify even when stale. One check passed on each of two different replies still cannot qualify either one.

Suppose instead that CheckoutAPI must acknowledge receipt promptly and later deliver an up-to-date total. A prompt acknowledgement and a later up-to-date total can now suffice. Check that both belong to the same checkout. A second customer’s total cannot complete the first customer’s transaction ([§4.4](https://fpf.tools/C.25:4.4)).

**Can the next operation still run?** Two diagnostic calls give equivalent answers. One needs eight blocks and retains one, the other needs five and retains four. For a one-block repair they need eight and five blocks overall. For a five-block repair they need eight and nine. By [§18.2](https://fpf.tools/C.25:18.2), if all repairs need between one and four blocks, checking one and four suffices. At four, each route needs eight. Across that range the second route never needs more space. The time it takes remains a separate question.

**Escalation examples.** See §15 for families in which a scenario, control or recovered state can change the verdict.

