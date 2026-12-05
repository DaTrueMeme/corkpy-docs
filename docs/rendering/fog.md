---
icon: lucide/cloud-fog
---

# Volumetric fog

`FogVolume` is a [`Node`](scene-and-nodes.md#node): add it to the scene like any other node and move, scale or parent
it with its transform.

```python
from corkpy.env.fog import FogVolume
from corkpy.core.transform import Transform

mist = scene.root.add(FogVolume("mist",
                                Transform(position=(0, 2, 0), scale=(24, 6, 24)),
                                shape="box", density=0.06, scatter=1.5, anisotropy=0.5))
```

Hide it with `mist.visible = False`. A fog volume has no mesh, so it never casts or receives shadows itself.

## Shapes

| `shape` | What the transform means |
| --- | --- |
| `"box"` | A unit cube centred on the node, stretched by `Transform.scale` |
| `"sphere"` | A sphere of diameter 1, stretched by `Transform.scale` (non-uniform scale gives an ellipsoid) |
| `"global"` | Fills the whole world. The transform is ignored except for its **y position**, which is the fog floor used by `height_falloff` |

## Look

| Setting | Default | Meaning |
| --- | --- | --- |
| `density` | `0.1` | How thick: light is dimmed by `exp(-density × distance travelled)` |
| `color` | `(0.8, 0.85, 0.9)` | Fog colour (display space, like a texture). At full thickness a pixel becomes this colour: match it to your sky to blend |
| `softness` | `0.3` | `0..1`: how far inside a box or sphere the edge fades out (`0` = hard edge) |
| `height_falloff` | `0.0` | `0` is uniform. Above `0` thins the fog with height above the volume's bottom; `0.5` is a low, hugging mist |
| `ambient` | `1.0` | Self-lit amount of the fog colour. `1` is classic fog; `0` is visible only where lights hit it (pure light shafts) |
| `emissive` | `0.0` | Extra constant glow in the fog colour (a luminous mist) |

## Light scattering

This is the "volumetric" part.

| Setting | Default | Meaning |
| --- | --- | --- |
| `scatter` | `1.0` | How strongly scene lights light the fog. `0` turns it off (and is much cheaper). `1.0` is a sensible start; lower it if the fog glares, raise it for brighter beams |
| `anisotropy` | `0.0` | `-1..1`. `0` is even scattering; above `0` is bright when you look toward a light (halos, shafts); below `0` is bright with the light behind you |

Lights that **cast shadows** produce real shafts, because objects block the beams. The sun scatters too, including its
shadows.

## Detail

| Setting | Default | Meaning |
| --- | --- | --- |
| `noise_strength` | `0.0` | `0..1` wispiness: how much animated noise breaks up the density |
| `noise_scale` | `4.0` | World units per noise feature |
| `wind` | `(0.15, 0, 0.05)` | Noise drift in world units per second |
| `steps` | `32` | Ray-march samples per pixel: quality versus speed (`16` to `64` is typical) |

## Examples

=== ":lucide-mountain: Distance haze"

    ```python
    scene.root.add(FogVolume("haze", Transform(position=(0, 0, 0)), shape="global",
                             density=0.012, color=scene.ambient, height_falloff=0.3))
    renderer.fog_max_distance = 200
    ```

=== ":lucide-trees: Ground mist"

    ```python
    scene.root.add(FogVolume("mist", Transform(position=(0, 0.8, 0), scale=(40, 1.6, 40)),
                             shape="box", density=0.15, softness=0.6,
                             noise_strength=0.6, noise_scale=3.0))
    ```

=== ":lucide-sun: Light shafts"

    ```python
    scene.root.add(FogVolume("shafts", Transform(position=(0, 4, 0), scale=(30, 8, 30)),
                             shape="box", density=0.03, ambient=0.0, scatter=2.0, anisotropy=0.6))
    scene.sun.cast_shadows = True
    ```

## Limits and notes

!!! info "Things to know"

    - Up to `CorkRenderer.MAX_FOG` (**4**) volumes are drawn per frame.
    - Overlapping volumes are composited one after another, so they don't truly blend: the second is drawn "over" the
      first.
    - While any fog volume exists, the scene renders offscreen first (fog needs depth), which costs a little extra
      memory and bandwidth.
    - `renderer.fog_max_distance` (default `100`) caps how far fog marches, which matters for `"global"` fog and sky
      pixels.
    - [First-person layers](layers.md) are drawn after fog, so fog never touches a viewmodel.
