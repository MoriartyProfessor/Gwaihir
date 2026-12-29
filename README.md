![](res/eagle.jpg)

Gwaihir - UCI Compatible chess engine
=======================================

* * *

**Gwaihir** is a UCI compatible chess engine written in C++20. It is under active development, and search and evaluation changes are tested with engine-vs-engine matches using SPRT.

## Features list

Board representation:

- [x] Move generation (with Magic Bitboards)
- [x] Construction of position from FEN

Search:
- [x] Negamax
- [x] Alpha-Beta pruning
- [x] Move Ordering (Hash > MVV-LVA > Killer > History)
- [x] Iterative Deepening
- [x] Transposition tables (with Zobrist Hashing)
- [x] Quiescence search
- [x] Principled Variation search
- [ ] Aspiration windows
- [ ] SEE
- [x] Late Move Reductions (LMR)
- [ ] Search Extensions
- [ ] Null Move Pruning
- [ ] Lazy SMP

Evaluation:
- [x] Material
- [x] Game-Phase dependent evaluation
- [x] Piece-Square Tables
- [x] Bishop Pair
- [ ] Pawn Structure
- [ ] Evaluation of Pieces
- [ ] Evaluation Patterns
- [ ] Mobility
- [ ] Center Control
- [ ] Connectivity
- [ ] Trapped Pieces
- [ ] King Safety
- [ ] Space
- [ ] Tempo
- [ ] Evaluation/Pawn TT

Other game phases:
- [ ] Opening book
- [ ] Endgame tablebases

Miscellaneous:
- [x] UCI protocol implementation
- [x] Time control

Tests:
- [x] Perft Test
- [x] Unit tests (GoogleTest)


## Current To-Do list
* Engine could not mate in NBK vs K endgame (sigh...)
* Figure out why are so few nodes searched if compiled with RelWithDebInfo
* 50 move rule
* MNPS drops significantly towards the endgame. Potential causes:
    * More TT hits, so nodes are not being counted.
    * History stack is getting too big.
* Minor - don't make illegal move when getting mated
* Minor - stop iterative deepening when there is a mate already

## Dependencies

* C++20 compiler with `std::format` support (built with GCC 13)
* CMake 3.12
* Boost headers
* GoogleTest

On Ubuntu 24.04:

```bash
sudo apt install build-essential cmake libboost-dev
```

## Building

```bash
git clone --recurse-submodules https://github.com/MoriartyProfessor/Gwaihir.git
cd Gwaihir
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
```

## Usage

The engine is built as `build/Gwaihir_executable`. Add it to any chess GUI that supports UCI, or run it directly:

`go` supports `movetime`, `wtime`, `btime`, `winc` and `binc`.

The transposition table has a fixed size, and the engine uses about 2 GB of RAM.

## Testing

Run the unit and perft tests:

```bash
./build/tests/Gwaihir_test
```

[`sprt/run-sprt.sh`](sprt/run-sprt.sh) is a template for running SPRT matches with cutechess-cli. Match results are in [`sprt/tournaments`](sprt/tournaments).
