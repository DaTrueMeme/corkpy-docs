---
icon: lucide/book-marked
---

# API index

Where to import everything from. corkpy uses explicit module paths: `import corkpy` exposes only `__version__`.

## Core

| Name | Import | Docs |
| --- | --- | --- |
| `CorkRenderer` | `from corkpy.renderer import CorkRenderer` | [Renderer](../rendering/renderer.md) |
| `Scene` | `from corkpy.env.scene import Scene` | [Scene](../rendering/scene-and-nodes.md#scene) |
| `Camera` | `from corkpy.env.camera import Camera` | [Camera](../rendering/camera.md) |
| `Node` | `from corkpy.core.node import Node` | [Nodes](../rendering/scene-and-nodes.md#node) |
| `Transform` | `from corkpy.core.transform import Transform` | [Transform](../rendering/scene-and-nodes.md#transform) |
| `Mesh`, `SkinnedMesh`, `ModelParts` | `from corkpy.core.mesh import ...` | [Meshes](../rendering/primitives-and-meshes.md) |
| `perspective`, `look_at`, `mouse_offset` | `from corkpy.core.util import ...` | [Meshes](../rendering/primitives-and-meshes.md#vertex-data-helpers) |
| `Layer` | `from corkpy.core.layer import Layer` | [Layers](../rendering/layers.md) |
| `Overlay2D`, `Sprite2D` | `from corkpy.core.overlay2d import ...` | [2D overlay](../rendering/overlay2d.md) |
| `Controller`, `Btn`, `Axis` | `from corkpy.core.controller import ...` | [Controller](../input/controller.md) |

## Environment

| Name | Import | Docs |
| --- | --- | --- |
| `Material`, `ALPHA_MODES` | `from corkpy.env.material import ...` | [Materials](../rendering/materials.md) |
| `Light`, `PointLight`, `SpotLight`, `AreaLight` | `from corkpy.env.light import ...` | [Lighting](../rendering/lighting.md#local-lights) |
| `Sun` | `from corkpy.env.sun import Sun` | [Sun](../rendering/lighting.md#the-sun) |
| `FogVolume` | `from corkpy.env.fog import FogVolume` | [Fog](../rendering/fog.md) |
| `Batch`, `Instance` | `from corkpy.env.batch import ...` | [Batching](../rendering/batch.md) |
| `LODModel`, `update_lods` | `from corkpy.env.lod import ...` | [LOD](../rendering/lod.md) |
| `Animator`, `update_animators` | `from corkpy.env.animator import ...` | [Animation](../animation/animator.md) |
| `AnimatedTexture` | `from corkpy.env.animated_texture import AnimatedTexture` | [Animated textures](../rendering/materials.md#animated-textures) |

## Collision

All of these are exported from `corkpy.collision`:

`Collider`, `Sphere`, `Box`, `Capsule`, `MeshShape`, `bounds`, `ALL_LAYERS`, `CollisionWorld`, `Contact`,
`CharacterController`, `wish_from_yaw`, `RigidBody`, `raycast`, `camera_ray`, `ray_aabb`, `ray_triangles`, `Hit`.

See [Collision](../physics/collision.md), [Character controller](../physics/character-controller.md),
[Rigid bodies](../physics/rigidbody.md) and [Ray casting](../physics/raycasting.md).

## AI

`from corkpy.ai import NavGrid, NavAgent, AgentGroup`. See [Navigation](../ai/navigation.md) and
[Agents](../ai/agents.md).

## Audio

`from corkpy.audio import Mixer, Source, SoundAsset, Listener, Group, MODELS`. See [Mixer](../audio/mixer.md).

## Debug

`from corkpy.debug import Debug, HandleGroup, Item, colors, shapes, palette, parse_color, ramp`.
See [Debug overlay](../debug/debug-overlay.md).

## Utilities

`from corkpy.util.move_on_track import move_on_track`. See [Moving along a track](../utilities/move-on-track.md).

## Internal modules

Useful to know about, but not part of the everyday API:

| Module | Contents |
| --- | --- |
| `corkpy.core.primitives` | `plane`, `cube`, `sphere`, `cylinder`, `cone`, `torus`, `build(kind, **kw)` |
| `corkpy.core.animation` | `Rig`, `Skin`, `AnimationClip`, `MAX_JOINTS`, quaternion helpers |
| `corkpy.core.model_types.obj_loader` | `load_obj`, `parse_mtl` |
| `corkpy.core.model_types.gltf_loader` | `load_gltf` and the `Gltf*` result classes |
| `corkpy.collision.narrow` | Analytic narrow-phase tests |
| `corkpy.collision.bvh` | `BVH` triangle hierarchy |
| `corkpy.ai.navrules` | Role resolution for the nav bake |
| `corkpy.audio.backends`, `corkpy.audio.loader` | Output backends and file decoding |
