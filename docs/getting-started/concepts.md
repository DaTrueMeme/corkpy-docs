---
icon: lucide/lightbulb
---

# Core concepts

A short tour of the ideas every corkpy page assumes.

## Package map

```text
corkpy
├── renderer            CorkRenderer: the one object that draws everything
├── core/               Node, Transform, Mesh, primitives, model loaders, Layer, Overlay2D, Controller
├── env/                Scene, Camera, lights, Sun, FogVolume, Material, Batch, LODModel, Animator, GIF textures
├── collision/          Colliders, CollisionWorld, raycast, CharacterController, RigidBody
├── ai/                 NavGrid, NavAgent, AgentGroup
├── audio/              Mixer: 3D positional sound
├── debug/              Debug: immediate-mode overlay, HUD, shapes
└── util/               move_on_track
```

corkpy uses **explicit imports**. Importing `corkpy` itself exposes only `__version__`:

```python
from corkpy.renderer import CorkRenderer
from corkpy.env.scene import Scene
from corkpy.env.camera import Camera
from corkpy.core.node import Node
from corkpy.core.transform import Transform
```

The full table of import paths is on the [API index](../reference/api-index.md).

## The coordinate system

<div class="grid" markdown>

!!! abstract "World space"

    - **Right-handed**, **+Y is up**.
    - A camera with `yaw = 0` looks down **-Z**.
    - **Positive yaw turns left** (counter-clockwise seen from above), `pitch` is elevation.
    - 1 world unit is whatever you decide; physics defaults assume **1 unit = 1 metre**.

!!! abstract "Angles"

    | Where | Unit |
    | --- | --- |
    | `Transform.rotation` | **degrees** (Euler, applied as `Rz · Ry · Rx`) |
    | `Camera.yaw`, `Camera.pitch` | **radians** |
    | `Camera.fov`, light cones, `Sun.pitch / yaw` | **degrees** |
    | `RigidBody.angular_velocity` | **radians / second** |

</div>

!!! warning "Camera uses radians, everything else uses degrees"

    This is the most common source of confusion. `camera.yaw = 90` is *not* a quarter turn; use
    `math.radians(90)`. `node.transform.rotation[1] = 90` *is* a quarter turn.

### Matrices

All matrices are **row-major numpy 4×4 arrays that transform column vectors** (`p' = M @ p`), with
translation in the last column. They are uploaded to the GPU transposed for you.

```python
world = node.world_matrix()        # copy: free to modify
position = world[:3, 3]
```

`Transform.matrix()` returns a fresh copy; `matrix_ref()` and `Node.world_matrix_ref()` return the cached array
itself for hot paths and must be treated as **read-only**.

### Textures and UVs

UV `(0, 0)` is the **bottom-left** of an image, as in OBJ and OpenGL. glTF's top-left origin is converted
for you when a model loads. Diffuse textures are treated as sRGB colour (gamma 2.2) and lit in linear space;
data maps (normal, roughness, metallic, AO, height) are never gamma-converted.

## The scene graph

A [`Scene`](../rendering/scene-and-nodes.md#scene) owns a tree of `Node`s, the list of lights, the sun, the ambient
colour and a [`CollisionWorld`](../physics/collision.md). A node has a `Transform`, optional drawable
`parts`, an optional `collider`, and children. A child's transform is relative to its parent.

```mermaid
graph TD
    root[scene.root] --> player
    root --> level
    player --> hitbox["hitbox (collider only)"]
    player --> gun["gun (parts)"]
    level --> tree1[tree]
    level --> tree2[tree]
```

## Anatomy of a frame

```mermaid
flowchart LR
    A[Events + input] --> B[Gameplay update]
    B --> C["collision.update()"]
    C --> D[Controllers / bodies / agents]
    D --> E["update_lods / update_animators"]
    E --> F["mixer.update"]
    F --> G["renderer.render()"]
    G --> H["pygame.display.flip()"]
```

A typical per-frame order:

```python
dt = clock.tick(60) / 1000

# 1. input and game logic
# 2. physics
scene.collision.update()                 # refresh non-static colliders from their nodes
ctl.update(dt, wish, jump)               # CharacterController
for body in bodies: body.update(dt)      # RigidBody
group.update(dt, target=ctl.feet)        # AgentGroup

# 3. things that depend on the camera or time
update_lods(scene, camera.position)      # LODModel + Batch level selection
update_animators(scene, dt)              # skeletal animation
mixer.update(dt, camera)                 # 3D audio

# 4. draw
renderer.render()
pygame.display.flip()
```

!!! tip "One renderer per process"

    corkpy is designed around a single `CorkRenderer` and window. Scenes, mixers and debug overlays are ordinary
    objects with no hidden global state, except the model cache, which is shared at class level on `CorkRenderer`
    (see [Models](../rendering/models.md#caching)).

## Naming conventions

- **Nodes are named.** `scene.find("player")` returns the first visible node with that name.
- **Settings are plain attributes.** Almost every setting (`light.color`, `material.opacity`,
  `renderer.shadow_softness`, `batch.max_distance` ...) can be changed at any time and is read again next frame.
- **Handles go dead, they don't raise.** Audio `Source`s and batch `Instance`s are cheap handles; see each page for
  what happens after removal.
- **Errors are specific.** Invalid enum-like values (`alpha`, `filter`, `shape`) raise `ValueError` listing the valid
  choices.
