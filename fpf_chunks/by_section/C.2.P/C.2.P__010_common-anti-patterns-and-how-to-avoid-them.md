---
chunk_kind: "child"
pattern_id: "C.2.P"
pattern_title: "Clarify Episteme, Publication, and Source Wording (Epistemic Precision Restoration)"
section_id: "C.2.P:8"
section_title: "Common Anti-Patterns and How to Avoid Them"
source_path: "FPF-Spec.md"
output_path: "by_section/C.2.P/C.2.P__010_common-anti-patterns-and-how-to-avoid-them.md"
commit_sha: "2518c6d3d0081f00da7bdc01c1570fdb1a088792"
heading_path:
  - "C.2.P — Clarify Episteme, Publication, and Source Wording (Epistemic Precision Restoration)"
  - "C.2.P:8 — Common Anti-Patterns and How to Avoid Them"
line_start: 56051
line_end: 56063
dependencies:
  - "A.10"
  - "A.15"
  - "A.15.4"
  - "A.20"
  - "A.21"
  - "A.6.3.CR"
  - "A.6.3.CSC"
  - "A.6.3.RT"
  - "A.6.A"
  - "A.6.F"
  - "A.6.P"
  - "A.6.P.WMR"
  - "A.7"
  - "B.3"
  - "C.11"
  - "C.16.P"
  - "C.16.Q"
  - "C.2.1"
  - "C.30.P"
  - "E.10"
  - "E.10.ARCH"
  - "E.12"
  - "E.17"
  - "E.17.0"
  - "E.17.AUD"
  - "E.17.EFP"
  - "E.17.ID.CR"
  - "E.19"
  - "E.2"
  - "E.24.PUB"
  - "E.6"
  - "E.7"
  - "E.8"
  - "E.9"
  - "F.18"
  - "F.19"
keywords:
---

### C.2.P:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Failure | Avoidance |
| --- | --- | --- |
| Token swap | Replace `display` with `face` or `host` with `file` without recovering kind and sentence function. | Apply head-kind and relation recovery before rewriting. |
| Group-kind list | Leave a list such as `pattern, record, relation, or action` as if the list names one kind. | Decide whether the sentence needs one kind, a relation record, a tuple-like record, alternative cases, or a blocked ontology. |
| Type-correct but inert rewrite | The terms are precise but the reader loses the reason to act. | Recover the practical judgement, its grounds and any pattern that supplies it (§4.6). Restore the connection to Tech under `E.10:6.2` or limit the use. |
| Expressive overread rebound | A repair restores practical guidance with a memorable Plain or didactic line, but that line carries a claim not recoverable from the Tech fields, named FPF kind, recovered relation, project-side reference, disposition, or pattern application. | Map the line to the recovered Tech interpretation under `E.10:6.2`; use the FPF pattern that defines, constrains, or tests the claim; or demote the phrase to reduced-use cue, blocked use, or rewrite incomplete. |
| Pillar-blind precision pass | The wording passes lexical checks but readers can no longer recognize their situation or make the first move. | Read the explanation they receive (§4). Keep ordinary recognition aids. Where a metaphor conveys a claim, recover it in Tech. Restore the aid or repair the wording. |
| Source-companion header leakage | Carry a source-companion header into a pattern and let `Authority: none` or `Current use` define the new pattern. | Replace the copied metadata with the pattern’s own subject, use, and applicable normative status. |
| Pattern as procedure | Treat a pattern episteme as executable code or performed Work merely because an instruction says to call, route to, or invoke it. | Keep ordinary instrumental wording when it clearly means that a practitioner uses the pattern. For an asserted dated Work occurrence, use A.13 and independent A.15.1 admission; add F.6 only for precise assignment-bound attribution. Use A.3.2 when a claimed `U.MethodDescription` membership needs checking. |
| Strength metaphor | Say a claim is strong or weak without a recoverable comparison basis, such as a characteristic, threshold, evidence class, scope, gate condition, or use-boundary relation. | Name that basis, or replace the metaphor with the recovered use-boundary claim when that is what the sentence means. |

