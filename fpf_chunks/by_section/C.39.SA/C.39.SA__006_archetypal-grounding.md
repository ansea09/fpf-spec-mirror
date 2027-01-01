---
chunk_kind: "child"
pattern_id: "C.39.SA"
pattern_title: "Choose Which Parts and Wholes Matter and What the Model Must Distinguish"
section_id: "C.39.SA:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.39.SA/C.39.SA__006_archetypal-grounding.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.39.SA — Choose Which Parts and Wholes Matter and What the Model Must Distinguish"
  - "C.39.SA:5 — Archetypal Grounding"
line_start: 101853
line_end: 101902
dependencies:
  - "B.1"
  - "B.5.MR"
  - "C.37.MM"
  - "C.39.GA"
  - "C.39.QR"
  - "F.19"
keywords:
---

### C.39.SA:5 - Archetypal Grounding

**Example of choosing what to include in a count.** A cooperative asks how many crates it owns at close of business. Crates in transit between its branches still belong to it. A certified total for that time, covering every owned crate exactly once, settles the question. If the total is assembled from branch returns, count the stock in transit under the cooperative’s ownership rule. Two correct counts on the branches’ shelves can miss it. To combine changes in stock, take disjoint holdings, use the same unit and cover the same interval from opening to close. Count the departure and the corresponding arrival at each handover, including entry to and exit from stock in transit. Every internal handover then contributes equal and opposite changes to the combined holdings. These changes cancel at each regrouping. This is why the same rule can carry from branches to districts and to the cooperative. A crate omitted in transit breaks that reasoning. C.39.WA:4.2 develops the inference across composition scales.

A branch manager has to tell a customer how many crates can be issued at one branch today. The cooperative could own the same total with the crates ready at that branch, at another branch, reserved, or on a vehicle. Preserve location, reservations and availability at the promised time. A reliable count of available stock at that branch can suffice. If a transfer will be needed before collection, follow the relevant transfer work and the stock it makes available. Both inquiries concern the same cooperative. Its ownership question and the branch’s issue question select different composition ranges and model distinctions.

