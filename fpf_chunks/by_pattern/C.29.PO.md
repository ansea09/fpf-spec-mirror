---
chunk_kind: "parent"
pattern_id: "C.29.PO"
pattern_title: "Establish What an Order Allows You to Conclude"
section_id: null
section_title: null
source_path: "FPF-Spec.md"
output_path: "by_pattern/C.29.PO.md"
commit_sha: "43af99a0ccde13445dbaebd28e3fc5cccd39da92"
heading_path:
  - "C.29.PO — Establish What an Order Allows You to Conclude"
line_start: 74889
line_end: 74990
dependencies:
  - "A.18"
  - "A.19"
  - "B.5.MR"
  - "C.18.1"
  - "C.28"
  - "C.29"
  - "C.30.STRAT"
  - "E.10"
keywords:
  - "composition scale"
  - "grade"
  - "ladder"
  - "level"
  - "partial order"
  - "rank"
  - "rung"
  - "scale invariance"
  - "scale-free"
  - "scaleless"
---

## C.29.PO - Establish What an Order Allows You to Conclude

> **Type:** Method pattern
> **Status:** Stable

**Use this when** you must decide what follows from “higher”, “at least”, “more concrete”, “the next level” or “at every scale”. If the claim compares positions, choose two things whose comparison matters to the decision. Say what it would mean for the first to be above the second, then test the comparison in both directions (§4.1). If the question is how a change at one scale affects another, trace that connection (C.39.SA:4.1). For a method applied at different sizes or a physical law under rescaling, see §4.4. A known rule may already settle the question.

### C.29.PO:1 - Problem frame

A buyer asks whether one qualification covers another. An engineer asks whether one design description settles more than another. Both can point to entries called “level 3”. Before either can answer, the buyer needs to know which work the qualification covers, and the engineer which designs the description permits. A position in a table supplies neither fact.

### C.29.PO:2 - Problem

What exactly does the comparison establish, and what should we call it? A buyer may need to know only whether a qualification meets a threshold. A designer may need to keep several alternatives open. Construct as much of the order as that question requires, and identify any missing fact that could change the answer.

### C.29.PO:3 - Forces

A common label can make a useful distinction easy to recall. A number can also make two profiles look comparable when each preserves something the other lacks. Building an entire hierarchy costs work when one inclusion already settles the decision.

### C.29.PO:4 - Solution

#### C.29.PO:4.1 - State and test the relation

Name the domain, what counts as the same element, the conditions of comparison and one consequence of the direction you propose. Read **x ⪯ y** as a complete sentence. In a qualification scheme it might mean “every task authorized by x is also authorized by y”. Among models with at least one admissible completion under a common interpretation, B.5.MR reads “every completion of x satisfies y”. More authorizations point up in the first order and fewer restrictions point up in the second. State an orientation once and keep it when comparing a pair.

For a non-strict partial order justify three properties on this domain. Each element relates to itself. Whenever x ⪯ y and y ⪯ z, the same meaning carries from x to z. If x ⪯ y and y ⪯ x, they are the same **element of this order**. A strict order instead uses an irreflexive, transitive relation. Distinct records can cover exactly the same tasks. On the records, mutual coverage gives a preorder. If coverage is all that matters here, compare the classes of records with equal coverage. Keep their separate identities whenever issuer, date or other conditions affect the receiving decision. A direct-part or immediate-predecessor relation may require a justified transitive closure before it serves as a strict order. Combining edges for parthood, authority and time does not supply that justification.

For the non-strict relation just defined, test the two directions from their conditions. Both true gives equivalence for a preorder, or equality for a partial order. Exactly one true gives a strict comparison. Both false gives **incomparability**. If a direction still lacks evidence, report what is known and what the unresolved direction could change. For a strict relation first check identity. On distinct elements, two established negative answers give incomparability. One established non-strict direction can already settle “at least this much”. A factual negative in the required direction can settle refusal without determining the reverse.

#### C.29.PO:4.2 - Use branches, thresholds and ranges

Under set inclusion, proving “at least R” requires that every required member of R belongs to the proposed set. For a product order, check each required coordinate under its own comparison rule. Establish an observation, a proof or an applicable acceptance result wherever it can change the conclusion. A lookup suffices when it already supplies those grounds. An order on authority, descriptions or evidence does not by itself say which alternative to prefer.

A **chain** has comparable pairs throughout. An **antichain** has pairwise incomparable distinct elements. An alternative is **maximal** if none in the set is strictly greater. Several can be maximal. A **greatest** alternative must be at least as great as every other one. Branches may never meet, or may have no unique lowest point above both. To count adjacent steps on a path, check that each link is a cover, meaning that no element of the order lies strictly between its ends. If paths have different lengths, specify which path you counted. Differences and ratios require a measurement scale that permits them. Sorting a branching order into a list can give a useful schedule while putting previously incomparable entries in sequence.

For “every level from a to b”, ask what the claim is about. The order as a whole may branch. A particular node may have several parents. A claim about every node needs grounds for the whole domain. The domain may be one chain, the entire interval a ⪯ x ⪯ b, or the branches named in the question. A bound can settle a claim for every member without anyone visiting them individually. To report work done at each member, establish which members were actually reached. A recursive instruction must say where to start, which related cases call for another application and where to stop.

