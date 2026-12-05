---
icon: lucide/map
---

# Navigation grid

`NavGrid` bakes a **walkable-surface grid** from your scene's colliders and finds paths over it with A\*.

```python
from corkpy.ai import NavGrid

nav = NavGrid(scene, min_xz=(-30, -30), max_xz=(30, 30), cell=1.0)    # bake once, after the level is built
path = nav.find_path(enemy_ctl.feet, player_ctl.feet)                 # list of world-space waypoints, or None
```

## How it works

1. **Bake.** For every `(x, z)` column a ray is cast straight down through the `CollisionWorld`'s colliders. Every
   surface it finds (floor, stair tread, ramp, ledge top, the floor *under* a tunnel roof...) becomes a cell if its slope is
   walkable **and** an agent-sized capsule fits standing there (checked against the real collision world, so mesh colliders
   and rotated boxes count). A column can hold several cells (layers).
2. **Links.** Neighbouring cells connect when the height difference is something the
   [`CharacterController`](../physics/character-controller.md) can walk: a step up to `step_height`, or a rise matching the
   slope of the cells (ramps and stairs are verified by sampling the real ground between cells).
3. **Search.** A\* over the cells (8 directions, no corner cutting), then a **line-of-sight pass** drops waypoints a
   straight walk can skip, so agents don't zig-zag along grid lines.

## Constructor

```python
NavGrid(scene, min_xz, max_xz, *, cell=1.0, agent_radius=0.4, agent_height=1.8,
        max_slope=50.0, step_height=0.4, step_margin=0.05, padding=0.1, y_range=(-5.0, 30.0),
        max_layers=4, fast=True, exclude=(), obstacles=(), walkable=(), layers=ALL_LAYERS)
```

| Parameter | Meaning |
| --- | --- |
| `min_xz`, `max_xz` | Corners of the area to bake, as `(x, z)` |
| `cell` | Cell edge in world units. Smaller gives tighter paths but bake time and A\* cost grow with the square. `1.0` suits a ~0.4-radius agent |
| `agent_radius`, `agent_height`, `max_slope`, `step_height` | **Match these to the agent's capsule and its `CharacterController`** |
| `step_margin` | A rise only counts as a step if it is at least this much below `step_height`, because the controller's step-up is unreliable right at its limit |
| `padding` | Extra clearance added to the radius while testing cells, so paths keep off corners |
| `y_range` | Lowest and highest height a ray is cast between |
| `max_layers` | Most walkable surfaces stacked in one column (floor + tunnel roof + bridge ...) |
| `fast` | Use the vectorised bake (default). `fast=False` runs the original one-ray-per-column bake, for comparison |
| `exclude`, `obstacles`, `walkable`, `layers` | Which colliders take part, see [roles](#roles) |

Make sure the **level is built and its colliders registered** before baking. Moving colliders are switched off during the
bake so other characters never count as terrain.

### Bake speed

The fast bake is vectorised (about **10 µs per column**): a 300×300 map bakes in about a second, a 1000×1000 map in
about 10 s, on boxes, spheres and triangle meshes alike. It produces exactly the same cells as the reference bake.
Cell data lives in numpy-backed arrays (`nav.pos` is an `(n, 3)` array of feet positions), so million-cell grids fit in
memory.

## Finding paths

```python
path = nav.find_path(start, goal, *, nearest=True, smooth=True, max_expansions=20000)
```

Returns waypoints (world-space **feet** positions, **start excluded**) or `None`.

| Argument | Meaning |
| --- | --- |
| `nearest=True` | If the goal is unreachable (player on a rooftop you can't climb), walk to the **reachable cell closest to it** instead of giving up. `False` returns `None` |
| `smooth` | Run the line-of-sight pass |
| `max_expansions` | Cap on A\* work per query |

A path is `None` when start or goal is too far from any cell, or when there is nowhere to go. The last waypoint is the
goal's own x/z when it lies inside the final cell, so agents stop where asked rather than at a cell centre.

Other queries:

| Method | Description |
| --- | --- |
| `nav.snap(point, max_dist=3.0)` | Index of the cell nearest a feet position, or `None`. Cells well above the point (a tunnel roof overhead) are ignored |
| `nav.neighbors(i)` | `[(cell index, cost), ...]` reachable in one move |
| `nav.role_of(node)` | How a node took part in the bake |
| `nav.is_ground(node)` | Whether a node's surfaces can be walked on |

## Roles

Every collider plays two independent parts in a bake: it can be **ground** (its upward-facing surfaces become walkable)
and it can **block** (an agent can't stand where its body would overlap it).

| Role | Ground | Blocks | Typical use |
| --- | :---: | :---: | --- |
| `"solid"` | :lucide-check: | :lucide-check: | Default for everything |
| `"exclude"` | | | Triggers, decoration, doors the AI can open: as if it weren't there |
| `"obstacle"` | | :lucide-check: | Wall tops, pillar tops, roofs: agents go around, never onto |
| `"walkable"` | :lucide-check: | | Rugs, grass, thin decals: stand on them and pass through |

Roles are chosen three ways (strongest first):

=== "On the node"

    ```python
    door.nav = "exclude"        # or "obstacle" | "walkable" | "solid"; False = exclude, True = solid
    ```

=== "Rules to NavGrid"

    ```python
    nav = NavGrid(scene, (-30, -30), (30, 30),
                  exclude=["door*", "*_trigger"],          # names, globs, nodes, predicates, or lists
                  obstacles=[lambda n: n.name.startswith("wall_top")],
                  walkable=["rug_*"])
    ```

=== "Collider layers"

    ```python
    nav = NavGrid(scene, (-30, -30), (30, 30), layers=WORLD)   # colliders whose layer isn't in the mask are excluded
    ```

A rule is a node **name** (`"door_3"`, or a glob like `"door*"`), a **Node** object, a **predicate** `lambda node: ...`, or a
list of any of those. A node's role applies to its **whole subtree** unless a child says otherwise (`child.nav = "solid"`
puts one back). When rules disagree about one node, `exclude` beats `obstacles` beats `walkable`. A rule that matches
nothing raises a `UserWarning` (probably a typo).

## Limits

!!! info "On purpose, it's the simple version"

    - **No dynamic obstacles.** The grid is static; other enemies are handled by the controller's push-out and
      [`AgentGroup`](agents.md) separation.
    - **No jumping.** It never plans a jump across a gap or up a ledge taller than `step_height`.
    - **No moving platforms or doors.** Re-bake when static geometry changes.

??? tip "Visualise it"

    ```python
    dbg.navgrid(nav)             # a dot per cell (colour = steepness), a line per link (yellow = a climb)
    dbg.layer("navroles", lambda d: d.nav_roles(nav), enabled=False)
    ```

    See the [debug overlay](../debug/debug-overlay.md#cork-integrations).
