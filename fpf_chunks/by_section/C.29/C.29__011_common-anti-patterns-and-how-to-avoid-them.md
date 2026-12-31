---
chunk_kind: "child"
pattern_id: "C.29"
pattern_title: "Mathematical Lens Use"
section_id: "C.29:10"
section_title: "Common Anti-Patterns and How to Avoid Them"
source_path: "FPF-Spec.md"
output_path: "by_section/C.29/C.29__011_common-anti-patterns-and-how-to-avoid-them.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "C.29 — Mathematical Lens Use"
  - "C.29:10 — Common Anti-Patterns and How to Avoid Them"
line_start: 79645
line_end: 79671
dependencies:
  - "A.1.1"
  - "A.10"
  - "A.15"
  - "A.15.1"
  - "A.15.2"
  - "A.15.4"
  - "A.19"
  - "A.3.3"
  - "A.6.0"
  - "A.6.1"
  - "A.6.3.CSC"
  - "A.6.3.RT"
  - "A.6.P"
  - "A.6.RCD"
  - "B.3"
  - "B.5.MPC"
  - "C.11"
  - "C.16"
  - "C.16.P"
  - "C.18.1"
  - "C.19.1"
  - "C.2.P"
  - "C.26"
  - "C.27"
  - "C.27.TA"
  - "C.28"
  - "C.29.1"
  - "C.29.2"
  - "C.29.3"
  - "C.29.BB"
  - "C.29.PO"
  - "C.31.ASAP"
  - "C.39"
  - "E.10"
  - "E.17.EFP"
  - "E.17.ID.CR"
  - "E.18.1"
  - "E.19"
  - "E.8"
  - "F.19"
  - "F.9"
  - "G.10"
  - "G.2"
  - "G.5"
  - "G.9"
keywords:
---

### C.29:10 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | What it looks like | Repair |
|---|---|---|
| **Map-territory collapse** | “The organization is a quantum system.” | Explain ordinary order or probe effects through their subject account. Use a QL model only for C.26's remaining contextual-model obstruction; its success alone establishes no physical quantum claim. |
| **Naming a formalism without its structure** | “Use category theory” without naming objects, morphisms, functors, preservation, or loss. | Name the categorical structure, preserved composition or interface, and any limit on transfer. |
| **Family-name as object** | `field`, `graph`, `category`, `RG`, or `quantum` appears as if the family name were enough. | Start with an operation you need. Identify its inputs and the relation it uses. Construct the particular mathematical object that represents them (§4.2b), or keep the name only if it helps recognition. |
| **C.29-everywhere** | Every measurement template, score, graph, kernel, ODE, equation, or local formal object is treated as requiring `C.29`. | Apply :4.3: enter for a separate representation or transfer issue that affects the result. An adequate domain account remains sufficient for its stated use. |
| **Card-before-problem** | Fields are filled before the question or mathematical operation is known. | State the question, construct the correspondence and derive or delimit its consequence before choosing a record. |
| **Local-theory over-escalation** | Accepted local dynamics or domain equations are treated as needing C.29 by default. | Keep the adequate local result. Enter C.29 when its correspondence or transfer conditions need work; repeating or publishing the same supported explanation does not create that need. |
| **False exactness** | Equivalence, isomorphism, or representation is declared by value when only analogy, fit, or simulation exists. | Downgrade `LensMappingMode` or justify the declared relation named by value through the subject pattern. |
| **RG without a scale construction** | “Everything is coarse-graining” with no scale window, coarse-graining rule, or fixed point. | Declare scale variable, coarse-graining rule, what changes or stays invariant, and any rival micro-model that affects use. |
| **Elegant-math override** | A specialized or elegant mathematical lens is selected over a more general or scale-amenable alternative because of elegance or prestige while a general method scale-preference claim or architecture scale-preference claim is being made. | Use BLP scale-audit when a general method scale-preference claim is being made; use C.31.ASAP when an architecture scale-preference claim is being made; otherwise mark the lens as local and bounded by `C.29` stop condition. |
| **Familiar math misses needed structure** | A graph, linear trend, average, two-characteristic chart, or score omits structure needed by the working question. | Vary what the representation omits. If the same representation can leave no answer acceptable across all those cases, or hide a needed reason, restore the relevant distinctions (§§4.1, 4.1.2). Suspend the consequence dependent on the missing structure; retain results the existing mathematics still supports. |
| **Vanchurin over-adoption** | “FPF now says physics is learning.” | Mark as candidate lens; retain open questions and evidence limits. |
| **A metaphor used as a result** | “The market is a field” used to predict prices without specifying the quantity, its arguments, how it was measured or a law for the prediction. | Keep the metaphor if it helps orientation. For a comparison, establish what determines a price and which differences a single value would hide (§§4.1, 7). A `MathLensUse.OneLine` or a `MiniCard` can record that work. To rely on a price forecast, justify the prediction rule and validate it for that market and period under §§4.4–4.5a. |
| **Loss-free bridge** | Mathematical structure is exported across semantic contexts as a Bridge without `F.9`, loss notes, counter-example, or declared lens use. | Use `F.9` Bridge plus MathLensUse `LostStructure` and `StopCondition`. |
| **Duplicate bridge writing** | C.29 repeats sense cells, optional CL, or the grounds for using the correspondence in the receiving task. | Use `F.9` to establish the correspondence between contexts. Cite the Bridge and, when relying on it, the separate finding for this use (§4.4.6). |
| **LensMappingMode as BridgeKind** | A local `LensMappingMode` value is used to skip `F.9`. | Do not define a bridge-valued `LensMappingMode`; use a local transfer class only for declared lens use and use `F.9` to establish the correspondence. Check its suitability for the intended use separately, including any substitution and tolerance. Check authority to act under the applicable rule. |
| **Unsupported causal inference** | Lens fit is treated as proof of intervention effect. | Apply `C.28` and evidence design, or block causal use. |
| **Unsupported assurance inference** | Elegant formalism is treated as release confidence. | Use the direct release pattern, `A.10` for evidence reliance, and `B.3` only for a named assurance claim; C.29 can be evidence input only when `LensUseBoundaryValue` and validation regime are declared. |
| **LensUseBoundaryValue as authority** | `SoTA-echo candidate` sounds like authority. | Restrict to exploration or lens-use tests unless validation and neighboring evidence patterns define or constrain prediction, decision, causal use, bridge substitution, assurance, or ontology. |
| **RivalLensSet as literature review** | A broad survey is produced before a material rival question has been named. | When a comparison matters, start with the principal alternative for the same task. If you need one, try the usual calculation or direct observation (§4.2b). Hold the proposed model’s answer fixed. Could a change in the work alter what the alternative would show (§4.1)? Would that difference or the cost of obtaining the answer affect which method you use or what you can rely on it for? Broaden the comparison only when the selection or superiority question requires it. |
| **StopCondition boilerplate** | The card says only “does not prove everything.” | State the concrete stop, no-lens exit, or source-return condition; include a blocked overread only when it passes F.19's plausible-reader test. |
| **Plain metaphor carrying law** | “What survives transfer” carries a claim whose operation or preservation condition is unclear. | Work back from the claim to the operation used. Name what it does in the subject and in the model, and show why the two agree as far as the claim requires. Use C.2.P only when unresolved epistemic meaning prevents that recovery; keep adequate ordinary wording. |
| **C.29 local-kind inflation** | `MathLensUse.Card` is treated as a universal `U.*` object or durable FPF record. | Keep it pattern-local; durable cross-pattern records require explicit minting or reuse, naming, kind, and design-rationale decision through `F.8`, `F.18`, `C.3`, and `E.9`. |

