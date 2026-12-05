---
icon: lucide/camera
---

# Camera

```python
from corkpy.env.camera import Camera

camera = Camera(position=(0, 2, 5), yaw=0.0, pitch=0.0, fov=75.0, near=0.05, far=100.0)
```

| Attribute | Default | Unit | Meaning |
| --- | --- | --- | --- |
| `position` | `(0, 0, 5)` | world | numpy array |
| `yaw` | `0` | **radians** | `0` looks down -Z; positive turns **left** |
| `pitch` | `0` | **radians** | Up/down; clamped to ±1.55 by `look()` |
| `fov` | `75` | degrees | Vertical field of view |
| `near`, `far` | `0.05`, `100` | world | Clip planes |

## Moving and looking

```python
camera.look(dyaw, dpitch)                       # add to yaw / pitch (pitch stays just short of ±90°)
camera.move(forward=1.0, right=0.0, up=0.0, flat=False)
camera.set_position((0, 2, 0))
camera.point_at((10, 1, 10))                    # face a world point
```

- `look()` keeps pitch just inside ±90° (±1.55 rad) so the up vector never degenerates.
- `move(..., flat=True)` moves along the horizontal plane (ignoring pitch), which is what walking games want.
- `forward` and `right` are read-only unit vectors; `view()` and `proj(aspect)` return the matrices.

### Mouse look

```python
dx, dy = pygame.mouse.get_rel()
camera.look(-dx * 0.002, -dy * 0.002)           # mouse right turns right (yaw decreases)
```

### Following a character

```python
camera.set_position(ctl.eye)                    # CharacterController.eye
```

## Matrices

| Method | Returns |
| --- | --- |
| `camera.view()` | The 4×4 view matrix |
| `camera.proj(aspect)` | The 4×4 projection matrix for `aspect = width / height` |

`aspect` should use the **viewport** size, `w, h = renderer.viewport_size()`.

## Picking with the camera

```python
from corkpy.collision import camera_ray, raycast

w, h = renderer.viewport_size()
origin, direction = camera_ray(camera, mouse_x, mouse_y, w, h)
hit = raycast(scene.root, origin, direction)
```

See [Ray casting](../physics/raycasting.md).

## Cameras for other systems

Anything with `.position` and `.forward` can act as a camera for the [audio listener](../audio/mixer.md#the-listener)
and the [debug frustum](../debug/debug-overlay.md#cork-integrations). A [`Layer`](layers.md) has its own
`Camera` whose `fov`, `near` and `far` are used for that layer only.
