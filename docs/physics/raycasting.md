---
icon: lucide/crosshair
---

# Ray casting

```python
from corkpy.collision import raycast, camera_ray, ray_aabb, ray_triangles, Hit

origin, direction = camera_ray(camera, mouse_x, mouse_y, width, height)   # click picking
hit = raycast(scene.root, origin, direction)                              # nearest drawn mesh
if hit:
    print(hit.node.name, hit.distance, hit.point, hit.normal)

hit = raycast(scene.root, camera.position, camera.forward, max_distance=50, colliders=True)
```

## `raycast`

```python
raycast(root, origin, direction, max_distance=math.inf, *, colliders=False, predicate=None)
```

Returns the nearest `Hit` under `root` (a `Node`), or `None`. The direction is normalised for you.

| Argument | Meaning |
| --- | --- |
| `colliders=False` | Test the triangles of each visible node's `parts`: **what you see**. Alpha cut-outs are *not* honoured (a leaf card is hit as a full quad) |
| `colliders=True` | Test each node's `Collider` shape (box, sphere, capsule, mesh), **what the game physically sees**, including hitbox nodes with no parts. Disabled colliders are skipped |
| `predicate` | `fn(node) -> bool` to filter further, e.g. `lambda n: n is not player` |
| `max_distance` | Ignore anything farther |

### `Hit`

| Field | Meaning |
| --- | --- |
| `node` | The node that was hit |
| `distance` | World units along the normalised ray |
| `point` | World-space hit position |
| `normal` | World-space unit normal (facing the ray for mesh hits) |

## Behaviour notes

- Invisible nodes (`visible = False`) are skipped together with their children, the way the renderer skips them.
- The ray is moved into each node's local space, so scale, rotation and parenting all work. A non-uniform scale on a
  sphere collider gives the matching ellipsoid. Capsules are exact for **uniform** scale only.
- Mesh triangles are tested **double-sided**.
- A ray that starts **inside** a box, sphere or capsule collider does not hit it (it only reports surfaces it enters).
- [`Batch`](../rendering/batch.md) instances are not hit.

!!! warning "Not a scene-wide BVH"

    Every candidate node is tested (local AABB first, then its triangles, all vectorised). That is plenty for picking and
    the odd gameplay ray; **don't fire thousands of rays per frame at thousands of nodes.**

## `camera_ray`

```python
camera_ray(camera, x, y, width, height) -> (origin, unit_direction)
```

World-space ray through pixel `(x, y)` (top-left origin, like Pygame mouse positions). Pass the **viewport** size and
subtract any [render offset](../rendering/renderer.md#viewport) from the mouse position first.

## Low-level helpers

| Function | Description |
| --- | --- |
| `ray_aabb(origin, direction, lo, hi)` | Distance to a box, or `None`; `0.0` if the origin is inside |
| `ray_triangles(origin, direction, tris, t_max=inf)` | Möller-Trumbore against `(T, 3, 3)` triangles, double-sided and vectorised. Returns `(t, triangle_index)` or `None` |

## Recipes

=== ":lucide-mouse-pointer-click: Click to select"

    ```python
    if event.type == pygame.MOUSEBUTTONDOWN:
        w, h = renderer.viewport_size()
        o, d = camera_ray(camera, *event.pos, w, h)
        hit = raycast(scene.root, o, d, predicate=lambda n: n.name != "ground")
        selected = hit.node if hit else None
    ```

=== ":lucide-target: Hitscan weapon"

    ```python
    hit = raycast(scene.root, camera.position, camera.forward, 100.0,
                  colliders=True, predicate=lambda n: n is not player)
    if hit:
        spawn_impact(hit.point, hit.normal)
    ```

=== ":lucide-eye: Line of sight"

    ```python
    to_player = player_pos - enemy_pos
    dist = np.linalg.norm(to_player)
    blocked = raycast(scene.root, enemy_pos, to_player, dist, colliders=True,
                      predicate=lambda n: n is not player and n is not enemy)
    can_see = blocked is None
    ```
