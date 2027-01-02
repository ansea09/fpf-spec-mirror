---
chunk_kind: "child"
pattern_id: "A.10.1"
pattern_title: "Revalidate Affected Uses When a Relied-on Source Changes"
section_id: "A.10.1:1"
section_title: "Problem Frame"
source_path: "FPF-Spec.md"
output_path: "by_section/A.10.1/A.10.1__002_problem-frame.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.10.1 — Revalidate Affected Uses When a Relied-on Source Changes"
  - "A.10.1:1 — Problem Frame"
line_start: 32572
line_end: 32600
dependencies:
  - "A.10"
  - "A.10.1"
  - "A.11"
  - "B.3"
  - "C.2.1"
  - "E.15"
  - "G.11"
  - "G.6"
keywords:
---

### A.10.1:1 - Problem Frame

Use this pattern when a source changes and you need to find or revalidate the uses that depended on it.

The `EntityOfConcern` is the bounded source-to-use structure. Which results, decisions, specifications, plans or actions used the claim or depended on the condition that changed? Start from the source comparison and the question that determines which uses count. The uses themselves may still be unknown.

**First useful move.** Compare source episteme `S0` with later or replacement episteme `S1` for the present question `Q`. Identify what changed in the claim or the conditions for relying on it for `Q`, or state what prevents that comparison.

If only the address or presentation changed, follow the reference from the starting information and access available to each affected audience. Show how to locate the relevant claim and recover its conditions and grounds under the same terms, in time for the same use. If easier to state, give one way to translate any earlier route into a usable new one. Check also what the new presentation lets the recipient infer or do (§4.2). Can a reader now take a step on grounds that the source did not supply? Check integrity, permission and any duties triggered by republication. Once these conditions are met, correcting the reference can finish the task without a wider search or a second account. A new URL, file, layout, revision label, carrier, or publication occurrence alone establishes no material claim change. Missing claim content or access leaves a scoped gap rather than establishing unchanged meaning.

When a material change warrants revalidating several uses or finding additional ones, state:

> The material change to the claim or a condition of reliance is `ΔC`. Uses count for question `Q` within search frame `F`. Known coverage limits are `G`.

**What goes wrong if missed.** One team replays every analysis because a version changed. Another preserves every result because the represented world did not change. A third follows citations or graph edges and calls every reachable item affected while missing an undeclared use of the premise. All three replace actual reliance with a proxy.

**What this buys.** The practitioner can finish with a repaired reference, a qualified subject result, or a scoped limit. When a common receiving question needs an affected-use account, it remains local, replayable, and bounded by its coverage. Inspected unaffected uses remain usable for their stated conditions. State how unresolved reliance or gaps in coverage limit the conclusion. Apply the subject rule to uses classified as `depends`. Follow each branch through the last use whose conclusion, conditions, required grounds, checks or actions could change.

**Not this pattern when.**

- Use `A.10` when one already-known bounded reliance use is the whole question.
- Use `C.2.1`, `E.17`, or `E.24.PUB` when source identity, edition continuity, publication, carrier, form, audience, or availability is the live question and no revalidation across several uses is needed.
- For one claim, [establish when its grounds support it](https://fpf.tools/B.3.4:4.2). Use `G.11` to plan or report a refresh.
- Use `E.15` when the changed object is one FPF pattern edition; it retains Delta-Class, predecessor-function continuity, pattern checks, and its own change result.
- Use the direct subject pattern for a world-side change with no source change; examples include a changed sensor, market, organization, configuration, or situation affecting a law's applicability.
- Use the direct subject pattern for the judgment or action needed after discovering an affected use. Section 4.5 identifies the governing contributions for those questions.

**What changes in practice.** The team compares the claims and identifies any missing evidence. If it needs to find affected uses, it states which uses count, searches for them, and checks reliance in the receiving content. It then applies the relevant subject guidance where the change could alter a conclusion, its required grounds or an action. A sufficient direct result closes its receiving question.

