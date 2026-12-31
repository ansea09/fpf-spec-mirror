---
chunk_kind: "child"
pattern_id: "C.36.RP"
pattern_title: "Sustain and Renew Shared Ways of Working"
section_id: "C.36.RP:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.36.RP/C.36.RP__006_archetypal-grounding.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.36.RP — Sustain and Renew Shared Ways of Working"
  - "C.36.RP:5 — Archetypal Grounding"
line_start: 114127
line_end: 114184
dependencies:
  - "B.5.MPC"
  - "B.5.RA"
  - "B.5.RC"
  - "C.18"
  - "C.19"
  - "C.2.8"
  - "C.36"
  - "C.39.INV"
  - "C.40"
  - "E.10.INT"
  - "E.23.CAE"
  - "E.23.CDI"
keywords:
---

### C.36.RP:5 - Archetypal Grounding

#### C.36.RP:5.1 - A replacement sensor and a changed interpretation

The following is a constructed laboratory case. A group infers position `q` from a sensor indication `r` under a linear working account. The earlier device has reference readings `q=0, r=2` and `q=1, r=5`. They give `r=3q+2`, so indication 14 corresponds to position 4.

A replacement device has available reference readings `q=0, r=4` and `q=2, r=10`. A saved notebook still returns 4 for indication 14. The group needs the method that relates a device's indication to position.

