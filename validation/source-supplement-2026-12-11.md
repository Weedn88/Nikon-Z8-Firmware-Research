# Supplement and source reconstruction audit

The supplementary private archive passed ZIP integrity checks. Eight requested files plus its manifest were present; no missing entries. Compared against the original CLI inventory, all 43 recorded toolkit-identical hashes match (40 PNG icons and three .inc files). The additional z8precapture/review_table.inc matches SHA-256 `051f00b10695879dd46c6d953c1752c69fe955cd25350aede8d818c885b35ac5`.

The consolidated CLI inventory comprises 224 entries: 32 exact source-overlay files, 171 unchanged upstream identities and 21 compiled-unit identities. All 124 source hash references in the compiled manifest match inventory entries. The five previously missing AF metadata inputs are present privately, including the original model MANIFEST with matching Git blob SHA-1 `e21335ced340742c722b7cb074bcbedac064880f`. The external model binaries remain required; redistribution permission is unresolved.

## Compiled resources

Comparison against [the pinned upstream v0.5.1 manifest](https://github.com/XinmiaoZhao/NikonFirmwarePatch/blob/v0.5.1/resources/compiled.json) identifies 18 matching units and the following three exceptions:

| Unit | Bytes | Required SHA-256 |
| --- | ---: | --- |
| nvme | 7420 | `0beda8623bbc5678f4c5dae76d171096c865d44545eb3189956cf1d16caf5296` |
| precapture | 48368 | `2120efdad7c3dfcbc2b269f5fa78748e22d043b3b28f1b697139ad8de47c3910` |
| precapture-menu | 1416 | `3c905bbbe3481a8920eaa6058f6098def9e20b272166884a583d6bc262897019` |

NVMe is absent from that upstream manifest; the other two differ. This is a manifest comparison, not a fresh binary reproduction. The exact local units must be independently verified or rebuilt to match; do not silently repin.

## Source lineage

The original canonical merge was `3ff27fa6e52a7c7b443fd01ca6d6c3370cd201f6`, with recorded Born2Ski then OpenGate parents. Local combined repository HEAD at supplementary export: `0626705a1eba885f6a705f462ba2620995f5e816`, parent `87b462189ae5e1add3a03c5d5396d62da0885efe`. The final tree was not clean: eleven modified tracked files and one untracked AF recipe. The exact overlay hashes are in [SOURCE-OVERLAY.sha256](../integration/SOURCE-OVERLAY.sha256). Local-only commits are provenance identifiers, not public GitHub links.

The historical 9 December work record and 10 December relocation addendum were compared against the later validation reports. The earlier review-only relocation and pending AF tests were superseded by subsequent offline verification. V2 selects the bird model version, not a single-model configuration. Gallery Stills remains unidentified. Runtime ownership, cross-mode persistence, recovery, updater acceptance and physical-camera boot are still open.

A consolidated private source review ZIP was prepared. Its staging utility passed synthetic matching-input and negative source-hash tests. It has not been run against the actual upstream ZIP in this environment. No complete public source release, firmware build, or camera approval is implied.
