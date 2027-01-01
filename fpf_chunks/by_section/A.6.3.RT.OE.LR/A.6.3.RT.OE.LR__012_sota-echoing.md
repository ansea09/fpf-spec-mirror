---
chunk_kind: "child"
pattern_id: "A.6.3.RT.OE.LR"
pattern_title: "Express and Reconstruct a Line of Reasoning"
section_id: "A.6.3.RT.OE.LR:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.3.RT.OE.LR/A.6.3.RT.OE.LR__012_sota-echoing.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "A.6.3.RT.OE.LR — Express and Reconstruct a Line of Reasoning"
  - "A.6.3.RT.OE.LR:11 — SoTA-Echoing"
line_start: 24158
line_end: 24191
dependencies:
  - "A.6.3.NAR"
  - "A.6.3.RT.OE"
  - "B.5.RR"
  - "B.5.WN"
  - "C.39.SC"
keywords:
---

### A.6.3.RT.OE.LR:11 - SoTA-Echoing

**What can we decide from the text?** Adopt the question of which referents remain available across clauses from [Discourse Representation Theory §4](https://plato.stanford.edu/entries/discourse-representation-theory/). [Naproche](https://naproche.github.io/) generates proof obligations for a controlled mathematical language. For ordinary prose we have to justify the readings and the shared conventions ourselves. [Halpern and Pucella](https://www.cs.cornell.edu/info/people/halpern/papers/pragmatics.pdf) examine the gap between logical consequence and a reasoner's knowledge. [Peñaloza](https://rpenalozan.github.io/papers/Pena-FB19.pdf#page=5) distinguishes one justification from all minimal justifications. In §4.5.1 we use the distinction for the operations a practitioner must know. A claim that an explanation presupposes a skill calls for ruling out other ways through it. A claim that someone used that skill calls for evidence about the occasion.

**What does a reader have to supply?** [Duval](https://link.springer.com/article/10.1007/s10649-006-0400-z) distinguishes working within a register of representation from converting between registers. [Sfard](https://www.fisme.science.uu.nl/publicaties/literatuur/1991_sfard_DualNature.pdf) examines how a process can come to be conceived as an object. [Morante-Rodríguez and colleagues](https://link.springer.com/article/10.1007/s10649-026-10549-7) connect work on actions, processes and objects with work on representation. In §4.4.1 we use both directions. Start from a comparison, form a predicate and reason about substitutions. Then recover how someone in the practice could make the comparison. A reader who can manipulate the predicate may still need help in either direction.

**Can a command express a premise?** [Tanswell and Inglis](https://mjinglis.github.io/files/LanguageOfProofs.pdf) study imperatives in mathematical proofs. [Morgan's refinement calculus](https://www.cs.ox.ac.uk/files/3391/PRG70.pdf#page=5) allows specifications and executable constructs in one language. Take these as reasons to look past the verb and the notation. In §4.4.1 we try performing the instruction with what the reader has. If we can only assume a suitable result, a procedure may have to be developed. If the reader is following a conditional proof, making that assumption may already be the appropriate step.

**What does “all” attach to?** [A study of the grammar of multiply quantified statements](https://doi.org/10.1016/j.jmathb.2022.100992) describes a collective reading of a universal quantifier that can lead students to seek one witness for the whole collection. In §4.4.1 we change one argument of the predicate and ask whether the choice made for it may change too. That comparison reveals a difference between the claims even where we have no evidence about which reading a particular person adopted.

**How can a condition yield a procedure?** [Dijkstra, §3.1, Example 3](https://www.cs.utexas.edu/~EWD/transcriptions/EWD04xx/EWD472.html) gives the composition rule for weakest preconditions. [Program Verification, Table 2.6](https://pv.cmath.eu/01-overview.html) gives the calculation for assignments and sequences. In §4.4.1 we use the backward direction to find what an earlier step must supply. For a decision in the work, also establish who can make it and which states they can tell apart at the time. A separate solution for each fully described state can leave the decision maker without a way to act.

**When does the check help us construct a solution?** In [syntax-guided synthesis](https://sygus-org.github.io/) the specification and the language of admissible programs make distinct demands. In §4.4.1 this distinction explains why finding an answer for every observation can still leave the writer without a procedure to give the reader. [Larrosa and Dechter, p. 7](https://ics.uci.edu/~dechter/publications/r89a.pdf#page=7) eliminate variables while retaining the means to build an optimal assignment. We derive the simpler feasibility argument for choosing parts of a design. Compare the cost of computing intermediate tests with the cost of returning to earlier choices.

**Which rule did the procedure implement?** [Mitchell](https://www.cs.cmu.edu/~tom/pubs/generalizationassearch1982.pdf) retains competing hypotheses compatible with the evidence in a specified language. For §4.4.1, even complete knowledge of a sound procedure’s outputs can leave competing accounts of what the work permits. Recover the independent grounds of the requirement before attributing a restriction to it.

**When does the subject enter the mathematics?** [Kuo and colleagues](https://arxiv.org/abs/1102.3453) examine how physical reasoning can guide the manipulation of equations. In §4.4.1 look for the first inference that draws on the subject and teach the connection there. Compare [Sowa and Majumdar](https://jfsowa.com/pubs/analog.htm) on finding structural analogies. Adapt the search for a similar relation to suggest another reading. Require grounds for carrying the particular inference across (§4.2).

**What does a successful return establish?** Adopt the [RDF distinction between the graph and its serializations](https://www.w3.org/TR/rdf11-concepts/#section-rdf-documents) for §4.4. The order of statements in the document need not change the graph. Adapt the two directions of [Rendel and Ostermann’s syntax descriptions, §3](https://doi.org/10.1145/1863523.1863525). Prepare the expression and work back to what a reading must recover. Ordinary discourse can admit several readings even under a shared convention.

[Zeinalipour and colleagues, §3.1](https://aclanthology.org/2026.acl-industry.140.pdf#page=3) compare a reconstruction from generated text with the input using a similarity score. Adapt reconstruction for checking stated relations. Reject a high score as a sufficient test of an argument. Even exact recovery of those relations could omit the rule for using them. In §§4.2–3 keep the structure fixed and try a different operation or a changed premise. The extra comparison earns its cost where the operations or the answers after revision matter (§5.2). If the source explicitly encodes the steps and their grounds, check which of these tests its interpretation already settles.

**What if the rule comes back intact?** [Amrollahi, Lopez and Barrett, §3, preprint](https://arxiv.org/pdf/2604.25031#page=3) formalize, translate back into natural language and formalize again. Agreement can recur after the same misreading. Compare [Yu and colleagues, §2, preprint](https://arxiv.org/pdf/2610.25018#page=3), who distinguish premises from conclusions when comparing formal statements. Adapt both tests in §4.4.1. Put the explanation back into formal terms. Compare what you started from and what you concluded separately. Then try the original work from the explanation with the means available to the reader. Even exact recovery of the rule for checking an answer can leave the reader without the method of constructing an answer.

**What should I try after an apparent match?** [Mendoza and colleagues, ARTEMIS](https://cs.stanford.edu/people/trippel/pubs/mendoza_ICSE26.pdf#page=4) present traces on which candidate formal requirements disagree. Adapt the search for a distinguishing sequence. When practitioners need a later choice, use [van Glabbeek’s counterexample, p. 2](https://cgi.cse.unsw.edu.au/~rvg/pub/Bisimulation.pdf#page=2) to see where comparing sequences must stop. In §5.5 we give the branches a practical interpretation and ask who can still select a finish. Use [C.40 §4.12.1](https://fpf.tools/C.40:4.12.1) for successive moves, including outcomes outside the practitioner's control.

**What work did the expression save?** [Larkin and Simon, §1.1.1](https://www.khreda.com/teaching/cs526/papers/larkin-simon.pdf#page=3) compare information with the operations and effort needed for inference. Adapt the comparison to §4.4.1. To claim a gain in a practice, establish how its users can obtain the inputs and perform those operations with the means they have. An equivalent expression in another language may take longer to learn than the task allows.

**Can the account support revision?** Adopt [B.5.RR §4.3.1](https://fpf.tools/B.5.RR:4.3.1) for recovering minimal sufficient grounds. The further step in §4.3 here is to use each account’s minimal grounds to question the other. That avoids trying every withdrawal once the lists are available. If obtaining the lists would cost more than answering the permitted questions directly, compare those answers instead.

**Where did the connection come from?** Adopt the question about unexpressed premises in [*Informal Logic*, §3.1](https://plato.stanford.edu/archives/sum2026/entries/logic-informal/). Adapt [eRST](https://aclanthology.org/2025.cl-1.3/) on concurrent relations and their signals and [*DM Doppelgangers*, §4](https://aclanthology.org/2026.codi-1.6/) on matching inferred connectives to relations. In §§4.2 and 4.4 ask what each proposed link contributes and what authorises it. Picking the first plausible connective can hide another explanation. A discourse analysis does not establish that an event occurred or an author used a premise. Reconsider if a different reading changes what the reader can defend.

**Will a better view suffice?** Adapt [*Recent Trends in Inverse Rendering* (2026)](https://doi.org/10.1111/cgf.70592) on ambiguity in recovering a scene from observations. In §4.4 ask which alternatives the new evidence excludes. Reusing an existing view can cost less than obtaining another. A preferred reconstruction may depend on additional assumptions. Review those before treating the reconstruction as evidence about the subject (§5.3). The optical account does not explain the author's reasoning.

