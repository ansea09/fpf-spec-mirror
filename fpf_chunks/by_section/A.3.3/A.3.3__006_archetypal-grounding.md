---
chunk_kind: "child"
pattern_id: "A.3.3"
pattern_title: "U.Dynamics: State-Space and Transition-Law Episteme"
section_id: "A.3.3:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.3.3/A.3.3__006_archetypal-grounding.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "A.3.3 — U.Dynamics: State-Space and Transition-Law Episteme"
  - "A.3.3:5 — Archetypal Grounding"
line_start: 14010
line_end: 14091
dependencies:
  - "A.1.1"
  - "A.10"
  - "A.15.1"
  - "A.15.2"
  - "A.19"
  - "A.20"
  - "A.21"
  - "A.3.1"
  - "A.3.2"
  - "A.3.4"
  - "A.6.1"
  - "B.3"
  - "C.16"
  - "C.27"
  - "C.27.TA"
  - "C.29"
keywords:
  - "calibration"
  - "configuration"
  - "constraints"
  - "dynamics"
  - "initial data"
  - "observation relation"
  - "permitted alternatives"
  - "prediction"
  - "predictive memory"
  - "probability law"
  - "simulation"
  - "state construction"
  - "transition law"
---

### A.3.3:5 - Archetypal Grounding

#### A.3.3:5.1 - Reactor control

Which future change must the model predict? Start with the quantity the decision concerns, then ask what other conditions can change its trajectory even at the same current reading. For example, a reactor team models temperature and concentration with a nonlinear ODE and disturbances. Identify the reactor as the changing subject, specify the two state coordinates, and declare the ODE, disturbances and applicable operating region. The resulting episteme meets :4.1 when those state-space and law claims are present under its reference scheme.

For a thermocouple comparison, the observation relation can simply select temperature if the thermocouple tracks that temperature closely enough there and then. Check its location, calibration and response time. If the lag matters, account for it before attributing a discrepancy to the reactor model. Align the observed and predicted temperatures over the comparison window, then use the tolerance and validation conditions required by :4.6.

Suppose the controller can use a temperature forecast to set the next input. Under one rule the controller calculates the setting from the forecast. Under another it holds the previous setting. Both rules can produce the same commands throughout a run, even when the controller uses the forecast on every cycle. To tell the rules apart, find an operating condition where the first rule would call for a different setting. Calculate the response under each rule, taking account of when the controller would receive the forecast. Include the response to a late reading if that delay is possible.

**Which rule ran?** A test under the new condition can distinguish the candidates. To attribute the earlier command, look for evidence from that run. Which rule was active? Trace the reading through the forecast and control calculation. Check also for an operator override or a fallback that supplied the command. If the record shows only the final setting, the choice can remain unresolved. To identify or describe the procedure, use §4.3.

If the question concerns an actual regeneration of the catalyst bed, recover that event's boundary, observed bed conditions and continuity or reidentification under A.3.4. A proposed trajectory remains available for prediction; the actual-change claim needs the occurrence facts.

#### A.3.3:5.2 - Reliability and operations

A service team asks whether the backlog can stay at or below 20 requests. It counts all unfinished requests, including any in service. There are 18 at the start of the next interval. Ten more will arrive. The server can complete at most five, and every request stays until completion. The final backlog is at least 23. This balance rules out the requested bound. With uncertain demand, estimating the probability of exceeding 20 requires a model of arrivals and departures.

#### A.3.3:5.3 - Evolutionary architecture

An architecture group tracks latency, coupling, operational cost, and change lead time across releases. To predict the effect of the next release, ask how the proposed change enters the transition. Two releases can start with the same four readings and make different architectural changes. If the model predicts the same successor for both, establish why those differences leave the requested prediction unchanged, or include the relevant change as an input. An episteme about that architecture can be `U.Dynamics` when its `ClaimGraph` declares the state space and the discrete-time transition law. Its usefulness for this forecast depends on that law and its assumptions.

#### A.3.3:5.4 - Knowledge dynamics

For a continuing portfolio of claims, specify what identifies the same portfolio through updates. Trace an incoming observation to the claim it bears on and identify the source content that supports or challenges the claim. A Bayesian rule may update its degree of belief while leaving the next evidence weight, source currentness and contestability unspecified. If you retain those coordinates, say how each may change or why it stays fixed. For a prediction about belief alone, check whether any omitted distinction could change the update (§4.4). An episteme with this portfolio as its `EntityOfConcern` qualifies as `U.Dynamics` when its `ClaimGraph` declares both the state space and the transition law for it (§4.1). Distinguish it from the portfolio it describes.

#### A.3.3:5.5 - Natural physical evolution

To predict where the Moon will be the following night, an astronomer using a two-body model specifies its position and velocity relative to Earth at the initial epoch. The same initial position with the opposite tangential velocity leads to motion in the opposite direction. Timed observations or an applicable ephemeris supply the velocity information the forecast needs.

#### A.3.3:5.6 - When the observed total is not enough to predict

A team wants to predict how much of two removable substances will remain after treatment. For this worked model, let `a_n` and `b_n` be their nonnegative remaining masses in kilograms after `n` cycles. Assume that each cycle leaves half of the first substance and a quarter of the second, with no new material added:

`a_(n+1) = a_n/2`, `b_(n+1) = b_n/4`.

The instrument reports only their total, `y_n = a_n + b_n`. The model's state is `(a_n, b_n)`; its observation relation maps that pair to the total. The states `(1, 0)` and `(0, 1)` both give `y_0 = 1 kg`, but their next totals are `1/2 kg` and `1/4 kg`. No deterministic law using only the current total can reproduce the next total for every admitted state.

