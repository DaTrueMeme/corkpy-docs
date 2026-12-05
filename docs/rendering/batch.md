---
icon: lucide/boxes
---

# Batching (GPU instancing)

A `Batch` draws **many copies of one model** with GPU instancing: one draw call per mesh part (per level) for *all*
the instances, instead of one per object. That is what makes forests, rocks and grass cheap.

```python
from corkpy.env.batch import Batch
from corkpy.env.lod import update_lods

forest = Batch(renderer,
               ["tree_full.obj", "tree_third.obj", "tree_half.obj", "tree_quarter.obj"],
               max_distance=80, hide_beyond_max=True, name="forest")
scene.add(forest)

for x, z in spots:
    forest.add(position=(x, 0, z), rotation=(0, random.uniform(0, 360), 0))

# every frame
update_lods(scene, camera.position)
```

## Constructor

```python
Batch(renderer, levels, max_distance=50.0, name="batch", transform=None,
      cast_shadows=True, receive_shadows=True, filter="mipmap", alpha=None,
      hide_beyond_max=False, capacity=256, frustum_cull=True,
      chunk_size=None, shadow_cull=False)
```

| Argument | Meaning |
| --- | --- |
| `renderer` | The `CorkRenderer` (loads the models, needs the GPU) |
| `levels` | One model path, or a list of paths, **highest detail first** |
| `max_distance` | Distance at which the last level takes over (must be `> 0`) |
| `hide_beyond_max` | `True`: instances farther than `max_distance` are not drawn at all |
| `capacity` | Instances to make room for up front (it grows by itself) |
| `frustum_cull` | Skip instances outside the camera's view. Flip any time |
| `chunk_size` | `None` for a normal batch; a number `> 0` makes a [chunked](#chunked-batches) batch. Fixed once made |
| `shadow_cull` | Shadow passes draw only what the main pass draws. See [Culling](#culling) |

The batch's **own transform** moves, rotates or scales the whole group. Animated (skinned) models are rejected with a
`ValueError`: instancing can't pose each copy.

## Instances

```python
tree = forest.add(position=(10, 0, 4), rotation=(0, 90, 0), scale=(1, 1.2, 1))
tree.position[1] += 0.5       # edit in place...
tree.rotation = (0, 45, 0)    # ...or assign
tree.remove()                 # remove (the handle is dead afterwards: using it raises)
```

| Method | Description |
| --- | --- |
| `batch.add(item=None, *, position, rotation, scale)` | Add one instance and return it. Omitted values are `0 / 0 / 1`. Pass a `Transform` or `Node` as `item` to copy its numbers |
| `batch.add_many(positions, rotations=None, scales=None)` | Add many at once (much faster than a loop). Arrays shaped `(n, 3)`. Returns the instances |
| `batch.remove(instance)` | Same as `instance.remove()`. The last instance takes the freed slot, so order is not kept |
| `batch.clear()` | Remove every instance |
| `len(batch)`, `iter(batch)`, `batch.instances` | Count and iteration |
| `instance.level` | Level showing at the last update (`0` = full detail), or `None` if hidden |
| `batch.mark_dirty()` | See [chunked batches](#chunked-batches) |

```python
import numpy as np
rng = np.random.default_rng(1)
pts = rng.uniform(-100, 100, (5000, 3)) * (1, 0, 1)
grass.add_many(pts, rotations=np.c_[np.zeros(5000), rng.uniform(0, 360, 5000), np.zeros(5000)])
```

!!! tip "Keep the handle fresh"

    Read `tree.position[1] = ...` fresh each time rather than keeping the array: the batch moves its storage when it
    grows, and a copy you kept would no longer reach the batch.

Changed instances are noticed automatically: move one (or all) and the next frame picks it up. A batch nobody touches
costs **no uploads at all**.

## Levels of detail

Levels work exactly like [`LODModel`](lod.md), but **per instance**: the range `0 … max_distance` is cut into one equal
slice per level.

| Info | |
| --- | --- |
| `batch.level_count`, `batch.level_paths` | The levels |
| `batch.level_counts` | Instances at each level as of the last update (culled ones included, they still cast shadows) |
| `batch.hidden_count` | Hidden by `hide_beyond_max` |
| `batch.drawn_count`, `batch.culled_count` | Drawn by the main pass / skipped for being off-screen |
| `batch.max_distance` | Change any time |

`update_lods(scene, camera.position)` also updates every batch. You can call `batch.update(point)` yourself too.

## Culling

### Frustum culling (on by default)

Instances outside the camera's view are not drawn in the main pass: behind the camera, off the sides, top or bottom,
past the far plane. The test uses the model's **real bounding box** (the union over all its levels), carried through each
instance's transform and the batch's own. An instance is skipped only when its **whole** box is outside one edge of the
view (plus a 5% safety margin), so even one corner touching the screen keeps it and nothing visibly pops at the edges.
The renderer does this every frame; there is nothing to call.

### Shadow culling (off by default)

Shadow passes still draw off-screen instances by default, because a tree behind you can cast its shadow into view.
Every shadow-casting light draws the whole batch again, so `shadow_cull=True` can cut a big batch's shadow cost a lot.
The price: something just outside the screen no longer casts its shadow into it, which shows on big objects (trees,
rocks, buildings) but hardly ever on grass. Needs `frustum_cull`; can be flipped any time.

## Chunked batches

For big **static** scatters (grass, flowers, pebbles), set `chunk_size`. Instances are sorted into square cells (in the
batch's own x/z) once, and each cell gets its own GPU buffer uploaded once. Every frame the batch only looks at the
cells (a few hundred boxes) instead of every instance. **90,000 blades of grass cost about the same as a few hundred
cells.**

```python
grass = Batch(renderer, ["grass_hi.obj", "grass_lo.obj"], max_distance=75,
              hide_beyond_max=True, chunk_size=10.0, cast_shadows=False)
```

What changes compared with a normal batch:

- **Level and hiding are per cell**, never per instance. A cell uses the level of its *nearest* point and is hidden only
  when all of it is beyond `max_distance`, so nothing is drawn at lower detail (or hidden earlier) than it would be per
  instance; a little extra is drawn near edges. 5 to 20 units is a typical `chunk_size`: keep it well below
  `max_distance / levels`.
- **Instance data is not checked every frame.** `add`, `add_many`, `remove`, `clear` and assigning an attribute
  (`inst.position = ...`) are noticed; an **in-place** edit (`inst.position[1] += 1`) needs `batch.mark_dirty()`.
- **Any change rebuilds every cell buffer**, and so does moving the batch's own transform: chunks are for things that
  stay put. Moving things need a normal batch.
- Culling is per cell, so a cell with one blade on screen is drawn completely.

Extra info: `batch.chunk_count`, `batch.drawn_chunks`, `batch.chunk_size`.

## Good to know

!!! note "Limitations"

    - All instances **share the model's materials**: changing a material changes every instance. For a different look make
      another batch.
    - Instances have **no colliders** and raycasts do not hit them (the batch draws, it does not collide).
    - `"blend"` materials are not sorted between instances of one batch.
    - Only the built-in `"lit"` and `"screen"` materials can be instanced.
    - Batches are not drawn inside a [`Layer`](layers.md).
    - `batch.delete()` frees the batch's GPU buffers; the models stay (they are shared).

??? tip "Collision for batch instances"

    Batches don't collide, but you can make a few nodes with `Collider`s on invisible hitbox nodes near the player
    (for example only the trees within 15 units), or use a coarse `Collider.box` per instance registered on demand.
