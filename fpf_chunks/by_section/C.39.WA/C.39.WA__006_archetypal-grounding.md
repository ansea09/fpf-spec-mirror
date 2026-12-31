---
chunk_kind: "child"
pattern_id: "C.39.WA"
pattern_title: "Develop an Account of the Whole Subject"
section_id: "C.39.WA:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.39.WA/C.39.WA__006_archetypal-grounding.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.39.WA — Develop an Account of the Whole Subject"
  - "C.39.WA:5 — Archetypal Grounding"
line_start: 100843
line_end: 100900
dependencies:
  - "C.20"
  - "C.39.QR"
  - "C.41"
  - "E.8"
keywords:
---

### C.39.WA:5 - Archetypal Grounding

The following constructed cases expose different transitions in the Method. Their purpose is to make the common operation and its returns inspectable.

#### C.39.WA:5.1 - Mathematics replaced by a multiplication

“2 × 2 = 4” answers a request for that product. An author can draw two rows of two dots and label the first factor ‘rows’ and the second ‘dots per row’. If one dot is added to each row, which factor changes? The editor of a survey of mathematics still needs to explain how construction, proof and the selected branches fit together. The breadth of the survey may still be open. An author teaching explanation design can use the same display for another purpose. With two rows of two, swapping the labels would leave both numbers unchanged. Add one dot to each row and the second factor alone changes under the stated convention. A learner can use that contrast to see which factor counts the dots in a row. Here the author chooses a contrast and revises the explanation. The learner using the picture to multiply has a different task (§4.3).

#### C.39.WA:5.2 - Rebuild an explanation around the conditions of recovery

A technical author is asked to explain how a specified service design can resume within 60 seconds of a primary-server interruption while preserving acknowledged updates. The reader must be able to assess the proposed recovery and revise that assessment when the recovery deadline changes. The available draft describes the primary and backup servers and reports a successful backup start-up test.

The author first orders the account by server. That leaves two questions open. How do the acknowledged updates reach the new writer? When may clients resume? In this design the primary acknowledges an update only after the backup has stored its log entry. That log survives the specified interruption and remains accessible to the backup. The old writer loses authority before the backup receives it. The client route opens only after the new writer has restored all acknowledged updates. The author can now organize the account around state preservation, transfer of authority and usable service.

Explain why those conditions need to hold together. A running server could lack an update or lack authority to write. Keep the start-up test as evidence of start-up. Trace acknowledged updates through the surviving log to the restored state, and the right to write through the transfer of authority to the new writer.

The author then develops the timing paragraph from the same dependencies. In this constructed design the bounds cover successive elapsed intervals: at most 8 seconds from interruption to detection, 12 more until authority has transferred, 15 more until restoration is complete, and 5 more until clients can use the route. These intervals include waits and handovers between the milestones. Adding their bounds covers the entire interruption and gives at most 40 seconds. The text attaches the conclusion to that order and to the replication, authority and timing premises. A reviewer can now follow both questions in the commission: what preserves the acknowledged updates, and what supports the recovery bound. These premises support the bounds for the specified design. An account of recovery at an actual installation would need evidence about that installation and the event in question.

Now the author is asked whether the service can guarantee recovery within 30 seconds. The 40-second bound leaves that question open. With the other bounds unchanged, it would suffice to allow at most 30 − 8 − 12 − 5 = 5 seconds from the transfer of authority to the end of restoration. The designers propose keeping the backup warm with continuous computing resources and state maintenance. The last update acknowledged before the interruption may still need to be applied. Its log entry has already reached the backup. In the revised design, at most 4 seconds elapse from completion of the authority transfer until the new writer has restored all outstanding acknowledged updates from the surviving log, including any wait. The designers confirm that maintaining the warm state uses separate resources and leaves the other bounds and the rule for opening the route intact. The proposed design therefore gives a bound of 8 + 12 + 4 + 5 = 29 seconds. If the backup cannot be kept warm, the original bounds alone still leave the question open. The designers could find another way to save time. Even without changing the design, they might be able to prove a tighter bound on total time if the longest delays cannot occur together.

