---
chunk_kind: "child"
pattern_id: "A.6.CO.NET"
pattern_title: "Design an Offer Through a Group or Intermediary"
section_id: "A.6.CO.NET:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.CO.NET/A.6.CO.NET__005_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.6.CO.NET — Design an Offer Through a Group or Intermediary"
  - "A.6.CO.NET:4 — Solution"
line_start: 18984
line_end: 19041
dependencies:
  - "A.6.C"
  - "A.6.CO"
  - "B.1.2"
  - "C.32.LCA"
  - "C.32.MWA.PP"
keywords:
  - "Promise Theory"
  - "aggregation"
  - "delegation"
  - "proxy"
  - "substitution"
---

### A.6.CO.NET:4 - Solution

**Who takes the request, who acts, whose work will count?** Trace each possible route in both directions. Find who can start it, who can keep it from running twice and what can still reach the recipient if the assignment changes. Compare the promises the group can support with those already made. If a promise is unsupported, who will restore the means or seek a change of terms?

#### A.6.CO.NET:4.1 - Recover the offer from both sides

Start outside. What does the recipient need to be able to request, choose, check, refuse, change or cancel? Would it suffice that somebody deliver, or does the identity of the provider matter? Who stands behind the result if the performer changes? Distinguish the party that can [undertake something for the group](https://fpf.tools/A.2.8.RT:4.2) from the party able to assign the work.

Start inside as well. For each contribution, who offers it directly to outsiders? Who supplies it only to another member? Try replacing the group by a directory of all the offers already made to this recipient. What could the recipient obtain directly from them? What would the group still have to do to select, combine or stand behind the contributions? Which result depends on that joint work? Which internal commitments, limits on sharing or incompatible uses prevent a service from being offered outside? To discover a new offer, [look for a use of a member’s output](https://fpf.tools/A.6.CO:4.1). Try the output directly and look for a step another member could add to make it useful outside. Check what each would have to [offer and accept](https://fpf.tools/A.6.CO:4.2).

**Where is the choice lost?** Compare what the recipient could select by approaching particular members with what it can select through the group. Can it reach the member, obtain an undertaking and recognise the reply? Conversely, what can the group guarantee by choosing a member after learning something the recipient cannot know in advance?

#### A.6.CO.NET:4.2 - Build a way to reach the service

Find the earliest choice that depends on knowing who is available, acceptable and willing. Where can that knowledge be obtained in time?

* If the requester can choose, supply a way to find and address a suitable member. What keeps that information good until the member can act? If conditions can change, secure the contribution or arrange what to do on refusal.
* If someone else can choose, have that intermediary accept the request, obtain the member's acceptance and follow the result to the end. Is the intermediary promising a result, a choice of supplier, a faithful transfer or only an attempt? Follow the reply and any correction separately. The party able to forward a request may have no means to get a reply back.
* If members can recognise the work locally, let the request reach several of them or let them [find it in the work](https://fpf.tools/A.6.CO.ST:4). Which members might start without knowing another has already acted?

Combine these arrangements if needed. At each transfer establish who can start [without waiting for the result they must help produce](https://fpf.tools/A.6.CO:4.2.1). What does each acknowledgement establish? Where one party translates the order, can the next [act correctly on every meaning still possible](https://fpf.tools/F.9:4.2)? Apply the final recipient's acceptance terms to the actual performer and to any assurance another party could supply. For a claim about what the recipient actually accepted, check the decision or conduct that counts under those terms.

**Can each intermediary make both transfers?** For one request along a finite chain, list the ways each agent can receive, use and pass on the contribution. In each way keep the timing of both transfers, any assurance, waits and how long the input stays usable. Suppose the lists are finite, only neighbours constrain one another and the parties can arrange any sequence of compatible choices.

Keep the last agent’s choices that meet the recipient’s terms. Working backwards, keep an earlier choice exactly when it fits at least one retained choice at the next handover. Each retained choice has a way to finish through such a neighbour. Every way to finish needs one. Starting with an available first choice that survives, follow the matches forwards. Separate matches at each handover could require the same intermediary to work in two incompatible ways. If the sequence cannot be arranged in advance, a shared resource links distant steps or a participant must remain free to choose, [check the courses together](https://fpf.tools/A.6.CO.NET:4.4).

#### A.6.CO.NET:4.3 - One effect, one performer or a choice?

What could happen on one request, allowing for refusals, delays and old copies? Start with the cases the sender cannot distinguish before sending. For each case find all the members who would receive and act on an invitation in time. Separately include those who might still act too late. Check whether two routes or addresses reach the same member. Will a repeated invitation cause a second action?

**Can the sender invite a fixed set?** Suppose each invitation arrives in time. In each case identify the members who would act once if invited. Nobody else acts and the list of invitees does not change these responses. Include the possibility of no willing member if that is allowed. To secure at least one action, choose a permitted list meeting every possible set of willing members. For a finite group, take an uncovered case, try adding a willing member from it and repeat. If the invitations cannot be completed to a permitted list, go back and try the other choices. When all cases are covered, any permitted completion works. To secure exactly one, each intersection must contain exactly one member. This works because the intersection is exactly who will act.

For exactly one in a finite group, start with the case having the fewest willing members. If none is willing, no list works. Otherwise try inviting one of them. Wherever that fills the only place, exclude the others in that case. Continue with the cases still uncovered, going back on a contradiction. After covering the last case, can we complete the list to a permitted one without adding any action? If not, try the next alternative. This is the [same count as for a correction needed once](https://fpf.tools/C.39:4.3.4.12).

If later responses are possible, a deadline matters or invitations influence one another, check the actual sequence of responses to each proposed list. If no fixed list suffices, let an informed party choose, obtain [the missing distinction](https://fpf.tools/C.32.LCA:4.4), or let members claim the work through a common decision before acting. Can a member act on an old claim after a new assignment? A single final result may suffice even where several participants try. Then establish how the recipient can [recognise repeats of this very request](https://fpf.tools/SYSE.26:4.3) and apply the effect only once for as long as copies can still arrive. A single recorded result cannot establish that only one participant acted.

**How much must a dispatcher tell us?** Keep the assumptions about responses to a fixed list. Suppose the requester learns only the dispatcher's timely, reliable message before sending one batch. Agree on one list per possible message. [Cover the dispatcher’s observations](https://fpf.tools/A.6.RO:4.6): for each observation there must be a list that calls exactly one willing member in every case still possible. With one list no new information need pass.

If exactly two members would act if invited, [design lists that separate pairs](https://fpf.tools/C.39.RO:4.6). Each member has a row, each list a column. Mark members to invite with 1 and the others with 0. The dispatcher must be able to name a column where the two willing members’ rows differ. If several pairs still look alike to the dispatcher, the same column must work for them all.

When the dispatcher knows the pair and every pair among n members is possible, ⌈log₂ n⌉ distinct messages suffice and are necessary with unrestricted lists. Give the members distinct binary rows of that length and use a column on which the known pair differs. With fewer columns two rows would have to coincide ([C.39.RO §4.6](https://fpf.tools/C.39.RO:4.6)). With one name allowed per list the minimum is n−1. Offer the names of all but one member. Every pair includes at least one of them, whereas omitting two would leave their pair without a name. To let the requester [choose either member by name](https://fpf.tools/C.32.LCA:4.4), identify the pair: n(n−1)/2 different messages. These are numbers of alternatives, not bits per message.

#### A.6.CO.NET:4.4 - What can the group promise?

For each request the recipient can actually make, collect what could result under this arrangement. Include no response, wrong source and duplicate effects where possible. Keep work still in progress when it could affect the next request. Exclude impossible combinations by checking what participants would do on the **same** course. A shared means can rule out simultaneous successes. The same failure can disable several apparently separate alternatives.

Use [the recipient's choice among requests](https://fpf.tools/B.1.2:4.3). For a guaranteed outcome, find one request with at least one possible course and no course that defeats the result. To leave a specified selection to the recipient, do this separately for every selection it has the right to make. Anything settled before the recipient chooses must support the full selection still open at that point. If it has to choose before it learns which members are available, the chosen request has to work across all those possibilities. Reopen the design at the first point where only an insider could still make the required distinction.

When several requests may arrive together, [test assignments together](https://fpf.tools/C.32.MWA.PP:4.7.1). Which contributions are exclusive and which can be used several times? What can the intermediary itself accept and deliver under the same conditions? To remove a single point of failure, follow each alternative from the first indication of trouble to an accepted result. What [losses would defeat them all](https://fpf.tools/C.32.MWA.TR:4.4)? Change a shared dependency, leave time to switch or provide the needed capability elsewhere.

#### A.6.CO.NET:4.5 - What if we replace a member?

Try the replacement through every connection the other members need. For each affected recipient, use the terms to identify the options owed, including unused ones. Trace actual reliance in the work. Consult the recipient where its answer could settle a remaining question about use or plans. Can it still choose, verify and obtain the same result? Try the reverse substitution too before claiming interchangeability. A change of internal assignment can leave the result intact while invalidating an assurance about who produced it.

Protect the transition as well. Find what the departing member alone can recognise, complete, withdraw or correct. Follow [old requests through the mixed arrangements](https://fpf.tools/C.31.IA:4.1). Can the newcomer rely on the old acceptance or does someone have to agree again? Who remains responsible for earlier work? If the first member sends a result after the second has taken over, establish who can still act on it and what they can recognise about the work already done. Recover an unfinished case [without the former member](https://fpf.tools/C.32.MWA.TR:4.5). If no arrangement works, consider an overlap, completion by the former member, a narrower future offer or new terms. Before others build on a feature unique to the replacement, check which [later changes that would rule out](https://fpf.tools/C.32.MWA.RL:4.2).

**Could we do without the intermediary?** Trace its warning, its power to assign a replacement and the means of doing so separately. Who can still learn enough to act, who may call on a substitute and who can actually supply the work in time? Could the former provider still act too? [Compare the arrangements before the first choice they could change](https://fpf.tools/Library.Reference:1.4.29).