#### C.29.PO:4.3 - Name the comparison in the reader’s language

| What the reader can establish | Names in technical and ordinary use | What else a stronger claim needs |
| --- | --- | --- |
| Two models answer the same question under the same interpretation. | Ask about *the model’s level of abstraction*. The technical name is *level of model abstraction*. Use *level of model refinement* when reading the same order towards more concrete models. | Check that the proposed refinement permits at least one case and that every case it permits satisfies the other model’s assertions (B.5.MR). To call it *strictly more concrete for this question*, show an answer it rules out. Several such steps may fall within one of the L0–L4 levels. |
| A question concerns a part or the whole it belongs to. | With readers who use *holon*, call the position under the stated part–whole relation the *holon scale*. In ordinary use, say “for the pump” or “for the station as a whole”. For a method, name the whole procedure or the sampling step it calls for. For a job, name the repair or the test the crew actually carried out. | A traditional *system level* is intelligible within an identified system breakdown. With both the pump and its model under discussion, “one level up” could change the subject or change what the model leaves open. Ask which. Size and the amount of work have their own measures. |
| A bearer is assigned a value or a class by a criterion. | *Degree* can ask “to what extent?”. The degree of a node in a simple undirected graph counts its incident edges. A *grade*, *tier* or *band* can designate a value or class under a named rule. A *threshold* states which condition must be met. | Give the assignment rule and permissible comparisons. A service tier may bundle different entitlements. A numerical code for a category supplies no arithmetic. |
| The question concerns a position in an order. | *Partial order*, *chain*, *branch*, *rank*, *depth* and *precedence* describe different features. For a *hierarchy*, say how its members are ordered. | In a graded partial order, rank increases by one across each cover (§4.2). Different elements of equal rank may be incomparable. For depth, specify the starting points and the rule for path length, including whether the shortest or longest qualifying path counts if lengths differ. |
| A discipline has an established ordered scheme. | A *ladder* names the arrangement and a *rung* a position. Pearl’s *ladder of causation* distinguishes observational, interventional and counterfactual questions. | Each higher rung can express the questions of the rung below it. An observational question is the case where nothing is set by intervention. Separate outcome distributions under treatment and no treatment suffice to calculate an average treatment effect (rung 2). The fraction of people who would fare better with treatment depends on how the two possible outcomes go together for the same individual (rung 3). C.28 tests which evidence and assumptions can answer the particular question. |
| Functions or units are grouped. | *Layer*, *stratum*, *stack* or *tier* can preserve a conventional architectural name. *Stage* can mean a phase of work. | Identify an interface, dependency, precedence or control relation when the claim needs one. An image with rows also admits groupings with no order. C.30.STRAT recovers those other senses. |

Suppose a Silver service plan includes collection and a Gold plan includes delivery. The names alone say nothing about substitution. If Gold excludes collection, Gold cannot replace Silver for a customer who needs it. To call the plans incomparable under inclusion of services, establish the reverse too. If Silver excludes delivery, each plan includes something the other lacks. Either could still satisfy a different request for a service they both include.

Keep an established name when its meaning is clear in the discipline. The examples above help interpret words in a source. Use F.18 when a name needs a stable definition for reuse. Library.Reference:6.2.2 lists selected designations and gives a citation for each defined meaning. Everyday phrases can be used directly.

#### C.29.PO:4.4 - Decide what “scaleless” means here

**Reasoning across scales.** A limit on total power can rule out an otherwise suitable component. Conversely, the load drawn by the components when they run together can rule out a power supply for the assembly. Which interaction or constraint lets you draw the conclusion you need? In systems thinking, *scaleless reasoning* can mean following such connections as far as the question requires. The question may specify two scales in advance. If they settle it, stop there. If the answer also depends on an overlooked scale, include it. Both are examples of multiscale reasoning (C.39.SA:4.1).

**Applicability across sizes or durations.** A method of inquiry may apply to different-sized systems and events of different durations, including unrelated ones. Name the question and the conditions that carry over. For a desk instrument and an observatory, ask who needs the measurement and what uncertainty would suffice for that use. Each still needs its own calibration. If the larger instrument needs synchronization that the smaller one could ignore, carry over the question and revise the measurement arrangement. The two systems need no common enclosing assembly or common physical scaling law.

**No privileged composition scale.** A rule can apply to a part, its enclosing whole and a larger whole wherever its premises hold. Applying the same method independently to two assemblies can establish its usefulness in each. The application is *recursive* when solving the present question calls for the method again on a constituent or an enclosing whole. Say which relation leads to the next application and when to stop. The system doing the work and the system it changes can vary independently. A technician and a team can each reason about the same drive, and one technician can reason about either a seal or the drive. Check what each performer can do and what is true of each system. At a new boundary, check that the same rule still applies. Stop when another distinction cannot change the answer or when the premises for another application cease to hold. The inquiry needs no claim that physical parts continue indefinitely and no fixed list of assembly levels.

