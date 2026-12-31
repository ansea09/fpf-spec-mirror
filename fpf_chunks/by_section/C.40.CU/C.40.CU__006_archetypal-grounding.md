---
chunk_kind: "child"
pattern_id: "C.40.CU"
pattern_title: "Develop a Useful and Reproducible Use of a Construct"
section_id: "C.40.CU:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.40.CU/C.40.CU__006_archetypal-grounding.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "C.40.CU — Develop a Useful and Reproducible Use of a Construct"
  - "C.40.CU:5 — Archetypal Grounding"
line_start: 105552
line_end: 105603
dependencies:
  - "B.1.5.EW"
  - "B.1.5.RS"
  - "C.11"
  - "C.16.IR"
  - "C.16.MR"
  - "C.16.RM"
  - "C.28.CM"
  - "C.32"
  - "C.38"
  - "C.39.RO"
  - "C.40"
  - "C.40.CD"
keywords:
---

### C.40.CU:5 - Archetypal Grounding

These constructed cases provide their domain facilities and observations as teaching assumptions. They illustrate the reasoning; they are not reports of experiments or evidence of this pattern's effectiveness.

#### C.40.CU:5.1 - From an unexpected detour to a reproducible delivery arrangement

A simulated mobile platform makes a detour in a run that also includes an operator route update and a changed map. The intended use is a fixed delivery task without live route guidance. The immediate question is whether the tested configuration can deliver without that update, not whether it invents new routes.

