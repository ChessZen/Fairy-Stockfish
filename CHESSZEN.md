# Fairy-Stockfish source for ChessZen

This branch is the exact Fairy-Stockfish source that the ChessZen Android app's
engine is built from, published as GPLv3 §6 corresponding source for the engine
executable shipped inside the app. The ChessZen repository pins this branch as a
git submodule.

- **Base commit:** `73b5631290cb9c6daee6b0cfd77ca0bde4cbb2b1` (upstream `master`,
  2026-01-12).
- **Upstream:** <https://github.com/fairy-stockfish/Fairy-Stockfish>
- **License:** GNU General Public License v3 (see `Copying.txt`).

## Local modifications

Each is a separate commit on this branch, marked `ChessZen patch` in the code.

1. **`EvalFileSource` UCI option** (`src/evaluate.cpp`, `src/ucioption.cpp`):
   `<file>|<offset>|<length>` reads the NNUE net from a byte range inside another
   file (the app's APK, where the net is stored uncompressed), so the app does not
   keep an extracted copy. Empty (the default) leaves loading unchanged.

## Build configuration

The engine is a standalone UCI executable that the app runs as a separate process.
It is built from all `src/*.cpp` files except `pyffish.cpp` and `ffishjs.cpp`, plus
`syzygy/tbprobe.cpp` and the NNUE sources, with:

- C++17, `-O3`, warnings suppressed
- Defines: `NDEBUG`, `ALLVARS`, `NNUE_EMBEDDING_OFF`, `USE_PTHREADS`, `IS_64BIT`;
  `USE_NEON=8` + `USE_POPCNT` on arm64; `USE_POPCNT` + `-msse4.1` + `-mpopcnt`
  on x86_64. No `LARGEBOARDS`: the app plays chess and Chess960 only.
- Toolchain: Android NDK clang, `-static-libstdc++`, minimum API 26.

Per-release tags (`chesszen-android-v*`) mark the source state shipped in each
published ChessZen release.
