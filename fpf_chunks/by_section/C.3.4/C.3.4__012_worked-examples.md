---
chunk_kind: "child"
pattern_id: "C.3.4"
pattern_title: "KindUseAdaptationDeclaration — Tailor the Use of an Existing Kind"
section_id: "C.3.4:10"
section_title: "Worked Examples"
source_path: "FPF-Spec.md"
output_path: "by_section/C.3.4/C.3.4__012_worked-examples.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "C.3.4 — KindUseAdaptationDeclaration — Tailor the Use of an Existing Kind"
  - "C.3.4:10 — Worked Examples"
line_start: 63322
line_end: 63343
dependencies:
  - "A.2.6"
  - "C.2.1"
  - "C.3.1"
  - "C.3.2"
  - "C.3.3"
  - "C.3.A"
  - "F.9"
keywords:
---

### C.3.4:10 - Worked Examples

#### C.3.4:10.1 - `Vehicle@ABSOnly` Constraint Use

`VehicleABSUse-2026` designates `Vehicle`, pins its signature, and adds the governed candidate condition that the vehicle has ABS. For this example, the base signature's candidate domain is physical vehicles. A vehicle in the declared slice is admissible. With a `true` base judgment, the adaptation returns `true` if the vehicle is known to have ABS, `false` if it is known not to have ABS, and `unknown` if that condition is unresolved; a non-vehicle input is `not-applicable`.

Surface, rig, and time conditions used only to bound the claim remain Scope. If ABS becomes a stable classification distinction, recover another kind and test its subkind relation separately.

#### C.3.4:10.2 - `AuthenticatedRequest@Frontend` Vocabulary Use

`FrontendAuthHeaderUse-2026` binds `authHeader` to local spelling `X-Auth` and adds no candidate condition. Its judgment therefore equals the admissible base judgment.

When another team uses the same request kind, establish the classification its declaration requires. The earlier result may still apply to the request. For any further check called for by the receiving rule or commissioned separately, establish who must perform it and on which request (KUA-09). For independently identified distinct kinds, establish any required bridge separately.

#### C.3.4:10.3 - `AdultPatient@Clinic` Composite Use

`ClinicAdultPatientUse-2026` binds `ClinicAdultPatient` to the base kind's `AdultPatient` designator. It pins that signature and adds `ageAt(patient, slice) >= 21` in years. Keep clinic and claim window in the appropriate applicability and scope conditions.

For an admissible person with established base membership, apply the age test from C.3.3 §9.3. The same bounds work here without a second kind. Removing the extra threshold restores the base answer. A separate examination or record expressly required in Jurisdiction Y remains due.

For a change of jurisdiction compare the patient kinds first. If the same kind continues, apply Y's declaration. If the age distinction defines another kind, establish any needed `KindBridge`. Either case may call for a separate comparison of constraints and bindings (§5).

