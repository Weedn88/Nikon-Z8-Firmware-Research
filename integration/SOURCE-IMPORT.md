# Source import and provenance plan

A selected private source archive was inspected; see [archive audit](../validation/source-archive-audit-2026-12-11.md) for precise missing dependencies. The local source tree and raw reports are required to make the combined experiment independently reproducible. Do not invent replacements from the summary or publish unreviewed full archives.

| Local component (relative to integration/combined) | Purpose |
| --- | --- |
| features.py | Feature composition, review recipes and AF extension |
| resources/combinations.json | Native review-only feature recipes |
| resources/af-recipe-extension.json | Five-model AF recipe |
| resources/compiled.json | Resource identities and symbol manifest |
| z8h265/patcher.py | H.265 bounds and integration |
| z8nvme/patcher.py | Relocated NVMe integration |
| z8patch/compiled.py | Pinned compiled units |
| z8precapture/firmware.c | Updated writer references |
| expeed7_af_upgrade/patcher.py | AF resource validation and replacement |
| tests/test_expeed7_af_upgrade.py | AF regression checks |
| verify.py | Independent EG and package checks |
| z8patch/contract.py | NVMe and cross-module contracts |

Inventory the whole actual tree and its tracked/untracked/ignored files; this table is a recorded minimum, not a complete manifest. Recover the exact experimental-build wrapper and negative tests from the local archive, including original upstream revision identities. Prefer minimal reviewable diffs against the correct pinned upstream versions; include complete corresponding source where applicable licensing requires it. Verify every diff applies to the intended baseline and repeat independent checks.

## Licensing and publication boundaries

The pinned NikonFirmwarePatch v0.5.1 README identifies its source and self-compiled patches as GPL-3.0-only; consult its [LICENSE](https://github.com/XinmiaoZhao/NikonFirmwarePatch/blob/v0.5.1/LICENSE) and [NOTICE](https://github.com/XinmiaoZhao/NikonFirmwarePatch/blob/v0.5.1/NOTICE.md). Review every imported component, including Born2Ski changes, AF resources, and QEMU code, separately. Preserve attribution and applicable license terms. A repository-wide license has not yet been chosen.

Do not upload original or modified Nikon firmware, extracted MAIN/EG, proprietary model files, private logs, credentials or generated emulator fixtures. A source diff containing third-party code or proprietary material also requires review. Obtain resources directly from upstream where appropriate.

Complete the targeted source and metadata export, then audit and import eligible code, tests, build wrapper, source provenance and sanitized verification reports. Publish an exact build guide only after successful reconstruction. Until then this is a documented experiment, not a self-contained builder.

## Supplement resolved (2026-12-11)

See the [supplement audit](../validation/source-supplement-2026-12-11.md) and [32-file overlay identities](SOURCE-OVERLAY.sha256). A compact private source kit is staged for review; 43 formerly missing CLI assets match recorded upstream hashes, and the extra include is present. Public source files remain pending import. A source reconstruction must preserve the original notices, all source identities, and the separately pinned binaries.
