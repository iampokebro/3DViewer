# Vulkan 3D Viewer

A native C++20 **Vulkan** 3D model viewer with **dual-backend ray tracing** (Normal Cores by default, plus Hardware RT Cores via `VK_KHR_ray_query`), **glTF/demo keyframe animations**, **rigid body physics**, and built-in **glTF 2.0**, **GLB 2.0**, and **FBX** (ASCII & Binary 7.x) loaders.

## Features
- **Dual-Backend Ray Tracing**
  - **Normal Cores (Default):** Vulkan compute shader 2-level BVH ray tracer — runs on any Vulkan GPU
  - **RT Cores (Hardware):** Vulkan `VK_KHR_ray_query` acceleration structure tracer for NVIDIA RTX / hardware RT GPUs
  - Controls: **Max Bounces (1–6)**, **Samples/Frame (1–8)**, **Exposure**, **Shadows + Softness**, **Reflections + Strength**, **Ambient Occlusion**, **Smooth Progressive Accumulation**, **Reset Accum**, and live FPS / frame-time / sample readout
- **Standard Rasterizer**
  - Fast PBR-inspired 3-point lighting with ACES tone mapping
  - Modes: **Shaded (PBR)**, **Wireframe**, **Surface Normals**
  - Toggleable studio floor / reference grid + FOV slider
- **Animation Player**
  - Supports **glTF / GLB keyframe animations** (`STEP`, `LINEAR`, `CUBICSPLINE` for translation, rotation slerp, scale)
  - Built-in animated showcase clips (`Showcase Orbit`, `Pulse & Spin`) + `Gentle Turntable` mode for static models
  - Controls: clip selector, **Play / Pause**, **Restart**, **Loop**, live **Timeline Scrubber**, and **Speed (0.1×–3.0×)**
- **Rigid Body Physics**
  - Real-time rigid body simulation for the loaded 3D model (ground bounce, tipping/torque, friction)
  - **Drop Demo Balls** spawns 6 glossy/metallic spheres and cubes colliding with the model and floor
  - Works seamlessly in Rasterizer, Normal-Core Ray Tracing, AND Hardware RT-Core Ray Tracing
  - Controls: **Enable**, **Play / Pause**, **Drop / Reset**, **Kick / Impulse!**, **Gravity**, **Bounce**, **Friction**
- **Built-in Loaders:** `.gltf`, `.glb`, `.fbx` (ASCII & Binary with zlib decompression), drag & drop, Windows "Open with" / Default Apps support

## Controls
- **Left-drag**: Orbit camera
- **Right-drag / Middle-drag**: Pan camera
- **Mouse wheel**: Zoom
- **`R`**: Reset camera
- **`T`**: Toggle Ray Tracing
- **`1` / `2` / `3`**: Shaded / Wireframe / Surface Normals
- **`G`**: Toggle studio floor / grid
- **`Space`**: Play / Pause animation

## Build & Install
```bat
build.bat
build_msi.bat
```
Run [Vulkan3DViewer-1.1.0-x64.msi](dist/Vulkan3DViewer-1.1.0-x64.msi) to install into `Program Files` with the custom 3D logo, Desktop & Start Menu shortcuts, and **Open with / Default Apps** registration for `.gltf`, `.glb`, and `.fbx`.
"# 3DViewer" 
