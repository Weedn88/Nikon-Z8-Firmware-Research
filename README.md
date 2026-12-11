# Nikon Z8 Firmware Research

Nikon Z8 firmware reverse engineering, architecture analysis and patch validation.

Independent research into Nikon Z8 firmware architecture, compatibility of community firmware modifications, and reproducible offline validation. This is not an installable firmware distribution and is not affiliated with Nikon or upstream developers.

## Documentation

- [Build and reproduction guide](BUILD.md)
- [Supplement and reconstruction audit](validation/source-supplement-2026-12-11.md)
- [Source overlay hashes](integration/SOURCE-OVERLAY.sha256)
- [Source archive audit](validation/source-archive-audit-2026-12-11.md)
- [Source import plan](integration/SOURCE-IMPORT.md)
- [Combined candidate validation](validation/2026-12-11-combined-candidate.md)
- [QEMU reference comparison](validation/qemu-reference-2026-12-11.md)
- [Research status](research/README.md)
- [C3.11 firmware memory map](memory-map/c311-eg.md)
- [NVMe relocation](nvme-relocation/README.md)
- [EXPEED-7 IPU models](expeed7/README.md)
- [Patch integration](integration/README.md)
- [Validation](validation/README.md)
- [Upstream sources and attribution](UPSTREAM.md)
- [Roadmap](ROADMAP.md)
- [Changelog](CHANGELOG.md)

## Current status

As of 2026-12-11, combined candidate 04.08.x8 passed recorded independent offline package validation and 15 feature profile checks with five AF models. Its MAIN reached the native photo menu in QEMU using a diagnostic model. Stock and candidate subsequently showed matching visible and diagnostic symptoms. Physical boot, updater acceptance and runtime compatibility remain unverified. No custom combined firmware is released or approved for installation.

The initial documentation is based on dated project records through 2026-12-11; a selected private source archive and original reports have now been inspected; public source import remains pending. Published upstream results are distinguished from this project's own observations.

## Distribution policy

Do not commit Nikon firmware packages, decrypted images, proprietary model binaries, patched firmware, credentials or private logs. Obtain the original firmware separately from Nikon. Any later source imports must preserve their applicable licenses and attribution; see [Upstream](UPSTREAM.md). A repository-wide license has not yet been selected.

Firmware modification can cause data loss, card corruption or permanent camera malfunction. Offline verification is not a hardware safety guarantee.
