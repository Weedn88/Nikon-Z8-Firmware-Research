# Source archive audit — 2026-12-11

Historical first-export audit. Missing CLI source assets and AF metadata listed below were subsequently resolved in the [supplement audit](source-supplement-2026-12-11.md).

The owner supplied a selected local research archive (1,677,653 bytes, SHA-256 `4d63acc62d051da20967dd34e1400570e33749b16757015e737efe40a8334166`). The ZIP integrity check passed, and all 231 listed member SHA-256 hashes matched. The archive itself is private review material, not distributed here.

## Verified against supplied records

| Item | Result |
| --- | --- |
| Archived text files and reports | 231 |
| Unchanged upstream file identities | 142 |
| Combined prebuilt patch unit identities | 21 |
| Validation stages with records | 19 |
| Python source parsing | No syntax errors in archived Python files |
| Independent recipe review | 15 profiles, 11,488 edit hashes, 75 AF registrations |
| Full profile | 1,388 feature edits + 5 AF edits |
| Independent NVMe contract review | PASS across all 15 profiles |
| Experimental package and independent package report | Recorded PASS, no production approval |
| Stock QEMU replay | All 33 inputs forwarded in latest archived live-status snapshot |

These are archive integrity checks, source inspection and confirmation of recorded local results, not a fresh firmware build or hardware test.

## Provenance and completeness

- Main patch: v0.5.1, commit `25fefa1e17f321ee285bea77b3c54427f9912e4b`; toolkit SHA-256 `671121880acbd42d21aa1deb967e616b36cfae842d137e9df2b8e4ef51d8b979` (recorded local file identity; compare upstream release checksums independently).
- Born2Ski photo-tools-v17.4: `3fe63f9ef40e5b8aa2ff25889b87a9ab5f314b82`; recorded common ancestor v0.5.0 `edf143379daf57a8bf402848967d73b55a808ec8`.
- Model metadata source: `08e6d804f55f801889101e92c9fe59603604f932`; recorded MANIFEST.json Git blob `e21335ced340742c722b7cb074bcbedac064880f`.
- AF research source: `b1935f889318467bb060026ef8301531ec3fdcb1`.
- Emulator: `d50b07dbaeebae45b2cff936e5bfcd85251ac1fd`.

The selected archive accounts for 239 of the 368 entries in the earlier combined-tree inventory (included files or recorded upstream/binary identities). The inventory predates the package-verifier revision: verify.py changed from `69da580f813492d9da3883216b6c08bc2b0471a8962168ecfcd3ab58bc7f2a39` to `a78c813d12efb510cbf98d496a04ee6ad0a3be8f0eafbe2aa1b0cb0cb71e57d8`, the latter matching the package-verifier report. All other accounted-for entries match the earlier inventory. The 129 unaccounted-for files include GUI source, screenshots, icons, four .inc sources and a LUT; not all are required for the CLI. The missing .inc files and menu icons must be matched to the upstream toolkit or imported after license review.

AF preflight additionally requires local models/selected-models.json, models/native-ranges.json, pinned resource-identities.json, model MANIFEST.json and SHA256SUMS.txt, and the five stock/optimized pairs. The selected archive lacks these metadata inputs and the actual model binaries. Model weights remain private pending permission. The archive includes CLI arguments and build reports, but no standalone historical review-build wrapper. No ordinary build gate should be removed to compensate for these gaps.

The root-level Git commands in the archive manifest failed; the actual combined repository's Git provenance needs a separate inventory. Do not infer a clean Git working tree from the archive hashes.

## Publication status

No original or modified firmware, model weights, raw private logs or unreviewed archive contents have been committed. Next: complete the source overlay against the pinned toolkit, preserve applicable licenses and notices, and verify reconstruction. Full reproducibility remains open.
