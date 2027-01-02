---
chunk_kind: "child"
pattern_id: "A.6.RSIG"
pattern_title: "Recognition Signatures: Find the Defining Episteme for a Description"
section_id: "A.6.RSIG:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.RSIG/A.6.RSIG__006_archetypal-grounding.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.6.RSIG — Recognition Signatures: Find the Defining Episteme for a Description"
  - "A.6.RSIG:5 — Archetypal Grounding"
line_start: 17189
line_end: 17294
dependencies:
  - "A.6"
  - "A.6.P"
  - "E.10"
  - "F.18"
keywords:
  - "API access"
  - "carrier"
  - "description-recognition signature"
  - "method applicability"
  - "promise"
---

### A.6.RSIG:5 - Archetypal Grounding

#### A.6.RSIG:5.1 - System-side worked recognition repair: boundary-presented description

Draft cue:

> "The system shall reject invalid requests."

Why the cue is not enough yet:

- the reader cannot tell whether they are reading one
  law, admissibility gate, duty, work effect, or evidence statement;
- one summary page or local paraphrase can be mistaken for the governing
  boundary description;
- a reviewer can start arguing full semantics before identifying which
  description to inspect.

Recognition repair:

Which condition makes a request ineligible? Suppose the note cites the [boundary policy in A.6 §5.5](https://fpf.tools/A.6:5.5). `A-AC-1` gives a necessary header condition. Missing that header rules out entry. Having it leaves the other conditions to check. [A.6 §4.2](https://fpf.tools/A.6:4.2) explains how to separate that condition from the duty to reject and any actual rejection.

1. `description_seen` = the note on rejecting invalid requests.
2. `encountered_carrier_or_projection` = one clause or excerpt where the
   description is seen.
3. `reader_viewpoint` = the perspective of a practitioner or reviewer deciding whether this is
   the right boundary description to inspect first.
4. `applies_to` = requests presented at the boundary under the declared
   admissibility conditions.
5. `excludes` = downstream effect claims, duty allocation, or evidence claims
   not stated by this description.
6. `definitionEpistemeRef` = for the header condition, the policy at the edition the note cites (`A-AC-1`).
7. `nearby_false_description_or_wrong_definition_episteme` = an evidence/work claim or
   a different routed-quadrant statement mistaken for the governing admissibility
   description.
8. `first_admissible_entry_stop_or_reroute` = the reader can now say "this is the
   admissibility description to inspect first"; if the reader needs to classify
   the boundary claims, inspect `A.6.B`.

#### A.6.RSIG:5.2 - System-side anti-case: interface/access description over-read as promise

Draft cue:

> "`POST /deploy` triggers deployment."

Plausible but wrong first reading:

- the reader treats deployment initiation as a guarantee of successful
  completion or of the whole deployment result.

Recognition repair:

1. `description_seen` = one interface/access description.
2. `encountered_carrier_or_projection` = one API excerpt or endpoint note.
3. `applies_to` = request accessibility, invocation form, and the stated
   deployment initiation under the conditions in the defining description.
4. `excludes` = success, completion, rollout, or downstream effect guarantees
   not present in the access description itself.
5. `definitionEpistemeRef` = missing from this cue. Obtain the deployed API’s applicable specification for `POST /deploy`.
6. `first_admissible_entry_stop_or_reroute` = inspect the operation clause for what an invocation starts and under what conditions. Check permission to invoke and any completion guarantee separately.

Suppose an automated deployment tool has to check what counts as acceptance of the request. In one API edition the service issues a job identifier only after accepting the request. In another it issues one on receipt, even for a request it later rejects. Both manuals use the same path. On the manual page the edition selector directs the tool's maintainer to the right clause. A search result quotes just the path and the response. Does the tool still have the edition from the request or the service configuration? If so, look up that edition. Otherwise recover how the service selects the edition, including any default. If both editions remain possible, that identifier alone cannot establish acceptance. [Restore the missing cue where it is needed](https://fpf.tools/A.6.RSIG:4.1).

Use the applicable API clause to find what counts as accepting a request. Compare the responses possible after acceptance with those possible without it, including a rejection after receipt. Before inferring acceptance, establish that this response concerns this request and rules out every possible history in which it was not accepted. For a claim about a running deployment, check the evidence for that installation. When designing acceptance tests for the installation, [include a test of that use](https://fpf.tools/SYSE.2:4.0). For a past request, check what happened on that occasion. For a new trial, use the clause to find when and how to invoke the operation. Check permission, run the authorised test and examine its result.

#### A.6.RSIG:5.3 - Episteme-side worked recognition repair: method-description applicability

Draft cue:

> "Use pairwise comparison."

Why the cue is not enough yet:

- the reader cannot tell whether the note applies to ranking alternatives,
  selecting one option, shaping a shortlist, or comparing method families;
- the method note can be mistaken for the defining `U.Episteme` of selection
  semantics;
- a team can prematurely choose `C.11` or `G.5` before identifying what the
  pairwise comparison is to determine.

Recognition repair:

With only the cue, first ask what the pairwise comparison is intended to determine. For the worked branch below, suppose the defining episteme supplies comparison under a declared comparator but no selection or publication rule. If the source also defines selection, recover and use that contribution.

1. `description_seen` = one method-description applicability note.
2. `encountered_carrier_or_projection` = one method-description note, pattern excerpt,
   or review comment that mentions pairwise comparison.
3. `applies_to` = comparison under a declared comparator set or characteristic
   family.
4. `excludes` = selection or publication rules absent from this defining description. Apply the governing pattern if either result is needed.
5. `definitionEpistemeRef` = the defining comparison or Method-description episteme identified from the source, which this short cue does not supply.
6. `nearby_false_description_or_wrong_definition_episteme` = selection/publication doctrine
   treated as if the method note had already settled it.
7. `first_admissible_entry_stop_or_reroute` = inspect the identified comparison description. Its applicability and any subsequent selection need their own conditions established.

**Example of returning to your own note.** You find “Use pairwise comparison” in your notes on replacing two reports. Which things were you going to compare?

* If you meant to check whether one report format includes every field in another, the pair consists of two sets of fields. Inspect the rule for inclusion in C.29.PO §4.2.
* If you meant to check whether a reviewer could still establish an earlier finding, take a run in which the old reports established it. Pair that run with one where the finding would be false or the test would not apply. Could both give the reviewer the same evidence after the change? For independent changes by several providers, inspect A.6 §4.7.1.
* If you were choosing which reporting rules to allow together, the pair could consist of two rules. Can one produce the same evidence as the other in circumstances that call for different answers? For a choice of action, a pair can miss a conflict. Ask whether one action works in every situation still open to the reviewer ([A.6.RO §4.2](https://fpf.tools/A.6.RO:4.2)). The supplier might have a choice even when the report layout stays the same. Recover the choices already open (A.6.C §4.3.1). To decide which to offer, [compare the rules one supplier could use](https://fpf.tools/A.6.RO:4.4) or [work back from a conflict involving several suppliers](https://fpf.tools/A.6.RO:4.5).

Suppose the next line reads “The fields can stay the same. Could the reviewer still tell which test failed?” That points to the reviewer's evidence. Were you checking an agreed replacement or choosing which alternatives to offer? Look for the proposal you were discussing. If the request names a single replacement to check, compare runs. You can now add “For each finding we need to retain, compare the runs the reviewer must still be able to tell apart. See A.6 §4.7.1.” A request to decide whether to let the supplier choose between two conventions calls for comparing rules as well. A [change of the reviewer’s question](https://fpf.tools/FPF.Reference:16.10) could change which conventions you can keep.

A new reference can help you now. To say which account you actually used, [recover its connection to the note](https://fpf.tools/A.6.RSIG:4.2.2). You might have devised the comparison before reading any of these accounts.

**When repairing a cue**, supply enough of the question to identify the operation. For a question about someone’s unaided choice, look for a record of what they tried with the original cue and what other help they had. If their first attempt is still to come and matters to the assessment, preserve it before supplying the repair. Return to [§4.2.2](https://fpf.tools/A.6.RSIG:4.2.2) to separate a useful pointer from evidence of an earlier choice.

