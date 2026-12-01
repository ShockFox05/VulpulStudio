# VulpulStudio
A modular 2D and 3D game development environment using **[VulpulEngine](https://github.com/ShockFox05/VulpulEngine)** (currently in EARLY development).
> [!NOTE]  
> This repository is in its initial set-up phase. Core editor systems and engine are actively being built.

## Planned Features
* **Live Play-in-Editor (PIE):** Run and debug game logic directly inside the viewport.
* **One-Click Client & Server Builds:** Package standalone games and servers built on **VulpulEngine**.
* **3D Architectural Styles/Presets:** Voxel, Freeform Mesh, Heightmap Terrain + Freeform Props, Smooth Voxels, and Snap-Piece* (actively being developed)
* **2.5D Architectural Styles/Presets:** Tile-Based 3D(DOOM), TBD
* **2D Architectural Styles/Presets:** Tile Grid, Continuous 2D Space, TBD

## Building
### Prerequisites
* **CMake** 3.25 or higher (3.31 is used for development)
* A **C++23** Compatible compiler (MSVC, GCC13+, or Clang 16+)

### Compile from Source
```bash
git clone https://github.com/ShockFox05/VulpulStudio.git
cd VulpulStudio
cmake -B build
cmake --build build
```

---

[VulpulStudio](https://github.com/ShockFox05/VulpulStudio) © 2026 by [ShockFox05](https://github.com/ShockFox05) is licensed under the [Apache License 2.0](LICENSE).  
[![GitHub License](https://img.shields.io/badge/License-Apache_2.0-D22128?style=for-the-badge&logo=apache&logoColor=white&labelColor=orange)](LICENSE)
