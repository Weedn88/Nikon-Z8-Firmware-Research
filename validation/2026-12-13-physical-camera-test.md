# Nikon Z8 – Combined Firmware 04.08.x8: Physical Camera Validation Update

**Date:** December 13, 2026  
**Base firmware:** Nikon C 3.11  
**Experimental firmware:** 04.08.x8

## Integration

The combined firmware brings together multiple community development and research projects:

- **XinmiaoZhao/NikonFirmwarePatch v0.5.1** – extended video and photography functionality.
- **Born2Ski/NikonFirmwarePatch v17.4** – advanced RAW pre-capture, burst processing, NVMe optimization and extended shooting menu functionality.
- **YCX81/expeed7-models** – updated EXPEED 7 autofocus and subject-recognition models.

Additional architectural research and validation references include YCX81/z8-qemu, J-X-C-Z/Z63-Ultra and WonderLantern/z8-qemu.

The integration includes the relocation of the NVMe module, resolution of known static memory conflicts, updated cross-module references and independent offline verification of all 15 feature profiles.

## Physical Camera Testing

Following successful offline validation and QEMU execution, the combined firmware has now been successfully installed on a physical Nikon Z8.

Initial hardware testing has confirmed operation of the following functionality:

- RAW pre-capture in the high-speed C modes.
- C60 RAW shooting in DX format.
- CH20 RAW pre-capture, including lossless-compressed RAW.
- Accelerated CFexpress card writing.
- N-RAW and N-RAW 3:2 Open Gate recording.
- ProRes RAW and ProRes 422 recording.
- H.265 recording.
- In-camera Pixel Shift Merge.

The initial results demonstrate that the tested photography and video extensions can coexist within a single firmware installation, including the relocated NVMe module.

## Current Status

No reproducible critical malfunction has been identified during the initial functional testing.

Extended stability testing, complete file-integrity verification, cross-mode compatibility and practical evaluation of the updated autofocus models remain ongoing validation objectives.

The current results represent a significant milestone in the integration process, but do not constitute complete hardware qualification or a general release recommendation.

## Next Phase

The Nikon Z8 is now entering active real-world production testing with the combined experimental firmware installed. Further results, long-term observations and any identified issues will be documented and reported in a subsequent update.

## Project References

- https://github.com/Weedn88/Nikon-Z8-Firmware-Research
- https://github.com/XinmiaoZhao/NikonFirmwarePatch
- https://github.com/Born2Ski/NikonFirmwarePatch
- https://github.com/YCX81/expeed7-models
- https://github.com/YCX81/z8-qemu
- https://github.com/J-X-C-Z/Z63-Ultra
- https://github.com/WonderLantern/z8-qemu

All credit for the respective upstream implementations and research remains with their original developers.
