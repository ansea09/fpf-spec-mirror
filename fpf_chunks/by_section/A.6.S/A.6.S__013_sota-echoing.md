---
chunk_kind: "child"
pattern_id: "A.6.S"
pattern_title: "TargetSignature and optional ConstructorSignature - demand-driven signature engineering"
section_id: "A.6.S:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.S/A.6.S__013_sota-echoing.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.6.S — TargetSignature and optional ConstructorSignature - demand-driven signature engineering"
  - "A.6.S:11 — SoTA-Echoing"
line_start: 30435
line_end: 30454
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

### A.6.S:11 - SoTA-Echoing

* **What must happen after a reply?**
  Adopt the separation of the operation declaration from handling in [Leijen (2017), §§2.3–2.4](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/12/algeff.pdf#page=3). A handler can stop or resume a computation more than once. [Hillerström and Lindley (2018)](https://www.research.ed.ac.uk/en/publications/shallow-effect-handlers/) compare deep and shallow handlers. In §§4.1 and 5.1, matching the result type leaves the continuation to check. If further requests can arise, determine which handler then applies. A software rule alone cannot establish delivery.

* **Which edit laws does the recipient need?**
  Adapt the two laws for a fixed source type and view type in [Pickering, Gibbons and Wu (2017), §6](https://mpickering.github.io/papers/profunctor-options.pdf#page=23). [Foster et al., pp. 6–7](https://www.cis.upenn.edu/~bcpierce/papers/lenses-full.pdf#page=7) treat overwriting earlier edits as a separate, optional law. §§4.2 and 5.2 show where the first two leave an earlier edit visible. Revisit the laws if some writes become unavailable or the source must retain history. A viewing or retargeting arrow alone supplies no update operation.

* **What can a reader recover from a view?**
  Adapt [ISO/IEC/IEEE 42010:2022, §§3.7–3.8](https://www.iso.org/standard/74393.html). A viewpoint frames concerns and the view addresses them. §4.4 uses this distinction to find a question a faithful publication might leave unanswered. Recheck on a change of reader or concern. E.17.0 governs any FPF view membership claim. A reusable operation for producing such views is a further choice under §4.2. To assign responsibility for a view, identify the parties and the rule that makes one answerable for it.

* **Can each participant follow a rule for the whole exchange?**
  Adapt the distinction between allowed sequences and local implementability from [Li and Wies (2025), §1, Fig. 1](https://drops.dagstuhl.de/storage/00lipics/lipics-vol352-itp2025/LIPIcs.ITP.2025.15/LIPIcs.ITP.2025.15.pdf#page=2). A condition on a message can use information unavailable to its sender. §§4.1 and 5.1 apply that test to who can revise or omit a term. Recheck on a change in order, permitted messages or knowledge. The test for a particular conflict gives no general proof of progress for an asynchronous protocol.

* **Can we recognise a retry and still honour a second refund?**
  [Stripe’s refund operation](https://docs.stripe.com/api/refunds/create) identifies a payment and permits partial refunds. Its [API v1 retry policy](https://docs.stripe.com/api/idempotent_requests) associates a result with a request key for a limited time. [Amazon Builders’ Library](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/) explains why the caller supplies an identifier and why recording it and making the change need to be atomic and isolated from concurrent attempts. [§5.1](https://fpf.tools/A.6.S:5.1) applies these distinctions to an edit of the law for a single ledger. Check other effects and replies separately.

* **Where did the expected answer come from?**
  [Schemathesis](https://schemathesis.readthedocs.io/en/stable/reference/checks/) tests generated requests against response conditions that depend on the schema and check settings. [Playwright](https://playwright.dev/docs/test-snapshots) can take the reference image from an actual rendering. Both can detect discrepancies. In [§5.3](https://fpf.tools/A.6.S:5.3) ask which discrepancies can disappear when the reference changes. Establish the rule for selecting it before accepting agreement as evidence of compliance.

