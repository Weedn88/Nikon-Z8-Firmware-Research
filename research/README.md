# Research status

Snapshot: 2026-12-11.

## Evidence levels

- **Recorded offline PASS:** a completed check reported in project records; raw logs are pending import.
- **Static candidate:** an address or integration proposal that has not been validated on hardware.
- **Upstream report:** a result attributed to another developer, not reproduced here.
- **Hardware observation:** a limited observation on a physical camera, not a comprehensive safety test.
- **Open:** a question not yet resolved.

## Independent work

The project investigated C3.11 firmware reference integrity, memory layout, the H.265/NVMe address conflict, a relocation candidate, AF model resources, and in-memory patch composition. The original reverse engineering of the RAW pipeline and the existing NVMe optimizations belongs to the upstream developers.

The relocation and combined experimental package passed recorded offline checks. MAIN initialization and native menu rendering were observed in QEMU; stock and candidate subsequently showed matching display and diagnostic symptoms. The combined configuration remains unapproved. See the [validation status](../validation/README.md).

The original local repository, scripts, diffs and raw reports have not yet been imported. These documents summarize the recorded results rather than providing a complete reproduction package.
