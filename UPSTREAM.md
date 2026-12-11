# Upstream references

This independent research builds upon existing community reverse engineering. It does not claim authorship of the upstream firmware patches or optimized IPU models.

| Project | Reference |
| --- | --- |
| [XinmiaoZhao/NikonFirmwarePatch](https://github.com/XinmiaoZhao/NikonFirmwarePatch) | [v0.5.1](https://github.com/XinmiaoZhao/NikonFirmwarePatch/tree/v0.5.1), commit `25fefa1e17f321ee285bea77b3c54427f9912e4b` (project reference) |
| [Born2Ski/NikonFirmwarePatch](https://github.com/Born2Ski/NikonFirmwarePatch) | [v17.4 research baseline](https://github.com/Born2Ski/NikonFirmwarePatch/commit/3fe63f9ef40e5b8aa2ff25889b87a9ab5f314b82), firmware 03.12.j9 |
| [YCX81/expeed7-models](https://github.com/YCX81/expeed7-models) | [Recorded model baseline](https://github.com/YCX81/expeed7-models/commit/08e6d804f55f801889101e92c9fe59603604f932) |
| [YCX81/z8-qemu](https://github.com/YCX81/z8-qemu/tree/codex/e7-neural-research/research/e7) | EXPEED-7 architecture research |
| [J-X-C-Z/Z63-Ultra](https://github.com/J-X-C-Z/Z63-Ultra/tree/main/core/ipu_models) | Related Z6 III IPU model replacement research |

The runtime comparison used [WonderLantern/z8-qemu](https://github.com/WonderLantern/z8-qemu) with QEMU 11.1.1. Local emulator commit: `d50b07dbaeebae45b2cff936e5bfcd85251ac1fd`. The two firmware patch branches share the recorded v0.5.0 ancestor `edf143379daf57a8bf402848967d73b55a808ec8`. The model repository had no identified LICENSE in the reviewed root; model weights must not be redistributed pending explicit permission. See [build inputs](BUILD.md) for the toolkit, Nikon download and checksum links. NikonFirmwarePatch v0.5.1 identifies its source and self-compiled patches as GPL-3.0-only; preserve its LICENSE and NOTICE on eligible imports. Review other components separately.

References are recorded in the project notes; check availability and exact revisions before reproduction. Preserve upstream copyright notices and applicable licenses on any future source import. No third-party source or firmware binaries are distributed in this initial documentation.
