# Card recording time: how long 128GB lasts at 200Mbps · Work record

> Copy one sheet per run; fill the conditions, follow the four steps, then check every acceptance item. Template: `tool-storage-time-calc-record.en.md`.

## Fixed information
| Item | Value for this run |
|---|---|
| Topic | Card recording time: how long 128GB lasts at 200Mbps |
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
- [ ] Step 1 done: Check bitrate: confirm the actual recording Mbps in the camera menu for that codec and frame rate, not just resolution.
- [ ] Step 2 done: Convert speed: Mbps / 8 = MB/s, then estimate usable capacity at 93% of the nominal card size.
- [ ] Step 3 done: Compute runtime: usable GiB x 1024 / MB/s gives seconds, divide by 60 for minutes and multiply by a 0.9 safety factor.
- [ ] Step 4 done: Apply backup policy: with simultaneous dual-card recording count only one card as editable capacity; for two cameras add both runtimes and check remaining space per operator.
- [ ] Recompute the worked example once and retest within the stated tolerance

## Filled example

| Item | Filled value | Result |
|---|---|---|
| Step 1: Check bitrate | confirm the actual recording Mbps in the camera menu for that codec and frame rate, not just resolution. | Example result: completed, logged, checked |
| Step 2: Convert speed | Mbps / 8 = MB/s, then estimate usable capacity at 93% of the nominal card size. | Example result: completed, logged, checked |
| Step 3: Compute runtime | usable GiB x 1024 / MB/s gives seconds, divide by 60 for minutes and multiply by a 0.9 safety factor. | Example result: completed, logged, checked |
| Step 4: Apply backup policy | with simultaneous dual-card recording count only one card as editable capacity; for two cameras add both runtimes and check remaining space per operator. | Example result: completed, logged, checked |
