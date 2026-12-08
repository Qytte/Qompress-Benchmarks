# Qompress Benchmarks - Six Standard Compressors, One SDK

Measured, reproducible benchmarks for **Qompress**, Qytte's single interface to the six most widely used standard compressors:
**Zstandard, Brotli, LZ4, zlib, gzip and Snappy**. Output is each compressor's own standard format, so every file opens with ordinary tools.
Website: [qytte.com/qompress](https://qytte.com/qompress)

| What you get | Measured result |
|---|---|
| **One SDK for six compressors** - native C (`qompress.h`) and Node | Same call for every compressor; switch with one option |
| **Standard output** | Zstandard, Brotli, zlib and gzip bytes identical between the native C SDK and Node |
| **Exact restore** | 10 native runs, **0 failures** - every file restored byte-for-byte |
| **Cross-platform files** | **900 of 900** native-made files restored in Node and **900 of 900** Node-made files restored natively |
| **QStream dictionaries built in** | Zstandard 19 goes from **71.05% to 88.54%** reduction on cloud events - **60.41% smaller output** |

---

## The datasets

| Test set | Files | Size | What it contains |
|---|---:|---:|---|
| 30-file reference set | 30 | 4.93 MB | 30 everyday files: web pages, CSS, JavaScript, Python, C++, PHP, SQL, JSON, CSV, MessagePack, WebAssembly, logs, ledgers and two program binaries. |
| Silesia corpus | 12 | 211.94 MB | The standard 12-file Silesia corpus: text, XML, databases, medical images, program binaries and source archives. |
| ClickBench hits (100 MB) | 1 | 100.00 MB | The first 100 MB of the public ClickBench web-analytics table (118,947 rows, tab-separated). |
| Cloud events | 100 test (+80 training) | 0.47 MB | Generated cloud-event JSON (~4.7 KB each); training files never overlap the test files |

In total **143 test files and about 317 MB** of data, each compressed by every Qompress compressor and restored.

---

## Choosing a compressor in Qompress

| Need | Qompress setting | Why (measured) |
|---|---|---|
| Fastest restore | **LZ4** | Up to 3,509 MiB/s restore |
| Fastest encode | **LZ4** or **Snappy** | Up to 808 MiB/s encode |
| Everyday balance | **Zstandard 3** | 70.28% reduction at 351 MiB/s on everyday files |
| Web delivery | **Brotli 5 / 11** | Up to 93.02% reduction, supported by every browser |
| Archives | **Zstandard 19** | 92.96% on ClickBench with 1,373 MiB/s restore |
| Existing systems | **gzip / zlib** | Opens everywhere |
| Smallest small files | **any compressor + QStream** | Up to 87.94% on cloud events |

---

## Complete results - 30-file reference set

| Compressor | Output | Reduction | Encode MiB/s | Restore MiB/s | Encode peak RAM |
|---|---:|---:|---:|---:|---:|
| Zstandard 3 | 1.47 MB | 70.28% | 350.7 | 1,200 | 8.9 MiB |
| Zstandard 19 | 1.17 MB | 76.24% | 3.9 | 1,008 | 41.2 MiB |
| Brotli 5 | 1.32 MB | 73.24% | 59.5 | 441 | 16.8 MiB |
| Brotli 11 | 1.07 MB | 78.26% | 0.8 | 388 | 41.1 MiB |
| gzip 6 | 1.48 MB | 70.02% | 35.5 | 377 | 8.1 MiB |
| LZ4 | 2.20 MB | 55.36% | 789.1 | 3,509 | 8.1 MiB |
| Snappy | 2.32 MB | 52.91% | 778.9 | 1,072 | 8.5 MiB |

## Complete results - Silesia corpus

| Compressor | Output | Reduction | Encode MiB/s | Restore MiB/s | Encode peak RAM |
|---|---:|---:|---:|---:|---:|
| Zstandard 3 | 66.14 MB | 68.79% | 271.8 | 1,032 | 103.9 MiB |
| Zstandard 19 | 52.89 MB | 75.04% | 3.1 | 949 | 183.6 MiB |
| Brotli 5 | 59.55 MB | 71.90% | 55.6 | 430 | 156.0 MiB |
| Brotli 11 | 50.33 MB | 76.25% | 0.7 | 377 | 203.2 MiB |
| gzip 6 | 68.22 MB | 67.81% | 32.1 | 319 | 102.6 MiB |
| LZ4 | 100.88 MB | 52.40% | 550.6 | 1,973 | 102.6 MiB |
| Snappy | 101.35 MB | 52.18% | 549.1 | 824 | 110.7 MiB |

## Complete results - ClickBench hits (100 MB)

| Compressor | Output | Reduction | Encode MiB/s | Restore MiB/s | Encode peak RAM |
|---|---:|---:|---:|---:|---:|
| Zstandard 3 | 10.82 MB | 89.18% | 492.5 | 1,270 | 196.9 MiB |
| Zstandard 19 | 7.04 MB | 92.96% | 3.0 | 1,373 | 276.7 MiB |
| Brotli 5 | 9.06 MB | 90.94% | 98.6 | 706 | 215.6 MiB |
| Brotli 11 | 6.98 MB | 93.02% | 0.9 | 743 | 264.9 MiB |
| gzip 6 | 12.77 MB | 87.23% | 73.2 | 509 | 195.8 MiB |
| LZ4 | 18.65 MB | 81.35% | 796.0 | 1,605 | 196.0 MiB |
| Snappy | 22.76 MB | 77.24% | 808.0 | 1,056 | 211.6 MiB |

These rows are the official libraries Qompress uses, measured natively with the same harness as the QSwift benchmarks. Per-file runs: `results/standard-codecs-per-file.csv`.

---

## Native C SDK - cloud events (469,116 bytes, 100 files)

| Compressor | Output | Reduction | Encode MiB/s | Restore MiB/s | Exact restore |
|---|---:|---:|---:|---:|---:|
| Zstandard 3 | 143,081 B | 69.50% | 164.6 | 252.2 | 100% |
| Zstandard 19 | 135,819 B | 71.05% | 3.9 | 250.9 | 100% |
| Brotli 5 | 126,459 B | 73.04% | 63.1 | 607.9 | 100% |
| zlib 6 | 136,953 B | 70.81% | 136.6 | 497.9 | 100% |
| gzip 6 | 138,153 B | 70.55% | 138.1 | 515.2 | 100% |
| LZ4 | 207,564 B | 55.75% | 1,509.2 | 5,921.0 | 100% |
| Snappy | 203,561 B | 56.61% | 1,887.7 | 1,981.4 | 100% |

## QStream dictionaries inside Qompress

Zstandard and zlib load QStream dictionary exports natively, so your existing compressor gets the QStream gain with no new file format.

| Native C SDK | Plain | With QStream dictionary | Smaller output |
|---|---:|---:|---:|
| Zstandard 3 | 69.50% | **85.80%** | **53.43%** |
| Zstandard 19 | 71.05% | **88.54%** | **60.41%** |
| zlib 6 | 70.81% | **85.71%** | **51.05%** |

With full QStream profiles, every Qompress compressor gets smaller:

| Compressor | Plain | With QStream profile | Smaller per file |
|---|---:|---:|---:|
| Zstandard 19 | 71.05% | **87.94%** | **58.35%** |
| Zstandard 3 | 69.50% | **85.20%** | **51.47%** |
| zlib 6 | 70.81% | **85.11%** | **49.01%** |
| Brotli 5 | 73.04% | **80.91%** | **29.18%** |
| gzip 6 | 70.55% | **79.74%** | **31.21%** |
| LZ4 | 55.41% | **71.53%** | **36.16%** |
| Snappy | 56.65% | **71.65%** | **34.61%** |

---

## Native and Node work together

| QStream container codec | Native restored Node files | Node restored native files |
|---|---:|---:|
| zstd | 100/100 | 100/100 |
| brotli | 100/100 | 100/100 |
| lz4 | 100/100 | 100/100 |
| zlib | 100/100 | 100/100 |
| gzip | 100/100 | 100/100 |
| snappy | 100/100 | 100/100 |
| qswift-flash | 100/100 | 100/100 |
| qswift-turbo | 100/100 | 100/100 |
| qswift-maximus | 100/100 | 100/100 |

---

## Reduce your data even more with QStream

QStream learns the repeated structure of one type of data once and stores it in a small fixed profile. Every later file of that type is then stored without repeating that structure, with QSwift or any of the six standard compressors in Qompress, and every file still restores on its own. On the cloud-event study QStream took QSwift Maximus from **71.15% to 89.65%** reduction and Zstandard 19 from **71.05% to 87.94%**. See the `qstream/` folder for every result.

---

## What is in this folder

| Path | Contents |
|---|---|
| `results/standard-codecs-all-suites.csv` | Seven compressor settings on three test sets: sizes, speeds, peak RAM |
| `results/standard-codecs-per-file.csv` | Every file × every compressor setting |
| `results/native-codecs.csv` | Native C SDK size, speed and exact-restore rate on cloud events |
| `results/native-node-parity.csv` | Native vs Node byte parity and cross-restore counts |
| `results/qstream-profile-boost.csv` | Each compressor with and without a QStream profile |
| `json/native-results.json` | Original frozen native SDK measurements |
| `templates/my-results-template.csv` | Blank sheet for your own results |

## How the numbers were measured

- Native programs with warm-up and repeated batches; best per-call time recorded. Peak RAM is whole-process Linux VmHWM.
- Totals come from summed bytes, never averaged percentages. A dictionary or profile is a one-off shared file; whole-batch totals that count it once are in the `qstream/` folder.
- Library versions: zstd 1.5.7, gzip/zlib 1.3.2, brotli 1.2.1, xz 5.8.4, snappy 1.2.2, lz4 1.9.4, lzo 2.10. Measured 2026-11-23.

## Add your own benchmark

1. Pick a folder of similar files (logs, JSON events, CSV exports).
2. Compress them with each compressor and note the complete output size and whether the file restored exactly.
3. With a QStream evaluation, run the same files again with the dictionary for your data.
4. Fill in `templates/my-results-template.csv` and save it as `YYYY-MM-DD-<dataset>-<machine>.csv` with a short `.md` note.
5. Share only rows where `verified` is `true`.

---

© 2026 Qytte · All Rights Reserved · https://qytte.com
