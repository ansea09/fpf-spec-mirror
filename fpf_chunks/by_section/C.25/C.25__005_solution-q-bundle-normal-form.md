---
chunk_kind: "child"
pattern_id: "C.25"
pattern_title: "Q-Bundle: Express a Quality Claim as One Characteristic or a Structured Bundle"
section_id: "C.25:4"
section_title: "Solution - Q-Bundle normal form"
source_path: "FPF-Spec.md"
output_path: "by_section/C.25/C.25__005_solution-q-bundle-normal-form.md"
commit_sha: "5da65e6986f79fc64e5fa4a797f26996c0a24ac1"
heading_path:
  - "C.25 — Q-Bundle: Express a Quality Claim as One Characteristic or a Structured Bundle"
  - "C.25:4 — Solution - Q-Bundle normal form"
line_start: 69450
line_end: 69493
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

Use the **single-characteristic branch** when one exact `U.Characteristic`, one declared Scale, and the ordinary CHR laws carry the quality claim. The claim-bearing result is still one `C.2.1` episteme about its exact bearer; C.25 adds no bundle record.

Use the **Q-Bundle branch** when the claim requires contributors with distinct roles, even several measures on the same scale. The ClaimGraph of one C.2.1 episteme then contains the following structure.

#### C.25:4.2 - Q-Bundle shape and identity boundary

The full escalation form is:

`Q-Bundle := <Name, QualityBearer, ClaimScope?, WorkScope?, Measures[CHR], QualificationWindow?, Mechanisms?, Status?, Evidence?>`

`Q-Bundle` names a C.25-local record-shaped portion of one episteme's claim content. It is not a new Kernel kind, an independently identified world object, or a second identity beside the enclosing episteme. That episteme supplies the claim content, one independently identified `QualityBearer` as its EntityOfConcern, and the effective reference scheme under which the quality claim is read.

The `?` marks an optional slot: omit that slot unless changing it could change the current claim or receiving action. A bundle may therefore contain only Name, QualityBearer, Measures, and one load-bearing scope or window. The full tuple is an escalation aid, not a form every author must fill.

Changing any bundle content that changes the quality claim changes the ClaimGraph and therefore identifies another episteme under `C.2.1`. A changed layout, form, publication occurrence, or carrier can leave that episteme unchanged.

A gate, publication, proxy, comparison, or roll-up cites the exact episteme or one exact `C.2.1 ClaimAddress`, meaning the exact edition plus an intrinsic claim identity declared by that edition's ClaimGraph. Later `ClaimAddress` uses in C.25 mean that same value; a field list or raw record reference is not enough.

#### C.25:4.3 - Field meanings

- **Name.** The engineering quality family label inside the claim content, such as `Availability`, `Resilience`, or `Security`; it is not an identity key.
- **QualityBearer.** The one independently identified EntityOfConcern of the enclosing claim episteme. It may be a `U.System`, `U.PromiseContent`, `U.Episteme`, or another entity under its direct identity pattern. When selected organization is the subject, use one `A.22` `U.Structure` with exact constituents, selected obtaining relations, applied constraints, and one selection-use frame. A list of local system-role kinds and assignment occurrences does not by itself identify a bearer.
- **ClaimScope / WorkScope.** USM sets over `U.ContextSlice` describing where the claim holds or where the capability's deliverability claim may be evaluated. These are **set-valued scope objects**, not characteristics.
- **Measures[CHR].** One or more admissible CHR characteristics, each bound to one declared scale.
- **QualificationWindow.** The temporal policy under which the quality claim is judged.
- **Mechanisms / Status.** References to realizations of operation families declared in `U.Mechanism` epistemes, control presences, certification states, or other named gating prerequisites. They are not measurements.
- **Evidence.** Anchors that justify the measures, mechanisms, or scope claims.

#### C.25:4.4 - Guard reading

Read the rule that combines the conditions. For a conjunction, check coverage of the target, the measures on their own scales and each required prerequisite. For alternatives, trade-offs or partial orders, apply the governing decision rule.

**Where must the conditions coincide?** A supplier may promise a prompt reply. A recipient may need a reply that is both prompt and current for the same request. A late fresh reply and a quick stale reply can each meet one limit. Does the promise concern a designated reply, or would any one usable reply do? In either reading check that the same reply meets both limits. For a service target over many requests, try the bounds in §19.3 before asking for paired records.

Two separate targets for speed and freshness may each be settled by a separate count. To establish that both properties held together, tests at different times can suffice if you can show the properties persisted to the relevant moment. Simultaneous readings of different versions can still leave the question open. Before gathering more evidence, check which observations would foreclose others (C.24:4.1).

For a guarantee before work begins, find one permitted arrangement that supplies the required combination (C.40.JF:4.3). A tool can finish every test within its space allowance yet leave too little space to use the result. Ask who can change the order, release space or choose a different test (C.24:4.1).

