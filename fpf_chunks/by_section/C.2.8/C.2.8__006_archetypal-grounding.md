---
chunk_kind: "child"
pattern_id: "C.2.8"
pattern_title: "ExtractableStructuralInformation — Structure This Reader Can Recover"
section_id: "C.2.8:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.2.8/C.2.8__006_archetypal-grounding.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.2.8 — ExtractableStructuralInformation — Structure This Reader Can Recover"
  - "C.2.8:5 — Archetypal Grounding"
line_start: 62400
line_end: 62480
dependencies:
  - "A.17"
  - "A.18"
  - "A.2.2"
  - "A.6.3.NAR"
  - "C.16"
  - "C.2.1"
  - "C.2.4"
  - "C.29"
  - "C.33"
  - "E.17.EFP"
  - "E.23.CDI"
keywords:
  - "bounded observer"
  - "description comparison"
  - "epiplexity"
  - "extractable structure"
  - "reader preparation"
  - "reading budget"
  - "structural information"
---

### C.2.8:5 - Archetypal Grounding

#### C.2.8:5.1 - Architecture account in prose and a diagram

For a service engineer tracing dependencies, does adding a diagram make the same four architecture claims easier to recover? Compare the expressions against what the engineer must recover. The prose states:

> The API returns “stored” only after the Store confirms a durable write. Reports read a Replica updated from Store and may lag by five minutes. A synchronous report query to Store was rejected because report bursts must not delay request writes. If required report freshness becomes one second, reconsider the replica update design.

A second expression adds this diagram while retaining those four sentences:

```text
API returns "stored" <--only after-- Store confirms durable write
Store --source of updates to--> Replica --read by--> Reports
```

The reader is an engineer familiar with durable writes and replicas. Select these four relations:

- the acknowledgment dependency;
- the report-source/lag relation;
- the rejected alternative with its reason;
- the reconsideration condition.

Both expressions expose the same claims; the described architecture is unchanged. Compare recovery with the same three-minute budget and source access. The diagram's presence alone establishes no advantage. To locate the dependency, try returning “stored” before confirmation. What assurance would be lost? A short prediction could read, “Both expressions state why the reporting replica was chosen. For engineers familiar with replication, with the same access and three minutes to read, I expect the diagram to make the source of report updates easier to trace.”

“Reports read the Replica” locates the source. Someone following the diagram alone could say this without knowing why the designers rejected queries to the Store. To test discovery, leave the choice of what to investigate open. To test the reason directly, ask what failure the design was intended to prevent. Look for the link between report bursts and delayed writes.

Suppose readers demonstrate three relations with prose and four with the combined expression. Name the additional relation. Did readers see a source paragraph only before the second reading? Did the same reader see both versions? Assistance or prior reading could explain the difference. If the diagram aligns the parts to compare, use a fresh dependency problem without that alignment to see whether a reader now chooses the comparison. Evidence about who first thought to make it on this job must come from this job (§§4.3, 4.5).

**Can they use the relations together?** Tighten freshness to one second while bursts can still delay writes. Can the reader reopen the update design without assuming direct queries are safe? Changing only a decorative arrow colour should leave the decision intact. A reader might recover the trigger and the reason separately but drop the reason on reopening. The count of four would miss that loss.

The account gives a reason to reconsider and leaves the replacement architecture open. C.33 can record the recovered structure and where to return for that next question. Adding a prerequisite explanation for readers unfamiliar with replication changes the account if it supplies new claims.

#### C.2.8:5.2 - A technical pattern's explicit plan

In C.2.4 §13.2 a planner can recover who isolates Pump P-17, replaces the seal and restores service only after LT-9 passes (AE4 for the planning use). Can a dispatcher recover permission to restore service **as soon as** it passes? The plan leaves that open. A reader who keeps the prerequisite and reports this gap has read the dependency correctly.

To perform LT-9 a maintainer also needs the procedure. Compare which required test relations that reader can recover with the available access. Check actual performance separately.

#### C.2.8:5.3 - An observer with a two-statement budget

Account E gives four edges. Form F lists each directed edge once, one per line, in any order. Order belongs to the expression. Observer O reads the first lines up to a fixed budget, then returns every two-edge path supported by those edges. Start with a budget of two lines.

| Expression | Statement order | Paths recovered out of A→B→C and A→D→C |
| --- | --- | --- |
| X1 | A→B, B→C, A→D, D→C | A→B→C (1 of 2) |
| X2 | A→B, A→D, B→C, D→C | None (0 of 2) |

Changing the order can also give O just the other path. Which one will a successor need? If the writer knows and can choose the order, two lines suffice. If either path may be requested after reading stops and access ends, **even raising the budget to three lines cannot suffice**. Each path needs both its lines and they share none. With four lines, both expressions work.

Apply §4.4. The two paths require four distinct statements. If the observer can infer missing facts, try two admissible accounts that agree on what the observer saw but differ on the required answer (C.2.7 §4.1). For fixed binary positions with a known number active and a family of count thresholds see C.2.7 §4.1.2.

