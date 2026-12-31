---
chunk_kind: "child"
pattern_id: "A.21"
pattern_title: "Gate Decisions from Independent Check Results"
section_id: "A.21:0"
section_title: "Use this when"
source_path: "FPF-Spec.md"
output_path: "by_section/A.21/A.21__002_use-this-when.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "A.21 — Gate Decisions from Independent Check Results"
  - "A.21:0 — Use this when"
line_start: 45583
line_end: 45604
dependencies:
  - "A.10"
  - "A.15.5"
  - "A.2"
  - "A.2.1"
  - "A.2.6"
  - "A.20"
  - "B.3"
  - "C.3.2"
  - "E.17"
  - "E.18"
  - "F.17"
  - "F.19"
  - "F.6"
  - "F.9"
  - "G.11"
  - "G.6"
keywords:
---

### A.21:0 - Use this when

Use A.21 to decide whether a bounded action or transition may proceed under a named gate profile.

**First useful move.** Identify the action and profile. Establish the subject and criterion of each check the profile uses. Apply it to each result or absence. With consistent inputs one `block` settles the worst value even with a check outstanding (§4.5). Before starting, check what the rule authorizes and which other entry conditions apply.

An unknown outcome needs the profile’s explicit mapping. A pass may complete an operator’s authority to start or leave a separate permit outstanding (§§5.1–5.2). A policy may accept a bounded uncertainty only through an explicit rule that names the subject, tolerance, consequence, and validity window.

**Short boundary.** A gate decision is neither work-entry readiness nor performed Work. Use `A.15.5` for the ordinary readiness question. An asserted later Work uses the independent admission grounds in §4.9. The gate, plan item and prospective claim do not identify that later Work.

**What goes wrong if missed.** A green display is mistaken for permission, an unknown required check disappears as a neutral value, two different check subjects are merged by label, or a new path slice is treated as authority to weaken policy.

**What this buys.** The practitioner can recover what was decided, which rule applied, which facts supported the decision, what action follows, and when the decision must be made again.

**Not this pattern when.**

- Use `A.20` for one internal-constraint result.
- Use `A.15.5` for full-kit or work-entry readiness without a gate decision.
- Use `E.18` for transformation-flow positions, paths, slices, and structural crossings.
- Use the pattern that defines the policy, safety rule, regulatory rule, evidence claim, channel condition, or system-role claim for the truth of that check.
- Use `E.17` when the decision needs a source-backed reader face and return to source; use `E.24.PUB` when its publication occurrence, form, carrier, or availability matters.

