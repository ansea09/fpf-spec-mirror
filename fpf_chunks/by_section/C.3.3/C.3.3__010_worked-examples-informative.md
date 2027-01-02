---
chunk_kind: "child"
pattern_id: "C.3.3"
pattern_title: "KindBridge and CL^k — Correspondence between Distinct Kinds"
section_id: "C.3.3:9"
section_title: "Worked Examples (informative)"
source_path: "FPF-Spec.md"
output_path: "by_section/C.3.3/C.3.3__010_worked-examples-informative.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.3.3 — KindBridge and CL^k — Correspondence between Distinct Kinds"
  - "C.3.3:9 — Worked Examples (informative)"
line_start: 63888
line_end: 63911
dependencies:
  - "A.2.6"
  - "A.6.REL"
  - "C.2.1"
  - "C.2.2"
  - "C.3.1"
  - "C.3.2"
  - "F.9"
keywords:
---

### C.3.3:9 - Worked Examples (informative)

#### C.3.3:9.1 - Vehicle → TransportUnit (manufacturing)

A catalogue editor imports a factory's vehicle classifications. Can a query over transport units include passenger transport units? Can the editor select units by battery health?

Source kinds `Vehicle` and `PassengerCar`, target kinds `TransportUnit` and `PassengerTransportUnit`, and their declaration editions are independently identified. One KindBridge relation obtains from `Vehicle` to `TransportUnit` and another from `PassengerCar` to `PassengerTransportUnit` under the pinned scheme editions.

Suppose the target definition requires every passenger transport unit to qualify as a transport unit (§6.3). The bridge assertion records that source fact `SubkindOfObtains(PassengerCar, Vehicle; sourceRS)` is preserved by target fact `SubkindOfObtains(PassengerTransportUnit, TransportUnit; targetRS)`. Under the declared correspondence, the separate source subkinds of battery-electric and combustion-only passenger cars both map to `PassengerTransportUnit`. The assertion records this collapse and the loss of battery-health data and limits the mapping to `registryAPI v1.4` in the selected time window.

The editor checks receiving admissibility and classification under KB-04. The preserved order allows inclusion of passenger transport units. Any scope translation has its own grounds. The kind correspondence leaves F and G unchanged.

**Now require the original battery test record for each unit that could need service.** Two units with different battery health can have the same imported classification. The factory supplies records in batches by model or by depot (§7.2). Suppose the only possible model and depot pairs for the affected units are R–D, R–E and S–D. The R and D batches cost 2 each. S and E cost 5 each.

Request R and D for 4. Match duplicates by unit and test. Can we spend less? R–E requires R or E, and S–D requires S or D. These two demands share no batch, so together they cost at least 4. If S could also have reached E, our order could miss a test record. Order both models for 7. Covering the disjoint pairs R–D and S–E costs at least that much. If S at E was never tested, no choice of batches can recover that missing result.

#### C.3.3:9.2 - Same AuthenticatedRequest kind across services — no bridge

The frontend and gateway use the same request domain, signature-validity condition and membership distinction. A trusted earlier judgment suffices for the same request if it covers the gateway’s criterion and validity window. If a rule or a separate commission calls for the gateway to verify the request itself, that check is still due (§5). The name `x-auth` may need a C.3.4 vocabulary binding. Use F.9 only for distinct local senses. Neither spelling nor the service boundary creates a kind or bridge.

#### C.3.3:9.3 - AdultPatient across jurisdictions (clinical)

In this example the minimum age is 18 for `AdultPatient` and 21 for `AdultPerson_Y`. The bridge assertion states the jurisdictional editions and the loss. A source pass on the same date establishes the lower bound of 18, leaving ages below and above 21 possible. Suppose the other target conditions hold. A source judgment compatible with both 20 and 22 on the target date leaves the receiving judgment `unknown`. A guard requiring a positive result can refuse use. Any admitted evidence settling the threshold will do, for example a lower bound of 22. A separately required birth-date record remains due.

