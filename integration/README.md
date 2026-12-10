# Integration research

This is a historical experimental configuration, not the firmware currently recommended or approved by this repository.

## Investigated combination

H.265 video, still-photo tools, RAW pre-capture, HN29 Fast Card Writes and HN42 CH20 pre-capture from the pinned Born2Ski v17.4 baseline.

The original composer excludes NVMe when video modules are selected. An isolated review composition investigated coexistence using a relocated NVMe module. The ordinary build gate remained closed.

The project records describe an in-memory composition with 1,342 non-overlapping edit records and exact reconstruction of the resulting image from the edit register. This was an offline result, not a firmware installation or hardware test. An independent full review of all edits remained open.

## Cross-module dependencies

- NVMe code base and exported table references.
- H.265 menu end bound at the proposed NVMe start.
- Compiled resource source hashes, module hashes and symbol addresses.
- HN42 state reservation; HN36 diagnostic logging excluded because of overlap with video quality resources.
- Existing compatibility and ordinary build gates.

## Unresolved runtime risk

The upstream NVMe flush interception uses queue and shared state conditions rather than identifying a particular RAW file. It remains unresolved whether pending video writes could overlap with a subsequent photo burst state. The possible cross-mode interaction is a hypothesis requiring further evidence, not an observed defect.

A static address relocation does not establish runtime isolation, persistence guarantees or data integrity under power loss.

No experimental combined package has been approved for installation. Historical research is retained separately from ordinary upstream release testing.
