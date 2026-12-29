---
chunk_kind: "child"
pattern_id: "C.32.LCA"
pattern_title: "Construct and Compare a Control Architecture"
section_id: "C.32.LCA:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/C.32.LCA/C.32.LCA__012_sota-echoing.md"
commit_sha: "471664ac441f48c38a36064dddaed493e9ed5740"
heading_path:
  - "C.32.LCA — Construct and Compare a Control Architecture"
  - "C.32.LCA:11 — SoTA-Echoing"
line_start: 88323
line_end: 88354
dependencies:
  - "A.3.3.PI"
  - "B.2.5"
  - "C.30.LCA"
  - "C.32"
  - "C.32.MWA.PP"
keywords:
---

### C.32.LCA:11 - SoTA-Echoing

**Which line answers the working question?** For constructing joint control under different information, timing and authority, this pattern selects a synthesis of whole-arrangement comparison, explicit dynamic and temporal connections, and domain-specific qualification. A fixed three-layer template is cheaper to draw but leaves those connections to the reader.

The additional work here is justified when a consequential dependency remains unresolved; :5 shows a changed command interface and an authority-dependent deadline. These are conditional constructions, not measured enterprise benefits. Retain a sufficient incumbent and reopen this choice if its extra analysis cannot change the receiving decision.

**Adopt joint design rather than independent layer tuning.** Matni, Ames and Doyle's [2024 treatment, §§2–3 and 4.5](https://arxiv.org/html/2401.15185) supports reasoning from a whole control problem to interacting layers. This changes :4.4 and :4.8: a removed consistency condition becomes an obligation to construct the connection. The source develops a research programme, not a universal optimal layer count. The common method adapts that question beyond its technical constructions; a claimed transfer still needs the receiving dynamics, conditions and evidence. Reopen when the proposed separation has no supported interface or a simpler controller answers the same demand.

