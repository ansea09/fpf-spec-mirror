---
chunk_kind: "child"
pattern_id: "E.5.1"
pattern_title: "DevOps Lexical Firewall"
section_id: "E.5.1:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/E.5.1/E.5.1__005_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "E.5.1 — DevOps Lexical Firewall"
  - "E.5.1:4 — Solution"
line_start: 123208
line_end: 123228
dependencies:
  - "E.5"
keywords:
---

### E.5.1:4 - Solution
Apply the **Lexical Firewall** to the subject the text governs:

1. **Keep abstract definitions independent of incidental machinery.**
   A Core definition **SHALL NOT** make an unrelated tool, file format, command or deployment arrangement necessary to identify or use its conceptual subject. Follow a result back to the inputs and operations the tool uses. Where you can, try the same task with a different tool or by hand. Even when the answers agree, what choices did the tool make along the way? Trace a setting or exclusion back to what the work requires. If readers must choose the unit, rounding rule or range of alternatives, [show what could guide them](https://fpf.tools/E.8:4.2.1.1). Preserve an applicable convention they can already use. Describe the subject and any required conditions directly. Place the implementation in Tooling.

2. **Retain the syntax needed to test conformance of a concrete subject.**
   When a rule governs a publication form, protocol or grammar, it **MAY** state the exact syntax needed to apply that subject's conformance condition. Name the subject and its edition or use boundary. The exception applies only where replacing the syntax with a conceptual alias would remove an operative condition.

   E.8 H-2 specifies the characters that separate a heading identifier from its title. An editor can explain the separator in prose. Inspect the characters to decide whether a titled heading uses the canonical separator. For a Unicode dash, check whether H-2’s allowance for previously authored headings applies. A correct explanation of the rule can accompany a heading that fails it. An unrelated build command belongs with the tool that uses it.

3. **Keep executable teaching in its teaching or Tooling source.**
   A Core concept needing a runnable illustration cites the teaching or Tooling artifact by conceptual name. Runnable teaching programs, concrete execution paths and commands remain there. A subject-defining syntax fragment under item 2 is not a runnable illustration merely because it appears in a code span or block.

   Mathematical expressions follow E.5.2: explain their interpretation, operation and prerequisites, with semantic mapping when compared or translated.

4. **Use aliases where they preserve the rule.**
   An incidental technical term can be defined in a Tooling Glossary and cited by conceptual alias. Preserve necessary spelling under item 2 when the concrete subject's condition would otherwise become untestable.

*Checking an instance.* A Tooling check of the characters can establish whether the separator is canonical. To apply H-2’s migration provision, the check also needs the heading’s history. Finding a technical word can locate a possible dependency. To decide whether the definition actually depends on that tool, examine its meaning under the Core rule. Acceptance follows the authority and conditions of the governing practice. The executable check **MUST** remain outside Core.