**No characteristic scale in a regime.** Name the variable, observable and range for which no particular length, time or other scale is picked out by the claimed law. For *scale invariance*, say how coordinates and observables transform and what form is preserved. For example, a proposed scaling law F(bx) = b^α F(x) predicts a definite relation between two readings when x and bx lie in its regime. The readings themselves may differ. Compare the prediction with a derivation or observations of sufficient accuracy, and state a cutoff or a crossover if it limits the result. A finite correlation length can separate different regimes. A change of units simply redescribes the same observation, and a dimensionless ratio can still vary with size.

**Change of effective description.** In a real-space renormalization-group calculation, group microscopic degrees of freedom into blocks, sum over the eliminated degrees of freedom and express the effective model at the new resolution. Successive transformations describe a flow of effective couplings. A parameter can grow, shrink or remain fixed. For instance, the block-spin model can acquire interactions absent from the assumed short list. Check which long-distance observable or prediction the effective model reproduces and to what accuracy any truncation is justified. The flow also describes departures from criticality and crossovers. A claim of scale invariance at a fixed point requires the transformation law for the observables of interest and its regime. At a fixed point, an observable with nonzero scaling dimension can change its numerical value under rescaling.

If a source calls a network *scale-free*, recover the particular distribution and tested range. Evidence for a power-law tail bears on that distribution. C.29 connects the mathematical claim to the subject. In physics, PHY.1 selects the regime and PHY.5 examines a change of regime. In its empirical generator or selector use, C.18.1 supplies the scale window and conditions of comparison.

### C.29.PO:5 - Archetypal grounding

A maintenance lead needs a crew authorized for both isolation and pressure testing. Under the same jurisdiction and conditions, the blue crew is authorized for isolation and flushing, and the green crew for isolation and pressure testing. These are the complete lists. Read x ⪯ y as “y is authorized for every operation x is authorized for”. Blue can flush and green cannot. Green can pressure-test and blue cannot. Neither authorization covers the other, although both list two operations. The green crew is authorized for both tasks in this job. A third certificate mentions isolation. Until the lead knows whether it covers pressure testing, it settles only the isolation question. If the contract also specifies the issuer, check who issued the certificate.

Now compare two models of the same valve. The common model permits either seal material and either opening speed. One revision fixes the material and the other fixes the speed. For the permissible material/speed combinations the common model is an abstraction of both. Each revision admits a completion the other excludes. A fully specified permissible combination can refine both revisions, so one model can have several incomparable abstractions. Counting how many items the drawings show cannot recover either comparison.

### C.29.PO:6 - Bias-Annotation

Lists and diagrams tend to suggest a vertical ranking. A declared preference for one option, an ordering used for display and an order derived from the subject can all lead to different choices. Give the reader the one the work relies on.

### C.29.PO:7 - Conformance Checklist

Can the reader say what x ⪯ y means for the two things in question and check that this relation has the claimed order properties? Can they distinguish a pair known to be incomparable from a comparison still open? If the conclusion is used at another scale or for another decision, what makes it hold there?

### C.29.PO:8 - Common Anti-Patterns and How to Avoid Them

Two certificates called “advanced” can cover different tasks. Compare their authorizations. A team can attain the highest appraisal class while an important delivery problem remains. Inspect the work whose result needs to improve and determine whether the change helped there. When an external appraisal is an explicit contract condition, check it on its own terms. Previous grades, high ranks and further opportunities answer different questions.

### C.29.PO:9 - Consequences

An engineer can justify a sufficient threshold, keep two incomparable candidates available or identify the one unknown fact worth finding. If a stakeholder requires a single choice among maximal alternatives, obtain the additional preference, authority or constraint on which that choice depends.

### C.29.PO:10 - Rationale

An ordering relation tells you what carries over. If every operation allowed to one crew is allowed to another, permission for a particular operation carries in that direction. Whether a different certificate, operating condition or scale preserves the conclusion depends on the criterion used for that comparison.

### C.29.PO:11 - SoTA-Echoing

Order theory supplies the pairwise laws and the distinction between maximal and greatest elements. Pearl’s causal hierarchy orders the information expressed by different classes of queries. Renormalization relates descriptions under a specified change of scale. For empirical scaling, determining the supported range and competing explanations matters to the conclusion. [Ordering relations](https://cs225.uni-book.ac.nz/relations-and-functions/) · [Bareinboim et al.](https://causalai.net/r60.pdf) · [Wilson on transformations and fixed points](https://doi.org/10.1103/PhysRevB.4.3174) · [E, Engquist and Huang on coupling models](https://doi.org/10.1103/PhysRevB.67.092101) · [Clauset, Shalizi and Newman](https://doi.org/10.1137/070710111)

### C.29.PO:12 - Relations

A.18 and A.19 govern scale values and an order over a characteristic space. B.5.MR establishes model refinement. C.30.STRAT recovers the object behind an architectural label. C.28 handles a causal query. C.18.1 covers empirical scaling in its generator, selection and comparison uses. In the Mathematical Practice DPF, MATH.22 tests the additional order properties needed by a calculation and MATH.18 can recover an order from its defining operation.

### C.29.PO:End

