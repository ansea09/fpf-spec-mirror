---
chunk_kind: "child"
pattern_id: "C.29.PO"
pattern_title: "Establish What an Order Allows You to Conclude"
section_id: "C.29.PO:5"
section_title: "Archetypal grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.29.PO/C.29.PO__006_archetypal-grounding.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "C.29.PO — Establish What an Order Allows You to Conclude"
  - "C.29.PO:5 — Archetypal grounding"
line_start: 81633
line_end: 81650
dependencies:
  - "A.18"
  - "A.19"
  - "B.5.MR"
  - "C.18.1"
  - "C.28"
  - "C.29"
  - "C.30.STRAT"
  - "E.10"
keywords:
  - "composition scale"
  - "grade"
  - "ladder"
  - "level"
  - "partial order"
  - "rank"
  - "rung"
  - "scale invariance"
  - "scale-free"
  - "scaleless"
---

### C.29.PO:5 - Archetypal grounding

A maintenance lead needs a crew authorized for both isolation and pressure testing. Under the same jurisdiction and conditions, the blue crew is authorized for isolation and flushing, and the green crew for isolation and pressure testing. These are the complete lists. Read x ⪯ y as “y is authorized for every operation x is authorized for”. Blue can flush and green cannot. Green can pressure-test and blue cannot. Neither authorization covers the other, although both list two operations. Could each operation have a threshold on one totally ordered qualification scale (§4.2.3)? Flushing would put blue above green and pressure testing would put green above blue. No single ranking can do both. Keeping the actual sets lets us check each permission directly. The same conflict arises when two grades add electrical testing and leak testing respectively to shared inspection skills and each grade has a crew that lacks the other qualification. The green crew is authorized for both tasks in this job. A third certificate authorizes isolation. Until the lead knows whether it covers pressure testing, it settles only the isolation question. If the contract also specifies the issuer, check who issued the certificate.

**Can the tutor demonstrate the loss?** Four readings have one grade. The tutor must show two from the same instrument, one below 5 and the other at least 5. If the instruments supplied (2, 6) and (3, 7), either pair works. With (2, 3) and (6, 7) the grade still hides a difference, but the tutor cannot show it under this rule (§4.2.3).

Now compare two models of the same valve. The common model permits all four combinations of two seal materials and two opening speeds. One revision fixes only the material and the other only the speed. For the permissible material/speed combinations the common model is an abstraction of both. Each revision admits a completion the other excludes. A fully specified permissible combination can refine both revisions, so one model can have several incomparable abstractions. Now give each material and each speed a code. Write the four allowed pairs explicitly. The notation can be precise while leaving every combination open. Conversely, the words “only the first material is allowed” rule out two pairs. To compare the models, read each expression back as a choice of seals and speeds for the valve. To compare how formally they are written, examine the rules for interpreting those expressions (A.6.3.RT, C.2.3). Counting marks on a drawing settles neither question.

**What changes when we move a function?**

A control team wants to move a control function to another device. Will the operator still get the required response by the promised time? **At the scale of the cabinet**, the controller is one of the cabinet’s components. **At the scale of the installation**, the installed cabinet is a component of the installation. It houses and powers that controller. A wiring list can identify the cabinet and controller even if the overview drawing shows only the cabinet. **At the planning layer**, one function selects a target. At the control layer another function corrects deviations from the target. The planner sets the target for the regulator, and a report of a deviation can travel back. Both functions can run on the same controller. To find which device to change, the team needs the allocation of functions to devices.

“Move correction to the second controller” changes the allocation of a function. The control layer can keep its responsibility. Suppose the second controller is an immediate component of the cabinet and the device deployment scheme assigns that controller to the field tier. Both descriptions locate the controller itself. The function it runs is a member of the control layer. The communications link introduced by this move can still make the old timing argument fail. A physical tier can host several logical layers. Where one function runs across two devices, neither device alone necessarily carries the whole function. If the question is about the **model of the same installation**, one version can leave the delay open and a refinement can select values within the earlier bound. The refinement preserves what every earlier completion had to satisfy under the same interpretation. A delay that used to be possible may now be excluded (B.5.MR §4.2). If a required mode misses the deadline, the engineer can revise the allocation or the link.

The team can also ask about the commissioning **method** as a whole and its submethods, and about the commissioning **work** and its constituent actions on Tuesday. The method may allow two timing tests. A record of Tuesday’s check can establish that one test was performed as part of that job. To say that this action enacted a named method, establish that its execution met that method’s conditions. One action can enact two compatible methods. Deciding which of two exclusive alternatives was used requires evidence that distinguishes them. Changing that assessment neither moves the controller nor changes the model’s level of abstraction. Before adopting the new allocation, check whether the operator will get the response in time in each operating mode the promise covers. A bound covering every allowed delay may settle that question without enumerating every device or test run.

To distinguish a position in an order from its occupants, ask what the order compares and what qualifies for the position. In Pearl’s ladder, the ladder as a whole distinguishes kinds of causal questions. Its interventional rung contains many questions. “What would changing the target do to the average response?” belongs on that rung. To answer it from an operating record, establish how targets were chosen and which other influences on response changed with them. In each passage the familiar noun helps the reader recognize the structure and the verb supplies the claim.