Apply [§4.3](https://fpf.tools/C.40.CU:4.3). The stipulated sandbox can clone the complete relevant snapshot S: map, controller configuration, learned parameters, cached routes, task and prior interaction state. Both runs start from S with the same assigned route, detectable blockage, sensing rules, pre-update history and observation window T. Later sensor values follow each run's trajectory under the same deterministic environment rules. The map permits a detour. One run receives route R at the selected post-blockage instant; the other receives no route update. There is no other operator input. Documented replay and readout facilities expose channel deliveries, blockage detection and positions.

| Observation by T | Supported conclusion and next use |
| --- | --- |
| Both deliver | The configuration starting from S can complete this task without a live route update. It may still use a route learned or supplied before S. Consider the bounded fixed-task application. |
| Only the updated run delivers | R changes failure into delivery in this matched setting. Retain the helper as a contribution or develop another way. |
| Only the no-update run delivers | R impairs this tested outcome. Inspect its meaning and interaction before retaining it as helpful support. |
| Neither delivers | Neither tested arrangement supplies the result. Another route or intervention remains untested. |
| Parity, channel observation or blockage detection is missing | The intended contrast is unsupported at that condition. Repair it or keep the uncertainty. |

Suppose both deliver. The result supports the fixed-task question. It does not distinguish use of cached state from new route generation. If the receiving use requires unfamiliar-route generation, an additional domain-supported observation or intervention must distinguish those accounts. Deleting a cache without accounting for other stored state would not establish the intended contrast.

Now the developer considers two candidate ways for a corridor delivery application. Way A uses the retained controller state and operating checks. Way B changes the environment: a physical guide supplies the route constraint, removing runtime route selection on that path. Neither is established by the sandbox comparison. Engineering must still realize and qualify the physical arrangement.

For the same load and protected separation, A takes two minutes to prepare per delivery. B takes forty minutes to install and 0.1 minute per delivery to check the guide, route and load. With all other costs equal, B saves 1.9 minutes each time. It repays installation on delivery 22 (§4.4), provided the route stays usable that long.

Suppose the authorized application retains B for a stable hundred-delivery run. The candidate's receiving requirement is delivery within ninety seconds, timed from the start of preflight checks to completed unloading. Under the supplied model, preflight needs six seconds, the guided path is thirty metres, travel speed is 0.5 m/s and loading plus unloading needs twenty seconds. Completion takes 6 + 30/0.5 + 20 = 86 seconds. The conditional deadline result is supported; real operating reliability still requires the relevant engineering evidence.

The whole's operating Method includes preparing and inspecting the guide, confirming route availability and the permitted load, loading, initiating motion, recognizing arrival and unloading. A receiver who can press the start control but cannot recognize a displaced guide lacks a contribution the whole requires. The repair can be teaching that recognition, obtaining a qualified inspection or changing the guide so misplacement is prevented. Return to [§4.6](https://fpf.tools/C.40.CU:4.6) to decide which contribution the receiver will need.

Apply [§4.5](https://fpf.tools/C.40.CU:4.5). Under a seventy-second limit only four seconds remain for handling after preflight and travel. If handling needs ten seconds, travel can take at most 54 seconds, allowing at most 27 metres at the same speed. Engineering must still establish a suitable path or faster handling. No further route-update comparison can supply either.

If later deliveries call for branching routes, establish when the crew or controller can tell which path to take. A route fixed before dispatch may permit advance setup. A choice first possible in motion reopens the route selection that B removed. Success with the guide on the old path leaves the choice in motion untested. The developer can retain the fixed-route use while constructing and qualifying the new branch. This is a change in the encompassing application, not proof that the platform lost a previously established general planning capability.

**Who adapted the service (§4.6)?** The dispatcher saw a closure notice and selected the east branch. The schedule already suggested east for this delivery. The dispatcher could take either branch until the closure. Even a record of the dispatcher reading the notice before choosing leaves open whether it influenced the choice. A time-stamped proposal to take the west branch, followed on receipt of the notice by a message explaining a switch to east because the west branch had closed, would support that explanation. Check who made the proposal and whether the supervisor had already supplied the reason. A different exercise can test whether the dispatcher can find and act on a closure unaided today.

#### C.40.CU:5.2 - Use a worker's response to qualify environmental support

A stipulated deterministic worker reads a payload through an environmental service. For this constructed case, assume its response relation t = a + x/b holds for payloads from 10 through 30 MB under the named service conditions: payload x in MB, nonnegative setup time a in seconds, throughput b in MB/s and observed total time t. Applicability over that range is a supplied teaching premise, not a validation inferred from the two observations below. Fresh comparable requests preserve a and b; there is no caching, compression or retry, and timing resolves the needed difference.

If the receiving use only needs the same 10 MB request within four seconds under these conditions, the stipulated three-second response supplies that bounded answer; identifying throughput adds no necessary result. Now consider the stronger question of whether b is at least 8 MB/s. One response, x=10 and t=3, fits both (a=1, b=5) and (a=2, b=10). The same successful response supports opposite answers. Repeating the identical request under unchanged conditions does not distinguish them.

With setup unchanged, a 20 MB request separates those accounts. Here setup time supplies the common contribution required in [§4.3](https://fpf.tools/C.40.CU:4.3). The extra 10 MB takes two seconds or one second respectively. The time per MB is the extra time divided by 10 MB. Its reciprocal gives the throughput. Subtract the transfer time from the total to recover setup time. A different response can point to another rate. Check the timing uncertainty and the shared setup assumption. No positive finite rate fits a nonpositive exact difference, and the inferred setup must be nonnegative.

Suppose the 20 MB request takes four seconds. The environment supports the throughput threshold under the tested conditions. A proposed use must transfer 30 MB within six seconds. The relation predicts 2 + 30/10 = 5 seconds, so it supplies a conditional application result. It does not establish the same service during contention or in another environment.

Reproduction requires the receiver to know the payload and time meanings, use fresh requests under the shared-condition rule, and recognize when that rule no longer applies. The receiver can obtain the algebra from a tool; understanding why a cached response is unsuitable remains necessary somewhere in the arrangement. A cached reply can omit the transfer whose time the calculation needs. To assess the receiver’s own recognition of this change, look for work in which they had to distinguish the two sources of a reply (§4.6).

Now suppose the application requires the same 30 MB within four seconds. Reaching 8 MB/s alone cannot guarantee that result. Reducing setup from two seconds to one would give four seconds at the same throughput. Increasing throughput to fifteen MB/s would also give four seconds at the old setup. These are candidate ways requiring their own feasible realization, costs and evidence. The problem has moved from interpreting a response to [constructing an adequate arrangement](https://fpf.tools/C.40.CU:4.4).

Keeping x=10 fixed and changing the environment could instead compare the two arrangements' total times. That comparison would not isolate b if setup also changed. Return to [§4.3](https://fpf.tools/C.40.CU:4.3) for a comparison that could separate the contributions.

**Could the worker use a temporary improvement?** Suppose the service offers a single fast period starting somewhere in the first ten seconds, including either endpoint. The worker can read the service state instantly without using capacity. The offer lasts at least six seconds. A transfer started on detection takes four seconds and must finish before the offer ends. Under [§4.2](https://fpf.tools/C.40.CU:4.2) two checks, at seconds 4 and 10, guarantee detection. An offer starting at second 4.1 and lasting six seconds would be detected too late for the transfer. For that promise check at 0, 2, 4, 6, 8 and 10. An offer starting at exactly zero can expire at second 6, so waiting until second 2 for the first check would fail.