The engineer asks, “Relate this indication to position for the replacement device.” That gives the provider the use without prescribing the instrument model ([§4.2](https://fpf.tools/C.36.RP:4.2)). The missing contribution is the replacement device's relation. A technician supplies its reference readings and conditions. An AI obtains the slope `(10-4)/(2-0)=3` and intercept 4. An engineer connects the resulting equation `r=3q+4` to the device and infers `q=(14-4)/3=10/3`. The saved answer changes because the physical interpretation changed. The group can obtain the algebra elsewhere while keeping the ability to spot a wrong interpretation with the engineer ([§4.3](https://fpf.tools/C.36.RP:4.3)).

The group retains the two-point construction with its device and reference meanings and an obtainable way to perform each contribution. The technician need not derive every formula independently; the receiving engineer needs to recognize which device and account the formula concerns. The linear relation is a working assumption: two points determine its coefficients but leave empirical adequacy across a wider range open.

**The technician is leaving before the next replacement arrives.** We can prepare the calculation now. Where could the crew get both reference readings later? The calculation needs two distinct known positions paired with readings on that device under the same conditions. Suppose the installation already takes the mechanism to two independently known positions. Have the crew capture the reading at each, together with the position and device identity. If the readings differ and the linear account still applies, the crew can recover the position from the indication. Repeating a reading at just one position cannot determine both slope and intercept. With only one reference, arrange a second or obtain a nonzero slope independently. If distinct positions actually give the same reading under the linear account, no inverse exists. Check the device and the account before relying on that indication.

Suppose instead that a trained fitter must set two mechanical stops to fix the reference positions for each installation. The technician can do that today. After she leaves, only the two maintenance crews will have access to the stops. Either could learn to set them from the technician. Neither has another way to learn. The engineers can already do the calculation. Both crews could miss out on training without spoiling today's result. Can we leave out either one? Yes. Can we leave out both? No. Ask the technician to teach one crew and have that crew set the stops while the technician can still help. Check that it can do so unaided on another installation. This works if that crew can attend every time.

A later question about another range can use that retained construction to ask where the linear account is usable or what further account is needed. The current case finishes at the interpreted conditional position result; a new inquiry depends on the use that needs it.

#### C.36.RP:5.2 - Retain a rhythmic operation

In this constructed case, an ensemble uses an eight-pulse cycle with onsets at 0, 3 and 6. New participants can copy the recording. The next arrangement requires shifting each onset position by `+2 modulo 8`.

Adding two modulo eight gives 2, 5 and 0, or the ordered onset set 0, 2, 5. The operation depends on knowing the cycle, what an onset position means and how positions wrap at its end. Retaining those meanings lets a contributor produce the changed phrase.

One musician demonstrates both phrases while counting the cycle. If the ensemble's commission is to perform the supplied arrangement, the musicians may use the marked parts and count together. A rehearsal can establish that result. If a musician is to arrange future rotations, give that musician a new offset and the original phrase. Leave them to determine the new onsets using the support the ensemble normally provides. Their calculation and its use in the changed phrase can show that they applied the rotation to the new offset. A performance of the already demonstrated phrase can leave that question open.

The new phrase can become material for another variation. That continuation uses the operation and its means of performance. A claim about which phrase listeners find interesting adds the listener and musical-use question through E.10.INT. Suppose the group keeps just a loop of each phrase. To compare two offsets that may suffice. To find out who can move the entry to meet another player's cue and keep the cyclic intervals, leave the cue time open and give players a way to count the pulse. Before discarding the counting exercise, ask how else they could try that variation ([§4.1](https://fpf.tools/C.36.RP:4.1), [4.4](https://fpf.tools/C.36.RP:4.4)).

#### C.36.RP:5.3 - Learn a strategy discovered by AI

In [Brinkmann et al., Figs. 2b and 3](https://www.nature.com/articles/s41467-026-76113-2.pdf#page=3), learners in generations 1–4 tried two networks on their own. They then chose a demonstrator from five randomly selected players of the previous generation, using the players’ average scores. They watched and repeated the moves, then tried the problem themselves. They recorded solutions on other networks for the next generation.

In this task, scoring above 2,000 required accepting early losses for larger gains. Compare the best player’s **average** score in each generation. In nine of the fifteen populations that started with machines among the players, the best human player’s average exceeded 2,000 in every subsequent human generation. In the other six, it did so only temporarily. An average above the limit requires at least one performance above it. A lower average can conceal one.

At least one player in every successor group in the nine populations thus took early losses on a high-scoring run. To investigate deliberate use, compare the player’s choices where accepting a loss could and could not open a later gain, if those cases are available. Look for that player’s own explanation too. Figure 4c gives the proportion of human players whose written strategies after social learning mentioned deliberately accepting losses. The researchers kept those statements for analysis. Players in the next generation could see the moves their chosen demonstrator had made. A group share cannot identify the reason for a particular move. Was the way of playing passed along the entire chain? The authors report an independent discovery in a human-only population. To investigate descent, use the recorded links as well as the scores. Do the moves or scores establish that the learner already used the strategy in either initial trial? If so, the demonstration could have refined it but not introduced it. Otherwise, independent discovery remains possible. Did a player who used that strategy also demonstrate it to the next learner? When a different player taught it, how did that player obtain it ([§4.5](https://fpf.tools/C.36.RP:4.5))?

#### C.36.RP:5.4 - Who can start and who will keep the drawings usable?

Two workshops have agreed on a drawing convention. Each will start using it only if the other can exchange the new drawings that day. With no further conditions, neither can move first but they can switch together. Now add a requirement: the second shop needs instruction from someone who has used the convention on a job. Only the first shop can teach it without outside help, after a day’s use.

**Help one shop.** With the added requirement, none of the partners available can give the instruction before the first shop starts. So neither shop can start alone and the second cannot start with the first ([§4.6](https://fpf.tools/C.36.RP:4.6)). A visiting fitter can equip either shop to start on its own, one visit per team. With the first shop equipped, the second can join the next day. With the second equipped, the first can exchange drawings with it the next day. Either choice gets both started.

**Keep them working.** Both shops can go on producing drawings, but before the next order they will need a fresh reference drawing. The first reference lasts through both changes. A new one is due each week. Neither shop can prepare another. A standards group can prepare one each week once trained. Suppose it has no other way to learn and needs a separate visit before the fitter leaves. The two shops without that group cannot sustain the work. The group alone cannot supply its contribution without an initial visit. The fitter must start it as well. Two visits suffice if the fitter has time for both, the group starts in time and the drawing reaches both shops before it is needed. This additional visit follows from the renewal requirement. The group supplies the reference, not the instruction the second shop needed to switch.

If the fitter could instead teach the first shop to prepare the reference as part of its visit there, the way a shop starts would change what it can renew. Compare the two offers anew. The shortcut in [§4.6](https://fpf.tools/C.36.RP:4.6) assumed the same renewal conditions however the team started.

#### C.36.RP:5.5 - Who chose the work that revealed the opportunity?

**Notice a use.** A unit has put aside a tool because nobody could use it on current work. Five earlier projects stopped for lack of the operation it performs. The newcomers can inspect all the abandoned work, including the reasons for stopping. No one asks them to reopen anything. Before suggesting a comparison, see what they bring back. The newcomers retrieve their own abandoned project, try the tool on it and find that they can now finish the job. That is evidence of finding a use. Telling them to look for stalled projects would already have suggested where to look.

**Find two requests.** Give another group a different task. They know what the tool does and why each project stopped. Two owners of different projects have asked to reopen work stalled for lack of that operation. The newcomers must identify the two projects by inquiry and ask the owners what a trial would need to establish. The organiser knows who applied. Before making inquiries, the newcomers have no way to narrow the five down.

The organiser invites the newcomers to reconsider a selection of projects and says that both requests concern projects on the list. The organiser does not say which. Only two of the five are on it. All the other projects on the list stalled for different reasons. This identifies the pair. Without the selection all five would still be candidates. If only two projects in the whole unit had ever lacked the operation, the description of the requests alone would have identified the pair. Withdrawing the list would then change nothing ([§4.6.1](https://fpf.tools/C.36.RP:4.6.1)).

**Arrange the next invitation.** Give a different group the same task without the selection. Taking back the list from the group that saw it cannot make them forget the answer. After finding the two projects by inquiry, the newcomers offer each owner a comparison on open material and invite corrections. One owner shows where the tool would have to handle a different input and allows the newcomers to test that operation on a fresh job. That invitation secures one trial. If it also costs the unit its last introduction and for each further trial the group will need another introduction through the organiser, the next teacher still needs the organiser or a replacement. If instead a successful trial earns another introduction, check that the terms, deadlines and consent allow each promised handover. Ask who could arrange a meeting after an unsuccessful trial as well.

**What did the teachers learn to do?** A recording of how the two projects were found might let a teacher show the contrast without having to devise it. Keep the first transfer fixed and vary what comparable newcomers receive. That comparison concerns the help. To find what preparing teachers adds, compare preparations on the same terms but let teachers find the projects and devise the lesson. A benefit achieved by choosing better material belongs in that total once. If each tradition teaches only from its own material, we cannot separate the two contributions from that difference alone ([§4.6](https://fpf.tools/C.36.RP:4.6)).

