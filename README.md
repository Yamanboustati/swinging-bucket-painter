# Swinging Bucket Painter

A **Unity 6 (URP)** physics toy: a wooden paint bucket hangs from a simulated rope and swings over a drawing board. Paint leaks through a hole in the bucket, falls as thousands of GPU-simulated particles and splashes onto the board to paint it — while the board's material (paper, metal, wood or fabric) changes how the paint sticks and spreads.

## Highlights

- **Rope & bucket physics (CPU)** — a position-based rope of 20 segments with 40 constraint iterations carries the bucket. The bucket's mass is the empty bucket plus the paint still inside it, and `Rope.cs` reports the live swing angles θ and φ.
- **Torricelli-style paint leak** — `BucketBody.cs` drains paint through a hole at a rate that grows with the paint head (`sqrt(head) × holeArea × leakRate`) and with how fast the bucket is moving, so a swinging bucket spills more.
- **GPU SPH fluid (compute shader)** — `SPHCompute.compute` + `SPH.cs` run a 3D smoothed-particle hydrodynamics simulation on the GPU: 16×16×16 = **4,096 particles** by default, spatial hashing with a bitonic sort for neighbour search, density/pressure/viscosity/cohesion forces, gravity and boundary/bucket collisions.
- **Painting onto a live board** — `DrawingBoard.cs` owns a 1024×1024 writable `RenderTexture`. When particles hit the board, the compute shader stamps the selected colour into the texture with a falloff controlled by the surface's friction, stickiness and absorption; the texture is shown directly on the board.
- **Surface materials** — `SurfaceMaterial.cs` provides four presets:

  | Surface | Friction | Stickiness | Absorption | Feel |
  |---|---|---|---|---|
  | Paper | 0.55 | 0.92 | 0.95 | absorbs almost all impact, sticks quickly |
  | Metal | 0.97 | 0.20 | 0.30 | paint slides and bounces |
  | Wood | 0.75 | 0.60 | 0.70 | medium |
  | Fabric | 0.30 | 0.98 | 0.99 | grabs the paint instantly |

- **In-game UI** — `UIManager.cs` builds the whole canvas at runtime: a menu with the game title, **12 paint colour presets** and a **START PAINTING** button, plus a live **SIMULATION DATA** panel showing θ, φ, paint mass and total mass.
- **Rendering** — URP 17.4, custom `ParticleBillboard.shader` for the particle draw (indirect instanced quads, two-colour density ramp), textured wooden bucket model and rope mesh.

## Controls

| Action | How |
|---|---|
| Choose paint colour | Click one of the 12 swatches in the menu |
| Start the simulation | **START PAINTING** — clears the board, then particles unfreeze and the bucket starts swinging |
| Show / hide the data panel | `Tab` |

The bucket then swings on its rope, loses paint as it moves and paints the board underneath.

## How it works

| Script | Responsibility |
|---|---|
| `Rope.cs` | Rope chain + bucket integration, constraints, tube mesh, live θ/φ, leaking mass passed to the bucket |
| `BucketBody.cs` | Bucket dimensions, hole, Torricelli-style leak, velocities, total mass |
| `SPH.cs` | Spawns the particle grid, creates GPU buffers, sets SPH/board/bucket parameters and dispatches the compute kernels every `FixedUpdate` while playing, then draws particles with `Graphics.DrawProceduralIndirect` |
| `SPHCompute.compute` | Kernels: `CSClearGrid`, `CSHash`, `CSBitonicSort`, `CSCellBounds`, `CSForcesAndIntegrate` (density, pressure, viscosity, cohesion, gravity, bounds), `CSCollideObstacles` (bucket + board collision and paint stamping) |
| `DrawingBoard.cs` | Creates and clears the writable board texture and exposes the board's top Y and half-size to the shader |
| `SurfaceMaterial.cs` | Paper / Metal / Wood / Fabric presets for friction, stickiness and absorption |
| `GameManager.cs` | Singleton state (`Menu` / `Playing`), selected colour and events (`OnColorChanged`, `OnGameStarted`) |
| `UIManager.cs` | Runtime-built menu, colour swatches, start button and simulation HUD |
| `BoxMovement.cs` | Moves a box back and forth between limits after a configurable delay |

Default SPH settings in `SPH.cs`: smoothing radius 0.13, rest density 1000, stiffness 50, viscosity 0.01, cohesion 0.0003, gravity −9.8, damping 0.995, bounds (−10, 0, −10) → (10, 20, 10).

## Getting started

1. Install **Unity 6** — the project was made with **6000.4.4f1** (any recent 6000.4 LTS should upgrade cleanly).
2. In Unity Hub, **Add → Add project from disk** and select this folder.
3. Open `Assets/Scenes/SampleScene.unity` and press **Play**.
4. Pick a paint colour and press **START PAINTING**.

Requires a GPU with **compute shader** support (the simulation logs an error and disables itself otherwise). `Library/`, `Temp/`, `Logs/` and builds are ignored by `.gitignore`; the first open will re-import the assets.

## Project structure

```text
Assets/
├── Scripts/          Rope, BucketBody, SPH, DrawingBoard, SurfaceMaterial,
│                     GameManager, UIManager, BoxMovement
├── Shaders/          SPHCompute.compute, ParticleBillboard.shader
├── Scenes/           SampleScene.unity
├── Models/           Wooden bucket FBX + PBR textures
├── Materials/        rope, bucket, fluid, paint, glass, walls, ground, …
├── Settings/         URP PC/Mobile pipeline assets and volume profiles
└── _Recovery/        Unity auto-recovery copies of the scene
Packages/             manifest.json (URP 17.4, Input System 1.19, uGUI 2.0, Timeline, …)
ProjectSettings/      Unity project settings (Unity 6000.4.4f1)
```
