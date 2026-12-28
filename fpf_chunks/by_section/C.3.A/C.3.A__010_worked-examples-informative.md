---
chunk_kind: "child"
pattern_id: "C.3.A"
pattern_title: "Typed Guard Macros for Kinds + USM (Annex)"
section_id: "C.3.A:9"
section_title: "Worked examples (informative)"
source_path: "FPF-Spec.md"
output_path: "by_section/C.3.A/C.3.A__010_worked-examples-informative.md"
commit_sha: "e63a5140c4c2a88a604bbf739677adb742bd0ecc"
heading_path:
  - "C.3.A — Typed Guard Macros for Kinds + USM (Annex)"
  - "C.3.A:9 — Worked examples (informative)"
line_start: 63489
line_end: 63504
dependencies:
  - "A.15"
  - "A.15.1"
  - "A.2.6"
  - "C.2.2"
  - "C.2.3"
  - "C.3"
  - "C.3.1-C.3.5"
keywords:
  - "ESG"
  - "Method-Work"
  - "assurance"
  - "declaration compatibility"
  - "exact candidate judgment"
  - "guard refusal"
  - "regulatory"
  - "true/false/unknown"
---

### C.3.A:9 - Worked examples (informative)

**E1 — Same-context braking claim.** A universal policy for `Vehicle` pins `VehicleSignature@v4`; the receiver pins `PassengerCarSignature@v3`. Declaration admission establishes `SubkindOfObtains(PassengerCar, Vehicle; plantVehicleScheme)`.

Applying the policy to VIN-17 evaluates `J(VIN-17, PassengerCar, v3, S-plant)`; on `true`, C.3.1 monotonicity supplies the Vehicle-side consequence needed by the universal claim. If axle data are missing and the remaining facts do not settle this VIN’s classification, the judgement is `unknown` and the guard separately refuses the use.

**E2 — Cross-plant reuse.** An obtaining KindBridge relates source `Vehicle` to target `TransportUnit`; its assertion records a collapse of the EV/ICE distinction for passenger cars (C.3.3 §9.1). The target signature is independently authored.

Plant B evaluates the candidate under its target edition. Suppose the source rule requires every mapped vehicle to carry the same identifier. It can apply where the mapping covers the target units and preserves that identifier requirement. A source rule specific to battery-electric vehicles needs to distinguish those vehicles. If Plant B's classification combines them with vehicles powered only by combustion, establish the propulsion type from another admissible source or restrict the rule to a supported subset. The `CL^k` rating alone supplies neither this distinction nor a numerical R decrement.

**E3 — API adapter.** The producer may emit a `Request` that fails the consumer’s `AuthenticatedRequest` criterion. Describing an adapter cannot fix this. Establish the narrower output contract at the actual handover. A filter could pass on just the authenticated requests. If every request must get a reply, who handles the others? One design adds a refusal reply outside the authenticated service. Check that this meets the promised use.

For `req-884` suppose key validation is unavailable and the other facts leave authentication open. For this admissible request the receiving judgment is `unknown` and the filter withholds it. Failure of a different necessary condition already gives `false`. Restored key support alone cannot remove that failure.

**E4 — Clinic use.** Pin `ClinicAdultPatientUse-2026`, the base signature, candidate and slice. For an admissible patient with established base membership, a lower age bound of 22 settles the extra requirement. A range permitting both 20 and 22 leaves it open (C.3.4 §10.3). A name and row can identify the declarations without establishing age.

