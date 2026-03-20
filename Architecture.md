# Architecture Overview

## Repository layout (high level)
- `src/` — main application/source code
- `include/` — headers and shared interfaces
- `CV64_RMG.cpp` / `CV64_RMG.h` — large integration/entry layer (core glue)
- `mupen64plus-*-static/` — bundled static Mupen64Plus components
- `scripts/`, `patches/`, `examples/`, `docs/` — supporting material

## Build system
- Visual Studio project files: `CV64_RMG.vcxproj`, solution: `CV64Recompiled.slnx`
- Dependency tooling: `vcpkg.json`, `packages/`, and helper scripts

## Where to start reading code
- Start at `CV64_RMG.cpp` to understand initialization, main loops, and integration points.
- Then follow into `src/` modules that implement features (config, mod loader, UI, etc.).

(As the wiki evolves, we can replace this with an actual call-graph overview and links to specific `src/` submodules once enumerated.)