**What could pass the appraisal?** Suppose every exercise supplies the four intervals, confirms coverage and asks whether their sum meets a deadline. A guide teaching addition and comparison could pass. Instead start from the design, the interruption and an update acknowledged just before it. Can someone following the guide identify the events that allow clients to write again, derive what preserves that update and revise the assessment for a tighter deadline? Trace each step to what the guide explains or assumes. In an exercise leave the events and grounds for the reader to find (§4.5). Now the client wants to see that update on the first read after recovery. Does the read go to the restored writer? An intact log and a recovered writer leave that answer open. If reads can go to other replicas, find out when they catch up or what keeps the client off a stale replica. Reconsider the time bound if opening the route has to wait.

The revision follows the account's organizing grounds. It changes the premises, connection and qualified claim that depend on restoration, while preserving the still-supported contributions. This is the author's construction the reader can reuse when another whole-subject account consists of accurate component descriptions with its decisive relations missing.

#### C.39.WA:5.3 - Build a disciplinary account through knowledge and practice

An author is preparing the common entry to an operations-management guide. Its reader needs to choose and revise ways of obtaining continuing production or service under competing demands and changing conditions. The supplied chapters explain admission of work, capacity allocation, development of operating methods and review of results. The initial entry groups them by department. That arrangement helps locate a chapter but leaves the reader to discover why a finding in one chapter changes work in another.

The author recovers the field question and reads the knowledge–practice connections in OPS.Reference:1.1–1.6. Two different grounds in the source guide the author's construction. With a consistently identified work population, opening unfinished work plus entries minus exits gives closing unfinished work. A completion forecast additionally depends on premises about capacity, work mix, variability and dependencies. The author uses this difference to construct the entry's organizing explanation: operating knowledge both constrains the arrangement and supplies revisable grounds for anticipating its results; performed work can reveal errors in the account, failed premises or a need for a different Method.

This explanation reorganizes the connections among the four chapters. Admission and allocation now return a jointly supportable arrangement. Review compares its predicted and observed consequences, identifies which ground is affected, and returns that question either to the operating account, to provision or to development of the Method. The author writes the reasons for those different returns alongside the connection. An arithmetic discrepancy requires recovering the event account; a defeated forecast premise requires revising the forecast or arrangement. The shared field question holds these contributions together while their different grounds explain why they remain distinct Methods.

To check whether this connection is available in the guide, the reviewer follows a supplied report of growing unfinished work. The report counts only items awaiting technicians and explains delay by technician capacity. Completion also requires specialist approval. The author recovers that omitted transition and revises the account's work population and exit condition. The guide's diagnosis paragraph now explains how more technician output can increase the approval queue, and directs the reader to establish the approval contribution or revise admission. These details are needed to show the author's repair: changing the represented operating unit changes the explanation and the Method choice together.

A second supplied situation concerns readiness for an unknown future incident. The initial entry treats every operating result as an item that can be completed and stored. The author discovers that this common assumption cannot organize the readiness chapters: the required capability must remain available during the covered interval. The entry is revised to explain the relation between receiving result, operating unit and commitment. Its production branch follows completed items; its readiness branch follows maintained availability. Both branches ask what can be provided from the same staff and equipment in time. An idle team may be supplying the very readiness that was promised. Counting only completed items would lose that contribution.

The completed entry contains that field explanation and the connections at the four chapter entrances. The reviewer reads those connections against the original commission, including how a changed knowledge claim returns to practice and how a practice finding revises knowledge. The guide now supplies the joins that its departmental outline had left to the reader. Further chapters receive their own place through the same field question and their knowledge–practice relations.

**Did the planner select the model?** Return to admission and allocation (§4.2). Each of two stores closed yesterday with ten unreserved crates. They still hold them this morning. Twenty is the right total. Can the second store receive six more from the first by noon? The only timely run has room for either eight crates or four. Both schedules fit the total. If stock and space on that run are the only limits, the answer turns on how much space is free. A confirmed reservation for six on that run could settle this order. It would leave tomorrow’s capacity open.

