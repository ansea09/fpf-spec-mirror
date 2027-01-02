---
chunk_kind: "child"
pattern_id: "C.39.INV"
pattern_title: "Invent a Method"
section_id: "C.39.INV:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/C.39.INV/C.39.INV__012_sota-echoing.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.39.INV — Invent a Method"
  - "C.39.INV:11 — SoTA-Echoing"
line_start: 99831
line_end: 99860
dependencies:
  - "B.5.2"
  - "B.5.2.1"
  - "B.5.QD.CF"
  - "C.36.RP"
  - "C.39"
  - "C.40"
  - "C.40.CD"
  - "C.40.NU"
  - "C.43"
  - "C.45"
keywords:
  - "analogy"
  - "creativity"
  - "design abduction"
  - "functional fixedness"
  - "method invention"
---

### C.39.INV:11 - SoTA-Echoing

**Inventing the means.** [Dorst, pp. 523–525](https://doi.org/10.1016/j.destud.2011.07.006) distinguishes design with a known working principle from the search for both principle and arrangement. [Koskela and Kroll](https://doi.org/10.1017/S0890060420000165) also examine the inventive choice of what to tackle first in a design process. In §4 we adapt that question to a stalled search. When the principle is missing, abstract a dependence (§4.3). Compare the expected behaviour with what the arrangement would produce, following [Gero and Kannengiesser, Fig. 1](https://doi.org/10.1016/j.destud.2003.10.010). These distinctions can redirect the search. Test the proposed connection before relying on it.

**Who can start?** [Allamigeon, §4.1, pp. 58–59, Fig. 4.1](https://www.cmap.polytechnique.fr/~allamigeon/publications/thesis.pdf#page=59) presents Gallo and colleagues’ reachability algorithm for directed hypergraphs. To adapt the single source, let a common start supply all the initial means together. In Petri nets, any move supplying a member of a siphon needs a member as input ([Esparza, Definition 4.4.1 and Proposition 4.4.2](https://www.cse.iitb.ac.in/~akshayss/courses/cs735/Esparza-lecture-notes.pdf#page=90)). This explains why a group can stay empty. The sufficiency of covering the groups in §4.5 depends on retaining the inputs. Reaching each of two consumable inputs separately may leave no way of using them together.

**How can failed proposals guide the next choice?** [Chandrasekaran, Karp, Moreno-Centeno and Vempala, §2.1](https://arxiv.org/pdf/1102.1472#page=5) solve a hitting set problem using the sets missed so far. In §4.5 the search from the original supplies tells us which offers cannot work. The comparison by price uses the same argument. The least price among the offers still in contention after the tests for each group gives a lower bound on the cost of success. A feasible package at that price attains it. Finding that package can itself take considerable work.

**Joining the searches.** [Vazirani and colleagues, Fig. 1 and Table 4](https://doi.org/10.1038/s41598-023-50232-y) use BrainSwarming to connect goals with features of resources. [Poole and Mackworth, §6.5](https://www.cs.ubc.ca/~poole/aibook/3e/html/ArtInt3e.Ch6.S5.html) protect a causal link in a partial-order plan by placing a threatening action outside it. In §4.4, when both orders fail, the reasons they fail suggest which part to split off. The planning argument assumes given actions. Splitting one is a design proposal.

**Limits.** [Newell, Shaw and Simon, *Functional or Means-ends Analysis*](https://iiif.library.cmu.edu/file/Newell_box00043_fld03606_doc0001/Newell_box00043_fld03606_doc0001.pdf#page=4) use the difference between present and wanted situations to choose an operation. In §4.4.1 use [Torralba and Croitoru’s two directions of planning, slide 29](https://fai.cs.uni-saarland.de/teaching/winter18-19/planning-material/planning06-progression-and-regression-post-handout-4up.pdf#page=6) to specify an operation that is missing. [Lipovetzky, Muise and Geffner, Definition 3 and Theorems 4–5](https://cdn.aaai.org/ojs/13774/13774-40-17292-1-2-20201228.pdf#page=2) explain how to rule out reaching a goal. Establish a property at the start, show that each possible step preserves it and that it excludes every acceptable finish. Breaking that invariant alone can still leave the goal out of reach.

[McCaffrey, Fig. 1, Method and Results](https://doi.org/10.1177/0956797611429580) teaches people to describe parts independently of familiar uses. In a randomised study with 28 undergraduates and eight selected insight problems, the trained group solved an average of 82.7% of unfamiliar problems against 49.4% for a word-association control. The trained group also got a reminder to use the technique on each problem. In a different task with 94 undergraduates, [Akao, Yamakawa and Kiyokawa, p. 2894](https://escholarship.org/uc/item/0074r50m) report fewer ideas for unusual uses of an umbrella after parts training than after word association. Try this move when a familiar use hides an opportunity. These studies leave open who would think of trying it and how often it would help in professional work.

**What can I do with a newly noticed feature?** [Yamakawa and Kiyokawa, §§2–4](https://www.jcss.gr.jp/meetings/jcss2017/proceedings/pdf/JCSS2017_P1-24F.pdf#page=2) asked people to find common features of unrelated things. Judges rated the features people named as less obvious on average than those elicited by word association. The study found no clear advantage in the number or rated quality of ideas, nor did a [reanalysis, §3.2](https://www.jcss.gr.jp/meetings/jcss2025/proceedings/pdf/JCSS2025_P3-9.pdf#page=2) establish one in the range of categories. In §4.2 we propose removing the feature in imagination to find an action that could use it. These comparisons leave the value of that extra move open.

**Inventing an observation.** [Woods and colleagues, §2, Fig. 4](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=933299) infer optical power from the change in electrical heating needed to maintain a receiver’s temperature. To use this balance in §4.3.1, establish which contributions can substitute for one another on a common scale and what stays fixed.

**What can we learn from other people's solutions?** [Parvin, Cascini and Becattini, §§3–5, Tables 2–3](https://www.designsociety.org/download-publication/39793/Information%2Bextracted%2Bfrom%2Bpatents%2Bas%2Bcreative%2Bstimuli%2Bfor%2Bproduct%2Binnovation#page=7) gave pairs of R&D engineers different help after an initial round of ideation. In the second half-hour of work the seven pairs with maps of problems, solution strategies and conflicts proposed 54 ideas in total, the seven with a problem–solution map alone 39 and the seven continuing unaided 22. Seven pairs with five patent texts proposed 34. The mean novelty scores for both maps and for unaided brainstorming were 7.46 and 2.97 respectively. For the comparison of both maps with the problem–solution map alone, Table 3 gives p-values of 0.16 for quantity, 0.09 for novelty and 0.47 for variety. At the 5% level these tests establish neither a difference nor equivalence. Performance in use remains open. The researchers supplied the maps. To use one example without a map, take a successful step and imagine withholding one of its inputs. What would first fail, and how did that input prevent the failure (§4.3)? Check what else the proposed means would prevent or put at risk, including compliance with any prescribed procedure. For example, they might damage the material or take a choice away from someone who needs it. Whether preparing a map earns its cost is a separate question.

**What did comparison contribute?** In [Gentner, Loewenstein and Thompson, Experiment 3, Table 4](https://groups.psych.northwestern.edu/gentner/newpdfpapers/GentnerLoewensteinThompson03.pdf#page=9), pairs of undergraduates negotiated after different preparation. Both partners wrote down a deal contingent on a future event in 18 of 20 pairs after guided comparison, 14 of 20 after simple comparison, 11 of 20 after separate study of the cases and 7 of 19 without the cases. The guided group received the principle and diagrams. Even the test materials highlighted the different expectations. Use guidance when the task is to teach a known principle. To find out who can derive one, leave the crucial comparison to the learner. For a joint attempt, trace who selected the cases and who made the comparison. The swap in §4.3 is a proposal for making such a comparison. The experiment did not test it.

**When might another problem help?** [Minervino, Olguín and Trench, Experiment 2](https://link.springer.com/content/pdf/10.3758/s13421-016-0655-2.pdf#page=7) asked people to invent an analogous problem. An advantage in solving the target appeared with prior exposure to a source solution. In §4.3 we also use two unsolved problems to frame a search. That extension needs its own evidence for any claim about success. [Hope and colleagues, §4](https://arxiv.org/pdf/1706.05585#page=8) separate purpose from mechanism to retrieve analogues. In their product redesign task a larger proportion of proposals met the judges’ criteria than with random or text-similarity retrieval. In [Kang and colleagues, Study 1, Figs. 7–8](https://arxiv.org/pdf/2205.15476#page=17), partial matches in purpose often led to creative adaptation, but many yielded no useful idea. Try the borrowed method in the new job. At the first mismatch, find which part of the original setup the next step still relies on and which you can change. For exact reuse, looking up the known means may be cheaper.

**Designing a trial.** [Harirchi and colleagues, §3.3](https://web.eecs.umich.edu/~necmiye/pubs/HarirchiYJO_ifac17.pdf#page=4) seek an input sequence that distinguishes the models despite uncertainty. [Ni and colleagues, §III, Problem 2 (2026 preprint)](https://arxiv.org/pdf/2606.19590#page=3) let the input depend on measurements and require constraints to hold throughout. In §4.3.1 take that question back to the choice the trial serves. Identical readings can still allow a guarantee. Look for one rule the performer can apply in time that assigns each possible reply an action that works in every case still open on that reply. [MMP.16 §4.5](https://fpf.tools/MMP.16:4.5) derives settings from the records that could coincide. [PHY.9 §4.3](https://fpf.tools/PHY.9:4.3) constructs comparisons that cancel an unwanted influence. Use [C.39 §4.3.4.2](https://fpf.tools/C.39:4.3.4.2) to select among observations already available.

**What a signal establishes.** [Prometheus on offline processing and batch jobs](https://prometheus.io/docs/practices/instrumentation/) recommends tracing a test item to check progress through a process and tracking the last success of a periodic job. Choose the observation for that question. For a particular obligation, try losing just that delivery while both observations stay favourable (§§4.3, 5). From [Healthchecks.io](https://healthchecks.io/docs/) take the idea of acting when an expected signal is late. Its optional [automatic registration](https://healthchecks.io/docs/autoprovisioning/) suits a job that can announce itself. To catch a missing first run, establish the expectation independently. Include the grace period and the time for the alert to reach someone who can act. Reconsider the arrangement when either delay changes or another job could supply the signal. The application to teams is our design proposal.

**What counts as improvement?** A [2026 meta-analysis of 83 studies](https://doi.org/10.1016/j.tsc.2026.102374) found a gain in rated quality from seeing examples. The authors found no clear average gain in novelty, fluency or flexibility. Compare workable results on similar work at comparable effort, including failures and assistance. If the aim is a new principle, ask what would make the result come about differently. If the aim is to keep options open, compare what can still be attempted. A familiar solution can win the first comparison. A promising new lead can win the last and still fail in use.

