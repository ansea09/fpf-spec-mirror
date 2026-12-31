---
chunk_kind: "child"
pattern_id: "C.31"
pattern_title: "Modularity and Reusable Structure Characteristics"
section_id: "C.31:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.31/C.31__006_archetypal-grounding.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.31 — Modularity and Reusable Structure Characteristics"
  - "C.31:5 — Archetypal Grounding"
line_start: 86522
line_end: 86588
dependencies:
  - "A.10"
  - "A.17"
  - "A.18"
  - "A.19"
  - "A.6.M"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.25"
  - "C.29"
  - "C.30"
  - "C.30.ASV"
  - "C.31"
  - "C.31.ASAP"
  - "C.31.IA"
  - "C.31.RSA"
  - "C.32"
  - "C.32.P2S"
  - "G.5"
keywords:
  - "ModularityVectorLite"
  - "bespoke residue"
  - "cohesion"
  - "coupling"
  - "evidence reuse"
  - "interface variation"
  - "modularity characteristics"
  - "reusable-structure characteristics"
  - "substitutability"
---

### C.31:5 - Archetypal Grounding

Modularity has distinct action-guiding characteristics. Use them to identify the next repair.

A product architecture can have high interface standardization and still poor substitutability. A software-system architecture can reduce external coupling while increasing hidden data custody. A safety-case architecture can reuse evidence while increasing regulatory bespoke residue. Each case needs a different characteristic and a different repair.

Suppose the second field replacement took half as long. That can settle a question about the two recorded durations. The second crew may have found the correct wiring adapter in a prepared kit. For a claim that a technician has learned to select an adapter, establish what they could do previously and how they selected a suitable adapter on a different qualifying job with the help allowed there. A tool can display the candidates while leaving the consequential choice to the technician. A service that can depend on prepared kits may itself have gained a repeatable way to complete replacements even while the technician’s independent selection remains unestablished.

A DSM or dependency graph can substantiate a modularity interpretation, but the graph does not by itself say which dependency kind matters, what scale applies, whether the interpretation is comparable, or what action follows.

For the architecture question at hand, identify the module interfaces or other structures of the holon to be characterised. The holon may be a system (including an organisation), an episteme, a work occurrence, a discipline or another admitted kind. Try the test for a hidden decision (§4.1.1) on a safety argument. Vary the justification for a claim while preserving its stated conclusion. Does a later inference rely on an assumption about independence buried in the old justification? If so, expose that assumption or revisit the inference.

Publication-family material uses the episteme and publication patterns. A MethodDescription is an episteme; a Method uses A.3.1, and any relation asserted for it uses the pattern that defines that relation.

C.31 heads, cards, vectors, and report-only proxies are characteristic records, declared-measurement-basis records, comparability-basis records, or report-only records about those structures.

#### C.31:5.1 - Is the alternative qualified for field service?

