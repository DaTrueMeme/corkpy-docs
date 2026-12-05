---
icon: lucide/layout-dashboard
---

# 2D overlay

`Overlay2D` draws ordinary **pygame surfaces on top of the finished 3D frame**, with full transparency. Use it for
HUDs, menus, crosshairs, minimaps and anything else you draw with Pygame.

```python
from corkpy.core.overlay2d import Overlay2D

ui = Overlay2D(renderer)          # hooks itself into renderer.overlays
```

!!! info "Overlay order"

    Overlays draw in the order of `renderer.overlays`. Create the `Overlay2D` **after** a [`Debug`](../debug/debug-overlay.md)
    to draw over it, or pass `register=False` and insert it where you want.

## Three ways to draw

=== ":lucide-image: Immediate: `blit`"

    Call `blit()` any time during the frame. Everything is drawn at the end of `renderer.render()`.

    ```python
    ui.blit(icon, (20, 20))                                   # top-left corner at (20, 20)
    ui.blit(icon, (400, 300), anchor="center", alpha=0.5)     # centred, half see-through
    ui.blit(icon, (10, 10), scale=2, tint="red")              # 2x bigger, tinted
    ui.blit(sheet, (50, 50), area=(32, 0, 32, 32))            # one 32x32 piece of a sprite sheet
    ```

=== ":lucide-brush: Canvas"

    A viewport-sized surface with per-pixel alpha that you draw on with plain Pygame:

    ```python
    c = ui.canvas                                             # fetch it EVERY time you draw
    c.fill((0, 0, 0, 0))                                      # fully transparent
    pygame.draw.rect(c, (0, 0, 0, 160), (10, 10, 200, 60))    # translucent black panel
    c.blit(font.render("hello", True, (255, 255, 255)), (20, 20))
    ```

=== ":lucide-cpu: Sprite2D"

    A surface kept **on the GPU** for things that rarely change (HUD frames, icons):

    ```python
    heart = ui.sprite(heart_surface)
    heart.draw((10, 10), alpha=0.8)       # same as ui.blit(heart, (10, 10), alpha=0.8); no re-upload
    heart.update(new_surface)             # only when its pixels change (a different size is fine)
    heart.release()
    ```

## Constructor

```python
Overlay2D(renderer, space="viewport", filter="nearest", register=True)
```

| Argument | Meaning |
| --- | --- |
| `space` | `"viewport"` (default): coordinates are relative to the 3D viewport and drawing is clipped to it. `"window"`: relative to the whole window |
| `filter` | `"nearest"` (crisp pixels, default) or `"linear"` (smooth when scaled). Fixed at construction; a `Sprite2D` may choose its own |
| `register` | `False` to add it to `renderer.overlays` yourself |

Attributes you can change any time: `visible` (`False` skips everything), `canvas_visible`, `canvas_alpha` (`0..1`).
`ui.size` is the pixel size of the drawing area.

## Coordinates

Pixels from the **top-left**, y growing **downward**: the same as Pygame mouse positions. In `"viewport"` space that
corner is the top-left of the 3D viewport, so a UI follows the viewport if you use
[`display_size` / `render(offset=...)`](renderer.md#viewport) (subtract the offset for mouse input).

## `blit` parameters

```python
ui.blit(source, pos=(0, 0), *, alpha=1.0, size=None, scale=None, anchor="topleft",
        tint=None, area=None, snap=True)
```

| Parameter | Meaning |
| --- | --- |
| `source` | A `pygame.Surface` or a `Sprite2D` |
| `pos` | Where the anchor point of the image goes |
| `alpha` | `0..1` opacity, multiplied with the surface's own per-pixel alpha |
| `size` | `(w, h)` in pixels to stretch to |
| `scale` | A number or `(sx, sy)`, instead of `size` |
| `anchor` | Which point of the image sits on `pos`: `topleft`, `midtop`, `topright`, `midleft`, `center`, `midright`, `bottomleft`, `midbottom`, `bottomright` |
| `tint` | Multiply colours by any Pygame colour (`"red"`, `(r, g, b)`, ...) |
| `area` | `(x, y, w, h)` piece of the source in source pixels (sprite sheets) |
| `snap` | Round position and size to whole pixels (keeps pixel art sharp). `False` allows sub-pixel movement |

## Transparency rules

- Per-pixel alpha of the surface is used: load images with `convert_alpha()` or make surfaces with `pygame.SRCALPHA`.
  Surfaces with a colour key work too.
- `surface.set_alpha(n)` is honoured, and `blit(alpha=...)` multiplies on top of it.
- Blending is standard non-premultiplied alpha.

!!! warning "Pygame gotcha"

    `pygame.draw.*` on a `SRCALPHA` surface **writes** the colour you give it (alpha included) instead of blending
    with what is there. `Surface.blit()` does blend. That is Pygame's behaviour, not the overlay's.

## Draw order and cost

The canvas draws first (underneath), then every `blit()` in the order you called it.

| Method | Cost |
| --- | --- |
| `blit(surface)` | Uploads the surface's pixels **every call**. Fine for small things (text, icons) |
| `Sprite2D` | Uploaded once; drawing is cheap. Use for big surfaces that stay the same |
| `canvas` | Re-uploaded every frame you touch `ui.canvas` (a 1080p canvas is about 8 MB per frame) |

!!! tip "Optimising a busy HUD"

    Keep static parts in `Sprite2D`s, and skip touching `ui.canvas` on frames where nothing changed: the last upload
    stays on screen. Reading the `canvas` property marks it dirty, so don't hold a reference to it.

`ui.clear_canvas()` wipes the canvas, and `ui.close()` removes the overlay from the renderer and frees its GPU
objects. The overlay also reserves **texture unit 15**.
