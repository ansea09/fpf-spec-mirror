---
chunk_kind: "child"
pattern_id: "B.5.TC"
pattern_title: "Compare Theoretical Accounts for a Question"
section_id: "B.5.TC:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.TC/B.5.TC__005_solution.md"
commit_sha: "23799eb0e8ff25ae71cddc2e0b5101f2f05235d8"
heading_path:
  - "B.5.TC — Compare Theoretical Accounts for a Question"
  - "B.5.TC:4 — Solution"
line_start: 52367
line_end: 52439
dependencies:
  - "B.5.RA"
  - "B.5.RR"
  - "B.5.TU"
  - "C.11.DUA"
  - "C.28"
  - "C.29.1"
  - "C.29.2"
  - "C.29.3"
  - "F.0.2"
keywords:
---

### B.5.TC:4 - Solution

**Fix the question → establish what each applicable account can contribute → align competing answers or connect complementary grounds → derive what follows for the original question.** An unavailable contribution may leave the answer open or make another account the sufficient choice.

The sequence is revisable. Reuse an established application or correspondence. Return to the question when the accounts reveal that it combines different needs. Stop when the available result suffices for the intended use.

#### B.5.TC:4.1 - State the answer the work needs

Say what you want to explain, predict, construct or decide, and what would count as an answer. Specify the conditions that can alter that answer: for example, the initial state and time of a prediction, the allowed routes and quantity to minimize, or which intervention is contemplated.

Compare applications, including what each can actually deliver. A rival theory may promise more than the calculation you have. Construct its application or identify the missing contribution.

For rival answers, identify the shared question. Accounts answering different questions may instead contribute together. What does the intended use require from each? Agreement about what was observed can still leave a proposed intervention in dispute. What new question does this open? What did we establish for the original one? B.5:4.4 connects this result to problem development.

#### B.5.TC:4.2 - Recover an application of each account

For each account, recover the objects and relations used, what is supplied or assumed, the operation that obtains the answer, and how that answer is interpreted. Follow the reasoning far enough to reproduce the step on which the comparison turns. B.5.TU, B.5.RC and B.5.RA supply application, construction and argument recovery when needed.

Preserve the source's distinctions during this work. If two accounts use *state* differently, explain which information each state retains and what continuation it determines. If a symbol has no counterpart, say what the account does with it before proposing a correspondence. Translate the required objects and operations; a word-to-word substitution alone cannot settle their relation.

An account may need information the work lacks. Separate a supplied premise, a proposed premise and a derived result in the explanation. Continue conditionally when that is useful: “Under this independence assumption the minimum is 3; if continuations depend on the incoming route, we must retain that dependency.”

If you use a collaborator’s proof or a tool’s calculation, recover the interpretation and conditions needed here. Learn or request the decisive operation if it remains unclear.

#### B.5.TC:4.3 - Relate the contributions to the same question

For competing answers to the same question, use the actual situation or a case that retains the disputed operation or distinction. Give each applicable account its corresponding inputs and interpret its result in the terms of the question. If a required input is unavailable, say what it prevents you from deriving and what the other account can already establish. For complementary contributions, check that their premises hold together and derive the answer their combination supports.

For a mathematical application, compare the retained distinctions and operations. C.29.1 supplies the preservation argument when a result is to be transferred. For a physical application, keep the phenomenon, operating conditions and meaning of the predicted quantity aligned. For a computation, separate the mathematical formulation from approximation, numerical tolerance and execution.

Use a familiar case when it helps locate a transcription or implementation error. To investigate a difference, choose a case on which it matters and explain why. For a conclusion spanning cases, identify the dependence that carries it through the claimed range. One derivation for an arbitrary member can establish agreement there. One admissible counterexample can settle a claim of agreement everywhere. Where the question concerns only the given case, its sufficiently grounded result can finish the comparison.

Agreement of reported numbers is informative only after their meanings and conditions are aligned. Conversely, different intermediate objects can lead to the same answer through an explained correspondence. Record only the derivation or explanation the receiving use needs.

#### B.5.TC:4.4 - Locate what causes the difference

For rival answers, follow each back to the first step where the applications cease to agree. Use the following distinctions where they resolve that case.

| What differs | Next useful operation |
|---|---|
| The question or output meaning | Look for a supported correspondence. The answers may be complementary or unrelated. |
| A premise, boundary or retained distinction | Work the accounts under aligned premises, or show which case requires the additional premise or information. |
| A construction or inference | Recover the competing steps. Derive their relation or exhibit where one fails under its stated conditions. |
| An approximation or execution | Compare the mathematical result with the implemented procedure and its error under the relevant conditions. |
| The proposed physical or causal account | Derive the consequence on which they disagree; use the available domain knowledge and evidence for that consequence. |

Aligning one premise may expose another difference. A correspondence may be missing or impossible. Keep the uncertainty explicit. Return separate answers where no comparison is warranted. Seek further evidence only where it could change the use. Try an available derivation, counterexample, observation or established result first. C.11.DUA helps decide whether to obtain more.

**What exactly did we rule out?** If both theories require a property that the proposed method loses, try to derive the missing operation from that property. Which relation would make the loss vanish? Can we use it to construct the next step? Check the remaining requirements separately.

To rule out a whole family of methods, find a property shared by the starting materials and preserved by every allowed construction. Show why no result with that property can meet the demand. Now look for an operation that escapes the restriction (:5.2). Follow it through preparation as well as use. Who chose it, who supplied its result and who can change it?

#### B.5.TC:4.5 - Choose the use and preserve the reason

Return the decisive reasoning with the use it supports.

- **One sufficient account.** Use the account that answers the question under acceptable conditions and effort. State the limitation that would make another account necessary.
- **Agreement for a stated range.** Reuse either account for that result, choosing by effort, available tools or the further construction it makes easier. Preserve the relation that supports the agreement.
- **Complementary uses.** Give each account its question and contribution. When combining their results, establish the compatibility needed at the connection.
- **A consequential unresolved difference.** Keep the conditional answers and the premise or observation that would discriminate them. Continue with an unaffected result, a sufficient bound or the worthwhile inquiry selected for that difference.

Accuracy, reach, computational effort, learning effort and the ability to change the construction can matter differently across uses. Compare the values that can change this choice. If their trade-off is unresolved, C.11 supplies the decision method.

Reopen when the question, premises, interpretation, available operation or relevant evidence changes. B.5.RR helps revise the affected reasoning. Reuse the comparison where its dependencies remain intact.

#### B.5.TC:4.6 - Separate recognition from assurance

Recognize the need from an unresolved disagreement or a choice between accounts. One worked comparison can reveal an omitted premise or a useful complementary answer.

A mathematical equivalence needs a derivation over its domain, a physical prediction its model and observation basis, and an implemented approximation an adequate error account. Use the relevant subject Methods and B.3 for a named assurance claim. Stop at the scope the use needs.

For refinement, check that the proposed model admits a completion and every completion preserves the earlier commitments for the same inquiry. For strict refinement, identify an earlier answer it excludes (B.5.MR). Other grounds can still favor one of two incomparable models.

