# Decision methods

Methods should answer a named decision question, not add mathematical ceremony. Record the data window, definitions, assumptions, owner, and limitations with the result.

## Flow and bottleneck analysis

Plot lead-time observations over time and segment by work type or value stream when definitions are comparable. Use a cumulative-flow view to reveal growing queues; verify the state transitions and snapshot cadence before interpreting the shape. Averages alone can hide a long tail, so include a median and a high percentile when the sample supports them.

Little's Law (`WIP = throughput × cycle time`) is a consistency relationship for a stable system with compatible boundaries and units. It is not a promise that reducing WIP automatically increases throughput.

## Prioritization and uncertainty

| Method | Use | Required checks |
| --- | --- | --- |
| Pareto | Prioritize recurring categories of delay, defects, or risk actions. | Check category consistency and severity; frequency alone does not establish cause. |
| Sensitivity analysis | Identify assumptions that can change the preferred option. | Vary one material input at a time, then test interactions where relevant. |
| Scenario analysis | Compare coherent plausible futures and management responses. | Label scenarios as scenarios, not forecasts; document trigger signals. |
| Monte Carlo simulation | Estimate a range of outcomes when input distributions and dependencies are supported. | Validate distributions against data, show tail outcomes, and compare calibration to a simple baseline. |
| Bayesian updating | Revise an explicit estimate as relevant evidence arrives. | Document prior assumptions, evidence quality, and likelihood; preserve uncertainty. |

Do not present a single composite health score without the underlying measures, weighting rationale, missing-data behavior, and threshold owners. Avoid false precision and never treat correlation as proof that an intervention caused an outcome.

Quantum optimization is not a default portfolio tool. Require a clearly specified objective and constraints, a reproducible classical baseline, and measured end-to-end advantage before proposing a quantum approach.
