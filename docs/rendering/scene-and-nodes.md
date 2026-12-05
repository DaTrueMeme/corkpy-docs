---
icon: lucide/network
---

# Scene, nodes and transforms

## Scene

```python
from corkpy.env.scene import Scene

scene = Scene()
```

| Member | Default | Meaning |
| --- | --- | --- |
| `scene.root` | `Node("root")` | Top of the scene graph |
| `scene.lights` | `[]` | List of [lights](lighting.md#local-lights); append to add |
| `scene.max_lights` | `8` | Cap on lights drawn (never more than `CorkRenderer.MAX_LIGHTS`) |
| `scene.sun` | a `Sun` (pitch 40, yaw 35) | The [sun](lighting.md#the-sun); set to `None` to remove it |
| `scene.ambient` | sky blue `(0.53, 0.81, 0.92)` | Ambient light colour **and the clear/background colour** |
| `scene.collision` | `CollisionWorld()` | The [collision world](../physics/collision.md) |

| Method | Description |
| --- | --- |
| `scene.add(node)` | Add `node` to `scene.root` **and** register it (and its descendants) with the collision world. Returns the node |
| `scene.find(name)` | First *visible* node with that name, or `None` |

!!! tip "`scene.add` vs `scene.root.add`"

    `scene.root.add(node)` only attaches the node to the graph. Colliders are not active until you also call
    `scene.collision.add(node)`. `scene.add(node)` does both. Use `scene.root.add` for things with no collider
    (decals, [fog volumes](fog.md)).

## Transform

Position, rotation and scale of a node, relative to its parent.

```python
from corkpy.core.transform import Transform

t = Transform(position=(1, 0, 2), rotation=(0, 90, 0), scale=(1, 1, 1))
t.position[1] += 0.5          # in place
t.rotation[1] = 45            # euler degrees: X, Y, Z
t.scale = (2, 2, 2)           # or assign a whole value
```

- `rotation` is **Euler degrees**, composed as `T · Rz · Ry · Rx · S`.
- The matrix is **cached** and compared by value, so in-place edits like `t.rotation[1] = 30` are picked up
  automatically.
- `t.matrix()` returns a fresh copy you may modify; `t.matrix_ref()` returns the cached array (read-only).
- Static helpers: `Transform.translation(v)`, `Transform.scaling(v)`, `Transform.rotation_euler(rx, ry, rz)`.

## Node

A node is "a thing in the scene": a transform, optional drawable parts, an optional collider and children.

```python
from corkpy.core.node import Node

node = Node("crate",
            transform=Transform(position=(0, 1, 0)),
            parts=renderer.load_model("assets/crate.obj"),
            cast_shadows=True, receive_shadows=True,
            collider=None)
```

### Constructor

| Argument | Default | Meaning |
| --- | --- | --- |
| `name` | `""` | Label for `scene.find`, debug text and nav rules |
| `transform` | `Transform()` | Local transform |
| `parts` | `[]` | List of `(Mesh, Material)`; usually from `load_model` or `Node.primitive` |
| `cast_shadows` | `True` | Draw into shadow maps |
| `receive_shadows` | `True` | Be darkened by shadows |
| `collider` | `None` | A [`Collider`](../physics/collision.md#colliders) |
| `node_type` | `"unknown"` | `"primitive"`, `"model"`, `"lod"`, `"batch"` or `"unknown"` (informational) |
| `model_path` | `None` | Remembered source path when you load models some other way |
| `animator` | `None` | Set automatically by `Animator(node)` |

A node with a collider and **no parts is invisible**, which makes it a perfect hidden hitbox:

```python
car.add(Node("hitbox", Transform(position=(0, 0.7, 0)), collider=Collider.box((2, 1.4, 4.4))))
```

### Building from a primitive

```python
cube = Node.primitive(renderer.ctx, "cube", material, name="crate",
                      transform=Transform(position=(0, 0.5, 0)),
                      size=(1, 1, 1), tile_size=1.0)          # extra kwargs go to the primitive builder
```

The mesh made this way is **owned** by the node: deleting the last node using it frees its GPU buffers. See
[Primitives and meshes](primitives-and-meshes.md).

### Tree operations

| Member | Description |
| --- | --- |
| `node.add(child)` / `node.remove(child)` | Attach or detach a child; returns the child |
| `node.parent`, `node.children` | The tree links |
| `node.visible` | `False` hides the node **and its children** (drawing, shadows, ray casts) |
| `node.walk()` | Iterate this node and descendants, skipping hidden subtrees |
| `node.walk_all()` | Same, but includes hidden nodes |
| `node.world_matrix()` | World 4×4 matrix (copy) |
| `node.world_matrix_ref()` | Same without the copy (read-only) |
| `node.delete(release=True)` | Remove from the scene, collision and parent, see below |

### Deleting

```python
enemy.delete()                       # gone: from parent, collision world, and primitive GPU buffers freed
enemy.delete(release=False)          # keep GPU buffers so parent.add(enemy) can bring it back (undo)
```

`delete()` unregisters the colliders of the node and its descendants, so nothing keeps colliding with something that
is gone. Models loaded with `load_model` are shared through the model cache and are **never freed** by `delete`.
Deleting twice is harmless; the scene root cannot be deleted (`ValueError`).

### What a node knows about itself

Handy for editors and inspectors:

| Property | Meaning |
| --- | --- |
| `node.model_path` | Path the model was loaded from, or `None` |
| `node.materials` | The distinct `Material`s used by its parts, in order |
| `node.node_type` | `"primitive"`, `"model"`, `"lod"`, `"batch"`, `"unknown"` |

### Changing materials per node

Models are shared, so editing a part's material would change every node using it. `set_material` swaps materials for
**one node only**:

```python
node.set_material(red)                 # every part
node.set_material(red, part=0)         # one part by index
node.set_material(red, part=old_mat)   # the parts currently using old_mat
```

Make the replacement with [`make_material`](materials.md#make_material) or
[`clone_material`](materials.md#cloning-and-swapping).

## Finding and grouping

```python
for n in scene.root.walk():
    if n.name.startswith("coin"):
        n.visible = False

player = scene.find("player")
```

Group objects by parenting them to an empty `Node`; moving, rotating or scaling the parent moves them all. If a
group needs a collider, put it on an invisible child node (see above).
