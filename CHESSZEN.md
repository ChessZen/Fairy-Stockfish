# Fairy-Stockfish source mirror for ChessZen

This branch pins the exact Fairy-Stockfish source that the ChessZen Android app is
built from, published to satisfy GPLv3 §6 (corresponding source) for the engine code
distributed inside the app.

- **Base commit:** `73b5631290cb9c6daee6b0cfd77ca0bde4cbb2b1` (upstream `master`,
  2026-01-12). The source vendored into ChessZen is byte-identical to that commit —
  no local modifications.
- **Upstream:** <https://github.com/fairy-stockfish/Fairy-Stockfish>
- **License:** GNU General Public License v3 (see `Copying.txt`).

## Build configuration

ChessZen compiles the engine sources (all `src/*.cpp` except `main.cpp`, `pyffish.cpp`,
`ffishjs.cpp`, plus `syzygy/tbprobe.cpp` and the NNUE sources) with:

- C++17, `-O3`, `-fno-exceptions`, warnings suppressed for vendored code
- Defines: `NDEBUG`, `LARGEBOARDS`, `PRECOMPUTED_MAGICS`, `ALLVARS`,
  `NNUE_EMBEDDING_OFF`, `USE_PTHREADS`; `IS_64BIT` on 64-bit targets;
  `USE_NEON=8` + `USE_POPCNT` on arm64; `USE_NEON` on arm32;
  `USE_POPCNT` + `-msse4.1` + `-mpopcnt` on x86_64
- Toolchain: Android NDK (clang), driven by Cargo/`cc` from the app's build

Per-release tags (`chesszen-android-v*`) mark the source state shipped in each
published ChessZen release.