If both masses are known, update them separately. Two successive exact total readings can also recover their mixture because the two substances have different retention factors. [A.3.3.PI:5.1](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a33pi51---recover-a-treatment-forecast-from-component-masses-or-a-short-history) derives that reconstruction, the recurrence for the next total and its sensitivity to reading error.

If only the initial total is available, the model gives a range: for integer `n ≥ 0`, `y_0/4^n ≤ y_n ≤ y_0/2^n`. Each extreme is attained by putting all the initial mass in one substance. Use this range when it answers the working question; otherwise identify the composition information needed for a narrower answer and decide whether to obtain it. If the two substances instead have the same known retention factor `r` with `0 ≤ r ≤ 1`, the total alone obeys `y_(n+1) = r y_n`. Thus whether aggregation preserves the needed law depends on the modeled operations.

The calculation assumes exact readings and fixed retention factors. Applying it to treatment data requires accounting for measurement error and establishing the retention law over the intended operating range. [Lin and Lu, §§2.1–2.2](https://arxiv.org/html/1908.07725v5) explain the broader state/observation and model-reduction problem; the two-substance case here supplies an elementary construction.

#### A.3.3:5.7 - A constraint changes the state description

Two endpoints move in a plane and are connected by a rigid link of length `l > 0`. Four Cartesian coordinates obey `(x2-x1)^2+(y2-y1)^2=l^2`. One configuration description uses three coordinates: place the first endpoint at `(X,Y)` and the second at `(X+l*cos(phi),Y+l*sin(phi))`, with `phi` taken modulo a full turn. The construction makes the length constraint hold. To predict motion under an ordinary second-order mechanical law, also supply the required velocities and the forces or other interactions.

Change the question to longitudinal vibration of an elastic link. Fixed `l` has removed the extension that matters. Replace it with variable length `r`, keep its rate of change when required, and obtain the restoring interaction from the physical model. A rigid-link calculation remains useful for its earlier premise; the elastic question needs another state and law. [Tong, Classical Dynamics, §2.3](https://www.damtp.cam.ac.uk/user/tong/dynamics/dynhtml/S2.html) supplies the generalized-coordinate method; the two-endpoint comparison here applies it.

In another practice, two queues share a fixed total of `N` items. Retain `q1` and recover `q2=N-q1`, with `0<=q1<=N`. If arrivals change the total, obtain the updated total from the available inputs or retain enough state to recover both queues. The source of the constraint changes, while the construction still identifies which values can vary independently.

#### A.3.3:5.8 - A long-run average can coexist with predictive memory

Consider a three-state Markov model with this transition matrix. A readout reports 0 for A or B and 1 for C.

| Present state | Next A | Next B | Next C |
| --- | --- | --- | --- |
| A | 0.7 | 0.2 | 0.1 |
| B | 0.1 | 0.2 | 0.7 |
| C | 0.2 | 0.3 | 0.5 |

A present readout of 0 merges states with next-1 probabilities 0.1 and 0.7. The readout alone therefore leaves predictive information unresolved. The stationary distribution is `(19/54,13/54,22/54)`.

Start from the stationary distribution. For these deterministic readouts, update the weights after each observation. Keep the states that could give that readout and divide their weights by their sum. A zero sum would call the model or observation into question. Use the matrix to predict the next weights before taking in the next observation (A.3.3.PI §5.2). A 1 identifies C. The C row gives weights 0.2 and 0.3 for A and B. After a 0, divide both by their sum, 0.5. The history `1,0` therefore gives current A/B weights `2/5,3/5`. Weight the chances of going to C by these to get `(2/5) × 0.1 + (3/5) × 0.7 = 23/50`. After `0,0`, those weights are `73/105,32/105`, giving `99/350`.

A decision that changes above probability 0.4 takes different actions after these histories. Keeping only the present 0 and the stationary A/B mixture gives `11/32` and loses that difference.

Condition on the available history or retain the resulting predictive distribution. If all you know of the state is the current 0 and you have no grounds for the stationary mixture or narrower weights, the range `[0.1,0.7]` may already answer a weaker question.

The full finite chain is irreducible and aperiodic, and its long-run proportion of readout 1 converges to `22/54`. That long-run result leaves the history-dependent prediction above intact. The finite-chain results are given in [Cambridge's Markov Chains notes, §§9-10](https://www.statslab.cam.ac.uk/~rrw1/markov/M.pdf); the matrix and conditional calculations here are an authored example.

#### A.3.3:5.9 - Possible execution orders do not supply a probability law

Two participants A and B each read shared integer `x` into a local saved value, then write that saved value plus one. Each read or write is atomic, and each participant's read precedes its write. Initially `x=0`. To follow the permitted reads and writes, use `x`, each participant's position in its two-step procedure and any value already read.

There are six interleavings that preserve those local orders. Only `readA,writeA,readB,writeB` and its A/B reversal finish at 2. The other four finish at 1: both reads occur before either write, so each participant later writes 1. This enumeration identifies allowed histories that defeat the intended two-increment result.

**What determines the probability of a lost increment?** The six possible histories have no assigned probabilities yet. If the scheduler samples uniformly from them, the probability of a lost increment is 4/6, or 2/3. Now suppose that at each step the scheduler picks uniformly among participants with an operation left. After the first read, the two possible next operations are the same participant’s write and the other’s read. The increment is lost exactly when the next operation is the other participant’s read, with probability 1/2. The permitted histories are the same under both rules. A.3.3.TR §5.1 gives the probability of each history when the scheduler chooses uniformly among enabled operations at each step.

**Back to designing the procedure.** To obtain the intended result for every allowed history, serialize the read-and-write pairs or supply an indivisible increment operation. If that repair introduces waiting, separately check the progress condition required by the use.

