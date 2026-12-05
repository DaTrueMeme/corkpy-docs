---
icon: lucide/clapperboard
---

# The renderer

`CorkRenderer` owns the OpenGL context, the built-in shaders, the shadow maps and the texture cache, and draws the
scene each frame. You create exactly one.

```python
from corkpy.renderer import CorkRenderer

renderer = CorkRenderer(screen, scene, camera, display_size=None)
```

| Argument | Meaning |
| --- | --- |
| `screen` | The `pygame.Surface` returned by `pygame.display.set_mode(..., pygame.OPENGL \| pygame.DOUBLEBUF)` |
| `scene` | A [`Scene`](scene-and-nodes.md#scene) |
| `camera` | A [`Camera`](camera.md) |
| `display_size` | Size of the 3D viewport, see [Viewport](#viewport) |

!!! info "What the constructor does"

    1. Creates the ModernGL context from the window that is already open.
    2. Draws the corkpy loading logo (twice, so both buffers of the double-buffered window show it).
    3. Compiles the built-in shader programs and allocates the shadow atlas.

    The logo stays on screen while you load your own content, until the first call to `render()`.

## Rendering a frame

```python
renderer.render()
pygame.display.flip()
```

`render()` does not flip the window; that is always your call. Each call performs these steps in order:

```mermaid
flowchart TD
    A["Advance animated GIF textures"] --> B["Refresh Batches (frustum cull + upload)"]
    B --> C["Set viewport, clear to scene.ambient"]
    C --> D["Pack lights, render point/spot/area shadow atlas"]
    D --> E["Render the sun shadow map"]
    E --> F["Draw opaque parts, then blended parts far to near"]
    F --> G{"Any FogVolume?"}
    G -- yes --> H["Fog composite pass (scene was drawn offscreen)"]
    G -- no --> I
    H --> I["Layers (first-person weapon etc.)"]
    I --> J["Overlays (Debug, Overlay2D)"]
```

- **Sort order.** Opaque and cutout parts draw first in scene-graph order. `"blend"` materials draw afterwards,
  sorted by distance from their node's origin to the camera, farthest first, testing but not writing depth.
- **Fog needs depth.** When at least one visible [`FogVolume`](fog.md) exists, the scene renders into an offscreen
  colour and depth target and is composited to the window by the fog pass. With no fog the scene draws straight to
  the window.
- **Hidden nodes.** `node.visible = False` hides a node and everything below it from drawing, shadows and
  ray casts.

## Viewport

By default the 3D view fills the whole window. `display_size` shrinks it, and `render(offset=...)` positions it.

| `display_size` | Result |
| --- | --- |
| `None` | The whole window (default) |
| `(w, h)` | Exactly *w × h* pixels |
| a number, e.g. `0.5` | That fraction of the window's width **and** height |

```python
renderer.display_size = (960, 540)           # read every frame: change it any time
renderer.render(offset=(160, 90))            # pixels from the window's TOP-LEFT corner (y grows downward)
```

Pixels outside the viewport are left untouched, so you can draw a border, a sidebar or an editor UI around it.
For mouse picking, subtract the offset and use the viewport size instead of the window size:

```python
from corkpy.core.util import mouse_offset

pos = mouse_offset(pygame.mouse.get_pos(), renderer, offset=(160, 90), inside_only=True)
if pos is not None:
    origin, direction = camera_ray(camera, *pos, *renderer.viewport_size())
```

`renderer.viewport_size()` returns the viewport in whole pixels (at least 1×1).

## Settings

All of these are plain attributes you can change at runtime.

| Attribute | Default | Meaning |
| --- | --- | --- |
| `default_filter` | `"nearest"` | Texture filter used when none is given (crisp, pixel-art friendly) |
| `shadow_size` | `2048` | Resolution of one shadow tile for point/spot/area lights |
| `shadow_depth_bias` | `0.0003` | Depth bias for light shadows; raise to remove acne |
| `shadow_normal_bias` | `1.5` | Normal-offset bias in shadow texels |
| `shadow_softness` | `1.0` | PCF radius multiplier for light shadows (per-light `shadow_softness` multiplies it) |
| `fog_max_distance` | `100.0` | Farthest distance fog marches (sky pixels and `"global"` fog) |
| `display_size` | `None` | See [Viewport](#viewport) |
| `overlays` | `[]` | Objects drawn after the frame, each with `render(renderer, view, proj, viewport, scene_depth)` |
| `layers` | `[]` | Extra 3D passes, see [Layers](layers.md) |

!!! note "Scene-level look"

    The background colour, ambient light and sun belong to the **scene**, not the renderer:
    `scene.ambient`, `scene.sun`, `scene.lights`. See [Lighting](lighting.md).

## Texture filters

Everywhere a `filter` is accepted (`load_texture`, `make_material`, `load_model`, ...), it is one of:

| Filter | Look |
| --- | --- |
| `"nearest"` | Hard pixels, no mipmaps |
| `"nearest_mipmap"` | Hard pixels up close, mipmapped in the distance |
| `"linear"` | Smooth magnification, no mipmaps |
| `"mipmap"` | Trilinear + 8× anisotropic filtering: the high-quality choice for photographic textures |

`load_model()` defaults to `"mipmap"`; `make_material()` and `load_texture()` default to
`renderer.default_filter`.

## Loading things

| Method | Purpose |
| --- | --- |
| [`make_material(...)`](materials.md#make_material) | Build a `Material` from textures and settings |
| [`clone_material(material, **overrides)`](materials.md#cloning-and-swapping) | Independent copy of a material |
| [`set_diffuse(material, source)`](materials.md#cloning-and-swapping) | Swap a material's diffuse texture at runtime |
| [`delete_material(material)`](materials.md#deleting-a-material) | Remove a material from the whole scene |
| [`load_model(path)`](models.md) | Load `.obj`, `.gltf` or `.glb` into `(Mesh, Material)` parts |
| `load_texture(path, filter=None)` | Load (and cache) an image as a GL texture. A `.gif` becomes an [`AnimatedTexture`](materials.md#animated-textures) |
| `texture_from_surface(surface, filter=None)` | Turn a `pygame.Surface` into a GL texture (flipped for you) |
| `default_material` | A plain white lit material, created on first use |

```python
tex = renderer.load_texture("assets/noise.png", filter="linear")
surf = pygame.Surface((64, 64)); surf.fill((255, 0, 128))
magenta = renderer.texture_from_surface(surf)
```

## Advanced: shader programs

`renderer.programs` is a dict of compiled ModernGL programs: `"lit"`, `"screen"`, `"blit"`, `"shadow"`,
`"shadow_alpha"` and `"fog"`. A `Material`'s `shader` field names one of them. Instanced (for [`Batch`](batch.md))
and skinned (for [animated models](../animation/animator.md)) twins of `"lit"`, `"screen"`, `"shadow"` and
`"shadow_alpha"` are compiled on demand with `renderer.instanced_program(name)` and
`renderer.skinned_program(name)`.

`CorkRenderer.get_shader(name, defines=())` reads `shaders/<name>.glsl`, expands `#include "other"` lines and the
`@MAX_LIGHTS@`, `@MAX_SHADOW_SLOTS@` and `@MAX_JOINTS@` constants, and injects `#define`s after the
`#version` line.

!!! warning "Custom shaders"

    Batches and animated models only work with the built-in `"lit"` and `"screen"` materials. Using a custom shader
    name with them raises a `ValueError`.

The built-in `"screen"` shader is an **unlit** display shader (texture + optional CRT scanlines and vignette),
useful for in-world monitors. Give a material `shader="screen"`, a `u_screen` texture and the uniforms
`u_crt`, `u_brightness` and `u_screen_size`.

## Limits

| Constant | Value | Meaning |
| --- | --- | --- |
| `CorkRenderer.MAX_LIGHTS` | 8 | Lights drawn per frame (`scene.max_lights` can lower it) |
| `CorkRenderer.MAX_SHADOW_SLOTS` | 16 | Shadow-atlas tiles per frame (a point light uses 6, others 1) |
| `CorkRenderer.MAX_FOG` | 4 | Fog volumes drawn per frame |
| `MAX_JOINTS` | 128 | Joints per skin ([`corkpy.core.animation`](../animation/animator.md#limits)) |

See [Limits and constants](../reference/limits.md) for the complete list, including texture units.
