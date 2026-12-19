# Low-Density Lattice Gas Simulation under Kawasaki Dynamics

C++ simulation of a stochastic dynamic on a two-dimensional lattice, specifically a low-density lattice gas evolving under **Kawasaki dynamics** around a condensation droplet.

This repository accompanies my Master's Thesis in Mathematical Physics (*110/110 cum Laude*, Roma Tre University) and includes the full thesis dissertation (`DocumentoTesi.pdf`) and defense slides (`PresentazioneTesi`).

---

## Repository Structure

* `src/Main.cpp` — Simulation entry point, lattice initialization, Kawasaki dynamics evolution, and output generation.
* `src/Grid.h` / `src/Grid.cpp` — Two-dimensional discrete lattice representation and local nearest-neighbor dynamics.
* `src/DensManager.h` / `src/DensManager.cpp` — Density measurement and condensation droplet tracking across the lattice.
* `src/mersenne.cpp` / `src/randomc.h` — Mersenne Twister pseudo-random number generator.
* `src/myoptLexer.*`, `src/myoptParser.*`, `src/myoptSymtab.*` — Command-line option lexer, parser, and symbol table.
* `src/CMakeLists.txt` — CMake build configuration.
* `DocumentoTesi.pdf` & `PresentazioneTesi.pdf` — Master's Thesis manuscript and defense presentation.

---

## Build Instructions

From the repository root:

```bash
mkdir -p build && cd build
cmake ../src
make
```

The compiled executable `Low-DensKawasaki` is generated in the repository root directory.
This simulation's output is analyzed with the Python program 
in multi_file repository.
