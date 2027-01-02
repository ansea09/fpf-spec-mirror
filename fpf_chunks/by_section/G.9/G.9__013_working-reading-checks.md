---
chunk_kind: "child"
pattern_id: "G.9"
pattern_title: "Parity and Benchmark Harness"
section_id: "G.9:11"
section_title: "Working reading checks"
source_path: "FPF-Spec.md"
output_path: "by_section/G.9/G.9__013_working-reading-checks.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "G.9 — Parity and Benchmark Harness"
  - "G.9:11 — Working reading checks"
line_start: 163253
line_end: 163258
dependencies:
  - "A.19"
  - "A.2.6"
  - "A.21"
  - "C.18"
  - "C.19"
  - "C.21"
  - "C.22.1"
  - "C.23"
  - "C.27"
  - "C.28"
  - "E.10"
  - "E.17"
  - "E.18"
  - "E.5.2"
  - "F.15"
  - "F.17"
  - "F.9"
  - "G.0"
  - "G.4"
  - "G.5"
  - "G.6"
  - "G.7"
  - "G.Core"
  - "U.ClaimScope"
keywords:
  - "adaptation parity"
  - "benchmark plan"
  - "comparator pins"
  - "freshness windows"
  - "pairwise relations"
  - "parity harness"
  - "selection when commissioned"
---

### G.9:11 — Working reading checks

- Do the baselines and other inputs meet the freshness and comparison rules that apply to each? Different observed values can be the object of the comparison. Resolve any incompatible measurement or normalization meanings before relying on the result.
- Use the report and its cited sources to derive the comparison under the conditions held fixed. Could the same reported results warrant different conclusions for the intended use (§§4.2–4.3)? Give the grounds that settle the difference or limit the claim.
- If a scalar winner is being claimed where only a selected set or partial order is CSLC-admissible, parity is overclaiming and should publish the CSLC-admissible outcome shape instead.

