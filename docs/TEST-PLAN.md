# PeakShift | Test plan

**Planned, not run.** Assign a reviewer who did not tune the MVP. Record fixture/dataset version and rights, build revision, device/browser if applicable, baseline results, observed result, and reproduction notes.

## Test cases and controls

Chronological train/validation/test; no future weather leakage. Include a missing data interval, workday/weekend, peak-hour miss, impossible schedule, rebound peak, and no-improvement case.

## Acceptance criteria

Beat same-hour-last-week MAE on unseen dates before claiming better forecasts; report peak timing error separately. Every simulated shift must conserve kWh, obey the allowed window, and disclose any rebound. If the model loses, report baseline results.

## Release checks

- [ ] Negative case and unsupported inputs fail cleanly.
- [ ] Demo interaction works from a clean browser or local setup.
- [ ] Independent reviewer can reproduce at least one positive and one negative case.
- [ ] Baseline, limitations and failure examples are visible in the evidence.
