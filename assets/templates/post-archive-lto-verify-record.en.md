# Cold archive verification: whether LTO or a hard drive still reads after three years · Work record

> Copy one sheet per run; fill the conditions, follow the four steps, then check every acceptance item. Template: `post-archive-lto-verify-record.en.md`.

## Fixed information
| Item | Value for this run |
|---|---|
| Topic | Cold archive verification: whether LTO or a hard drive still reads after three years |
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
- [ ] Step 1 done: Write checksums: generate a SHA256 list for every file at archive completion, store two copies, one with the media and one off-site.
- [ ] Step 2 done: Yearly sample: on a fixed date each year read one file back, compare SHA256 and log read speed and errors.
- [ ] Step 3 done: Year-three full check: checksum the whole volume in year three against the list and flag any mismatch as a bad block.
- [ ] Step 4 done: Migrate, do not patch: copy the whole volume to a new drive or LTO tape, regenerate the checksum list and keep old media 30 days before retiring.
- [ ] Recompute the worked example once and retest within the stated tolerance

## Filled example

| Item | Filled value | Result |
|---|---|---|
| Step 1: Write checksums | generate a SHA256 list for every file at archive completion, store two copies, one with the media and one off-site. | Example result: completed, logged, checked |
| Step 2: Yearly sample | on a fixed date each year read one file back, compare SHA256 and log read speed and errors. | Example result: completed, logged, checked |
| Step 3: Year-three full check | checksum the whole volume in year three against the list and flag any mismatch as a bad block. | Example result: completed, logged, checked |
| Step 4: Migrate, do not patch | copy the whole volume to a new drive or LTO tape, regenerate the checksum list and keep old media 30 days before retiring. | Example result: completed, logged, checked |
