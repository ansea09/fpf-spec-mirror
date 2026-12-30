---
chunk_kind: "child"
pattern_id: "A.6.P"
pattern_title: "Relational Precision Restoration - Recovering Direct Relations from Under-Specified Claims"
section_id: "A.6.P:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.P/A.6.P__002_problem-frame.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "A.6.P — Relational Precision Restoration - Recovering Direct Relations from Under-Specified Claims"
  - "A.6.P:1 — Problem frame"
line_start: 24470
line_end: 24493
dependencies:
  - "A.1.SCR"
  - "A.1.STM"
  - "A.10"
  - "A.3.4"
  - "A.6.0"
  - "A.6.5"
  - "A.6.B"
  - "A.6.P.WMR"
  - "A.6.RCD"
  - "A.6.REL"
  - "A.6.RSIR"
  - "C.2.1"
  - "C.29"
  - "E.10"
  - "E.10.ARCH"
  - "E.10.ROLE"
  - "E.17.0"
  - "E.24.PUB"
  - "F.18"
  - "F.9"
keywords:
---

### A.6.P:1 - Problem frame

**Use this when.** Use this pattern when the next inference or action depends on a relation that a phrase leaves unclear. Which things does it relate, in which direction, and which distinction would change the conclusion? Common recognition moments include a broad predicate such as "linked", "aligned", or "supports"; a participant named by metonymy; a qualifier that sounds precise while leaving the head kind unknown; service, server, provider, delivery, access, or bare *role* wording that leaves the promise, interface, System, system-role kind or assignment, direct participation, Method, Work, or evidence object unclear; whole, part, complete, turnkey, or end-to-end wording that leaves a candidate whole, boundary, parthood, composition, coverage, or Work claim unresolved; and `integrity` wording that still leaves open whether the sentence is about a structural whole, a characteristic or measurement, or evidence or assurance. When bare *role* is the trigger, use E.10.ROLE to recover the intended branch before applying A.6.P to a direct relation claim.

Quoted, external, or ordinary source prose may remain as written. Use A.6.P only when an FPF statement will use the phrase to guide action, justify a decision or gate, support assurance or reliance, publish a claim, or reuse it in another named source, practice, or model-use setting. Repair that receiving FPF statement; preserve the source wording as a quotation or source expression instead of rewriting it as though the source had made the repaired claim.

**Primary working reader, viewpoint, and concern.** Start from what the recipient needs to establish, explain or do. Which part of that work depends on the ambiguous expression? The recipient must be able to identify the relevant objects in the world or in an account, recover the rule that defines the relation or constrains the operation, and establish which further details their use needs about its declaration, assertion, occurrence, designation or representation.

**Primary EntityOfConcern.** One relation-bearing claim in an episteme whose wording leaves the direct relation, the meanings of its participants or their identification unclear. The receiving use determines whether it needs a reusable declaration, an identified occurrence, a designation or a representation.

**First useful move.** Find what the reader needs to know. If the participants are missing, try completing the sentence from the work or the evidence (§4.1). To explain a rule, state who or what would participate, in what capacity, and under what conditions the relation would obtain. For a claim about an occurrence, identify which case is at issue and apply the rule to the available facts. Recover an individual participant’s identity when it affects the answer or the recipient asks for it. If a disputed reading changes the answer, recover the meaning needed before choosing a declaration, designator or representation.

**First useful result.** When inspection and the available records establish parthood over the interval under A.14, replace `Bearing_B is linked to Pump_P` with `Bearing_B is part of Pump_P during Interval_T`. To count installation episodes, check the plant’s rule (§5.1). A `RelationSignature`, occurrence reference or graph alone cannot tell us when one episode ends and another begins.

Suppose a handover proposal says “the desk clears the delivery.” The author means that the receiving department can accept a delivery through an officer who holds its delegated authority. Under the proposed rule, that officer’s signature for the delivery would constitute acceptance. A clerk could file the receipt without holding that authority. This distinction explains the proposal even before an officer is appointed. A claim that a particular delivery was accepted requires the rule in force and grounds that its conditions were met for that delivery.

**What goes wrong if missed.** A lexical replacement can make the sentence sound technical while preserving the same ambiguity. At the opposite extreme, an engineer can turn every relation phrase into a record-shaped episteme and then confuse that episteme, a declaration, or an identifier with the relation that obtains. Both failures obscure what is true, which object changes, and which pattern defines or constrains the needed claim or operation.

**What this buys.** The repaired claim remains readable. Load-bearing uses gain relation kinds, participant meanings, reusable typed declarations, occurrence identity, designations, and representations only where those distinctions change the later claim or operation.

**Not this pattern when.** Use the direct relation pattern when the relation and participants are already clear. Use `A.6.5` when only reusable `SlotSpec`s are needed, `A.6.REL` §4.2 when the question is how often the relation held or which occurrence a report concerns, `C.2.1` when the issue is assertion or description identity, and `F.18` when the object and relation are known and only designation remains unresolved.

FPF treats relation realism and epistemic access separately. A relation can obtain among its participants before anyone states, stores, diagrams, or names that fact. An assertion can affirm or deny the direct obtaining predicate. A declaration episteme carries reusable vocabulary and laws. A designator denotes an already recoverable object under an effective reference scheme. An episteme becomes available through a publication relation. A representation corresponds to an independently governed object or claim content. Relation precision restoration keeps these objects connected without collapsing them.

