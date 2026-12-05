---
icon: lucide/palette
---

# Materials

A `Material` says how a mesh is shaded: its textures, colour, transparency and (optionally) PBR settings. You almost
always create one with `renderer.make_material(...)`.

```python
brick = renderer.make_material(diffuse="assets/brick.png",
                               normal="assets/brick_n.png",
                               specular=0.4, shininess=48,
                               uv_scale=(2, 2))
```

## `make_material`

```python
renderer.make_material(
    diffuse=None, normal=None, normal_scale=1.0, color=(1, 1, 1),
    specular=0.3, shininess=32.0, uv_scale=(1, 1), uv_offset=(0, 0), filter=None,
    alpha=None, alpha_cutoff=0.5, opacity=1.0, double_sided=None,
    ao=None, roughness=None, metallic=None, orm=None, displacement=None,
    ao_strength=1.0, displacement_scale=None, displacement_steps=(8, 32),
    displacement_distance=40.0, displacement_shadow=1.0, displacement_filter=None,
    name="")
```

### Basics

| Argument | Meaning |
| --- | --- |
| `diffuse` | Image path (png, jpg, gif) or a texture; default is plain white |
| `normal` | Normal-map path or texture |
| `normal_scale` | Normal-map strength: `0` flat, `1` as authored, above `1` exaggerated, negative inverts bumps into dents. Safe to animate |
| `color` | Linear RGB tint multiplied with the diffuse texture |
| `specular`, `shininess` | Blinn-Phong highlight strength and tightness (ignored when PBR is on) |
| `uv_scale`, `uv_offset` | Tile and scroll the UVs. Animate `uv_offset` for flowing water or conveyors |
| `filter` | [Texture filter](renderer.md#texture-filters) (default: `renderer.default_filter`) |
| `name` | Label shown by editors and `Material.name` |

!!! tip "Diffuse is sRGB, `color` is linear"

    The diffuse texture is decoded from sRGB before lighting, and the final image is gamma-encoded. All data maps
    (normal, roughness, metallic, AO, height) are read raw.

## Alpha and transparency

| `alpha_mode` | Behaviour |
| --- | --- |
| `"opaque"` | Ignore the texture's alpha |
| `"cutout"` | Pixels with alpha below `alpha_cutoff` are discarded: leaves, fences, grates. Sharp, fast, order-independent, and it cuts matching holes in the shadows the material casts |
| `"blend"` | True translucency (glass, water, ghosts): drawn after everything opaque, farthest first, **without writing depth** |

Other related settings:

| Setting | Meaning |
| --- | --- |
| `alpha_cutoff` | Threshold for `"cutout"`, and for the shadows of `"blend"` materials |
| `opacity` | `0..1`, multiplied with the texture alpha. Fades `"blend"` materials; safe to animate |
| `double_sided` | Draw both faces (the back face is lit as a front face). Needed for single-quad foliage |

With `alpha=None` the mode is automatic: `"cutout"` if the diffuse texture contains transparent pixels, otherwise
`"opaque"`. With `double_sided=None` it is on whenever the material is not opaque.

```python
glass = renderer.make_material(color=(0.6, 0.8, 1.0), alpha="blend", opacity=0.35)
fence = renderer.make_material(diffuse="assets/fence.png")        # auto: cutout, double-sided
```

!!! note "Blend ordering"

    Translucent parts are sorted per *node* by distance. Instances inside one [`Batch`](batch.md) are **not** sorted
    among themselves, so prefer `cutout` for batched foliage.

## PBR

Passing any of `ao`, `roughness`, `metallic`, `orm` or `displacement` switches the material from Blinn-Phong to
**metallic/roughness GGX shading** (Cook-Torrance with Smith-Schlick geometry and Schlick Fresnel).

| Argument | Meaning |
| --- | --- |
| `roughness` | A greyscale map (red channel) or a number `0..1`: `0` mirror, `1` fully matte |
| `metallic` | A greyscale map or a number `0..1`: `0` dielectric, `1` metal (the albedo tints the reflection) |
| `ao` | Ambient-occlusion map. It darkens **ambient light only** |
| `orm` | One packed texture: **R** = AO, **G** = roughness, **B** = metallic (glTF style). Don't combine with `ao` / `roughness` / `metallic` |
| `ao_strength` | `0` ignores the AO map, `1` as authored |

When a map is given for `roughness` or `metallic`, the scalar of the same name becomes a **multiplier** (`1.0`) that
you can still animate. Unspecified values default to roughness `0.5`, metallic `0`, no AO.

```python
steel = renderer.make_material(diffuse="steel.png", normal="steel_n.png",
                               roughness=0.35, metallic=1.0)

painted = renderer.make_material(diffuse="crate.png", orm="crate_orm.png")
```

!!! info "Light colours are not divided by π"

    corkpy's light colours are artist-friendly values (a lamp of `2` to `3` is normal, the sun is around `1`); the
    PBR shader is balanced so both shading paths look consistent at the same intensities.

### Displacement (parallax)

`displacement=` takes a height map (white = high, black = low) and enables **parallax occlusion mapping**: the view
ray is marched through the height field and then bisected, so steep walls look solid rather than sliced.

| Argument | Default | Meaning |
| --- | --- | --- |
| `displacement_scale` | `0.04` | Depth in UV units (about 0.02 to 0.08 is typical). Negative inverts the relief. Safe to animate |
| `displacement_steps` | `(8, 32)` | `(min, max)` march layers: min when looking head-on, max at grazing angles |
| `displacement_distance` | `40.0` | Parallax fades out toward this camera distance (`0` = never) |
| `displacement_shadow` | `1.0` | `0..1`: how strongly the relief **shadows itself** from lights (`0` off). A big part of why displacement reads as solid |
| `displacement_filter` | `"mipmap"` | Filter for the height map (a path only; a texture you pass keeps its own) |

A height map is data, not pixel art: it is always smoothly filtered, regardless of `default_filter`, because a
nearest-filtered height field renders as terraces.

## Material attributes

Everything is a plain attribute that is read again every frame:

```python
mat.color = (1.0, 0.6, 0.6)
mat.opacity = 0.5
mat.roughness = 0.2
mat.uv_offset = (t * 0.1, 0.0)
mat.alpha_mode = "blend"
```

| Attribute | |
| --- | --- |
| `name`, `shader` | Label and the program name (`"lit"` by default) |
| `color`, `specular`, `shininess` | Shortcuts for the lit shader's uniforms |
| `textures`, `uniforms` | Dicts: shader sampler name to texture, uniform name to value |
| `uv_scale`, `uv_offset`, `normal_scale` | |
| `alpha_mode`, `alpha_cutoff`, `opacity`, `double_sided` | |
| `pbr`, `roughness`, `metallic`, `ao_strength`, `channels` | `channels` picks which RGBA channel each of the AO / roughness / metallic maps reads: `(0, 0, 0)` for separate greyscale maps, `(0, 1, 2)` for a packed ORM map |
| `displacement_scale`, `displacement_steps`, `displacement_distance`, `displacement_shadow` | |
| `deleted` | `True` once removed with `renderer.delete_material()` |

### Inspecting a material

For inspectors and editors:

```python
mat.properties()
# {'name': 'brick', 'shader': 'lit', 'color': (1.0, 1.0, 1.0), 'specular': 0.3, ...,
#  'textures': {'diffuse': 'assets/brick.png', 'normal': 'assets/brick_n.png'}, ...}
```

It returns a plain dict of numbers, strings and tuples, reading the **live** values, so it is safe to display,
diff or `json.dumps`. `mat.texture_paths` and `mat.texture_filter` record where the textures came from.

## Cloning and swapping

```python
# an independent copy: editing it leaves the original (and its other users) alone
ghost = renderer.clone_material(stone, opacity=0.4, alpha_mode="blend")
node.set_material(ghost)

# swap the diffuse texture of every node using this material
renderer.set_diffuse(stone, "assets/stone_mossy.png")
```

`set_diffuse(material, source, filter=None, alpha="auto")`:

- `source` is an image path (an animated GIF becomes an [`AnimatedTexture`](#animated-textures)) or an existing texture.
- `alpha="auto"` re-picks `"cutout"` / `"opaque"` from the new texture's transparency (a `"blend"` material stays
  `"blend"`); pass `"opaque"`, `"cutout"` or `"blend"` to force a mode, or `None` to leave it alone.

## Deleting a material

```python
users = renderer.delete_material(old, replacement=None, release=True)
```

Every part using `old`, on every node (hidden ones too, and every instance of a shared model), switches to
`replacement` (default: the plain white `renderer.default_material`). Cached models are patched too, so loading the
same file again won't bring it back. It returns the list of nodes that were using it.

With `release=True` the material's GPU textures are freed, but only those that no other material still uses.
Nodes you removed with `node.delete(release=False)` and kept for undo are **not** updated: delete the material before
you bring them back, or give them a new one.

## Animated textures

An animated `.gif` can go anywhere a texture goes: diffuse maps, normal maps, `.mtl` files (`map_Kd fire.gif`). It
also animates the shadows of cutout materials. Single-frame GIFs are ordinary static textures. Requires
[Pillow](../getting-started/installation.md#optional-extras).

```python
fire = renderer.make_material(diffuse="assets/fire.gif")          # just works
```

You normally never build an `AnimatedTexture` by hand; asking for a `.gif` returns one automatically.

### Playback

| Member | Meaning |
| --- | --- |
| `speed` | `1.0` as authored, `2.0` twice as fast, negative plays backwards |
| `loop` | `True` (default) loops; `False` stops on the last frame |
| `play()`, `pause()`, `stop()`, `restart()` | `stop()` pauses and returns to frame 0 |
| `frame` | Current frame index; assign to jump |
| `seek(seconds)` | Jump to a time (wraps if looping, clamps if not) |
| `finished` | `True` once a non-looping animation has ended |
| `frame_count`, `duration`, `frame_durations`, `size` | Read-only info |

Time passes while the renderer draws (once per `render()`), and the animation starts the first time it is drawn.
GIF frame delays of 10 ms or less play as 100 ms, like web browsers.

### Independent copies

Every material using the same file shares **one** playhead, so they stay in step. For an independent phase, speed or
play/pause use `clone()`:

```python
tex = renderer.load_texture("assets/torch.gif")
for torch in torches:
    mat = renderer.make_material(diffuse=tex.clone(offset=random.random() * tex.duration))
    torch.set_material(mat)
```

`clone(offset=0.0, loop=None, speed=None, filter=...)` shares the decoded frames (cheap) but has its own playhead.
Call `release()` on a clone when you swap it out for good.

!!! warning "Memory cost"

    The frames are kept in memory (`frames × width × height × 4` bytes) and the GPU holds one texture that is
    refreshed only when the frame changes.
