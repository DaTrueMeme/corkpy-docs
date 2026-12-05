---
icon: lucide/spline
---

# Moving along a track

`move_on_track` advances a point along a **3D path of keyframes**: moving platforms, cameras on rails, patrols, rollercoasters.
It is a plain function with no state: you feed it the current position every frame.

```python
from corkpy.util.move_on_track import move_on_track

track = [(0, 1, 0), (10, 1, 0), (10, 4, 10), (0, 1, 10)]

# every frame
platform.transform.position[:] = move_on_track(platform.transform.position, track, speed * dt, loop=True)
```

```python
move_on_track(current_position, track, speed, loop=False, smooth=False, ease=False,
              keyframe_speeds=None, samples=16, ease_floor=0.15, tolerance=1e-4,
              rotations=None, current_rotation=None, rotation_type="euler")
```

| Parameter | Meaning |
| --- | --- |
| `current_position` | `(x, y, z)`. It does **not** have to be on the track: the point first interpolates back onto it |
| `track` | List of `(x, y, z)` keyframes (a single keyframe works too) |
| `speed` | Distance to travel this call: pass `speed * dt` each frame |
| `loop` | Connect the last keyframe back to the first |
| `smooth` | Round the corners with a **Catmull-Rom spline** |
| `ease` | Slow down toward each keyframe and speed up between them |
| `keyframe_speeds` | Per-keyframe speed multipliers (same length as `track`, or one number) |
| `samples` | Spline / easing resolution per segment |
| `ease_floor` | Slowest ease multiplier at a keyframe (`0..1`, keep above 0) |
| `tolerance` | How far from the track still counts as on it |

Returns the new position as a tuple.

## Rotations

Give `rotations` (one per keyframe) to interpolate orientation along the way. The function then returns
`(position, rotation)`.

| `rotation_type` | Format | Interpolation |
| --- | --- | --- |
| `"euler"` | `(x, y, z)` degrees | Per axis along the **shortest angle** (350 to 10 goes through 0, not 340) |
| `"quat"` | 4-tuple | Slerp (any component order works if consistent) |

```python
pos, rot = move_on_track(pos, track, 3 * dt, loop=True, smooth=True,
                         rotations=[(0, 0, 0), (0, 90, 0), (0, 180, 0), (0, 270, 0)],
                         current_rotation=rot)
cart.transform.position[:] = pos
cart.transform.rotation[:] = rot
```

If `current_rotation` is `None`, the rotation snaps to the one at the nearest track point.
