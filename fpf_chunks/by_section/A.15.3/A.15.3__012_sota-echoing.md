---
chunk_kind: "child"
pattern_id: "A.15.3"
pattern_title: "SlotFillingsPlanItem: Plan a Value for an Existing Declaration Member"
section_id: "A.15.3:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/A.15.3/A.15.3__012_sota-echoing.md"
commit_sha: "471664ac441f48c38a36064dddaed493e9ed5740"
heading_path:
  - "A.15.3 — SlotFillingsPlanItem: Plan a Value for an Existing Declaration Member"
  - "A.15.3:11 — SoTA-Echoing"
line_start: 35362
line_end: 35371
dependencies:
  - "A.15.1"
  - "A.15.2"
  - "A.15.5"
  - "A.6.1"
  - "A.6.5"
  - "A.6.RCD"
  - "C.2.1"
  - "E.17"
  - "E.24.PUB"
  - "U.WorkPlan"
keywords:
  - "WorkPlan claim content"
  - "actual-use predicate"
  - "baseline replay"
  - "concrete RefKind and policy"
  - "direct owner"
  - "edition pin"
  - "exact declaration member"
  - "intended-performance designator"
  - "no actuality by plan"
  - "open-world omission"
  - "participant/argument/result meaning"
  - "positive planned designation"
  - "semantic cardinality"
---

### A.15.3:11 - SoTA-Echoing

| Source contribution | Adoption in A.15.3 | Rejected shortcut |
| --- | --- | --- |
| [ISO/IEC/IEEE 12207:2017](https://www.iso.org/standard/63712.html) describes software life-cycle processes, activities and tasks; it is retained as a historical anchor, withdrawn on 29 April 2026 and superseded by [12207:2026](https://www.iso.org/standard/90219.html). [ISO/IEC/IEEE 15288:2023](https://www.iso.org/standard/81702.html) provides system life-cycle process descriptions without prescribing a specific life-cycle model and refers detailed information-item content to ISO/IEC/IEEE 15289. | Keep the declaration, intended plan content, and performed work separate. | Treating a process-tooling layout or checklist field as an FPF declaration. |
| [SLSA v1.2 build provenance](https://slsa.dev/spec/v1.2/build-provenance) distinguishes supplied parameters, resolved dependencies and run details. Coverage of resolved dependencies can be incomplete even at Build L3. An [in-toto Statement v1](https://github.com/in-toto/attestation/blob/main/spec/v1/statement.md) specifies subjects and a typed predicate. | For the [comparison in §4.5](https://fpf.tools/A.15.3:4.5), check what the statement attests about which artifact and run. A dependency absent from a partial account could still have been used. | Taking a provenance field for the member declaration or a resolution for proof of use in the declared operation. |
| [Nix lock files](https://nix.dev/manual/nix/2.26/command-ref/new-cli/nix3-flake.html#lock-files) map original inputs to locked inputs through the dependency graph, including revisions where applicable and content hashes. The root itself is outside this mapping. [Nix build](https://nix.dev/manual/nix/2.35/command-ref/new-cli/nix3-build.html) allows an input override without rewriting the lock file. | Preserve the root sources separately. Check the invocation for overrides. Did the plan allow the substitution? Who could authorize it? | Inferring from an unchanged lock file that two attempts used the same inputs. |
| [GitHub Actions reruns](https://docs.github.com/en/actions/reference/workflows-and-actions/reusing-workflow-configurations#behavior-of-reusable-workflows-when-re-running-jobs) use the original commit of a called workflow when rerunning a failed job. Rerunning all jobs uses the specified reference, which can now resolve to a different commit. | [§4.6](https://fpf.tools/A.15.3:4.6) distinguishes using the earlier value from applying the earlier rule again. | Taking the same workflow reference to guarantee the same revision. |
| The [Go team](https://go.dev/blog/rebuild) removed a source of variation by building with the target source tree’s sorting code even during bootstrapping. Its [rebuild report](https://go.dev/rebuild) records the bootstrap toolchain separately from the outcome of comparing the archives. | Where the result matters, look for a dependence you can remove (§4.6). To identify an input, go back to the particular step (§4.5). | Inferring the original bootstrap compiler from a matching archive. |