**When you teach the choice.** A guide that supplies both counts can show how to use them. If it promises to teach how to design the explanation for the next order, the reader needs the step the author took first. Identify who owns the stock when ownership is asked about, where and when it must be usable when issue is asked about, and who may choose the means. From that commission derive which totals may be combined, which differences the recipient must retain and what grounds would be sufficient. Comparing the questions helps readers see why the boundary moves. An adequate total can settle either question without identifying a single crate. Apply [§4.1](https://fpf.tools/C.39.SA:4.1) again if the branch must now promise a quantity by a particular time.

#### C.39.SA:5.1 - Where and when do we need another slot?

**Can one extra slot protect two desks?** Two desks can receive up to two simultaneous requests in total, both at either desk. With one slot per desk the common total fits. Two requests restricted to the same desk lack a second slot. If requests from either desk can use both slots, route one request to each slot. This works if routing and return fit the window. Local service would need two slots at each desk. Now reserve each original slot for its own desk. A reserve that can serve either desk adds one slot for each desk considered separately and one for the pair. It covers both possible concentrations because we can assign it after we see where the requests arrive ([§4.2](https://fpf.tools/C.39.SA:4.2)). If we have to dedicate it to one desk before the requests arrive and cannot learn which will need it, the other can still be short.

**Could an early assignment still meet the target?** Suppose both requests always go to the same desk. The first desk gets the pair with probability 0.9 and the second with probability 0.1, independently of our allocation. If we must dedicate the only reserve slot before learning anything about demand, assigning it to the first desk makes the chance of serving both 0.9. No assignment made in advance can do better. This meets a target of at least 90% under that distribution. It still leaves the second desk short whenever the pair arrives there. For an unconditional promise, either let the allocator learn where the demand is while routing is still possible or provide enough local capacity at both desks (§4, step 2).

**Did the desk respond in time?** A lamp comes on for one minute when the response begins. It is on for one tenth of a ten-minute watch. A request arrived at the start. Turning on at minute one or at minute six gives the same average. Only the first meets a two-minute response limit. Under [§4](https://fpf.tools/C.39.SA:4) identify when it lit for this request, or obtain a comparison with the limit that settles the answer directly.

Where did the two minutes come from? Suppose a clerk must finish by minute five and needs three uninterrupted minutes after starting the response. With the clerk and equipment available throughout, the latest start is minute two. A record saying that the response began “within two minutes” of the request can establish that the clerk started in time. You would still need evidence of completion to say when the work actually finished. If the remaining work now takes four minutes, the clerk must start by minute one. The old record alone would also fit a start at minute two. Ask for the start time or a comparison that settles the tighter limit.

#### C.39.SA:5.2 - Did we change the whole or refine the model?

**Could we leave out the circulation unit?** Flow leaving a pump can divide within a circulation unit. At steady flow with constant density and no other routes or losses, the part returning through a bypass reduces what reaches the header. A 12 m³/h discharge with 2 m³/h returning leaves 10 m³/h. Changing the return to 3 m³/h leaves 9 m³/h with the same discharge. Include other paths and units when deriving station output ([A.1.STM §5.1.4](https://fpf.tools/A.1.STM:5.1.4)). A direct measurement can settle outlet flow. To choose the unit to isolate for maintenance one still needs its actual connections.

**Follow one pump through a different assembly.** In an aircraft design, examine the fuel pump, the engine containing it and the aircraft containing the engine. The two composition relations can remain in the same model. Use [§4.3](https://fpf.tools/C.39.SA:4.3) to consider a different question about this same design. A disciplinary model (L2) may permit two suitable pump types. A local standard (L1) can restrict the fleet to one. A plan (L0) may then assign one of two available pumps of that type by serial number. Relative to possible assignments, each step excludes an alternative. For the permitted type alone, the serial number adds no restriction.

What did the crew actually fit? Consult the record for that installation and date. A mismatch could reveal a departure from the plan. Even a match leaves open how the installed system performed. If the question is simply which units fit, the engine interface specification may suffice. If local practice calls for a check of fuel supply before return to service, obtain evidence of that check under the applicable operating conditions.

#### C.39.SA:5.3 - What does each operation have to leave for the next?

**Which work belongs to this acceptance?** An acceptance method can permit sampling. A sampling method may itself require selection of locations. How the resulting observations enter the acceptance decision tells us why those methods belong together. The batch sizes they can handle describe applicability. A specification can restrict sampling even when one person both specifies and takes the sample.

In one acceptance decision the team may rely on an earlier report. Establish which samples were taken for this job and which findings were reused. The decision may enact the acceptance method without any new sampling. Does the new report state the earlier finding as a premise in its own argument? Does it instead direct the reader to the earlier report for an assessment the decision requires? A study can also appear in the references without contributing to the argument. What could you still establish if you lost access to the earlier report? What shows which findings the team actually used for acceptance?

**Can the shop replace the finishing operation?** A pump shaft must turn under load without binding. The replaceable bushing in its support helps locate the shaft. How much clearance will the finished surfaces allow under load? The shop drills the bore and leaves material for reaming. Choose the reamer and feed for that material and the required finish. How much can this operation remove? If a new finishing operation needs a different allowance, revise the diameter after drilling. Then work forward from the finished bore. Do the existing tests and the verified relation between clearance and shaft position still establish that the pump will turn freely under load? If the inference fails, establish what evidence could settle the remaining question (§4.3.1). Arrange a new assembly test if needed for that evidence or required for acceptance ([§4.3](https://fpf.tools/C.39.SA:4.3)).

**Try the range test in [§4.3](https://fpf.tools/C.39.SA:4.3).** A machinist applying an interchangeability rule might reason, “Our shop permits replacement inserts from 1.9 to 2.1 mm thick. The bearing seat accepts 1.8–2.2 mm. Every conforming insert therefore satisfies the thickness condition for this seat.” Widening the permitted range to 1.7–2.3 mm removes the guarantee, although an insert measured at 2.0 mm with an error of at most 0.1 mm still fits as far as thickness is concerned. For both conclusions assume the thickness stays the same in transit. To judge overall fit, establish that the other criteria hold under the conditions of use as well. In that argument, what the shop may supply gives the first set. What the seat accepts gives the second. Checking all permitted thicknesses settles interchangeability on these terms. Measuring one insert can settle whether to use that insert.

**Who chose the question?** A team asks how to select a finishing operation. An author explains why the current one works. An editor recommends the explanation because it is clear and accurate. Which choices were still open when the team ordered the text? Did anyone with authority agree to narrow the question? Which decision actually put the text into use? Compare the order, proposal and decision (§4). The same agent may have made both choices. Even an accurate explanation of the installed process can leave the team unable to choose a replacement.

#### C.39.SA:5.4 - Did the test establish joint performance?

**Equipment.** Two heaters serve separate zones. To keep each zone at its target temperature under steady conditions, the delivered heat must balance its losses. At the target, each loses 1.2 kW to the outside. Assume no other gains or transfers. The heaters deliver 1.6 and 2.4 kW respectively at full output. Each delivers its rated output times its setting from zero to one. The first therefore needs 1.2/1.6 = 0.75 and the second 1.2/2.4 = 0.5.

A single knob sets both to the number on its dial. At 0.75 the second supplies 1.8 kW. No dial position gives both required outputs. Suppose instead that the controller offers one command that sets the first heater to 0.75 and the second to 0.5. That command can suffice if the supply supports both loads together. Independent controls could also deliver that pair. All three designs have the same 4 kW rating. To promise the temperatures all night, check how losses, stored heat, available power and the settings we can reach change through the night ([§4.3.1](https://fpf.tools/C.39.SA:4.3.1)).

**Test method.** The technician must determine whether the installation can hold both zones at their targets under those steady conditions. To test reaching the targets from a colder start, also specify the starting conditions, the time allowed and what happens during warm-up. Separate bench tests could succeed with any of the three control arrangements. Check whether the installed controls can provide the two settings together and whether the supply can sustain both loads. Under the stated assumptions, the single knob with equal settings cannot provide the pair. Where a joint trial is needed and feasible, arrange for both loads together and measure each zone’s response to the available control command or commands.

**Work completed.** The technician’s log lists the right two outputs. Were they simultaneous? If the knob that sets both heaters alike was set first to 0.75 and later to 0.5, both entries could be right even though the heaters never met the two demands together. Conversely, one run with equal settings could also have used independent controls. Inspect the connections and the available adjustments. Recover the zone identities, actual load, commands and intervals. Check that the record shows the two outputs at the same time and the loads and temperatures at which they were obtained. This can establish what happened on that run. A calculation assuming steady heat loss still needs evidence that the losses stayed steady if you want to apply it throughout the run.

**How long must the technician wait for two analyses?** Two jobs each use twenty minutes of one analyst’s time. Starting together with separate analysts they can finish in twenty minutes. In immediate succession they take forty. Both arrangements consume forty analyst minutes. The time to both results depends on the feasible starts and on when both results are available to the technician. Return to [§4.3.1](https://fpf.tools/C.39.SA:4.3.1) if the analysts must share an instrument or if delivery takes time.

