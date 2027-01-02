---
chunk_kind: "child"
pattern_id: "A.7"
pattern_title: "Distinction: Repair Conflations of FPF Objects (Clarity Lattice)"
section_id: "A.7:9"
section_title: "Anti‑patterns (with fixes)"
source_path: "FPF-Spec.md"
output_path: "by_section/A.7/A.7__011_anti-patterns-with-fixes.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.7 — Distinction: Repair Conflations of FPF Objects (Clarity Lattice)"
  - "A.7:9 — Anti‑patterns (with fixes)"
line_start: 31059
line_end: 31101
dependencies:
  - "A.1"
  - "A.10"
  - "A.13"
  - "A.14"
  - "A.15"
  - "A.15.1"
  - "A.15.2"
  - "A.2"
  - "A.2.1"
  - "A.21"
  - "A.3"
  - "A.3.1"
  - "A.3.2"
  - "A.3.4"
  - "B.1.2"
  - "B.1.4"
  - "B.1.5"
  - "B.1.5.EW"
  - "B.1.6"
  - "E.10"
  - "E.17"
  - "E.18"
  - "E.24.PUB"
  - "F.17"
  - "F.9"
keywords:
  - "EntityOfConcern ≠ Description episteme"
  - "MethodDescription ≠ Method ≠ Capability ≠ Work"
  - "category error"
  - "system-role kind and assignment ≠ Work"
---

### A.7:9 - Anti‑patterns (with fixes)

1. **System-role-kind-as-behaviour** — calling the **system-role kind** a function or saying it acts.
   **Fix:** Name the acting System and direct behaviour or Work first. Add the local kind, assignment, Method, or Capability only when that stronger claim is current; none of them acts.

2. **Episteme‑as‑system** — “the model routed traffic” when “model” denotes an episteme rather than the deployed acting System.
   **Fix:** Trace the reported action to its possible performers (§5.4). Attribute it only as far as the facts warrant. Keep recoverable deployed-System shorthand when that is the intended referent. Add Work, carrier, assignment, evidence, or source details only when the receiving claim uses them.

3. **Missing performed-occurrence claim** — a receiving decision needs facts about actual Work but receives only Method, description or Capability claims.
   **Fix:** Admit and state that Work under the basis in :2. An ordinary action sentence or design-time distinction diagram needs no invented Work identity.

4. **Composition blur** — using one “process operator” for unlike claims.
   **Fix:** Recover the subject and intended result. To explain how a job was performed, establish which actions constituted it under :5.7. To explain its timing or cost, use the temporal or resource relations the question requires.

5. **Formal set, world-side collection, and collective collapse** — mathematical inclusion or collection belonging is used to make a grouping act or to infer constructive parthood.
   **Fix:** Keep formal inclusion with its mathematical or representation rule; state world-side belonging under the collection's own rule; require all six `A.1` matters for a collective System; state any constructive part relation separately.
6. **Unspecified evidence use** — citing content as evidence without identifying the episteme, target claim, or conditions needed for that use.
   **Fix:** Recover the evidence-use relation. Add A.10 carrier/source-currentness refs when that evidence or source use depends on them; a carrier reference alone does not establish support.

7. **Holon/system drift** — “holon maintains temperature”.
   **Fix:** Identify the acting System when “holon” leaves the capable participant unclear. Ordinary wording may stand when that participant is already recoverable.

8. **Function and system-role-kind swap in tables** — columns labelled “Function” whose entries are local system-role kinds.
   **Fix:** Rename the column to **System-role kind**. If behaviour is also being compared, give it a separate column and state the behaviour claim under its direct rule, including A.6.F functional behaviour or A.3.4 transformation where applicable.

9. **Process‑word leakage** — domain “process” used as FPF operator.
   **Fix:** Identify what the process wording refers to. For a composition question, recover the governing part–whole relation under :5.7 and apply the operation that relation warrants.

10. **Carrier and episteme swap** — “we versioned the model” meaning a file was renamed.
    **Fix:** State whether the **episteme content** changed; if only a carrier was renamed, say so.

11. **Publication relation versus publishing operation** — treating the availability relation as the Method or Mechanism used to publish.
    **Fix:** Identify the Description episteme through C.2.1 and keep specification use and publication separate. State any authoring, measurement, observation, model, source-use, representation or refinement relation needed by the claim. An asserted dated build, render or upload Work uses the basis in :2; the publishing System acts on carriers.

12. **Form-first MethodDescription** — “this is an SOP/algorithm/script, therefore it is a MethodDescription.”
    **Fix:** Identify the C.2.1 episteme, resolve one admitted Method as its EntityOfConcern, and find at least one substantive way-of-doing claim. If the test fails, keep what is established, such as a direct reference to the Method or a claim about its author (§5.3).

13. **Mandatory description hop** — a Method identifier or receiving `methodRef` is forced through a document or description edition.
    **Fix:** Resolve designation and the receiving reference directly to the Method under their effective ReferenceScheme discipline; cite `methodDescriptionRef` separately only when its claims are used.

14. **Lifecycle time as membership** — authoring, revision, citation, approval, publication, or use is treated as creating MethodDescription membership.
   **Fix:** Keep the authoring, revision, citation, approval, publication or use relation under its subject rule; admit dated Work separately only when claimed. Apply the A.3.2 membership test to the independently identified episteme.

