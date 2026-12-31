---
chunk_kind: "child"
pattern_id: "A.2.1"
pattern_title: "U.SystemRoleAssignment - Contextual System-Role Assignment"
section_id: "A.2.1:9"
section_title: "Common Anti-Patterns"
source_path: "FPF-Spec.md"
output_path: "by_section/A.2.1/A.2.1__011_common-anti-patterns.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "A.2.1 — U.SystemRoleAssignment - Contextual System-Role Assignment"
  - "A.2.1:9 — Common Anti-Patterns"
line_start: 6331
line_end: 6343
dependencies:
  - "A.15"
  - "A.15.1"
  - "A.2"
  - "A.2.2"
  - "A.2.5"
  - "A.2.7"
  - "A.3"
  - "A.6.5"
  - "A.6.REL"
  - "C.2.1"
  - "F.6"
keywords:
  - "assignment predicate"
  - "direct assignment species"
  - "holder System"
  - "identity"
  - "maximal interval"
  - "performedUnderAssignment"
  - "system-role kind"
---

### A.2.1:9 - Common Anti-Patterns

| Anti-pattern | Why it fails | Repair |
| --- | --- | --- |
| `Alice is reviewer`, used as assignment identity | It names neither species nor occurrence. | Recover the direct species and the obtaining occurrence needed by the receiver. |
| One universal binary assignment relation over `U.Kind` | It admits arbitrary kinds and hides stronger participant laws. | Use one exact local assigned-kind domain in every direct species. |
| Generic assignment plus appointment occurrence | One world-side episode receives two competing identities. | Make the appointment species a subtype of `U.SystemRoleAssignment`; use its holder projection. |
| One assignment row reused for every shift | Storage identity collapses repeated occurrences. | Check whether the assignment continued across shifts or ended and was renewed. |
| Assignment proves Work | Holding is confused with dated performance. | Establish the actual performer and the assignment in force under A.13, then admit the Work under A.15.1. Test precise attribution separately under F.6 when needed. Failure of attribution alone leaves independently admitted Work intact. Recheck any admission premise the finding undermines. |
| Durable `RoleEnactment` object | It duplicates Work and attribution. | Use the dated Work admitted under A.15.1. For attribution, apply F.6 to that Work and the assignment already established under A.13. This requires no duplicate occurrence. |
| Report holds a system-role assignment | An episteme is made a holder by usefulness. | Use its direct evidence, result, source-use, or publication relation. |
| Optional `ContextSlot` everywhere | Unrelated locality, scope, structure, and locus meanings collapse. | Recover the denoted object and declare it only when a direct species depends on it. |

