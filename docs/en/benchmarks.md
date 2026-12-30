# Benchmarks & Optimization (Geekbench 7)

Measured on the same Xiaomi Pad 8 Pro (SM8750, Adreno 830). The mainline uses native zero-translation Metal; scores will be re-measured on the final release build.

## Scores

| Benchmark | Score | Build | Date | Log |
| --- | ---: | --- | --- | --- |
| CPU Single-Core | 2,479 | fix13 | 2026-12-18 | `local/telemetry/fix13-live/gb7-cpu.log` |
| CPU Multi-Core | 8,717 | fix13 | 2026-12-18 | `local/telemetry/fix13-live/gb7-cpu.log` |
| GPU Metal (native zero-translation) | 12,095 | r9.15 | 2026-12-14 | `local/telemetry/r9.15-live/r915-stageb4-gb7.txt` |
| GPU Metal (native zero-translation, 11/11 subtests passed) | 12,022 | fix13 | 2026-12-18 | `local/telemetry/fix13-live/` |
| CPU Single-Core (Debian Linux, same device) | 2,639 | Debian | — | Log archived |
| CPU Multi-Core (Debian Linux, same device) | 9,326 | Debian | — | Log archived |
| CPU Single-Core / Multi-Core (Windows, same device) | 2,350 / 9,000 | Windows | Doc reference | Reference figure from documentation, not measured by this project |
| GPU (Windows, same device) | 18,800 | Windows | Doc reference | Reference figure from documentation, not measured by this project |
| GPU Metal (translation-path historical peak) | 14,387 | Translation path | — | For reference only; mainline stays native zero-translation |

## Notes

- GPU Metal scores come from the Native Metal V2 driver (direct AIR → NIR → IR3 → PM4 compilation with no Turnip/Vulkan translation layer).
- The fix13 score of 12,022 passed all 11 subtests, confirming full subtest coverage.
- The translation path (Turnip/Vulkan) historical peak of 14,387 is higher than the native path, but mainline does not use a translation layer; performance optimization on the native path is still ongoing.
- Debian Linux and Windows rows are included for same-device comparison; the Windows values are documentation references (exact build unconfirmed), not measured by this project.
- All benchmarks will be re-run on the final release build and this table updated accordingly.
