# PeakShift | MVP brief

## Demoable scope

One hourly meter series, optional forecast-available weather, seasonal-naïve and trained forecast, then a constrained what-if move. Show prediction error, baseline, original and shifted load curves, and the simulated peak change separately. Keep total modeled kWh unchanged.

## Explicit exclusions

No controls for live equipment, building management integration, savings guarantee, or claim that demand charge applies without the facility tariff.

## Build sequence, once permitted

1. Freeze the supported input, data rights and a simple baseline. Reserve unseen cases for the final run.
2. Implement one end-to-end flow first; persist evidence for reproducible verdicts and display uncertainty clearly.
3. Finish error states, keyboard access and obvious limits before adding scope.
4. Run the [test plan](TEST-PLAN.md) and repeat the demo from a clean environment.

## Definition of done

Beat same-hour-last-week MAE on unseen dates before claiming better forecasts; report peak timing error separately. Every simulated shift must conserve kWh, obey the allowed window, and disclose any rebound. If the model loses, report baseline results.

Proposal and research only. Do not claim site access or field savings. Disclose all prior work and AI assistance for RCAI.
