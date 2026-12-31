---
chunk_kind: "child"
pattern_id: "C.27.TA"
pattern_title: "Temporal Aspect: Time Windows, Rhythm, Cadence, and Currentness"
section_id: "C.27.TA:0"
section_title: "Use This When"
source_path: "FPF-Spec.md"
output_path: "by_section/C.27.TA/C.27.TA__002_use-this-when.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "C.27.TA — Temporal Aspect: Time Windows, Rhythm, Cadence, and Currentness"
  - "C.27.TA:0 — Use This When"
line_start: 76540
line_end: 76555
dependencies:
  - "A.10"
  - "A.15.1"
  - "A.15.2"
  - "A.20"
  - "A.21"
  - "A.3.3"
  - "A.3.4"
  - "A.6.5"
  - "A.7"
  - "B.3"
  - "C.16"
  - "C.2.1"
  - "C.27"
  - "C.28"
  - "C.29"
  - "E.18"
  - "E.24"
  - "G.11"
  - "G.9"
keywords:
  - "cadence"
  - "currentness"
  - "freshness"
  - "recovery timing"
  - "rhythm"
  - "temporal aspect"
  - "time window"
  - "validity window"
---

### C.27.TA:0 - Use This When

**What is timed, against what reference and over what extent?** Use this pattern to state a temporal property of a system, claim, episteme, work plan, occurrence, source, benchmark, selected structure, method description, publication or another object. Choose a clock, event order, cycle or local reference that lets the recipient tell whether the rule holds. An order can matter even when dates are unknown.

**Primary EntityOfConcern.** The `EntityOfConcern` is the independently identified bearer or claim being qualified. A temporal label such as *cadence*, *freshness*, or *recovery timing* is a predicate or qualifier in the ClaimGraph; it is not a second entity.

**C.2.1 and publication boundary.** A materialized temporal-aspect statement is ClaimGraph content in one `C.2.1` episteme whose effective ReferenceScheme makes the temporal terms interpretable. Changing that claim content identifies another episteme. A changed layout, publication occurrence, form, or carrier can leave the episteme unchanged; those publication objects remain separate under `E.24.PUB` when availability matters.

When the claim depends on another direct relation, cite that relation's declaration or independently established occurrence. A PatternID remains an ordinary rule citation and is never a relation reference.

**First useful move.** Identify the bearer or claim, state its temporal property, and supply the reference and extent needed to interpret it. An observed cadence needs the period observed; a general ordering rule can instead name the event types and their relative order.

**First result.** Another participant can tell which occurrences count and which timing would satisfy the claim. For instance, “CheckoutSystem-1 released at least once in each reporting week of R14.” This gives a colleague a criterion to apply. To report that it was met, check the release events against those weeks as in section 5.1.

Use the full statement only for references or qualifications on which the conclusion depends (§4.2). For the methods that use it see §4.3. For a fact that might arrive too late to guide action, use [C.27.RTA](https://fpf.tools/C.27.RTA:4.4). Stop at ordinary wording when the timing makes no practical difference.

