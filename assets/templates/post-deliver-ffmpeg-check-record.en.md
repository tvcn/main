# Technical delivery check: four parameters that catch a broken master · Work record

> Copy one sheet per run; fill the conditions, follow the four steps, then check every acceptance item. Template: `post-deliver-ffmpeg-check-record.en.md`.

## Fixed information
| Item | Value for this run |
|---|---|
| Topic | Technical delivery check: four parameters that catch a broken master |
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
- [ ] Step 1 done: Read the spec: get the platform or client delivery spec first, noting target resolution, frame rate, video codec, 48kHz stereo audio and MP4 container.
- [ ] Step 2 done: Read the file: pull actual values with a media info tool or command line instead of trusting an export preset name.
- [ ] Step 3 done: Compare every item: match four groups against spec, listening for a pop in the first second and checking the tail for an extra second of black.
- [ ] Step 4 done: Keep a record: put filename, parameters, duration and checker into the delivery list so client acceptance maps directly.
- [ ] Recompute the worked example once and retest within the stated tolerance

## Filled example

| Item | Filled value | Result |
|---|---|---|
| Step 1: Read the spec | get the platform or client delivery spec first, noting target resolution, frame rate, video codec, 48kHz stereo audio and MP4 container. | Example result: completed, logged, checked |
| Step 2: Read the file | pull actual values with a media info tool or command line instead of trusting an export preset name. | Example result: completed, logged, checked |
| Step 3: Compare every item | match four groups against spec, listening for a pop in the first second and checking the tail for an extra second of black. | Example result: completed, logged, checked |
| Step 4: Keep a record | put filename, parameters, duration and checker into the delivery list so client acceptance maps directly. | Example result: completed, logged, checked |