A pump maker is considering an interface change. Which observations justify a substitution now, and which only suggest what to change? Apply [§4.1a](https://fpf.tools/C.31:4.1a).

```text
ModularityVectorLite:
  describedHolonRef: ProductPlatform@FieldPumpFamily
  architectureQuestion: which structural repair would reduce field-replacement and certification burden?
  intendedArchitectureUse: choose the next modularity repair for field service and procurement
  claimScopeRef?: field-service and procurement architecture claims
  qualificationWindowRef?: 2026Q2
  architectureClaimRef?: ArchitectureClaim@PumpControllerPlatform
  selectedStructureRefs: PumpControllerModuleInterfaceStructure, PumpControllerEvidencePackageStructure
  structureKindRefs: ModuleInterfaceStructure, EvidencePackageStructure
  liveCharacteristics:
    - characteristicRef: InterfaceStandardizationShare
      currentCue: three field variants need different wiring adapters behind ports with the same API name.
      repairDirection: identify the electrical differences the adapters accommodate and which variants must remain in service before changing the shared interface.
      claimUseClass: local repair cue
      forbiddenOverread: the public API label is not substitutability or procurement suitability.
    - characteristicRef: SubstitutabilityWidth
      currentCue: both candidate boards fit the connector and passed a bench signal test. A is qualified for the required signal, rate and wiring throughout this enclosure's operating temperature range. B's rating excludes the required maximum.
      repairDirection: if qualification across this range is required, only A qualifies. Establish the range for another enclosure before transferring that judgement.
      claimUseClass: eligibility of the two boards for this signal and wiring throughout the specified operating range
      forbiddenOverread: the alternate-board count is not a selection result.
    - characteristicRef: EvidenceReuseShare
      currentCue: the electrical result covers A in this wiring and operating range. A different enclosure can expose the board to a higher temperature.
      repairDirection: use the electrical result within its qualification. Compare the field enclosure against the qualified thermal conditions before commissioning any further test.
      claimUseClass: local repair cue with possible evidence-package use
      forbiddenOverread: reused evidence is not assurance sufficiency.
  observedProblem: the team says the platform is modular because interfaces are public and evidence is reusable, but field replacement and certification still create variant-specific work.
  relatedClaimPatternLocatorsIfClaimed: A.6.M for the module-interface relation; C.31.RSA if report-only share becomes reusable-structure accounting; A.10 or B.3 only if an evidence-use or assurance-use assertion is being made.
  stopCondition: A meets the stated full-range qualification. The choice for the platform still requires a comparison of work and costs.
```

Excluding an unqualified board leaves its actual performance outside the rating open. Would changing the interface save field service costs? Compare the adapter, migration, service and qualification work on **both** sides for the same required service (§4.1). Greater standardization can increase service costs.

Suppose the maker also reports the fraction of field interfaces that conform. In [§4.3](https://fpf.tools/C.31:4.3) count each installed interface once, take all installed interfaces in the tested fleet at the inspection date as the population and divide the number passing the specified conformance tests by the size of that nonempty population. This gives the conformance share if the tests classify every interface correctly. With some untested and all tested cases classified correctly, count confirmed passes for a lower bound and add the untested interfaces for an upper bound. Divide both counts by the same total. State the specification, how the tests establish conformance and the limits of that evidence. If another edition counts a partial pass as conformance, go back to the results and apply the same rule to both fleets before comparing the shares. Neither share tells the buyer whether board B qualifies for the hottest enclosure.

**Who would consider changing the plug?** Suppose the wiring group chooses the pin assignments and sends them straight to production. The board designers may propose only boards that work with that wiring. They can make different boards interchangeable by hiding the internal layout behind a common pin assignment and signal specification. A different assignment that would eliminate an adapter lies outside their brief. The wiring group may already be free to propose it. Could they discover the saving on the board side? For the next design, suppose the chief engineer extends the brief so either group may propose a different pin assignment. Before fixing the wiring, let the two groups compare proposals against the field variants still in use. It might cost more to rewire the installed pumps than to keep the adapter.

The field crew finds that electricians call the board designer before connecting a replacement. What do they ask? If they must discover which unmarked pin carries the return signal, two boards can pass the same documented tests yet require different wiring. Restore that distinction to the specification or make the wiring independent of it. If the call merely books an inspection, investigate the wait separately. [§4.1.1](https://fpf.tools/C.31:4.1.1) distinguishes finding a design from changing a board within it.

**Can a second crew halve a replacement time?** The field job requires twelve minutes for isolation and restart outside the replacement tasks. Those tasks take eighteen minutes for one technician. Two equally fast technicians working on separate modules would still need at least nine minutes between isolation and restart. Even with a perfect split and no extra checks, the job would take at least twenty-one minutes. To promise fifteen, the team needs a change beyond that split. The adapter kit might reduce the work itself. Establish the revised work and rates before using [§4.5](https://fpf.tools/C.31:4.5).

#### C.31:5.2 - Can the next shift choose its own inspection procedure?

A repair shop accepts a job after a wiring inspection and a signal test. When only one check remains, the next shift may perform it and finish in four minutes. It may instead redo the previous check in two minutes. If it does, the shop requires the other check to be the last, so the crew can still finish in six minutes. The foreman proposes to let each shift make that choice anew, including after a handover.

Apply [§4.1.1](https://fpf.tools/C.31:4.1.1). Under that proposal repeating the previous check leaves the **same** check due and allows another repeat. The shifts can keep doing this indefinitely. A promise to finish within six minutes depended on a commitment about the next step. Work orders that distinguish “repeat still available” from “finish now” can enforce that commitment: on a repeat the first changes to the second, whoever takes over. Allow six minutes in the first situation and four in the second. These times assume no further delay. If a repeat requires handing the job over, add that time before making the promise. To leave both choices open under a shorter deadline, the shop has to shorten the repeat or the remaining work, or start earlier when the due time is fixed by the clock. If the inheriting shift cannot tell which order it has, finishing directly serves both but leaves no such freedom.

