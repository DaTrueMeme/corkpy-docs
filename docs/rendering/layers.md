---
icon: lucide/layers
---

# Layers (first-person view models)

A `Layer` is an extra 3D pass drawn over the finished frame on a **freshly cleared depth buffer**: the classic
first-person weapon or hands trick. Nothing in a layer can be clipped by the world (a gun never sticks into a wall),
the world can't hide it, and it has its own field of view and near plane (so zooming the main camera doesn't stretch
the weapon).

```python
from corkpy.core.layer import Layer
from corkpy.core.node import Node
from corkpy.core.transform import Transform

viewmodel = Layer(fov=60)
renderer.layers.append(viewmodel)

gun = viewmodel.add(Node("gun",
                         transform=Transform(position=(0.25, -0.22, -0.5)),
                         parts=renderer.load_model("assets/gun.obj"),
                         cast_shadows=False))
```

## Constructor

```python
Layer(fov=60.0, near=0.01, far=10.0, camera_space=True, name="layer")
```

| Member | Meaning |
| --- | --- |
| `layer.root` | The layer's own scene graph. It is **not** under `scene.root`, so the world pass, the shadow passes and collision never see it |
| `layer.add(node)` | Shortcut for `layer.root.add(node)` |
| `layer.camera` | Only its `fov`, `near` and `far` are used; the view itself is always the main camera's. `layer.fov` is a shortcut |
| `layer.camera_space` | `True` (default): positions are **relative to the camera**: `+x` right, `+y` up, forward is `-z`, so `(0.25, -0.2, -0.5)` is "a bit right, a bit down, half a unit ahead" wherever you look. `False`: positions are world positions, only the depth clear and projection are special |
| `layer.visible` | `False` skips the layer |

The renderer turns camera-space positions back into world space every frame, so **the lights, the sun and shadows still
light the layer correctly**.

## Order and limits

- Layers draw in the order of `renderer.layers`, **after** the fog pass and **before** overlays (so fog does not
  touch them, and [debug](../debug/debug-overlay.md) / [2D overlays](overlay2d.md) draw over them).
- [`Batch`](batch.md) nodes are not drawn in a layer.
- A layer's nodes don't cast shadows into the world, because the shadow passes only look at `scene.root`.
- Animate a layer's skeletal models with `animator.update(dt)` directly, since `update_animators(scene, dt)` only
  walks `scene`.

!!! example "Aiming down sights"

    ```python
    # lerp the viewmodel toward the screen centre and tighten the FOV
    ads = min(1.0, ads + dt * 8) if aiming else max(0.0, ads - dt * 8)
    gun.transform.position[:] = (0.25 * (1 - ads), -0.22 + 0.06 * ads, -0.5)
    viewmodel.fov = 60 - 15 * ads
    ```
