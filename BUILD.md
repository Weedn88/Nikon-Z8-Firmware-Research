# Build and reproduction guide

Status: upstream inputs verified from the pinned upstream documentation; combined build procedure recorded from local research. A selected private source archive has been audited; the complete integration source and reproduction scripts have not yet been imported here. See [archive audit](validation/source-archive-audit-2026-12-11.md). This is not a ready-to-run combined firmware release.

## 1. Pinned upstream inputs

| Input | Source |
| --- | --- |
| Nikon Z8 C3.11 | [Nikon original download](https://download.nikonimglib.com/archive8/wP5Vr003qbpC07ibhJ666rmRfF47/Z_8_0311.bin) ([alternate](https://download.nikonimglib.com/archive8/ulkCY0035nUW07Elwhy66zV8P546/Z_8_0311.bin)) |
| Main patch basis | [NikonFirmwarePatch v0.5.1](https://github.com/XinmiaoZhao/NikonFirmwarePatch/tree/v0.5.1) |
| Reviewed prebuilt modules | [v0.5.1 toolkit ZIP](https://github.com/XinmiaoZhao/NikonFirmwarePatch/releases/download/v0.5.1/NikonFirmwarePatch-v0.5.1-toolkit.zip) and [checksums](https://github.com/XinmiaoZhao/NikonFirmwarePatch/releases/download/v0.5.1/SHA256SUMS.txt) |
| NVMe and writer research baseline | [Born2Ski pinned commit](https://github.com/Born2Ski/NikonFirmwarePatch/commit/3fe63f9ef40e5b8aa2ff25889b87a9ab5f314b82) |
| AF resources | [YCX81 pinned model repository](https://github.com/YCX81/expeed7-models/tree/08e6d804f55f801889101e92c9fe59603604f932) |
| Runtime tests | [WonderLantern/z8-qemu](https://github.com/WonderLantern/z8-qemu), QEMU 11.1.1; local emulator commit `d50b07dbaeebae45b2cff936e5bfcd85251ac1fd` |

Use the released toolkit rather than assuming a source clone contains its prebuilt resources. Obtain Nikon firmware separately under Nikon's terms. See [attribution](UPSTREAM.md).

## 2. Verify the input and prepare the upstream environment

The official package must be 99,051,117 bytes with SHA-256:

`d67413c2ede6b9ce8887175f20700bd9fbad2a973a4820968c45503d15d80d96`

For macOS, with the original package saved in Downloads:

```sh
FW="$HOME/Downloads/Z_8_0311.bin"
printf '%s  %s\n' d67413c2ede6b9ce8887175f20700bd9fbad2a973a4820968c45503d15d80d96 "$FW" | shasum -a 256 -c
```

Check the toolkit ZIP against its upstream SHA256SUMS.txt before extracting. The archived local toolkit identity was `671121880acbd42d21aa1deb967e616b36cfae842d137e9df2b8e4ef51d8b979`. In the extracted toolkit directory (Python 3.10+ per upstream):

```sh
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
python patch.py "$FW" --check
```

This checks the upstream input, not our combined configuration. See the [original build documentation](https://github.com/XinmiaoZhao/NikonFirmwarePatch/tree/v0.5.1#english).

## 3. Our additional integration layer

The supplementary archive resolved all 44 previously unclassified CLI assets: 43 match recorded upstream identities, one is an additional local include. The CLI inventory comprises 32 overlay files, 171 upstream identities and 21 compiled units. Eighteen compiled hashes match v0.5.1; NVMe, pre-capture and pre-capture-menu require separate matching units. See the [supplement audit](validation/source-supplement-2026-12-11.md) and [overlay hash list](integration/SOURCE-OVERLAY.sha256). The required AF metadata is now available privately, but actual model binaries remain external. The ordinary build gates are retained.

The recorded local composer is under integration/combined in the original working archive. It is not yet present in this public repository. Required work includes:

- Relocated NVMe module, compiled-resource manifest and exported symbols.
- H.265 menu bound and rebuilt RAW pre-capture references.
- Five AF resources (bird V2, not V3) and AF-specific edit recipe.
- Native review-only recipes for all 15 feature combinations.
- Independent EG byte verifier, NVMe contract and package verifier.
- Exact prebuilt identities and original pinned v0.5.1 Pixel Shift units.

See [source import plan](integration/SOURCE-IMPORT.md) and [recorded verification](validation/2026-12-11-combined-candidate.md).

## 4. Recorded candidate build

The locally verified candidate was produced with the following recorded CLI arguments in the combined review tree: input Z_8_0311.bin, features video-recording log-colour still-photo-tools raw-precapture, version 04.08, tag x8, AF upgrade enabled, code-source prebuilt, output a new directory.

The ordinary build path is deliberately blocked in that tree. The one authorized experimental build used a narrowly scoped in-process review wrapper. That wrapper and its verification reports must be imported and audited before publishing an executable combined build procedure. The upstream toolkit alone cannot reproduce 04.08.x8; do not change its version tag and mistake the result for this candidate. No instructions here authorize removal of production gates or camera installation.

Expected research output: 99,051,117 bytes; SHA-256 `a97e861934f5c4995ed8e26aaf4d2e525ecff93f1c7c123879d63004c38dab02`. Independent byte, contract and package verification is required; matching the name or version is insufficient.

## 5. Reproduction acceptance

A future published source bundle must reproduce the pinned resource hashes, all 15 review profiles (11,488 total declared edits including AF), the independent negative tests and the candidate package identity. Distinguish source builds that differ from reviewed prebuilt units. No binary distribution, flash instructions or camera safety claim.
