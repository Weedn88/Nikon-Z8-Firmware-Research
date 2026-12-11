# Validation status

Updated research status as of 2026-12-11; historical checks retained. Raw logs and test scripts are pending import.

| Check | Result |
| --- | --- |
| C3.11 input identity and EG CRC16 | Recorded PASS |
| Five proposed EG ranges zero-filled | Recorded PASS |
| Apple Clang 21 NVMe binary reproduction | Recorded PASS |
| Twenty relocated symbol addresses | Recorded PASS |
| Experimental in-memory composition | Recorded PASS |
| 1,342 edit records non-overlapping | Recorded PASS |
| Exact edit-register reconstruction | Recorded PASS |
| Five-model AF tests | 16/16 recorded PASS; bird V2 selected |
| Independent full feature-edit review | Recorded PASS, 15 profiles / 11,488 edits |
| Experimental 04.08.x8 package | Recorded independent verification PASS |
| MAIN initialization and photo menu | Observed in QEMU diagnostic profile |
| Stock/candidate comparison | Matching visible and diagnostic symptoms |
| Strict paired QEMU qualification | Open |
| Runtime video/photo write isolation | Open |
| Combined experimental firmware hardware test | Not performed |
| Combined experimental firmware release | Not approved |

Detailed records: [candidate](2026-12-11-combined-candidate.md) and [QEMU](qemu-reference-2026-12-11.md).

## Distinct upstream hardware observations

The project owner separately reported successful installation and boot of the unmodified upstream NikonFirmwarePatch v0.5.1 full-feature package (04.08.p0), followed by successful RAW pre-capture use. Its recorded output SHA-256 is `73a151f7ce1f033a5eaadb44cfcf5e37c74bc250addc7841061a3a606fc4bab5`.

The earlier partial-feature upstream package 04.08.p1 was reported to record Open Gate video and display S-Log3. These observations refer to distinct upstream packages, not to the experimental NVMe or AF integration.

The observations are limited functional checks, not exhaustive validation or a guarantee of camera safety.

## Evidence import

Import sanitized original preflight reports, compiler logs, symbol comparisons, test reports and edit manifests when available. Preserve source revision and hash provenance. Do not upload proprietary firmware images or private system paths.
