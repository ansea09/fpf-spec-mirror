---
chunk_kind: "child"
pattern_id: "C.37.MM.IE"
pattern_title: "Design Independent Edits through Related Views"
section_id: "C.37.MM.IE:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.37.MM.IE/C.37.MM.IE__005_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.37.MM.IE — Design Independent Edits through Related Views"
  - "C.37.MM.IE:4 — Solution"
line_start: 97483
line_end: 97570
dependencies:
  - "B.5.MR"
  - "C.36.RP"
  - "C.37.MM"
  - "C.39"
keywords:
---

### C.37.MM.IE:4 - Solution

*Which settings can I change independently? → What else should change with them? → What must come back when I restore the settings? → Which edits will still let me do that next time? → What must the editor remember?*

#### C.37.MM.IE:4.1 - What must come back?

Start with one request. Trace each displayed value it could affect back to the decision, calculation or observation that supplied it. Try asking for one value to change while another stays put. Check who is entitled to choose each and which combinations the work requires. Separate independent choices from the values calculated from them and details left open by the edit. A **setting** is the value selected for one such choice. Read the choices in a fixed order from each source model. Call the list its **settings**. A request selects a value for one choice. The editor must return a definite source model. Read it back. The requested value must appear and every other independent choice must keep its value. Recalculate dependent fields.

Establish which source changes are permitted for each request, including a request for the current value. If reselection must leave the source unchanged, allow only that result. Respect prescribed edits. Retain the information, authority and means needed to do the work. Check that changing the source model is within the editor’s power. Acting on what the model describes is a separate undertaking.

Compare any two finite sequences from the **same start** that end at the same settings. Include doing nothing. Ask what ought to agree:

