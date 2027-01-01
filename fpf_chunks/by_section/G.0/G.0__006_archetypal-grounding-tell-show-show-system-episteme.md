---
chunk_kind: "child"
pattern_id: "G.0"
pattern_title: "Define Admissible Comparison and Aggregation for a Frame (CG-Spec)"
section_id: "G.0:5"
section_title: "Archetypal Grounding — Tell–Show–Show; System / Episteme"
source_path: "FPF-Spec.md"
output_path: "by_section/G.0/G.0__006_archetypal-grounding-tell-show-show-system-episteme.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "G.0 — Define Admissible Comparison and Aggregation for a Frame (CG-Spec)"
  - "G.0:5 — Archetypal Grounding — Tell–Show–Show; System / Episteme"
line_start: 157263
line_end: 157299
dependencies:
  - "A.10"
  - "A.17"
  - "A.18"
  - "A.19"
  - "A.19.CN"
  - "B.3"
  - "C.16"
  - "C.18"
  - "C.19"
  - "C.23"
  - "E.10"
  - "E.5"
  - "E.5.2"
  - "F.9"
  - "G.1"
  - "G.2"
  - "G.3"
  - "G.4"
  - "G.5"
  - "G.6"
  - "G.7"
  - "G.Core"
keywords:
  - "CG-Frame"
  - "CG-Spec"
  - "CL-routing"
  - "ComparatorSet"
  - "MinimalEvidence"
  - "RSCRTriggerKindId"
  - "ReferencePlane"
  - "ScaleComplianceProfile (SCP)"
  - "admissible comparison and aggregation"
  - "edition pins"
  - "evidence requirements"
  - "Γ-fold"
  - "Φ(CL)"
  - "Φ_plane"
---

### G.0:5 - Archetypal Grounding — Tell–Show–Show; System / Episteme

**Worked construction — backup jobs.** A team must compare compression methods for a specified archive batch on one host. The available request says “choose a method that fits the backup operation”; the maintenance allocation gives a 15-minute window and a 2 GiB memory allowance, while the archive policy calls for lossless recovery. The batch inventory and host configuration establish the scope. Working backward exposes three required properties: recovery identity, elapsed time and peak memory. Recovery identity is tested by comparing the recovered contents with the original batch; time and memory use the stated measurement procedures and units. Check recovery against that policy and compare elapsed time and peak memory with the allocation. Among passing alternatives, an additional request to reduce storage permits comparison by compressed size; without a preference for trading time against size, the frame retains those coordinates separately.

A report that tested recovery on the same batch supplies the observation for the method and run it covers. A report giving a 12-minute mean on a different host needs a justified transfer or a measurement on the receiving host. That mean does not establish a guarantee of fitting the allocated window. To guarantee completion within the allocation, bound elapsed time for the specified batch on that host across the permitted operating range. An upper bound within 15 minutes suffices. A looser bound leaves fit open unless other evidence settles it. One permitted run taking longer defeats a guarantee covering every such run. If the allocation is absent, the team can compare observed times and memory but must obtain the applicable allocation before claiming acceptance. For a question about storage alone, with no deadline for execution, set aside the 15-minute gate. Compare the space required for the specified batch at the required recovery fidelity. Check which reports supply those observations.

If the same backup requires two nine-minute jobs to finish in fifteen minutes, they must overlap for at least three minutes. Each job peaks at 1.2 GiB of private memory. Assume only these private allocations count against the allowance. Add the amounts in use at each instant and compare the largest total with 2 GiB. The sum of the two individual peaks, 2.4 GiB, is only an upper bound on that total because the peaks may occur at different times. If each needs 1.2 GiB throughout its run, the necessary overlap cannot fit. If both jobs are free to start anywhere they fit, try the shortest possible overlap. Start one job immediately and subtract the other's duration from the deadline to find its latest start. This gives starts at minutes 0 and 6. If the jobs can run together using 0.6 GiB each throughout minutes 6 to 9, run alone otherwise and still finish in nine minutes each, this schedule fits. A guarantee under other permitted schedules needs grounds covering them.

#### G.0:5.1 - Archetype 1: System comparability under mixed evidence and unit constraints

Two laboratories each test a candidate electric drive on the same specified duty cycle. They want to rank the two drives by energy efficiency. One reports electrical energy in kWh, the other in MJ. The useful output for this comparison is mechanical work delivered at the shaft. Some records are incomplete.

The team averages an ordinal safety rating, mixes units (“kWh” vs “MJ”), and silently treats missing lanes as zeros. Cross-lab reuse also leaves any differences in measurement meaning and their effects unexplained.

Start with the efficiency question. At the agreed input and shaft boundaries, express useful shaft work and positive electrical input over the specified duty cycle in the same energy unit. At one kilowatt, 1,000 joules are supplied each second. An hour has 3,600 seconds, so one kilowatt-hour is 3.6 megajoules. Check that each report measures the same kind of energy at the boundary it claims. Divide work by input for each drive. The higher ratio indicates greater efficiency. Pair work with input from the same drive and cycle or justify the substitution. With uncertain pairing use bounds covering all supported pairings. Leave a ranking open if it depends on the pairing. If both drives delivered the same positive useful work, smaller input suffices to rank them. If only input is known, equal consumption is compatible with different useful outputs. A ranking by efficiency then needs another ground.

A conformant `CG‑Spec`:

* specifies the comparator justified for each characteristic, including order comparisons for ordinal safety ratings,
* declares the `MinimalEvidence` lanes and carriers for each characteristic, together with the freshness windows used in this lab comparison,
* declares explicit failure behavior wiring (tri-state semantics delegated to `G.Core`),
* exposes Bridge and bounded-use pins when reuse projects between different local meanings under A.19.CN/F.9; unit conversion within the declared comparison basis follows CN-Spec and SCP,
* publishes the pinned editions so parity/refresh can detect drift.

#### G.0:5.2 - Archetype 2: Epistemic comparability for selected-set publication across traditions

A team selects an R&D set using multiple evaluation traditions: safety assurance, cost models, and readiness heuristics. Where eligibility depends on these assessments, compare the grounds they supply. Identify the claim each one supports, the projects and period it covers and the evidence it uses. Two assessments can use one test to support different claims. Count the test once when checking a requirement for independent tests. Use the resulting eligibility findings when comparing project sets.

The team collapses partial orders into a single score, hides the threshold policy in code, and cannot explain why cross-tradition penalties changed between runs.

A conformant `CG‑Spec`:

* defines a comparator bundle for the decision. If safety assurance sets an eligibility condition, apply the declared policy before comparing eligible sets on cost and readiness. When one eligible set is cheaper and another readier, Pareto comparison alone can leave both available. Use a priority between the characteristics only when the decision policy gives it. Otherwise, return the trade-off to the chooser,
* pins `CNSpecRef.edition` and the editioned segments (`ComparatorSetRef.edition`, `SCPRef.edition`, `MinimalEvidenceRef.edition`),
* makes `AcceptanceStubs` explicit as templates while locating thresholds in CAL (G.4),
* ensures RSCR triggers are emitted when comparator or policy pins change.

