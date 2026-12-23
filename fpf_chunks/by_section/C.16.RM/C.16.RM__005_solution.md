---
chunk_kind: "child"
pattern_id: "C.16.RM"
pattern_title: "Repair a Measurement Model or Arrangement"
section_id: "C.16.RM:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.16.RM/C.16.RM__005_solution.md"
commit_sha: "760d0c01aff92ffc95d8926d197f55f120b5b4d2"
heading_path:
  - "C.16.RM — Repair a Measurement Model or Arrangement"
  - "C.16.RM:4 — Solution"
line_start: 63137
line_end: 63217
dependencies:
  - "B.5.MPC.R"
  - "B.5.RR"
  - "C.11.DUA"
  - "C.16"
  - "C.16.IR"
  - "C.16.MR"
  - "C.28"
  - "C.29.2"
keywords:
---

### C.16.RM:4 - Solution

Follow the disagreement from the wanted result through the indication-producing relations. Compare changes at the contribution that matters, choose a sufficient available repair, and use the revised relation to obtain the result needed by the work.

**Align the question and observations → locate the consequential contribution → compare a model, computation or arrangement change → carry through the selected repair → determine what the revised result supports.**

The starting point can be a known fault, an unexplained discrepancy or a proved inability to distinguish the needed cases.

#### C.16.RM:4.1 - Align the comparison and target

State the quantity or distinction sought, its subject and operating conditions. Put the expected result and obtained indication on a comparable basis: same quantity, time interval, units and relevant preparation. If the expectation concerns an unconnected source but the reading concerns a loaded source, retain that difference in the relation.

Recover how the indication was produced and interpreted. Separate an observed disagreement from an assumed explanation. A temperature-dependent response may come from the subject, sensor or their interaction; the correlation alone leaves those contributions to be distinguished.

Use C.16.MR when the measurement relation itself is missing. Use C.16.IR to find which alternatives fit an available relation and which distinction remains unresolved. A sufficient bound may already answer the question and end the repair attempt.

#### C.16.RM:4.2 - Locate the contribution that could change the answer

Follow the target-to-indication relation far enough to identify the consequential influence or incompatible operation. Ask what each candidate explanation would require changing and what present information bears on it.

| Possible repair location | What to inspect | A useful change |
| --- | --- | --- |
| Subject model | Which interaction, boundary or varying condition is omitted from the predicted quantity? | Include a background contribution or the dependence on the actual preparation. |
| Instrument model | How does the instrument respond in the range and conditions used? | Include loading, offset, saturation or a calibrated nonlinear response. |
| Computation | Does the implemented operation evaluate the intended relation with its units, domains and required accuracy? | Correct a unit conversion, retained branch, numerical approximation or aggregation interval. |
| Subject arrangement | Can a relevant condition be controlled while retaining the target or a usable relation to it? | Shield an unwanted input or hold a consequential condition stable. |
| Measuring arrangement | Can a different interaction or indication distinguish the needed alternatives? | Change the input resistance, operating range, observation timing or reference measurement. |

The table locates choices; the domain Method supplies the physical law or diagnosis that makes one choice appropriate. A common influence can cross several rows. For example, a change in illumination can alter both the subject response and the detector response.

Suspect a computational fault? Derive what the calculation should return. Compare units, intermediate results and branch conditions on the affected input. Use a separate known-answer case if you need to isolate or exercise an operation. Test the adequacy of the underlying relation separately.

#### C.16.RM:4.3 - Compare changes by their predicted contribution

Compare feasible changes on the **same target**. Revise the relation for each change. What would it let us determine and what evidence could it erase? A new parameter can represent a missing effect yet remain unknown. A physical change can remove that effect or reduce it enough to bound it.

A difference measurement is useful when the target changes between two observations in a known way while the influences being cancelled remain sufficiently stable. A larger input resistance is useful when the loading relation shows how much it reduces the consequential error. Repeating an unchanged observation needs its own error or dynamics account to support a narrower conclusion.

Prefer an available comparison or a small reversible change when it can settle the repair choice. If two explanations predict the same indication under every condition of the proposed test, a deterministic reading cannot distinguish them. For probabilistic predictions compare likelihoods for the recorded value, or the probabilities assigned to its reported interval or category, as appropriate. A result possible under both explanations can still favor one. Use C.11.DUA to compare the gain from an attainable observation with its effort and delay.

