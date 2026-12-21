# Changelog

## [0.23.9] — 2026-12-21

- Added **shbeebhash** for Shbeeb Chain (SHBC).
- **pearl:** performance optimizations.
- **poscan:** reduced dev fee to 2%.
- Removed **CMFD**, **Exfer**, **Vela** and **sha3_256** algorithms.
- Reduced binary size.

## [0.22.3] — 2026-12-01

- Added **pearl** algorithm — Pearl (PRL); 0.5% dev fee. Normal hashrate is currently achieved on Ampere GPUs.

## [0.21.0] — 2026-11-16

- Added shared NVIDIA overclock controls: clock locks and offsets, power limits, fan control, inspection, dry-run and reset.
- Added standalone OC application and exit policies for mining sessions.
- Added OC examples and a separate NVIDIA OC reference.

## [0.20.9] — 2026-11-15

- Updated **blake2b_prox** pool connection examples and HiveOS flight sheets for AriaBrain and ProximaPool.
- Added InnovLab, Proxima Mine and Suprnova connection examples and HiveOS flight sheets.
- Added Ninjaraider TLS/TCP connection examples and a HiveOS flight sheet in a collapsed section.

## [0.20.6] — 2026-11-15

- Preparations for adding new pools.

## [0.20.5] — 2026-11-14

- Added ProximaPool connection example and HiveOS flight sheet for **blake2b_prox** with `txid` protocol, worker-name login and pool password.

## [0.20.3] — 2026-11-14

- Added **blake2b_prox** algorithm — Proxima (PROX); 1% dev fee.
- Added Proxima AriaBrain HTTP connection example and HiveOS flight sheet with token authentication.

## [0.19.6] — 2026-11-14

- **sha3_256:** reduced RigorChain dev fee to 2%.

## [0.19.3] — 2026-10-25

- **poscan:** hashrate improvement.

## [0.19.1] — 2026-10-25

- Added **sha3_256** algorithm.
- **poscan:** hashrate improvement on the RTX 4070.

## [0.18.1] — 2026-10-24

- **quantus:** hashrate improvement on Turing, Ampere, Ada and Blackwell.
- **btxv4:** hashrate improvement on Ada and Blackwell.

## [0.18.0] — 2026-10-23

- Added **quantus** algorithm — optimized for the RTX 3070 only for now.

## [0.17.4] — 2026-10-22

- **equihash144_5:** hashrate improvement on Ampere, Ada and Blackwell.

## [0.17.3] — 2026-10-20

- **equihash144_5:** hashrate improvement on Turing, Ada and Blackwell.

## [0.17.2] — 2026-10-20

- **equihash144_5:** hashrate improvement on Ampere.

## [0.17.1] — 2026-10-20

- **equihash144_5:** fixed pool connection issues.
- Removed **vecnohash** algorithm.

## [0.17.0] — 2026-10-20

- Added **equihash144_5** algorithm.
- **equihash** renamed to **equihash192_7** — `-a equihash` no longer works, update flight sheets.

## [0.16.4] — 2026-10-18

- **vela:** hashrate improvement on Ada and Blackwell.

## [0.16.3] — 2026-10-16

- **vela:** bug fixes.

## [0.16.0] — 2026-10-16

- Added **vela** algorithm.
- **vela:** the model (~1.2 GB) is downloaded on first start.

## [0.15.0] — 2026-10-15

- Added **cmfd** algorithm.
- **cmfd:** the model (~6.4 GB) is downloaded on first start.

## [0.14.61] — 2026-10-15

- **Equihash (192,7):** minor hashrate improvement on many architectures.

## [0.14.60] — 2026-10-10

- **Equihash:** minor hashrate improvement on Pascal and Turing.

## [0.14.59] — 2026-10-01

- **Equihash:** small speedups on Ampere, Ada and Blackwell.

## [0.14.57] — 2026-09-28

- **Equihash:** Pascal and Turing fixes.

## [0.14.44] — 2026-09-20

- Support mixed Turing and Ampere Equihash rigs in one binary.

## [0.14.43] — 2026-09-20

- **Equihash (192,7) — YEC:** hashrate improvement, lower CPU load (LA).

## [0.14.41] — 2026-09-16

- **Poscan:** hashrate improvement.

## [0.14.32] — 2026-09-14

- **Poscan:** hashrate improvement.

## [0.14.29] — 2026-09-14

- **Equihash:** fixed duplicate shares on multi-GPU rigs.

## [0.14.28] — 2026-09-13

- Added **poscan** algorithm.
- **Equihash (192,7):** hashrate improvement.

## [0.14.23] — 2026-09-08

- **Minor bug fixes.**

## [0.13.6] — 2026-09-02

