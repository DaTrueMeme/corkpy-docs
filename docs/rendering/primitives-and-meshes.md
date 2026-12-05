---
icon: lucide/shapes
---

# Primitives and meshes

## Primitives

Six procedural shapes are built in. All are centred on the origin, wound counter-clockwise facing outward, and have
tangents, so normal maps work on them.

| Kind | Arguments (defaults) |
| --- | --- |
| `"plane"` | `width=1, height=1, facing="+y"` |
| `"cube"` | `size=(1, 1, 1)` (a number makes a cube) |
| `"sphere"` | `radius=0.5, segments=32, rings=16` |
| `"cylinder"` | `radius=0.5, height=1, segments=32, caps=True` |
| `"cone"` | `radius=0.5, height=1, segments=32, cap=True` |
| `"torus"` | `radius=0.5, tube=0.15, segments=32, tube_segments=16` (`radius` is to the middle of the tube) |

Every one also accepts `repeat` and `tile_size` for [texture tiling](#texture-tiling).

```python
node = Node.primitive(renderer.ctx, "cylinder", material, name="pillar",
                      radius=0.4, height=3, segments=24)
```

!!! note "Planes are one-sided"

    A plane faces `"+y"` by default (a floor). Other facings are `"+z"` (a wall or screen), `"-z"`, `"+x"`,
    `"-x"` and `"-y"` (a ceiling). Because back faces are culled, a plane is invisible from behind unless its material
    is `double_sided`.

### Texture tiling

By default a texture is stretched once across each face. Two arguments change that:

| Argument | Effect |
| --- | --- |
| `repeat=(u, v)` | Repeat the texture this many times across each face (a number means `(n, n)`) |
| `tile_size=...` | World units covered by **one** repeat (number or `(u, v)`). Overrides `repeat` |

`tile_size` keeps pixel density constant regardless of object size, so big walls never stretch:

```python
wall = Node.primitive(ctx, "cube", brick_mat, size=(8, 3, 0.3), tile_size=1.0)
# front face repeats 8 x 3 times, the thin side face 0.3 x 3, the top 8 x 0.3, all at the same density
```

Textures wrap by default, so repeats above 1 just work.

## Mesh

A `Mesh` holds the GPU vertex and index buffers of one piece of geometry.

```python
from corkpy.core.mesh import Mesh

mesh = Mesh(ctx, vertices, indices)                       # raw data
mesh = Mesh.primitive(ctx, "sphere", radius=1.0)          # or from a primitive
mesh = Mesh.plane(ctx, 10, 10, facing="+y", tile_size=2)  # shortcut
```

### Vertex layout

A vertex is **12 floats**: `pos3  normal3  uv2  tangent4` (the tangent's `w` is the bitangent handedness).
Indices are `uint32`. Skinned meshes (`SkinnedMesh`) add `joints4 weights4` for **20 floats**.

### Members

| Member | Meaning |
| --- | --- |
| `mesh.positions` | `(n, 3)` float32 CPU copy of the vertex positions (used by collision and bounds) |
| `mesh.indices` | `(m,)` uint32 CPU copy of the indices |
| `mesh.owned` | `True` for meshes made by `Node.primitive`: freed with the last node using them |
| `mesh.released` | `True` after `release()`; drawing a released mesh raises `RuntimeError` |
| `mesh.release()` | Free the GPU buffers (the CPU positions stay, so collision keeps working). Idempotent |

!!! warning "Who frees what"

    - Meshes from `Node.primitive` are `owned` and freed automatically.
    - Meshes from `load_model()` are shared through the model cache and are never freed behind your back.
    - Meshes you build yourself are yours: call `release()` when done.

## ModelParts

`renderer.load_model()` returns a `ModelParts`, which is a plain `list` of `(Mesh, Material)` that also remembers
where it came from:

```python
parts = renderer.load_model("models/car.obj")
parts.path          # "models/car.obj" (exactly as you passed it)
parts.filter        # texture filter used
parts.alpha         # alpha override used (None = automatic)
parts.rig           # skeleton + animation data for animated glTF, else None
parts.animations    # {clip name: AnimationClip}, empty if none
```

A node built from it reports `node.model_path`.

## Sizing colliders from geometry

```python
from corkpy.collision import bounds, Collider

size, center = bounds(parts)                  # local-space bounding box of a parts list
node.collider = Collider.box(size)
```

For exact collision against a model's triangles use [`Collider.mesh(parts)`](../physics/collision.md#mesh).

## Vertex data helpers

`corkpy.core.util` provides the small maths helpers the engine uses and that you may find handy:

| Function | Description |
| --- | --- |
| `perspective(fovy_deg, aspect, near, far)` | OpenGL perspective projection matrix |
| `look_at(eye, target, up=(0, 1, 0))` | View matrix |
| `mouse_offset(mouse_pos, renderer, offset=(0, 0), inside_only=False)` | Window mouse position to viewport pixels (`None` if outside and `inside_only`) |
