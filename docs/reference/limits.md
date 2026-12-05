---
icon: lucide/ruler
---

# Limits and constants

## Renderer

| Constant | Value | Notes |
| --- | --- | --- |
| `CorkRenderer.MAX_LIGHTS` | `8` | Lights drawn per frame; also sizes the arrays in the shaders |
| `scene.max_lights` | `8` | Per-scene cap, never above `MAX_LIGHTS` |
| `CorkRenderer.MAX_SHADOW_SLOTS` | `16` | Shadow-atlas tiles per frame (point light = 6, others = 1) |
| `CorkRenderer.MAX_FOG` | `4` | Fog volumes per frame |
| `CorkRenderer.shadow_size` | `2048` | Tile size in the local-light atlas |
| `Sun.shadow_size` | `4096` | Sun shadow map size |
| `corkpy.core.animation.MAX_JOINTS` | `128` | Joints per skin |
| Animation bake rate | `30` fps | All clips are baked on load |

## Texture units

The engine reserves these units; keep clear of them if you bind your own textures.

| Unit | Use |
| --- | --- |
| `0` to `5` | Material textures (diffuse, normal map, and the PBR maps) |
| `8` | Local-light shadow atlas |
| `9` | Sun shadow map |
| `10`, `11` | Debug overlay (depth, glyph atlas) |
| `15` | `Overlay2D` |

## Collision

| Limit | Value |
| --- | --- |
| Static grid cells before a collider counts as "large" | `512` |
| Mesh colliders | static targets only (no mesh-vs-mesh) |
| `RigidBody` sub-step | at most 1/120 s, at most 32 per update, `dt` capped at 0.1 s |
| `CharacterController` | `dt` capped at 0.25 s, sub-steps of at most 1/30 s |

## Audio

| Limit | Value |
| --- | --- |
| `Mixer.max_voices` | `64` default |
| `Mixer.max_sources` | `2048` default |
| Groups | `64` |
| `Source.priority` | `-8` to `8` |
| `Source.pitch` | `0.01` to `32` |

## Debug overlay and HUD

`Debug` text is rasterised into a single glyph atlas at `font_size`; `Overlay2D` keeps a pool of 32 upload textures by
surface size.

## Model formats

| Format | Supported |
| --- | --- |
| `.obj` + `.mtl` | Yes (including PBR extension keys) |
| `.gltf`, `.glb` | Yes (no Draco/meshopt, no morph targets) |
| `.fbx`, `.dae`, others | No (`load_model` returns `[]`) |