The stock figures fit both schedules. A sufficient explanation must therefore show how to check the transfer, obtain independent assurance or leave the answer open. An exercise that supplies the capacity of the timely run and says to compare it with six can test the comparison. It has already selected the decisive distinction. For the planner’s actual choice, look for the records consulted and grounds used before any hint. If this remains important and unknown, offer another order and the ordinary records. Observe what the planner consults before asking for the grounds (§4.3).

Now suppose the stores ask whether the measuring instrument dispatched last week reached the second store. A reliable unique identifier on both records ties them to the same instrument. What caused the second store to enter it? A clerk may have copied the shipping notice. Check whether the clerk or scanner read the identifier on the instrument at receipt. Without evidence of arrival, leave delivery open. A matching type alone would also fit a replacement. Translating the certificate can give another reader access to the finding while the instrument stays at the store. Establish what moved from evidence about that transfer (§4.3).

#### C.39.WA:5.4 - Organize a theoretical account by the questions its structures answer

A mathematics author is commissioned to explain finite-dimensional linear maps to readers who can solve elementary linear equations. The account must connect maps, equations and matrix calculations so that readers can reason about existence and uniqueness of solutions. This scope is part of the commission. The available notes define a map, introduce a matrix, and then present successful calculations in that order.

The author recovers what must be explained before choosing a more elaborate calculation. Two questions organize the subject: which outputs can a map attain, and which inputs it treats alike? In the standard theory, the image answers the first question. Linearity gives the second a common construction: $T(x)=T(y)$ exactly when $x-y$ lies in the kernel. Consequently, $T(x)=b$ is solvable exactly when $b$ belongs to the image. Given a solution $x_0$, the solutions are precisely $x_0+k$ with $k$ in the kernel. Thus a solvable equation has a unique solution exactly when the kernel contains only zero. The [UCL account of linear maps](https://www.homepages.ucl.ac.uk/~ucahmto/0007_2021/3-3-linear-maps.html) supplies the definitions and structural grounds.

These relations give the author a reason to change the exposition. The new opening states the two questions and derives their connection through linearity. The kernel and image definitions now help answer those questions. A solved equation is placed after the solution-set construction, so the reader can see which features of that calculation arise from the common relation. For the matrix section ask what values would suffice to recover the map on every input. Expand the input in the chosen basis. By linearity its image is the same combination of the images of those basis vectors. Write their coordinates in the output basis as successive columns. Multiplying by the input coordinates now gives the output coordinates. For a specified output, use its coordinates in that same output basis as the right side of the equations. Read each solution as coefficients in the input basis. A change of basis can change the matrix while retaining the map and the two structural questions.

The reviewer then examines a transition the draft had left implicit: the claim that a map reaches every output. Take two maps with the same input space $\mathbb{R}^2$ and formula $T(x,y)=(x,0)$ and vary only the codomain. With codomain $\mathbb{R}^2$, some outputs are unattainable; with the first coordinate axis as codomain, each allowed output $(a,0)$ is the image of $(a,0)$. The formula alone leaves this judgement underdetermined. The author repairs the general explanation by including the declared codomain in the attainable-output question, and updates the affected statements and examples. The kernel argument remains valid. This local finding has changed the common account and selected its dependent revisions.

The reviewer returns to the commissioned use. Existence is explained through image membership; freedom among solutions through the kernel; matrix computation through the chosen representation. The text now gives their connecting grounds before asking the reader to interpret particular calculations. These grounds also let the author select useful contrasts: a different codomain tests the scope of the attainable-output claim, whereas changing only a matrix entry may exercise the same calculation again.

Here the whole account is organized by mathematical structures and justified implications. The author obtained that organization from the questions and theory, used it to choose and arrange the parts, then revised it when a judgement exposed a missing participant.

