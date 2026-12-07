---
chunk_kind: "child"
pattern_id: "E.17.0"
pattern_title: "Viewpoint and View Recognition for Multi-View Describing"
section_id: "E.17.0:5"
section_title: "Worked cases"
source_path: "FPF-Spec.md"
output_path: "by_section/E.17.0/E.17.0__006_worked-cases.md"
commit_sha: "67094a75d46fb290a7b23d79f1748c6966346309"
heading_path:
  - "E.17.0 — Viewpoint and View Recognition for Multi-View Describing"
  - "E.17.0:5 — Worked cases"
line_start: 114477
line_end: 114510
dependencies:
  - "A.22"
  - "A.6.3"
  - "A.6.3.RT"
  - "A.6.3.RT.OE"
  - "A.6.5"
  - "C.13"
  - "C.2.1"
  - "C.29"
  - "E.10.D2"
  - "E.17"
  - "E.17.1"
  - "E.17.2"
  - "E.18"
  - "E.24.PUB"
keywords:
---

### E.17.0:5 - Worked cases

#### E.17.0:5.1 - Directly authored architecture view

Architecture episteme E concerns system T. Maintainability viewpoint episteme P concerns its selected viewpoint-convention structure and states the target-kind, concern, admitted-kind, coverage, and semantic-form rules. E satisfies those fixed rules, so `EpistemeViewpointConformanceRelation(E,P)` obtains and the same E is a `U.View`. No source episteme or A.6.3 viewing is required.

For example, a maintenance team defines P for equipment on skid S2. P requires a keyed table linking every service isolator to the equipment it isolates. The team can use table M as a maintenance view of S2 because M uses the required isolator keys, covers every isolator in the specified scope and links each key to the equipment it isolates. A query that returns every valve name but omits the equipment links cannot answer which valve isolates pump P17. Conformance to P settles what the account shows. To rely on a particular connection on the delivered skid, use evidence for the installed configuration.

#### E.17.0:5.2 - Query output that is not yet a view

A query over source episteme X constructs episteme Y, and A.6.3 records the source-to-Y viewing relation. Y omits a concern component that viewpoint P requires. The construction relation obtains, but conformance does not; Y is not a `U.View` under P. A later repair may create Y2 with different claim content and a new C.2.1 identity.

#### E.17.0:5.3 - One episteme, two viewpoints, one selected use

Unchanged episteme E conforms to safety viewpoint P1 and maintenance viewpoint P2. Two participant-determined conformance occurrences obtain, while the named current review use selects only P1 through one `viewpointRef`. E remains one `U.View`; the selection neither creates the P1 conformance nor removes the P2 conformance.

#### E.17.0:5.4 - Viewpoint revision and library repackaging

Adding a reference to unchanged viewpoint episteme P to another E.17.1 local family declaration, or carrying it in another catalogue edition, changes only the catalogue declaration and provenance; it does not change P. Revising P's conformance rules creates another episteme `P_new`; conformance of E to `P_old` does not imply conformance to `P_new`. An `EpistemeEditionRelation` may relate the P editions, but it is not a conformance occurrence.

#### E.17.0:5.5 - Two publications of one view

View episteme E conforms to P. A web publication uses expression X1 following reusable form F1, borne by carrier K1; a printed publication uses X2, F2 and K2. Expression, bearing and selected form conformance obtain for each. Two exact publications make the same E available under their own audience, bounded-use and maximal availability intervals. E remains one view episteme. Broader availability of E can continue when an alternative expression or carrier replaces one of these exact publications.

#### E.17.0:5.6 - Cross-view correspondence

A functional view of a temperature recorder requires conversion from Celsius to tenths of a degree, rounded to the nearest integer under the agreed tie rule. A structural view places module M opposite that step. To decide which component realizes the conversion, trace the configured data path and inspect the code of the installed edition. Suppose M takes the Celsius value, performs that conversion and writes the resulting integer to the output field. The engineer can attribute the conversion to M in this configuration. If M forwards the reading unchanged to a separate encoder that performs the conversion, attribute it to that encoder instead. The project can state the supported realization relation and record its grounds in an assertion episteme. A traceability matrix can represent that assertion and its subject through an explicit correspondence; use C.29 when the review needs a mathematical lens.

#### E.17.0:5.7 - When a procedural view also describes a Method

A team reads a procedural episteme E about its factory to learn how the factory recovers after a stoppage. E is a `U.View` if it conforms to the selected procedural viewpoint P. E mentions the restart Method in its account of the factory. Its `EntityOfConcern` is the factory.

In a second case, an engineer writes an episteme M about the admitted restart Method itself. M qualifies as a `U.MethodDescription` when it describes how that Method is carried out under A.3.2. For a view claim, select a procedural viewpoint Q whose target criterion admits the Method and check whether M conforms to Q. When both conditions hold, the same M is a `U.View` under Q and a `U.MethodDescription`. If M omits a recovery branch required by Q, it can still qualify as a MethodDescription. A claim that a crew actually restarted the factory needs evidence of the work.

