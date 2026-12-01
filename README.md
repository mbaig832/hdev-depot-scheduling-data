# HDEV Depot Scheduling and Reserve Provision Dataset

This repository provides the input data for a study of heavy-duty electric vehicle (HDEV) depot scheduling on a modified IEEE RTS-96 24-bus system. The study uses sample average approximation (SAA) to schedule charging, discharging, and regulating reserve provision under uncertainty in depot arrival times and initial battery state of charge (SOC).

## Repository contents

| Folder | Contents |
| --- | --- |
| [System](System/) | Bus demands, generator characteristics and costs, and transmission branch data for the modified IEEE RTS-96 system. |
| [Profiles](Profiles/) | Five-minute load factors and wind power profiles for the high-, moderate-, and low-wind study days. |
| [Parameters](Parameters/) | HDEV depot specifications and experiment settings, including reserve requirements, sample sizes, and penalty coefficients. |
| [Scenarios](Scenarios/) | Depot-level arrival-time and initial-SOC scenarios for the baseline and distributional sensitivity cases. |
| [Representative49](Scenarios/Representative49/) | The 49 weighted joint arrival-time and initial-SOC scenarios used to compare expected-cost and risk-averse scheduling. |
| [Telemetry](Telemetry/) | Vehicle speed and battery state-of-charge records for the OK Produce fleet in Fresno, California, from the 2023 Run on Less – Electric DEPOT demonstration. |

## Time horizon and profiles

Each study day spans 288 five-minute intervals, from noon to noon the following day. Interval 1 begins at noon. Bus demand in each interval is calculated by multiplying each bus’s base demand by the corresponding value in `Load_Factor.csv`.

The wind profiles report power in MW for Maple Ridge, Sheldon, and Bliss. The scheduling model uses 90% of the listed power for each wind farm in each interval.

## Arrival-time and initial-SOC scenarios

The D1–D4 workbooks each contain seven scenarios per depot. Each scenario pairs a depot arrival time with an initial battery state of charge (SOC). `SOC0` is expressed as a fraction of battery energy capacity, so `0.28` means 28%. The seven scenario probabilities in `Prob` sum to one per depot, subject to rounding.

| Case | Arrival-time distribution | Initial-SOC distribution |
| --- | --- | --- |
| D1 (baseline) | Normal | Normal |
| D2 | Normal | Uniform |
| D3 | Uniform | Uniform |
| D4 | Lognormal | Lognormal |

The `Representative49` dataset combines seven arrival-time groups with seven initial-SOC groups to form 49 weighted joint scenarios. The same scenarios and probabilities are used to compare a schedule that minimizes expected operating cost with risk-averse schedules based on conditional value-at-risk (CVaR). In this study, CVaR measures the average operating cost in the highest-cost 10% of the probability distribution.

Each `System_Scenario` ID identifies a joint scenario with 10 rows, one per depot. The same `System_Probability` appears on all 10 rows. Counting one probability per ID gives a total of 1 across the 49 scenarios.

## Supporting telemetry

The study uses measured vehicle speed and battery state of charge to illustrate daily operating patterns for the OK Produce fleet in Fresno, California. The records cover a Freightliner eCascadia and an Orange EV terminal tractor tracked during the 2023 Run on Less – Electric DEPOT demonstration.

The [2023 Run on Less – Electric DEPOT data dashboard](https://results-2023.runonless.com/) presents results for all participating depots. Select **OK Produce (Fresno)** to view results for the depot whose vehicle records are included in this repository.
