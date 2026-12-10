# NVMe relocation candidate

Status: RELOCATION CANDIDATE VERIFIED — INTEGRATION NOT APPROVED.

Baseline: Born2Ski v17.4, commit `3fe63f9ef40e5b8aa2ff25889b87a9ab5f314b82`.

The isolated candidate moves the NVMe module from 0x40A12000 to 0x40A14000 to avoid H.265 menu data. See the [memory map](../memory-map/c311-eg.md).

## Recorded compiler reproduction (2026-12-10)

| Check | Result |
| --- | --- |
| Compiler | Apple clang 21.0.0 (clang-2100.4.1.1) |
| Target | arm64-apple-darwin27.2.0 |
| Original / relocated module size | 7420 / 7420 bytes |
| Original / relocated SHA-256 | `0beda8623bbc5678f4c5dae76d171096c865d44545eb3189956cf1d16caf5296` |
| Binary comparison | Identical |
| Exported symbols | 20 |
| Symbol displacement | All exactly +0x2000 |
| Original published module hash reproduced | PASS |

The relocated module ends at 0x40A15CFC (exclusive), inside a 24576-byte reservation.

The recorded preflight was read-only with respect to the active integration tree. The candidate must not be interpreted as a complete production integration or hardware safety proof.

## Pending integration checks

Review all cross-module symbol references, compiled resource manifests, H.265 menu bounds and the existing feature compatibility gate. Keep HN36 excluded. Validate the runtime ownership of memory and the interaction of queued video and photo writes before considering any build approval.

Raw report and exact reproduction scripts are pending import from the local project.