The needed conclusion sets the reach of diagnosis. Replacing a defective assembly and obtaining the required response may restore the measurement without identifying which internal component failed. Retain the unresolved cause if later reliability, maintenance or causal explanation depends on it. Use C.28 when the required result is a causal attribution.

**What will be lost when we put things right?** Work back from the intended use. Could two different original states leave identical evidence after the change? Include surviving traces elsewhere. [What would even a perfect later observation fail to distinguish](https://fpf.tools/C.28.CM:4.6.1)? Look for an unchanged reference, an earlier reading or a comparison still possible with both arrangements. Check [which changes still permit an answer](https://fpf.tools/C.16.IR:4.2). To explain why an indication changed, include effects on both subject and instrument.

**What must we keep now?** Can the earlier and later observations together give the required answer? Suppose they determine one exact answer, all combinations are possible and the message is the only early evidence retained. Assume the message cannot affect the later observation. Group early readings requiring the same answer for every later reading. One message per group suffices. Different groups need distinct messages because some later reading requires different answers. For an estimate within tolerance, look instead for one acceptable estimate across the possibilities the recipient cannot distinguish (C.29.1 §4.4). Can the first observer tell which message to send? Can the recipient obtain and use it in time?

For example, did at least seven of ten parts arrive clean? Eight are about to be washed. The other two are sealed in another container until later. Suppose we can inspect the first eight now. Only our message about them will survive. The last two will stay as received. Every combination is possible. Send just [how many clean parts we still need](https://fpf.tools/C.29.1:4.4).

| Clean among the first eight | What to tell the next inspector |
|---|---|
| 0–4 | Already impossible |
| 5 | Need both |
| 6 | Need at least one |
| 7–8 | Already enough |

Four messages suffice. For two different rows the smaller achievable number of clean parts still needed gives opposite answers. Stop at seven clean or four dirty. After six clean and one dirty we still need the eighth inspection. A shorter record can take just as much work to obtain.

If the first inspection was missed, a wash that erases every trace of dirt leaves the same parts clean however many arrived dirty. A replacement part needs a separate basis for any claim about this shipment. If the recipient may need to locate the dirt or change the threshold, reconsider what to keep before washing.

#### C.16.RM:4.4 - Carry the selected repair through the measurement

Keep the target and receiving question fixed while revising the selected contribution. If an alternative target or operating condition is acceptable, make that change part of the receiving decision and derive the relation for the new use.

For a model repair, include the consequential influence and obtain its value, range or relation from available information. An added correction term needs that basis. Carry any remaining uncertainty into the sought result.

For a computation repair, correct the operation and recalculate the affected results from retained inputs. Reuse observations whose meaning and conditions still fit. Identify outputs that depended on the incorrect operation so that subsequent comparisons use the repaired result.

For an arrangement change, derive how preparation, interaction, indication and calibration are affected. An attenuator can move a detector out of saturation while introducing an attenuation factor and its uncertainty. A shield can remove ambient light while changing alignment. Retain the conditions that make the new relation appropriate.

A planned change supports a conditional result. Once performed, use the resulting observations and conditions to interpret that measurement. Older observations can still answer their original question or be reinterpreted through a supported revised relation.

#### C.16.RM:4.5 - Test the repaired contribution at the needed scope

Choose a comparison capable of exposing the defect. For computation check the same mathematical input independently. For an omitted influence use a reference condition, intervention or existing contrast. Hold other influences fixed or account for them. For an arrangement change establish what actually happened to the subject and the instrument.

Recalculate under the revised relation with its consequential uncertainty (C.16.IR). A closer match can still leave rival answers. For a range claim cover the intervals as well as any critical boundaries. A monotonicity argument may let endpoints settle an interval. Where the result remains open, revisit the influence, narrow the claim, change the use by agreement or stop.

#### C.16.RM:4.6 - Return the usable result

Give the supported value or comparison, applicable conditions and consequences. Tell anyone who could still rely on the old interpretation why it changed. Stop once this use is covered. Justify further investigation of a wider range or the origin of a fault by what that work could change.

