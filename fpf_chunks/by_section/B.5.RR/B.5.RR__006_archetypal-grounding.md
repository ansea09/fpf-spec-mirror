---
chunk_kind: "child"
pattern_id: "B.5.RR"
pattern_title: "Revise Reasoning After a Premise or Question Changes"
section_id: "B.5.RR:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.RR/B.5.RR__006_archetypal-grounding.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "B.5.RR — Revise Reasoning After a Premise or Question Changes"
  - "B.5.RR:5 — Archetypal Grounding"
line_start: 55451
line_end: 55494
dependencies:
  - "B.5"
  - "B.5.MPC.R"
  - "B.5.RA"
  - "B.5.RC"
  - "C.11.DUA"
keywords:
---

### B.5.RR:5 - Archetypal Grounding

#### B.5.RR:5.1 - Changing the range of a sum

B.5.RA §5.1 derives S(n)=n² for the first n positive odd numbers, starting at S(0)=0 and adding 2n+1 to go from n terms to n+1. For n terms beginning at 3, remove the initial 1 from a longer sum. Then T(n)=S(n+1)−1=n²+2n. For n=4 we get 24 where the old substitution gave 16.

For n terms beginning at a with step 2, add a−1 to every original term. The total is n²+n(a−1). Now require four terms totalling 28. Solving 16+4(a−1)=28 gives a=4, and 4+6+8+10=28. Requiring odd terms makes this impossible since the only start is even. With zero terms no start yields a positive sum. Changing the step would require another derivation.

**Change the generator in the ordering problem from B.5.RA §5.1.** The old one emitted the first n positive odd numbers in increasing order. We now let the generator permute those terms, still using each once. We still require the running total after k terms to equal k² at certain positions. Set aside the positions where this is already established for the very run in question. Suppose every order meeting those guarantees remains possible.

**What must we inspect?** Suppose we can only ask for the actual running total at one position per query. For each required interior position k still open, swap terms k and k+1 in the increasing order. Only the total at k changes, by 2. The swap respects all retained guarantees. A procedure skipping k on the increasing order would receive the same replies and accept this failure too. With m required positions still open, m queries are necessary in the worst case. Asking once at each suffices. The final sum follows from using each term once.

**Can one report suffice?** Yes, for a fixed choice of positions. For each, subtract k² from the actual total. Every difference is nonnegative by the minimum argument in B.5.RA. Their sum is zero exactly when all pass. A supplier observing the run can send that one bit. The shorter message alone saves no observations. Computing k² again without observing the emitted order would miss every violation.

**What if the recipient chooses later?** Suppose any of the m checks can be requested separately and the report will be the only evidence. Mark zero, n, every guaranteed position and just the checks you want to pass. Reverse the increasing sequence within each block between marks. At each mark the same smallest terms have appeared. Every interior position of that block includes a larger term in place of a smaller one and fails. All `2^m` pass patterns are possible. A fixed-length report needs at least m bits. One per check suffices. If the generator imposes further restrictions, return to the orders it actually permits before sizing the report.

For example, suppose the generator can emit only (1,3,5) or (5,3,1). We require totals of 1, 4 and 9. Checking the final total alone misses the reversal. Both earlier totals fail together, so either one suffices to detect it. With only these orders allowed, the two classified outcomes also fit in one bit, even when the recipient chooses later which of the earlier checks to ask about (§4.3).

#### B.5.RR:5.2 - Losing one way to recover a report

A team needs to read revision 17 of a report. Its established account has two ways to obtain that revision's bytes: decrypt the local backup using its available key and decryptor, or obtain an unencrypted remote copy. An available viewer then displays the report.

The key becomes unavailable. Following that change removes the local decryption route. The remote copy and viewer supply the requested reading, so the team can proceed through them. The missing key need not be recovered for this use.

Now consider a different finding: the supposed remote alternative is encrypted with the key. Both routes need that key, so neither supplied route obtains the bytes. The next contribution is the key, another usable copy or a different way to obtain the report. A second storage location had concealed a shared prerequisite. This is why §4.2 asks what the alternatives share.

If instead the viewer becomes unavailable, either route may provide the bytes. Reading needs a suitable viewer or format conversion. This repair preserves the obtained result and locates the different operation that the receiving use requires.

**Example of deciding what to protect (§4.3.1).** Return to the case with two encrypted copies. Hold the decryptor and viewer available. The two minimal sets for reading the report are {key, local copy} and {key, remote copy}. A loss of the key alone suffices to block both. To block both while preserving the key, you must lose both copies. Protecting a third copy under the same key still leaves that first loss decisive. An independently readable copy would change the sets to check.

**Can we shorten the instructions?** Suppose we are considering keeping just the local route. The original instructions still work with the key and remote copy alone. Loss of the local copy defeats the shortened instructions. Could the team have the key and remote copy while the local copy is missing? If so, keeping just the local route loses a way to read the report. If the copies are always available together or both absent, either route suffices whenever reading was possible, with the other conditions unchanged (§4.3.1).

If the reader must open ten reports, each with its own pair of copies, suppose all the keys and viewers are available. Choosing one copy per report gives 1,024 minimal lists. The ten pairs and the instruction to take one from each recover them all. To establish how many choices the team can still make together, check actual access across the ten reports.

For a repair service the paths through a fault tree may show that a working repair remains possible. If the same loss also disables the indicator that distinguishes two faults requiring different repairs, what else can the operator observe before committing to one (§4.3.1)?

#### B.5.RR:5.3 - A repeated conclusion loses its starting support

An analysis establishes claim A from an observation O, derives B from A and uses B in a further argument for A. A corrected interpretation of O removes its support for A.

The second occurrence of A does not preserve that support: its offered reason B was obtained from A. Reopen both uses and look for an argument grounded in retained premises. The conclusion may be true, but this circular route no longer establishes it.

Contrast this with an induction argument whose base case remains established and whose step derives the next case from the preceding one. Its recurrence has a grounded way to obtain each finite case. The relevant inference, rather than the visual presence of a cycle or repeated letter, decides what can be retained. For the question in §4.3.2, suppose instead that all we still know is that A entails B and B entails A. The account with both true and the account with both false each respect those implications. Restoring the observation as a ground for A excludes the second account. Losing that ground alone proves neither claim false.

