---
chunk_kind: "child"
pattern_id: "C.25"
pattern_title: "Q-Bundle: Express a Quality Claim as One Characteristic or a Structured Bundle"
section_id: "C.25:4"
section_title: "Solution - Q-Bundle normal form"
source_path: "FPF-Spec.md"
output_path: "by_section/C.25/C.25__005_solution-q-bundle-normal-form.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.25 — Q-Bundle: Express a Quality Claim as One Characteristic or a Structured Bundle"
  - "C.25:4 — Solution - Q-Bundle normal form"
line_start: 73962
line_end: 74007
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

### C.25:4 - Solution - Q-Bundle normal form

**Fix the bearer, the use and what counts as success.** Follow the result from a component to the operation using it. If the question changes from a property of the tool to what the service achieves with it, formulate that second claim about the service.

#### C.25:4.1 - Endpoint split

**Could the same reading mean success in one admissible case and failure in another?** Hold fixed everything the recipient will still know. Vary the rest together, respecting dependencies ([§13](https://fpf.tools/C.25:13)). Use the **single-characteristic branch** if one `U.Characteristic` on its declared Scale, under the CHR laws, settles the question. Its claim is one `C.2.1` episteme about the bearer.

What did the reading leave open? If the uncertainty concerns the value of that one characteristic, [check the measurement](https://fpf.tools/C.16:5.3.1). If the claim needs several contributors together, retain each with its own role, even when their measures use the same scale. State how to combine them. Express this **Q-Bundle** within the ClaimGraph of one `C.2.1` episteme.

#### C.25:4.2 - Q-Bundle shape and identity boundary

The full escalation form is:

`Q-Bundle := <Name, QualityBearer, ClaimScope?, WorkScope?, Measures[CHR]?, QualificationWindow?, Mechanisms?, Status?, Evidence?>`

`Q-Bundle` names a C.25-local record-shaped portion of one episteme's claim content. It is not a new Kernel kind, an independently identified world object, or a second identity beside the enclosing episteme. That episteme supplies the claim content, one independently identified `QualityBearer` as its EntityOfConcern, and the effective reference scheme under which the quality claim is read.

The `?` marks an optional slot. Omit it only if the other information retained suffices for the claim and its intended use. Recheck after each omission (§13). Use only the slots you need.

Changing any bundle content that changes the quality claim changes the ClaimGraph and therefore identifies another episteme under `C.2.1`. A changed layout, form, publication occurrence, or carrier can leave that episteme unchanged.

A gate, publication, proxy, comparison, or roll-up cites the exact episteme or one exact `C.2.1 ClaimAddress`, meaning the exact edition plus an intrinsic claim identity declared by that edition's ClaimGraph. Later `ClaimAddress` uses in C.25 mean that same value; a field list or raw record reference is not enough.

#### C.25:4.3 - Field meanings

- **Name.** The engineering quality family label. It need not identify a particular claim.
- **QualityBearer.** The one independently identified EntityOfConcern of the enclosing claim episteme. It may be a `U.System`, `U.PromiseContent`, `U.Episteme`, or another entity under its direct identity pattern. When selected organization is the subject, use one `A.22` `U.Structure` with exact constituents, selected obtaining relations, applied constraints, and one selection-use frame. A list of local system-role kinds and assignment occurrences does not by itself identify a bearer.
- **ClaimScope / WorkScope.** USM sets over `U.ContextSlice` describing where the claim holds or where the capability's deliverability claim may be evaluated. These are **set-valued scope objects**, not characteristics.
- **Measures[CHR].** One or more admissible CHR characteristics, each bound to one declared scale. Include them whenever the claim involves measurement. If it depends solely on a mechanism and a status, state how they must hold together.
- **QualificationWindow.** The temporal policy under which the quality claim is judged.
- **Mechanisms / Status.** References to realizations of operation families declared in `U.Mechanism` epistemes, control presences, certification states, or other named gating prerequisites. They are not measurements.
- **Evidence.** Anchors that justify the measures, mechanisms, or scope claims.

#### C.25:4.4 - Guard reading

**What would count as passing?** For an intended quality in use, state the conditions and expected result [as a test](https://fpf.tools/SYSE.2:4.1). For each measured contribution give the operation that obtains the value and the rule for judging it. For architecture, [construct the fitness function](https://fpf.tools/C.32.ACE:4). Check coverage of the intended use and any required mechanism or status separately. Apply the agreed rule, including any permitted substitution or trade-off. If it ranks some results only partially, keep incomparable results distinct from ties.

**Where must conditions coincide?** What counts as one success? Find which contributions must serve the same task and which conditions must hold on a single result. If the rule designates a result, test that result. If any one reply may serve, apply all the conditions for a qualifying reply to each candidate in turn. Count a request with at least one qualifying reply once. Where different contributions are required, check each on its own terms and establish how they work together on that occasion.

Separate totals can settle separate targets. For a joint target, could the failures fall on different requests? [Bound the number affected](https://fpf.tools/C.25:19.3) before asking for matched records ([§5](https://fpf.tools/C.25:5)).

Measurements taken at different times can suffice if the properties persisted to the relevant occasion. Simultaneous readings can concern different versions. Check what the observations establish about the same subject in the required interval.

For a guarantee before work begins, [find one arrangement](https://fpf.tools/C.40.JF:4.3) that supplies the combination under the conditions promised. Could one test prevent another, or leave too little to use the result? [Check the order and what each step leaves available](https://fpf.tools/C.24:4.1) ([§5](https://fpf.tools/C.25:5)).

