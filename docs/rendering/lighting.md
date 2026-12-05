---
icon: lucide/sun
---

# Lighting and shadows

A corkpy scene is lit by three things: **ambient light**, one **sun**, and up to eight **local lights**.

```python
scene.ambient = (0.45, 0.55, 0.7)                       # ambient colour AND background colour
scene.sun.pitch, scene.sun.yaw = 35, 40
scene.lights.append(PointLight((0, 3, 0), (3, 2.7, 2.2), cast_shadows=True, range=15))
```

## Ambient light

`scene.ambient` is a linear RGB colour. It lights every surface a little (darkened by a material's AO map) and is
also the **colour the frame is cleared to**, which makes it the sky colour when nothing else is drawn there. Match your
[fog colour](fog.md) to it for seamless distance fading.

## The sun

Every scene has a `Sun`: a directional light that never falls off with distance.

```python
from corkpy.env.sun import Sun

scene.sun = Sun(pitch=40, yaw=35, color=(1.0, 0.95, 0.85), intensity=1.2)
scene.sun = None                                         # no sun at all
```

### Direction

The sun sits on a sphere around the world exactly like a camera look direction:

- `yaw` swings it around the horizon (`0` = toward -Z; positive yaw turns left, same as `Camera`).
- `pitch` is its **elevation above the horizon**: `0` on the horizon, `90` straight overhead.
- Pitch past `90` carries it over the top and down the other side, so animating `pitch` from `0` to `180` is a full
  sunrise-to-sunset arc.

```python
sun.pitch = 20 + 160 * (time_of_day / 24)       # a day cycle
```

Read-only helpers: `sun.to_sun` (unit vector toward the sun), `sun.direction` (the way the light travels),
`sun.elevation` (degrees above the horizon).

### Look

| Setting | Default | Meaning |
| --- | --- | --- |
| `color` | `(1.0, 0.96, 0.88)` | Linear light colour |
| `intensity` | `1.0` | Brightness multiplier; about `1` is a normal sun |
| `horizon_fade` | `5.0` | Degrees of elevation over which the sun fades in from the horizon, so it switches off smoothly as it sets (`0` = no fade) |

### Sun shadows

A directional light has no frustum, so the shadow map covers a **box of world space that follows the camera**.
Shadows outside the box are not drawn.

| Setting | Default | Meaning |
| --- | --- | --- |
| `cast_shadows` | `True` | Master switch |
| `shadow_extent` | `30.0` | Half-width of the box (it is `2 × extent` wide). Larger covers more; smaller is crisper |
| `shadow_depth` | `60.0` | How far the box reaches toward and away from the sun. Must exceed the height of the tallest caster in view |
| `shadow_size` | `4096` | Shadow map resolution in pixels (`2048` is lighter) |
| `shadow_center` | `None` | `None` follows the camera; or pin to a fixed `(x, y, z)`, e.g. the middle of a room in a cutscene |
| `shadow_bias` | `0.05` | World-unit depth offset; raise if you see speckled acne |
| `shadow_normal_bias` | `1.5` | In shadow texels |
| `shadow_softness` | `1.5` | Edge softness (PCF radius in texels) |

The box is **snapped to whole shadow texels** in light space, so shadow edges do not crawl or shimmer as the camera
moves.

## Local lights

Add lights by appending to `scene.lights`. The common settings:

| Setting | Meaning |
| --- | --- |
| `position` | World position |
| `color` | Linear RGB with intensity baked in (`2` to `3` is a normal lamp) |
| `range` | `0` = smooth falloff forever; above `0` = also fades to exactly `0` at this distance, which keeps a light local |
| `cast_shadows` | Render a shadow map for this light (respecting each node's `cast_shadows` / `receive_shadows`) |
| `shadow_softness` | Multiplies the renderer's PCF radius for this light only |
| `shadow_near`, `shadow_far` | Clip planes of the shadow camera(s); keep `far` as small as the scene allows for depth precision |

All of these can be changed at any time.

<div class="grid cards" markdown>

-   :lucide-lightbulb: **`PointLight`**

    ---

    Shines in every direction **and** casts shadows in every direction (six shadow maps in a cube layout).

    ```python
    PointLight((0, 3, 0), (3, 3, 2.6),
               cast_shadows=True, range=15)
    ```

-   :lucide-flashlight: **`SpotLight`**

    ---

    A cone of light. `inner` / `outer` are **half-angles in degrees**: full brightness inside `inner`, fading to nothing
    at `outer` (capped at 80).

    ```python
    SpotLight((0, 5, 0), (4, 4, 3.6),
              direction=(0, -1, -0.3),
              inner=15, outer=30,
              cast_shadows=True)
    ```

-   :lucide-lamp-ceiling: **`AreaLight`**

    ---

    A one-sided rectangle emitter (window, panel, softbox): light wraps around nearby objects and glossy surfaces
    reflect the rectangle.

    ```python
    AreaLight((0, 4, 0), (3, 3, 2.8),
              direction=(0, -1, 0),
              width=3, height=1.5)
    ```

-   :lucide-circle-dot: **`Light`** (base)

    ---

    The original light: shines in every direction like a point light but casts its shadow through **one** frustum
    aimed at `shadow_target`. Cheap (one shadow map).

    ```python
    Light((0, 5, 0), (2, 2, 2),
          cast_shadows=True,
          shadow_target=(0, 0, 0))
    ```

</div>

```python
from corkpy.env.light import Light, PointLight, SpotLight, AreaLight
```

### Spot and area lights

Both can be aimed with `aim(direction)`, the `direction` property, or `look_at(target)`:

```python
lamp = SpotLight((0, 5, 0), (4, 4, 3.6), inner=15, outer=30)
lamp.look_at(player.transform.position)          # follow a target
lamp.position = np.array([2.0, 5.0, 0.0])        # moving the light just works
```

!!! note "Area light approximation"

    Area lights use the cheap and stable **closest-point-on-the-rectangle** approximation, which is not physically
    exact. Their shadow comes from one map rendered at the panel centre (widened with `shadow_softness`, default
    `3.0`), so you get a soft edge but not a distance-varying penumbra. `up` sets which in-plane axis `height` runs
    along.

## Shadow control per node

```python
node.cast_shadows = False          # does not draw into any shadow map
node.receive_shadows = False       # ignores shadows (e.g. a glowing sign)
```

Both are per node (not inherited by children) and can be flipped at runtime. A **blend** material casts shadow where
its alpha is above `alpha_cutoff`; a **cutout** material casts matching holes.

## Cost and quality

Shadows are the single biggest GPU cost, so it pays to know the knobs.

!!! example "Shadow memory"

    - **Sun:** one `shadow_size × shadow_size` depth map (4096² by default is about 64 MB).
    - **Local lights:** one shared **atlas**: a `grid × grid` sheet of `renderer.shadow_size`-pixel tiles (2048 by
      default). It starts at 2×2 and **only ever grows**, so toggling shadows on a point light doesn't thrash it. Memory
      is `(grid × shadow_size)² × 4` bytes.

| Light | Shadow tiles | Notes |
| --- | --- | --- |
| `Light`, `SpotLight`, `AreaLight` | 1 | One extra render of every caster per frame |
| `PointLight` | **6** | Six extra renders while it casts shadows |

- The atlas has **16 tiles** (`MAX_SHADOW_SLOTS`). Two shadowed point lights use 12. If more are needed, extra lights
  silently lose their shadows and `[Cork] out of shadow tiles (16)` is printed once.
- Only the first `min(scene.max_lights, 8)` lights are used.
- Turn shadows on only for the lights that need them; give lights a `range` (or a tight `shadow_far`).
- Lower `renderer.shadow_size` (try `1024`) if you have several shadowed lights, and `sun.shadow_size` to `2048` for
  lighter sun shadows.
- Shadows are filtered with 25 bilinear taps; raise `renderer.shadow_softness` or a light's `shadow_softness` for
  softer edges at the cost of some blockiness.

??? tip "Fixing shadow artifacts"

    | Symptom | Fix |
    | --- | --- |
    | Speckled self-shadowing ("acne") | Raise `renderer.shadow_depth_bias` / `sun.shadow_bias`, or `shadow_normal_bias` |
    | Objects floating off their shadows ("peter-panning") | Lower those same biases |
    | Blocky shadow edges | Raise `shadow_size`, tighten `sun.shadow_extent`, or raise `shadow_softness` |
    | Shadows vanish at a distance | The sun box follows the camera: raise `sun.shadow_extent` |
    | Tall objects missing from sun shadows | Raise `sun.shadow_depth` |
