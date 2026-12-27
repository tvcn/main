# Battery runtime math: how many hours four 50Wh packs really power · Work record

> Copy one sheet per run; fill the conditions, follow the four steps, then check every acceptance item. Template: `tool-battery-runtime-calc-record.en.md`.

## Fixed information
| Item | Value for this run |
|---|---|
| Topic | Battery runtime math: how many hours four 50Wh packs really power |
| Run and re-check log |  |
| Date |  |
| Operator |  |

## Execution log
| Step | Done? | Evidence / filename |
|---|---|---|
| 1 |  |  |
| 2 |  |  |
| 3 |  |  |
| 4 |  |  |

## Acceptance
- [ ] Step 1 done: List loads: add nominal watts for camera, monitor, wireless receiver and recorder; if a rating is unclear, multiply measured voltage by current.
- [ ] Step 2 done: Calculate usable energy: multiply each pack's rated Wh by 0.8 usable, then by the number of packs, leaving a reserve above cutoff.
- [ ] Step 3 done: Divide for runtime: total usable Wh divided by total watts gives hours; for pack swaps, compute per pack and round up.
- [ ] Step 4 done: Apply field correction: multiply by 0.8 for cold or heavy codecs, keep a 20% reserve and write the final hours on the call sheet.
- [ ] Recompute the worked example once and retest within the stated tolerance

## Filled example

| Item | Filled value | Result |
|---|---|---|
| Step 1: List loads | add nominal watts for camera, monitor, wireless receiver and recorder; if a rating is unclear, multiply measured voltage by current. | Example result: completed, logged, checked |
| Step 2: Calculate usable energy | multiply each pack's rated Wh by 0.8 usable, then by the number of packs, leaving a reserve above cutoff. | Example result: completed, logged, checked |
| Step 3: Divide for runtime | total usable Wh divided by total watts gives hours; for pack swaps, compute per pack and round up. | Example result: completed, logged, checked |
| Step 4: Apply field correction | multiply by 0.8 for cold or heavy codecs, keep a 20% reserve and write the final hours on the call sheet. | Example result: completed, logged, checked |