Now change the task and the list of edges (§4.4). Can the observer establish reachability from A to each of three destinations, one request at a time? It can follow any complete path in the lines read. The graph has nine distinct vertices. Each destination has a two-edge path from A through its own intermediate vertex. Two further vertices B and D give another route to each destination via A→B→D. From D one edge leads to each destination. There are no other edges.

The three short paths together take six lines. The longer ones take just five. Could four suffice? Any selection needs an incoming edge for each destination. If it uses a path through D, it also needs A→B and B→D. Otherwise it needs all six edges of the short paths. Put the five edges of the shared routes first. If the writer knows the request before choosing the order, two lines suffice for that destination.

These results follow from the reading algorithm. Human comprehension and a Finzi estimate need their own evidence.

#### C.2.8:5.4 - A whole-framework architectural rationale

A framework maintainer has several individual pattern-quality results and needs to decide what they establish about the framework as a whole. E.4.FPF:3–4 explains the different questions: E.21 evaluates a pattern; E.2.DA evaluates whole-FPF Pillar adequacy. The selected structure is this relation between the two scopes and the corresponding return.

For a reader who can already use those evaluation questions, the existing rationale and direct links may be sufficient. A less prepared reader may need the questions explained before the links are useful. An ESI comparison checks recovery of that scope distinction and next return under stated preparation and access. Counting the account's headings would not answer it.

#### C.2.8:5.5 - Who chose the cases and who supplied the criteria?

A teacher and a learner arrange a lesson. Take them as two distinct participants. Either can make either contribution, with just one participant making each contribution. Record who chose the cases (A) and who supplied the criteria (B). For each lesson we can also ask whether the same participant did both (S). For an actual lesson, look for who proposed the cases, who could replace them and whose choice settled which ones to use. For B identify who supplied the criteria for this lesson. Check separately who devised them and who chose which ones to use if those questions matter. Match both contributions by lesson. If they chose the cases or supplied the criteria jointly, revise the assumption of a single contributor for each. A record of who taught the lesson alone would leave all four assignments open under these rules (§4.3).

**What if I can inspect two fields?** Any two of A, B and S determine the third. Compare A and B to obtain S. Given A and S, keep the participant in A if S says “same”, otherwise take the other participant. Given B and S, apply the same rule starting from B to recover A. With more participants, “different” may leave several candidates. If the third question concerned an independent choice with two possible answers, all eight lists could occur. Two bits together would then fail even though the possible answers to each pair of questions look exactly as before (§4.6).

**What if I can read just one bit for the question asked?** I need three fields for guaranteed answers to all three questions. Suppose I have room for two. Each assignment is equally likely and the request is independent of the assignment. Reading A or B alone leaves the chances of “same” and “different” equal. Storing A and S instead of A and B saves `Pr(S asked) − Pr(B asked)` bits per question on average under §4.6. I would keep B in preference to S if asked about B more often.

For the question about S alone, **adding** S to A and B lowers the best one-read loss by one bit. Allow the reader to compare A and B and that gain falls to zero. Neither reading tells us whether the learner could have chosen the criteria without help.

#### C.2.8:5.6 - Did the legend tell the editor which paper to open?

An editor has to check a citation. A diagram from a citation index is at hand. Which paper does the index say made the citation? The diagram shows A → B. In one index the arrow starts at the paper that cites the other. In another it ends there. Establish the convention independently, for instance by checking how the index was built. In the first index the arrow records a citation by A. In the second it records one by B. An editor who knows one index can get the right answer there without reading its legend.

Use two legends. “The paper at the tail cites the paper at the tip” and “The paper at the tip cites the paper at the tail” use exactly the same words. For each convention, try a paraphrase too. The first can read “An arrow points from a paper to one of its sources.” The second can read “An arrow points from a source to a paper citing it.” With the corresponding legend, both wordings pick out the same citing paper. Without the convention or another clue, either direction fits the diagram. Choosing a paper to inspect first can be sensible under either convention. For a remaining question about actual use, compare first readings by similarly prepared editors. Show each editor the diagram with just one of the four instructions or with none. Compare which paper, if any, they identify as the citing paper and why. Allow an editor to report uncertainty. If editors identify A as the citing paper whichever legend they read, they may be using a familiar convention. Following both conventions on separate occasions would show an ability to apply supplied rules. Allow for the effect of the first reading on the second.

Can the papers settle the convention? Follow an arrow and check which paper names the other in its reference list. A mutual citation fits both rules. One reliable entry for a citation in just one direction settles the choice if the index uses one of the two rules throughout. To support a claim about the papers themselves, check the citation in the paper. To learn whether editors actually find the convention, use evidence of their work with the index and papers before either rule was supplied. If a further observation matters, give that access without the legend. To see whether they notice the need to investigate, give them the citation check itself without suggesting that search.

