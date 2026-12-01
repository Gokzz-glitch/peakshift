# PeakShift roadmap

**Current state: planned, not implemented.** Role names below are suggestions, not assignments. Deliverable status is tracked in [DELIVERABLES.md](DELIVERABLES.md).

## Goal and scope
Moving a flexible activity might reduce a demand peak, but a schedule can also create a new peak. Operators need a quantified what-if view and clear assumptions.

**MVP:** One hourly meter series, optional forecast-available weather, seasonal-naïve and trained forecast, then a constrained what-if move. Show prediction error, baseline, original and shifted load curves, and the simulated peak change separately. Keep total modeled kWh unchanged.

## Milestones and exit gates

### M0 · Data and idea submission [current]
**Proposed owner:** project lead. Confirm 3–4 eligible members and on-site availability if shortlisted. Identify rights-cleared timestamped readings or disclose the public benchmark and prior work. Keep this proposal-only pending event choice.

**Exit:** written scope decision, constraints confirmed, and a named owner for implementation and QA.

### M1 · First end-to-end slice
**Proposed owner:** builder. Forecast one building for one unseen day and compare with the same-hour-last-week prediction; enforce the actual prediction cutoff.

**Exit:** a teammate can reproduce the first slice, including one failure case, from documented steps.

### M2 · Baseline and held-out evaluation
**Proposed owner:** QA/data reviewer. Simulate one constrained load shift and test kWh conservation, rebound peaks, and no-improvement cases. Report forecast error separately from simulation outputs.

**Exit gate:** Beat same-hour-last-week MAE on unseen dates before claiming better forecasts; report peak timing error separately. Every simulated shift must conserve kWh, obey the allowed window, and disclose any rebound. If the model loses, report baseline results.

### M3 · Demo package and release review
**Proposed owner:** release/demo lead. Record a reproducible walkthrough using the exact unseen date and list the data’s geographic limits. Do not claim site savings.

**Exit:** exact revision, observed QA, limitations, and deliverables agree. An organizer receipt is a separate item, not implied by release readiness.

## Decisions to record
- **In scope:** one end-to-end use case in the [MVP](MVP.md).
- **Hard boundary:** No live equipment control or implied tariff/savings.
- **Open:** who owns each milestone, data access, and the smallest stack that can meet M1.
- **Pause if:** M0 cannot clear, the baseline is not reproducible, or the dominant risk in [JURY-REVIEW.md](JURY-REVIEW.md) cannot be tested.

## Event reference
[NIT Calicut RCAI](https://rcai2027.nitc.ac.in/hackathon.php): student team of 3–4, idea due Dec 10, 11:59 p.m. IST; attendance if shortlisted and prior work disclosure.