**Check what each participant can know when choosing.** [Dave, Venkatesh and Malikopoulos, *On Decentralized Minimax Control with Nested Subsystems*, §II, equations (2)–(3)](https://arxiv.org/pdf/2109.06328) construct each agent’s action from its observations and memory and assess the resulting strategy by a shared worst-case cost. Section 4.4 uses the information restriction to test a proposed division of decisions. The finite test in §4.4 derives from the local choices in MMP.8:4.4 and allows other arrangements for communication. For a comparison by expected loss, [Moeller and Krishnamachari, *Too Late to Coordinate*, §II and Table I](https://anrgusc.github.io/TINA/lcss-letter/paper.pdf) distinguish fresh local measurements, delayed shared information and their combination. Use those alternatives when the cost of waiting matters. Their Gaussian tracking model leaves future observations unaffected by actions. Recompute what the participants will learn when an intervention changes that process (C.43:4.3).

**When must two messages differ?** [Dürr, Rapaport and Theyssier, *Cellular automata and communication complexity*, Fact 1, proof in the first direction of communication](https://theyssier.perso.math.cnrs.fr/data/tcs04.pdf#page=6) use identical rows to group inputs. In §4.4 the question for each possible response is whether it works. Distinguishing all answers recovers the entire list. Count distinguishable messages here. Their encoding, delay and reliability depend on the means of communication.

**A common signal for different decisions.** [Charpenay, Le Treust and Roumy, Definition 4](https://doi.org/10.3390/e26040338) relate a distinction at the sender to different required values with the same information at the receiver. [C.29.1 §4.4](https://fpf.tools/C.29.1:4.4) uses this for an exact answer. In §4.4 a team may accept either response. With two options, lack of a common one always has witnesses forcing opposite choices. Take the union of these conflicts when the sender has to apply one rule across teams. This settles feasibility under the stated assumptions, leaving cost and performance with unreliable delivery open.

**Compare what the team can guarantee.** [Lehrer, Rosenberg and Shmaya, *Signaling and mediation in games with common interests*, Theorem 3.5 and Example 3.6](https://www.math.tau.ac.il/~lehrer/Papers/signaling%20common.pdf#page=5) compare information structures across games by considering how participants could transform their signals. Their result concerns expected payoffs and coordinated randomization. Section 4.4.1 asks which joint actions can be guaranteed using local rules, given only which readings can occur together. The construction uses the constraint satisfaction formulation in [Krokhin and Opršal, *An Invitation to the Promise Constraint Satisfaction Problem*, §2.1](https://arxiv.org/pdf/2208.13538#page=4). Give readings their participant's identity and preserve one relation of possible combinations per situation. The map runs from new readings to old ones. The guarantees carry over from old to new. The example of two technicians uses the signal combinations in Lehrer and colleagues’ Example 3.6, grouping the four inputs by the agreement they call for. The response rule is the one in the classical version of the CHSH game as described by [Baruah, Teli and Kulkarni, *Nonlocal Teams and Information Structures*, §2.1](https://arxiv.org/pdf/2606.08645#page=3). Only the four possible pairs and the required agreement or disagreement enter the example.

**Locate changes that can be made together.** Gamba, Bogaerts and Guns, [*Efficiently Explaining CSPs with Unsatisfiable Subset Optimization*, Proposition 1](https://arxiv.org/pdf/2303.11712#page=5), relate minimal conflicts to minimal sets of constraints whose removal restores feasibility. In §4.4.3 the optional constraint for one receiver requires it to use every reading as received. It can take several such constraints together to block the conversion. The test with the old rules that report their inputs establishes when the conversion is necessary. Which installations may change and what an adapter can actually do are engineering premises.

**When choices bind later decisions.** [Whitmeyer and Williams, *Comparisons of Sequential Experiments for Additively Separable Problems*, pp. 1–2](https://arxiv.org/pdf/2405.13709#page=2) explain how restricting what matters across periods changes a comparison of information. Their period-by-period result concerns expected payoffs that add across periods. In §4.4.2 the first choice can determine what counts as success later. The construction there extends the preceding finite test by requiring agreement on each participant’s shared past. It compares guarantees over possible histories. A comparison of probabilities or expected returns needs a separate argument.

**What can the sender leave out?** [Charpenay, le Treust and Roumy, *Optimal Zero-Error Coding for Computing under Pairwise Shared Side Information*, Definition III.1](https://arxiv.org/pdf/2211.03649#page=2) connect two inputs when the same information at the receiver could require different outputs. Section 4.4.1 uses the single transmission case with no side information about the recipient at the sender. The conflict test applies once the output rule is fixed. Choosing among several acceptable outputs can change which inputs conflict. The comparison counts distinguishable messages, without a probability model.

**Adapt quantitative architectural co-design within its class.** [Verhoek et al., 2026, §§2, 5 and 7](https://arxiv.org/html/2610.20900v1) make model order, sampling ratio and controller parameters joint design variables for a two-layer LTI construction with compute constraints. Compared with fixed rate heuristics, this supports the whole comparison in :4.7–:4.10. The accepted cost is a demanding optimization and qualification problem. This is a bounded preprint result; general composition and several extensions remain open. Use a simpler qualified design when sufficient, and reopen on a changed plant, observation regime or implementation premise.

**Retain a governor as an alternative.** The [Garone, Di Cairano and Kolmanovsky survey, §§2 and 6](https://merl.com/publications/docs/TR2016-102.pdf) supplies the established alternative of managing commands over a pre-stabilized system. [Castroviejo-Fernandez and colleagues, 2024](https://arxiv.org/html/2401.02054v1), develop a disturbance-observer-based continuation. Their conditions motivate :4.5 and the observation change in :5.1. Adopt the architecture when its qualified loop and admissible-set construction answer the demand; reject treating it as automatic mission achievement. Its price is altered progress and model-dependent qualification. Reopen if those costs or assumptions defeat the receiving use.

**Adapt organizational design and commitment-based coordination.** [Joseph and Sengul's 2025 review](https://journals.sagepub.com/doi/10.1177/01492063241271242) compares organizational-design approaches rather than making decentralization a universal answer. [Guerreiro and Dietz, 2024](https://arxiv.org/pdf/2410.08215), preserve request, promise, declaration, acceptance and exceptional continuations in business-process descriptions. These lines change :4.2, :4.6 and :4.8: the organization must supply decision rights and workable commitments, not merely fast commands. Their use can add negotiation and coordination cost. Reopen when the decisive dependency is an unavailable capability, resource or conflicting interest rather than the proposed information or authority arrangement.

**Use safety analysis for its distinct result.** The [STPA Handbook, Chapters 2–3](https://psas.scripts.mit.edu/home/get_file.php?name=STPA_handbook.pdf), is an established approach to unsafe control actions and inadequate process models. Adapt its attention to timing, missing feedback and conflicting control in :4.3, :4.7 and :4.8. It is an alternative to checking only nominal performance when harmful loss is possible; it does not replace performance synthesis or prove absence of loss. Reopen the relevant safety analysis when a control action, model, responsibility or operating condition changes.

**Learned execution does not settle architecture qualification.** Figure's [Helix 02 description](https://www.figure.ai/news/helix-02) gives a comparator: semantic reasoning, 200 Hz joint targets and 1 kHz whole-body execution with a learned lower component. It supports considering different functional and timing demands, not the superiority of that allocation in every system. Use the distinction in :4.9. Keep a qualified programmed component in the comparison when available. Reopen on a changed policy, observation distribution, latency or relied-on constraint. The vendor demonstration supplies no general enterprise or closed-loop safety theorem.

