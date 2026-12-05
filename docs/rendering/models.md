---
icon: lucide/box
---

# Loading models

```python
parts = renderer.load_model("assets/tree.glb")
tree = scene.add(Node("tree", Transform(position=(4, 0, 0)), parts=parts))
```

`load_model(path, filter="mipmap", alpha=None)` returns a [`ModelParts`](primitives-and-meshes.md#modelparts):
one `(Mesh, Material)` part per material in the file.

| Argument | Meaning |
| --- | --- |
| `path` | A `.obj` (with `.mtl`), `.gltf` or `.glb` file |
| `filter` | Texture filter for this model's textures (see [filters](renderer.md#texture-filters)) |
| `alpha` | How to treat parts whose texture has transparent pixels: `None` / `"cutout"` (default), `"blend"` for true translucency, or `"opaque"` to ignore transparency |

Each part's `Material` is named after its material in the file and remembers which texture files it used
([`Material.properties()`](materials.md#inspecting-a-material)).

!!! warning "Unsupported extensions return an empty list"

    A path that is not `.obj`, `.gltf` or `.glb` returns `[]` instead of raising. Check `if not parts:` when the file
    name comes from outside your code. (`LODModel` and `Batch` do this check for you and raise a `ValueError`.)

## Wavefront OBJ

- Faces of any size are fan-triangulated, negative (relative) indices are supported.
- **Normals are generated** when missing; **tangents are computed from the UVs** for normal mapping.
- One part is produced per `usemtl` material.
- The `.mtl` file named by `mtllib` is read from the same folder.

### Supported `.mtl` keys

| Key | Becomes |
| --- | --- |
| `Kd` | Material colour |
| `Ks` | Specular (the average of the three components) |
| `Ns` | Shininess (clamped to 1 to 256) |
| `map_Kd` | Diffuse texture |
| `map_Bump`, `bump`, `norm` | Normal map |
| `map_Pr` / `Pr` | Roughness texture / value (switches the part to PBR) |
| `map_Pm` / `Pm` | Metallic texture / value (switches the part to PBR) |
| `map_ao` | Ambient occlusion map |
| `map_orm` | Packed map: R = ambient occlusion, G = roughness, B = metallic |
| `disp`, `map_disp`, `displacement` | Height map for [parallax displacement](materials.md#displacement-parallax) |

!!! note "Limitations"

    Texture file names containing spaces are not supported in `.mtl` files (option flags such as `-bm 1.0` are
    fine). A texture path that does not exist on disk is skipped silently and the part falls back to a plain white
    texture.

## glTF 2.0 (`.gltf`, `.glb`)

Both external-buffer `.gltf` files and binary `.glb` files load, including embedded images and `data:` URIs.

- **Static models** (no animations or skins) are flattened: every node transform is baked into the vertices, so
  they are exactly as cheap as an OBJ.
- **Animated models** keep their node hierarchy in a `Rig`, and *all* of their meshes draw through the skinning
  shader. Play them with an [`Animator`](../animation/animator.md).
- Materials map onto the PBR path: base colour to diffuse, metallic-roughness texture to roughness (G) and metallic
  (B), occlusion texture to ambient occlusion (R). glTF alpha modes map to `opaque`, `cutout` (`MASK`) and
  `blend` (`BLEND`); `doubleSided` is honoured.
- UVs are converted from glTF's top-left origin to corkpy's bottom-left origin.

!!! failure "Not supported"

    Draco or meshopt-compressed meshes (an error: re-export without compression), morph targets, vertex colours, a
    second UV set, `KHR_texture_transform`, emissive materials, and glTF cameras and lights. Sparse accessors work for
    plain attributes only.

## Caching

Models are cached by `(path, filter, alpha)`. Loading the same model twice returns the **same** `ModelParts`, so
100 trees share one set of GPU buffers.

```python
a = renderer.load_model("tree.obj")
b = renderer.load_model("tree.obj")
assert a is b
```

Because parts are shared, **do not edit them in place**. To give one node a different look use
[`node.set_material(...)`](scene-and-nodes.md#changing-materials-per-node); to change a material everywhere use
[`delete_material`](materials.md#deleting-a-material) or edit the `Material` itself.

!!! info "Class-level cache"

    The cache (`CorkRenderer._MODEL_CACHE`) is shared across the whole process. It assumes a single renderer and
    GL context.

## Collision from a model

```python
from corkpy.collision import Collider

parts = renderer.load_model("assets/building.obj")
building = Node("building", Transform(position=(0, 0, 10)), parts=parts,
                collider=Collider.mesh(parts))              # exact triangle collision, static
scene.add(building)
```

The triangle BVH is built once per model and shared by every instance. See
[Collision](../physics/collision.md#mesh).
