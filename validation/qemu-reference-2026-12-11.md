# QEMU reference comparison

Recorded local observations, 2026-12-11. WonderLantern/z8-qemu (commit `d50b07dbaeebae45b2cff936e5bfcd85251ac1fd`), QEMU 11.1.1, Python 3.12, ARM64 macOS VM reporting Apple M4 (Virtual). Four VM cores, 6 GiB RAM initially; four emulated cores, 1 GiB guest RAM, single-thread TCG, icount shift=0 sleep=on. Synthetic peripheral, sensor and ROM inputs; not a cycle-accurate EXPEED-7 model.

Stock C3.11 initialized. Candidate MAIN 04.08.x8 was initially rejected by the emulator's stock-specific SHA checks; those checks were scoped to the verified candidate digest in process, not changed in upstream files or camera firmware. The strict run reached frame acknowledgements and scanout then stopped at unmodeled read 0x15080014, PC 0x40C07C24. The instruction and surrounding +/-64 KiB were identical in stock and candidate. Upstream identifies the load as part of a diagnostic register dump, not its trigger.

Diagnostic run enabled the existing ramdmp-load-model: unmodeled words at the designated dump instruction read zero. It recorded 973 passed checks, no failed checks, no exception, six declared dump pages and visible native photo menu. This tests extracted MAIN initialization, not the physical updater or full boot chain.

The combined run forwarded 33 inputs including photo/movie/photo requests. Display count increased 7761 to 7866, sensor frames remained 172 and image version 19. Stock replay used relative input timing with a changed first-input offset; 30 of 33 commands had been forwarded at comparison. Both showed the following:

| Observation | Stock and candidate |
| --- | --- |
| RAMDMP pages in order | 15080000, 15081000, 15084000, 15083000, 15085000, 15280000 |
| Z8_UNKNOWN matches at snapshot | None |
| Last AUX0 event | input=3 pending=3 |
| current.ppm SHA-256 | `5e41cfc625f3a06f422cc3b88179dab3f2f16efa5b5f3f08658d91c0cc1e71ee` |

Same visible image and logged symptoms; not proof of identical internal state or root cause. The initial snapshot did not establish the stock sensor counter or replay completion. A later archived live-status snapshot shows all 33 stock inputs forwarded; the final stock replay result.json is absent. A separate earlier stock run reported 172 sensor frames at its last sample. No candidate-specific cause identified; missing experimental movie inputs are a plausible common limitation. See [movie inputs](https://github.com/WonderLantern/z8-qemu/blob/main/tools/movie_inputs.py).

Performance snapshot: 276.5 virtual seconds over 625 real seconds including startup (44.2% real-time). Another sample: QEMU 92.2% of one core, Python 54.6%, aggregate idle 60.24%, compressed memory ~1.2 GiB, no swap. Single-thread TCG and serial control overhead likely contribute; VM overhead not isolated. Owner subsequently allocated six VM cores and 10 GB RAM; no benchmark result yet.

Local report prefixes v08-23-r1-qemu, v08-24-stock-boot, v08-25-r2-combined-boot, v08-27-mmio-analysis, v08-28-diagnostic-boot, v08-30-functional-test and v08-32-stock-replay. Exact emulator revision and selected original runtime reports were inspected privately; public raw evidence import remains pending. Next: matched photo-only and movie profile tests, native-host benchmark, camera recovery research. No physical boot or flash approval.