* **The source itself**, including what no view displays. With just the current source and the request, use §4.2. If a separate record can guide the edits, use §§4.3–4.4 with the identity of the source itself as the required entry at every destination.
* **Exactly the same opportunities for work** at those settings. Identify who or what will need the result and what counts as the same opportunity for each. Compare the two destinations at the same settings. Take an action available at the first and try to complete it with the material, permissions and time available at the second. For a return to the starting settings include the unchanged source in this comparison. Repeat in the other direction to find any new choices. Check each opportunity the agreement covers, including any the user has yet to exercise. Include the ability to [revise a parent](https://fpf.tools/C.40:4.12.1), challenge a translation or reopen a decision when required. If the work calls for the original evidence, can you still produce it? Preserving [all guaranteed answers](https://fpf.tools/C.39:4.3.5) can still cost someone a choice. Use §§4.3–4.4.

Use a finite number of choices. Any admitted model can be the start. There is at least one such model. At each turn the users can select any value for any one choice. The editor knows the current model and request. The same rules apply throughout. Nothing else changes between turns. Keep a [history of trials](https://fpf.tools/C.39:4.3.4.3) outside the source if it need not be restored.

Can the settings [combine freely](https://fpf.tools/C.31:4.1.1)? Asking for each in turn must reach any list. A missing combination defeats both promises. A source for every list still leaves the problem of reaching it by permitted edits. What if users need only the freedom to edit again? Under the conditions above, check that every request at every model has a permitted reply with the right settings. This is necessary since any model can be the start. This suffices to leave a reply possible after any finite sequence of permitted replies. Each leaves an admitted model where the same test holds. To run the editor, show how to find and apply one such reply in time. For a finite list of models and requests with known permissions, choose and store one allowed reply for each pair. Two paths back to the same settings could still leave different work possible.

#### C.37.MM.IE:4.2 - Recover the very same source

**If you already have an editor**, check the following laws from every model, in addition to reading back the settings. The editor here uses only the current model and request.

1. Selecting the current value leaves the source unchanged.
2. Setting one choice twice has the effect of setting it directly to the second value.
3. For any two different choices, setting them in either order gives the same source.

The promise requires these comparisons because the final settings agree. Conversely, exchange adjacent requests on different choices until each choice has its own run. Keep only its last request. Insert selections of the initial values for untouched choices. Every sequence is now equivalent to setting all choices once in a fixed order. Only the start and final settings matter.

**Can the authors supply their commands independently?** Suppose each author supplies the rule for setting one choice. They may install any combination of the offered rules, then keep those rules throughout the edits. The rules use only the current model and the request. Check that every offered rule always makes a permitted edit with the right settings and passes tests 1 and 2. Apply test 3 to each pair of rules for different choices. If every author offers at least one rule, these tests are necessary since each rule and each such pair could be installed. They suffice because every installation now meets all three laws. What if editors can [switch rules between edits](https://fpf.tools/C.37.MM.IE:4.3)?

**To construct an editor**, choose one complete list of settings as a reference. Imagine switching a model to that list. Call the result its partner. Switching back must restore the model, by comparison with doing nothing. Starting at the reference and switching out and back proves the converse. Thus at every list the models must pair one to one with the reference models. Each edit must leave the partner unchanged. Switching to the reference after the edit must give the same source model as switching there directly. This follows by comparing the two paths from the same start.

For finite sets, start a group at each reference model. Give it one member at every other list, using every model exactly once. With unrestricted edits, equal counts at every list suffice: match by position in any fixed ordering at each list. With restrictions, try the following.

* Keep the results of prescribed edits with their sources. Reject a group with two different models at the same list.
* Between members whose lists differ in just one choice require the corresponding edit **both ways**. Require permission to leave the source unchanged on reselection.
* Fill the groups, trying unused models at the missing lists. If a link fails or a group cannot be filled, reconsider earlier placements. If every arrangement fails, no such editor exists. [Why can reversible links fail together?](https://fpf.tools/C.37.MM.IE:5.1)

On a request use the member of the same group at the new settings. No trip through the reference is necessary. The group never changes, so its unique member at the final settings gives the promised result. A failure can prompt you to retain a dormant alternative in the source, [branch](https://fpf.tools/C.40:4.7) or negotiate a narrower promise.

#### C.37.MM.IE:4.3 - Preserve the work after any further revision

Suppose there are finitely many source models, choices and values. Which opportunities for work does each model give each participant? Account for rights, capabilities and deadlines. If several tasks must remain possible together, check them together. The editor may see more than the participant who must act. Hold fixed what that participant can tell in time. Is there a permitted way to proceed that works across all the models still possible for them? [Check later choices](https://fpf.tools/NOT.5:4.4) with what they can learn by then. The test below assumes we can now specify the opportunities at each model. If they depend on which replies the editor will give, test the editing procedure and the way the participants do the work together. The record considered below guides the editor alone. If someone uses it to do the work, include its contribution in the model.

**What would you have to promise at the start?** Draw up a table with one row for each complete list of settings. At the initial settings enter the starting model’s full set of opportunities within the agreed scope. For each other row try each distinct set offered by a model at those settings. Check that the required work is possible in every row where it is due. If a start comes with further restrictions on its table, count it as covered only by a table meeting those restrictions. Different starts can require different tables.

A successful editor determines such a table at the start. Request all the settings in a row to find its entry. Every other route there must give the same opportunities. After any first edit, all rows are still within reach. Prepending that edit to the requests for a row makes no difference to the promised entry. Thus **a change can alter the work available now but must preserve the entire table for later**.

**Can the next editor choose afresh?** Suppose every model can be a start. For each model and request, anyone taking over can use any reply on offer there, however we reached that model. No separate record guides the edits. Check first that every request has a reply and every reply meets the terms of the edit. Join each model to every model any offered reply can produce, including replies that change the settings. Follow links in either direction to form groups. Within each group, compare the opportunities at each list of settings. They must agree wherever the settings agree. For exact restoration require just one source model there.

Why check even a link that works only one way? From either end we can ask for any list of settings. Every continuation from the destination is also possible after taking that step from the origin. So if the promise holds, the tables at both ends must be identical. This equality carries along the links in either direction. Conversely, edits never leave their group. Agreement there gives the promised return for every sequence. Check any further restrictions on each start’s table as well. To design **one** editor that can choose its replies, use the following less restrictive tests.

**Can the model itself tell the editor enough?** For each model choose a table that covers it as a start and matches the opportunities at its own settings. For every request from every model, find a permitted result with the requested settings and the same table. Try other assignments if a request fails. If successful, fix one such reply for each model and request. Each reply preserves the table, which proves sufficiency through any number of edits. Conversely, an editor using just the current model and request must make the same future choices there however it got there. Its tables give just such an assignment.

**Would keeping a record help?** For each candidate table list all models that agree with the entry for their own settings. Remove any model from which some request has no permitted result at the required settings still on the list. Repeat until no further removal is possible.

* For each starting model, check whether it remains on the list of at least one table admissible for that start. If any starting model fails this test, even keeping the full history cannot help. From any start, all models a successful editor could reach fit the start’s table. Each request at any such model has a reply within that reach. There could be no first removal of one of those models.
* Otherwise, for each start choose an admissible table whose surviving list still contains the starting model. Keep its identity and always choose an allowed reply on its list. This gives a working editor. Before storing the whole table identity, ask how much the current model already tells you (§4.4).

See [§5.2](https://fpf.tools/C.37.MM.IE:5.2) for the difference between a lost source and a lost choice of work.

#### C.37.MM.IE:4.4 - How many values must the editor remember?

Suppose you can initialise a mark from the starting model, read it with the current model and rewrite it at each edit. The editor has no other memory. Marks do not change the permitted edits or the opportunities. One possible value means no extra information.

For each table retain a subset of its surviving list, possibly empty. Each start must belong to at least one retained subset for a table admissible at that start. In each retained subset, every request at every member must have at least one permitted reply at the required settings **within that subset**. Recheck this after any pruning.

Count the retained tables at each model. Take the largest count. **Minimise that largest count** over the covers that pass both tests. For small designs try the possible subsets, discarding any that fail the reply test before combining them. If the storage limit is fixed, stop a trial as soon as one model exceeds that limit or a still uncovered start has no remaining candidate.

**Why this is enough.** Number the retained tables separately at each model. At the start choose one covering table and store its local number. Read the number at the current model to recover the table. Give a reply within its subset and write the number of the same table **at the new model**. The largest count supplies enough numbers. One number may denote different tables at different models. Through a run keep the table, changing its number when necessary.

**Why fewer values cannot work.** Take any working editor. Collect, for each starting table, the models it can reach from the starts with that table. These subsets cover the starts and pass the reply test. Two different tables reaching the same model need different marks there. Otherwise ask for a row on which they differ. From the same model and mark, the same sequence of requests gets the same replies, so the editor would have to supply two different sets of opportunities with one result. Hence no editor can use fewer values than the minimum above.

The largest surviving lists answer whether a record can suffice. Counting their overlaps can overstate the memory needed. See [§5.3](https://fpf.tools/C.37.MM.IE:5.3).

**For exact restoration with unrestricted edits there is a shortcut.** Suppose the only requirements are to read back the settings correctly and to recover exactly the same source at the same settings from each start. For finitely many sources, let the largest number of sources at any one list of settings be M and the smallest be m, with m positive. The least number of mark values is M divided by m, rounded up. Here the editor chooses the initial mark for each source. If instead every pair of source and mark can be a start and must itself be restored, apply §4.2 to those pairs.

Start all M sources at the most populous list and ask for the least populous one. The m possible destinations, together with their marks, must distinguish the M starts, since requesting the original settings must recover each of them. Conversely, prepare M tables. At each list distribute its sources among the M tables as evenly as possible, one source per table, cycling through all the sources there. This represents every start. A source at a list with n models appears in at most M divided by n tables, rounded up. The editor can move to the prescribed source in the same table on every request. The local numbering above therefore attains the bound. See [§5.2](https://fpf.tools/C.37.MM.IE:5.2).

#### C.37.MM.IE:4.5 - Which promise or means should change?

Find the first blocked request, forced disagreement or loss of a needed distinction. Would authority to change another part of the source remove it? Would a separate version cost less than carrying the distinction through every edit? Try the revised conditions across the whole design. Compare the cost of [keeping starting materials](https://fpf.tools/C.40:4.12), the right to retain them and the time to find and execute a reply.

**How fast can I edit with this much memory?** In a finite design suppose the current source, request and new source fix the entire response time, including the choice of reply and any change of mark. Try the distinct times as limits, shortest first. At each limit discard slower replies and test §§4.3–4.4 with the available memory. Exactly the replies meeting the limit remain, so the first success gives the least possible worst-case time. If all limits fail, the editor needs different means or a changed promise. If times depend on mark values, compare actual transitions between model and mark pairs, including the numbering.

If the editor cannot see which model it has, local numbers alone may be unreadable. Choose [one instruction that works for every source the editor cannot yet distinguish](https://fpf.tools/C.39:4.3.4.17). Allow for every possible outcome. What can the editor observe by the time it updates its memory? For each observation, including no visible change, find a mark that covers all possibilities still consistent with the evidence then available. Check that the same procedure works for every permitted continuation. If only some later settings are available, a request that would distinguish two tables may be impossible. Establish the needed distinctions again for the permitted continuations. When a trial is meant to [teach us to change the next model](https://fpf.tools/C.39.SMS:4.6), ask which effects of the trial ought to persist.