- **Fixed mass share rejects on multi-GPU rigs** on `minebtx`-protocol pools (btxbyronbay.com, diffpool.xyz and others speaking that protocol).
- Hashrate boost on some Turing cards (RTX 20xx).

## [0.13.1] — 2026-08-22

- **BTX v3 PoW removed** — `btx` is now an alias for `btxv4`, the post-185'000 fork.
- **Pool protocol auto-detection.** `--pool-proto` defaults to `auto` and probes the
  pool; `aria` removed, `minebtx` now covers diffpool.xyz and btxbyronbay.com.
- Added `-V` / `--version`.
- Removed CPU mining (`--cpu`, `--cpu-threads`).
- Fixed HiveOS and os.dog stats showing 0 hashrate on btxv4 — sub-1 H/s rates were
  truncated to whole numbers. HiveOS now reports H/s below 1 kH/s.

## [0.12.2] — 2026-08-09

- Added **btxv4** algorithm — BTX ENC_RC, the post-185'000 fork; 10% dev fee.

## [0.11.55] — 2026-07-09

- **Failover pools.** Specify one or more backup pools; automatic switchover if the primary drops.

## [0.11.52] — 2026-07-08

- **Bug fixes.**

## [0.11.41] — 2026-07-06

- **BTX hashrate improved.**

## [0.11.40] — 2026-07-05

- **BTX hashrate improved again.**

## [0.11.37] — 2026-07-05

- **BTX hashrate further improved.**

## [0.11.36] — 2026-07-05

- **BTX hashrate improved.**

## [0.11.35] — 2026-07-04

- Improved autotuning — now selects the correct kernel, restoring normal hashrate on some cards.
- Reports hashrate to the pool.
- Improved crash reports for easier self-diagnosis.

## [0.11.30] — 2026-07-04

- minor hashrate improve

## [0.11.29] — 2026-07-03

- **Hashrate improvements.**

## [0.11.28] — 2026-06-30

- **BTX hashrate further improved.**

## [0.11.27] — 2026-06-30

- **BTX dev fee reduced from 10% to 1%.**
- **BTX hashrate significantly improved.**

## [0.11.25] — 2026-06-18

- Added **Bitweb (BTE)** algorithm — Argon2id (m=1 MiB, t=3, p=1) memory-hard PoW; 1% dev fee. ~55 kH/s per RTX 3070 with memory OC (memory-bandwidth-bound — mem clock is the lever, core barely matters).

## [0.11.23] — 2026-06-17

- Added **BTX** algorithm — MatMul PoW with multi-pool support: ninjaraider.com (`--pool-proto ninja`, default), minebtx.com and bitminerpool.xyz (`--pool-proto minebtx`), AriaBrain at `stratum.ariabrain.com` (`--pool-proto aria`).
- Added **Equihash (192,7)** algorithm — Ycash (YEC), Zcash-style PoW.
- VecnoHash: minor hashrate improvements.
- Exfer: minor hashrate improvement.
- **CPU load eliminated** — all algorithms now use blocking GPU sync (near-zero CPU usage / load average, frees host cores).

## [0.9.23] — 2026-05-09

- Added Tesla P100 (sm_60) GPU support.
- Fixed exfer OOM crash on multi-GPU rigs.

## [0.9.19] — 2026-05-03

- Exfer hashrate boost (~814 H/s on RTX 3070 Ti Laptop).
- Fixed out-of-memory on multi-GPU rigs.

## [0.9.15] — 2026-05-02

- Added **luckypool.io** compatibility for Exfer algorithm (auto-detects pool protocol).
- Keryx (KHeavyHash) algorithm support.

## [0.9.13] — 2026-04-25

- Fixed high CPU load average on multi-GPU rigs (now correctly sleeps while waiting for GPU on all devices, not just the first).

## [0.9.12] — 2026-04-25

- Added **Exfer** algorithm — Argon2id memory-hard PoW (~580 H/s on RTX 3070 Ti Laptop).

## [0.7.x] — 2026-03-27 → 2026-04-03

- Autotune progress logs and 15-second tuning window.
- Various performance and stability improvements.

## [0.6.0] — 2026-03-26

- Added **VecnoHash** algorithm (Vecno blockchain).

## [0.5.x] — 2026-03-25

- DUTAHash performance improvements (~38 KH/s on RTX 3070).

## [0.4.x] — 2026-03-23

- SSL/TLS support and dev fee.
- DUTAHash algorithm.
- HiveOS/os.dog packaging.

## [0.3.x] — 2026-03-19

- BLAKE3 performance: 1.9 → 3.6 GH/s on RTX 3070.

## [0.2.x] — 2026-03-19

- Multi-GPU support, colored output, stats table.

## [0.1.0] — 2026-03-19

- Initial release: BLAKE3 (Qado) CUDA GPU miner.
