# EXPEED-7 IPU model research

The project investigated integration of YCX81 optimized IPU models into the C3.11 MAIN image. See [upstream references](../UPSTREAM.md).

Recorded native payload locations (MAIN-relative file offsets):

| Resource | Offset | Bytes |
| --- | --- | ---: |
| PCNNP700 | 0x1ED00F0 | 1300972 |
| PCNNP740 | 0x20900B0 | 1165636 |
| PCNNP744 | 0x21B00B0 | 1543726 |
| PCNNP750 | 0x23300B0 | 1130110 |
| PCNNP754 | 0x24500B0 | 1540550 |

The optimized model files were reported to contain a 64-byte Z8M1 container header. The intended approach preserves native resource headers and surrounding firmware data, replacing only the validated model payload. These offsets and format findings are recorded research references; independently confirm them against the exact MAIN image and resource table before any integration.

A five-model offline test run reported 16/16 tests passing on 2026-12-10. The final selection includes PCNNP700 (people), PCNNP740 (animals), PCNNP744_V2 (birds), PCNNP750 (vehicles), and PCNNP754 (aircraft). V2-only applies to the bird model version, not the number of models; PCNNP744_V3 is excluded. All five models were checked across 15 feature profiles and included in 04.08.x8. AF performance remains untested on camera.

No project-specific AF firmware installation or hardware test is claimed. [Upstream issue #2](https://github.com/YCX81/expeed7-models/issues/2) contains separately attributed reports of model replacement on a Z8.

Original model files and firmware images are not distributed here.
