---
chunk_kind: "child"
pattern_id: "C.32.CONWAY"
pattern_title: "Architecture-Influence and Transformed-Architecture Correspondence"
section_id: "C.32.CONWAY:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/C.32.CONWAY/C.32.CONWAY__012_sota-echoing.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.32.CONWAY — Architecture-Influence and Transformed-Architecture Correspondence"
  - "C.32.CONWAY:11 — SoTA-Echoing"
line_start: 91635
line_end: 91654
dependencies:
  - "A.10"
  - "A.12"
  - "A.13"
  - "A.15.1"
  - "A.19.CPM"
  - "A.2.1"
  - "A.22"
  - "A.3.4"
  - "A.3.4.P"
  - "A.6.P.WMR"
  - "A.6.RCD"
  - "A.6.REL"
  - "B.3"
  - "C.11"
  - "C.25"
  - "C.29"
  - "C.30"
  - "C.30.TFS-REL"
  - "C.32"
  - "C.32.ACS"
  - "C.32.FAIL"
  - "C.32.MLAO"
  - "C.32.MWA.PP"
  - "C.32.PAD"
  - "E.18"
  - "E.18.NET"
  - "F.6"
  - "G.5"
  - "U.Structure"
keywords:
  - "Conway’s law"
  - "architecture influence"
  - "correspondence"
  - "design organization"
  - "mirroring"
  - "qualified pair"
---

### C.32.CONWAY:11 - SoTA-Echoing

**How should we organize design work to make a desired architecture possible?** A direct assignment of each module to its own team can give clear responsibility at low cost when stable agreements settle all dependencies between modules. A chart of assignments alone misses both an interface nobody can revise and a dependency that only the designers’ exchanges reveal. In [§4.1.1](https://fpf.tools/C.32.CONWAY:4.1.1) we therefore compare the decisions that have to agree with the ways designers can actually reach agreement. Start with a consequential design choice. Where existing agreements settle it and no relevant alternative is in doubt, the cost of mapping every exchange may be unwarranted.

Conway already asks which alternatives the organization can pursue. Find the decision the designers would need to reopen. Trace who could question it and identify where, if anywhere, they lose that opportunity. To isolate what a change in communication could achieve, try keeping the groups and module assignments fixed. Compare ways to restore it, including their costs and what production or acceptance would still require. In [§5.1](https://fpf.tools/C.32.CONWAY:5.1) the same two groups and the same division of modules allow different designs once the groups can reconsider the interface. Revisit the arrangement when a proposed change crosses a boundary the groups cannot question, an agreement ceases to suffice or recurrent coordination undermines the autonomy sought. The wider comparison in [§5.3](https://fpf.tools/C.32.CONWAY:5.3) tests production constraints on their own grounds.

| Source | What it contributes to the choice | What to use in §4.1.1 | Limit |
|---|---|---|---|
| Melvin E. Conway, [How Do Committees Invent?](https://melconway.com/research/committees.html), 1968 | Delegation narrows the alternatives designers can pursue. Conway maps subsystems to their designers and discusses how to organize for changing communication needs. | **Adapt** the correspondence argument. Trace interface decisions and ask which alternatives the organization could develop. | The mapping can merge subsystems. Its direction differs from the direction of the proposed influence. |
| James D. Herbsleb and Rebecca E. Grinter, [Splitting the Organization and Integrating the Code](https://faculty.cc.gatech.edu/~beki/c10.pdf), 1999 | In §4.2.4 some developers report limiting their edits because a failure would be hard to repair across sites. Distribution can also reduce informal contact. | **Adopt** the inquiry into how designers notice and resolve unplanned dependencies. Find out which changes they avoid attempting and why. | A declared channel alone does not demonstrate use. |
| Manuel E. Sosa, Steven D. Eppinger and Craig M. Rowles, [The Misalignment of Product Architecture and Organizational Structure in Complex Product Development](https://stuff.mit.edu/people/eppinger/pdf/Sosa_MS2004.pdf), 2004 | Known interfaces and observed interactions can differ in either direction. In the engine study, teams investigated loads transmitted through other parts (pp. 1686–1687). | **Adopt** the two directions of comparison. Investigate missing and unexpected exchanges, including indirect ties. | Neither discrepancy by itself establishes a design error. |
| Thoughtworks, [Inverse Conway Maneuver](https://www.thoughtworks.com/en-us/radar/techniques/inverse-conway-maneuver) | Organizing teams to favour a desired architecture. | **Adapt** the maneuver. Work from the intended design to the decisions the designers have to make together. Trace who can question an interface and who can approve a revision. | The intervention gives the designers an opportunity. The resulting architecture still needs to be established. |
| Anatoly Levenchuk, *Systems Management* (R10), ch. 7, “The work of organization designers” and the exercise that follows | Work from each module to the group doing most of its design, then look for parts it leaves to others and work it does on other modules. | **Adopt** the comparison in both directions. Distinguish who sets and explains the interfaces, who designs the organization and who checks for work that bypasses those interfaces. | Assignments tell us where to look for design work. Actual contacts and the resulting choices need investigation. |
| [MacCormack, Baldwin and Rusnak, 2012](https://doi.org/10.1016/j.respol.2012.04.011) and [Colfer and Baldwin, 2016](https://www.hbs.edu/ris/Publication%20Files/16-124_7ae90679-0ce6-4d72-9e9d-828872c7af49.pdf) | The first study compares the propagation of dependencies in five matched pairs of software products. The review finds substantial support for mirroring in firms and industries, much less in open collaborative projects. | **Reject** automatic one-to-one matching. **Adopt** a conditional comparison. Test the correspondence at a stated scale and time. Consider who needs knowledge beyond their assigned work to explore a different architecture. | Neither comparison settles why one project took its present form. |
| DORA, [Loosely coupled teams](https://dora.dev/capabilities/loosely-coupled-teams/) | Software teams may depend on other teams for testing, deployment or approval even where the services look separate. | **Adapt** the test of independence. Identify the step where another group must intervene. Compare alternative interfaces, access and verification arrangements. | Testability and deployment can change without a change in who designs the system. Establish the required checks in the field of use. |
| [Team Topologies, Key concepts](https://teamtopologies.com/key-concepts) | Joint exploration, service provision and temporary help with learning address different dependencies and impose different burdens. | **Adapt** the choice of interaction to the open decision, the work and the knowledge each team can maintain. Revisit it when the interface settles or must change. | The names of the teams cannot establish which agreement they reached, what work they performed or who had authority. |
| C.30, A.3.4, A.13 and A.15.1 | An architecture claim, a change, a performer and the work performed have different grounds. | **Adopt** these distinctions in §§4.1–4.3 when explaining what happened. | The identification of actual participants alone cannot establish why an alternative remained unexplored. |

**Source-currentness boundary.** When the referent, performer basis, influence relation, architecture pair, selected structure, window or source premise changes, reconsider the row uses that depend on it. If the source no longer supports the selected local pressure, lower it to background lineage; do not preserve a technical claim by name alone.

