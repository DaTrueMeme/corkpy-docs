---
icon: lucide/gauge
---

# Level of detail

`LODModel` is a node with **several models**, one per level of detail (highest detail first), that swaps between them by
distance.

```python
from corkpy.env.lod import LODModel, update_lods
from corkpy.core.transform import Transform

tree = LODModel(renderer,
                ["tree_full.obj", "tree_third.obj", "tree_half.obj", "tree_quarter.obj"],
                max_distance=80, name="tree",
                transform=Transform(position=(10, 0, 4)))
scene.add(tree)

# every frame (or whenever you like): one call for every LODModel AND Batch in the scene
update_lods(scene, camera.position)
```

## How the level is chosen

`max_distance` is the distance **from which the last level is used**. The range `0 … max_distance` is cut into one equal
slice per level. With 4 levels and `max_distance = 8`:

| Distance | Level |
| --- | --- |
| `<= 2` | 1 (`levels[0]`, full detail) |
| `2 < d <= 4` | 2 (`levels[1]`) |
| `4 < d <= 6` | 3 (`levels[2]`) |
| `> 6` | 4 (`levels[3]`, and it stays there forever) |

The distance is measured from the given point to the node's **world position** (parents included). With a single level
there is nothing to switch.

## Constructor

```python
LODModel(renderer, levels, max_distance=50.0, name="lod", transform=None,
         cast_shadows=True, receive_shadows=True, collider=None,
         filter="mipmap", alpha=None, hide_beyond_max=False)
```

| Argument | Meaning |
| --- | --- |
| `levels` | Model paths, highest detail first |
| `max_distance` | Distance at which the last level takes over (`> 0`), changeable any time (for example from a graphics-quality setting) |
| `filter`, `alpha` | Passed to `renderer.load_model` for every level |
| `hide_beyond_max` | `True`: hide the model completely (`visible = False`, children included) once the distance is **past** `max_distance`. Toggle any time |
| `collider` | A normal collider: it is **not** swapped. Build it once (from the highest level, or a plain `Box`) and it stays the same at every distance |

It is an ordinary `Node`: `node.parts` simply points at the current level's parts, so drawing, shadows and raycasts all
follow the level that is showing.

## Reading and forcing levels

| Member | Description |
| --- | --- |
| `lod.level` | Current 0-based index |
| `lod.level_count`, `lod.level_paths` | Info |
| `lod.level_for_distance(d, max_distance=None)` | The level used at distance `d`, without changing anything |
| `lod.set_level(i)` | Force a level (negative counts from the end). Lasts until the next `update()` |
| `lod.update(point, max_distance=None)` | Pick the level for a viewer at `point`; returns `True` if anything changed |

`hide_beyond_max` only ever undoes a hide **that the model did itself**, so a node you hid by hand stays hidden.
Hidden nodes keep being updated, so they are correct the moment they are shown again. Colliders keep working while hidden.

## `update_lods`

```python
changed = update_lods(scene, point, max_distance=None)
```

Updates every `LODModel` **and** every [`Batch`](batch.md) under `scene` (a `Scene` or any `Node`). `max_distance`
overrides every model's own for this call: a global quality knob:

```python
update_lods(scene, camera.position, max_distance=settings.lod_distance)
```

Returns how many models changed (a new level, or hidden or shown).
