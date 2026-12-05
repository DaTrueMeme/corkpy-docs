---
icon: lucide/bug
---

# Debug overlay

`Debug` is an **immediate-mode debug drawing layer** for a `CorkRenderer`: lines, shapes, billboard text, a HUD with live
values and graphs, and ready-made views for colliders, nav grids, agents and characters.

```python
from corkpy.debug import Debug

dbg = Debug(renderer)                           # hooks itself into renderer.render(); nothing else to call

# anywhere in your game code, any time before renderer.render()
dbg.line(a, b, "red")                           # lives for ONE frame: call it every frame you want it shown
dbg.path(agent.remaining_path, "cyan")          # polyline with node dots
dbg.sphere(pos, 0.5, "yellow", on_top=True)     # over everything, even through walls
dbg.text(enemy_pos, "state: chase")             # billboard text anchored at a 3D point
dbg.watch("player.vy", lambda: ctl.velocity[1]) # a live value in the HUD
dbg.graph("frame ms", dt * 1000)                # a scrolling graph in the HUD
dbg.print("hits:", hits)                        # a line of text in the HUD, this frame only
```

Feed Pygame events through it for the built-in hotkeys:

```python
for event in pygame.event.get():
    dbg.handle_event(event)
```

## Constructor

```python
Debug(renderer, *, font=None, font_size=18, enabled=True, on_top=False, ghost=0.0,
      line_width=2.0, point_size=7.0, depth_bias=0.01, hud_scale=1.0, default_keys=True)
```

| Parameter | Meaning |
| --- | --- |
| `font`, `font_size` | System font name, `.ttf` path or `None` (a monospace default). Text is rasterised once at this size, so `text_size` values close to it look sharpest |
| `enabled` | Master switch. When `False` nothing is drawn and nothing is built (near-zero cost) |
| `on_top` | Default depth mode for elements that don't say |
| `ghost` | `0..1`: opacity of the hidden parts of depth-tested elements (`0` hidden) |
| `line_width`, `point_size` | Default sizes in pixels |
| `depth_bias` | World units debug geometry is pulled toward the camera so lines lying **on** a surface don't z-fight |
| `hud_scale` | `2.0` doubles the HUD text size (hi-dpi screens) |
| `default_keys` | Bind F3 to F6 (below) |

Create it **before** an `Overlay2D` if you want your 2D UI drawn over the debug layer.

## Lifetime

Every drawing call takes `duration`:

| `duration` | Behaviour |
| --- | --- |
| `0` (default) | **This frame only**: immediate mode, call it each frame |
| `2.5` | Stays 2.5 seconds, then disappears |
| `None` | Stays until you remove it |

```python
h = dbg.sphere(pos, 0.5, duration=None)      # every call returns a handle (an Item)
...
h.remove()
```

Calls that create several items (`navgrid`, `agent`, `path`) return a `HandleGroup`, whose `.remove()` deletes them all.
`dbg.clear(tag=None)` removes everything pending, persistent or timed (of one tag, or all).

## Depth

`on_top=False` (default) hides a shape behind scene geometry; `on_top=True` draws it over everything. Who decides,
**strongest first**:

1. `dbg.force_on_top` (`None` / `True` / `False`)
2. the call's `on_top=`
3. the tag's setting (`dbg.tag("ai", on_top=True)`)
4. `dbg.on_top`

`dbg.ghost = 0.3` shows the hidden parts of depth-tested shapes faintly instead of not at all.

## Tags and layers

**Tags** group things so a whole class of debug drawing can be switched off.

```python
dbg.line(a, b, tag="ai")
dbg.toggle("ai")            # also: dbg.enable("ai"), dbg.disable("ai")
dbg.tag("ai", enabled=True, on_top=True)
```

A **layer** is a function called once per frame **only while its tag is on**, so a hidden view costs nothing:

```python
dbg.layer("colliders", lambda d: d.colliders(scene))
dbg.layer("navroles", lambda d: d.nav_roles(nav), enabled=False)
```

## Hotkeys

| Key | Action |
| --- | --- |
| **F3** | Overlay on/off |
| **F4** | Depth mode: per element, then all on top, then all depth-tested |
| **F5** | HUD on/off |
| **F6** | Ghost on/off |

Bind your own with `dbg.bind(key, action, arg=None)`; actions: `"enabled"`, `"on_top"`, `"hud"`, `"stats"`, `"ghost"`,
`"tag"` (toggles the tag named in `arg`). `handle_event` returns `True` when a bound key was pressed.

```python
dbg.bind(pygame.K_F7, "tag", "ai")
dbg.bind(pygame.K_F8, "stats")      # fps / frame ms / cpu ms / counts
```

## Colours

Anywhere a `color` is accepted it can be:

| Form | Example |
| --- | --- |
| A name | `"red"`, `"orange"`, `"cyan"`, `"teal"`... (`white black gray dark red green blue yellow orange cyan magenta pink purple lime teal brown`) |
| Hex | `"#f80"`, `"#ff8800"`, `"#ff880080"` |
| Floats `0..1` | `(1.0, 0.5, 0.0)` or with alpha |
| Ints `0..255` | `(255, 128, 0)` (anything above 1 means 0..255) |
| `pygame.Color` | `pygame.Color(255, 128, 0)` |

```python
from corkpy.debug import palette, parse_color, ramp
palette(agent_id)            # a distinct, stable colour per integer
ramp(0.7)                    # heat-map colour for t in 0..1 (blue, cyan, green, yellow, red)
parse_color("#f80")          # (1.0, 0.533, 0.0, 1.0)
```

## Lines and shapes

`a` and `b` can be a 3-sequence, a numpy array, or a **Node** (its world position is used).

| Method | Draws |
| --- | --- |
| `line(a, b, color, width)` | One segment |
| `segments(a, b, color, width, dash=0)` | Many segments at once (`(N, 3)` arrays; the **fast path**; `color` may be an `(N, 3\|4)` array; `dash` in pixels) |
| `segs(segs, ...)` | Segments as an `(N, 2, 3)` array (what `corkpy.debug.shapes` returns) |
| `polyline(points, closed=False)` | Connected line |
| `ray(origin, direction, length=1)` | Arrow from a point along a direction |
| `arrow(a, b, head=None)` | Arrow |
| `path(points, color, width=3, nodes=True, node_size=6, arrows=False, numbers=False)` | A route: polyline + a dot per waypoint, optional chevrons and index numbers |
| `points(positions, color, size, shape="circle")`, `point(p, ...)` | Screen-space dots of constant pixel size; `shape`: `"circle"`, `"square"`, `"diamond"` |
| `cross(p, size=0.25)` | A small cross |
| `axes(origin, size=1)` | RGB = XYZ axes. `origin` may be a Node (shows rotation), a 4×4 matrix, or a point |
| `circle(center, radius, normal=(0,1,0))` | Circle in a plane |
| `sphere(center, radius)` | Three-ring wire sphere |
| `box(center, size, rotation=None)` | Wire box (`size` = full extents; `rotation` a 3×3 whose rows are the axes) |
| `aabb(lo, hi)` | Axis-aligned box from corners |
| `capsule(p0, p1, radius)`, `cylinder(p0, p1, radius)` | Wire capsule / cylinder |
| `grid(center, size=10, step=1, normal=(0,1,0))` | A reference grid |
| `frustum(camera_or_pos, ...)` | A camera's view volume (pass a `Camera`, or position + forward + fov...) |

!!! tip "Many things? Use `segments`"

    `dbg.segments(starts, ends)` with big numpy arrays is far cheaper than thousands of `dbg.line` calls.

## Text

```python
dbg.text(pos, "state: chase", color=None, size=None, *, world=False, align="center", valign="middle",
         offset=(0, 0), bg=None, shadow=True, on_top=None, tag=None, duration=0.0)
```

Text anchored at a 3D point (a Node works too), always facing the camera.

| Parameter | Meaning |
| --- | --- |
| `size` | Line height. In **pixels** by default (constant on screen, like a label); with `world=True` it is in **world units** (shrinks with distance, like a sign) |
| `align`, `valign` | `"left"` / `"center"` / `"right"`; `"top"` / `"middle"` / `"bottom"` |
| `offset` | Nudge in output units, y down: `offset=(0, -20)` puts a label 20 px above the point |
| `bg` | Colour of a padded box behind the text for legibility |
| `shadow` | 1 px drop shadow |

Multi-line text works (`"a\nb"`).

## HUD

<a id="hud"></a>

| Method | Description |
| --- | --- |
| `print(*args, color=None, sep=" ")` | A line of text in the HUD for **this frame** (call it every frame) |
| `watch(name, value, fmt=None, color=None, keep=False)` | Show `name = value`. A **callable** value is evaluated every frame and stays until `unwatch()`; a plain value disappears 3 s after you stop updating it, unless `keep=True`. `fmt` is `"{:.1f}"` or a function |
| `unwatch(name)` | Remove a watch |
| `graph(name, value, *, history=96, lo=None, hi=None, color=None, warn=None, fmt=None, unit="", keep=False)` | Add one sample per frame to a scrolling bar graph. `lo` / `hi` fix the range (default `0 ..` the largest seen); bars above `warn` turn red |
| `notify(text, seconds=1.5)` | A short message in the middle of the screen |

Attributes: `show_hud`, `show_stats`, `fps`, `frame_ms`, `cpu_ms`, `counts`.

```python
dbg.watch("pos", lambda: ctl.feet, fmt=lambda v: f"{v[0]:.1f}, {v[1]:.1f}, {v[2]:.1f}")
dbg.watch("grounded", lambda: ctl.grounded)
dbg.graph("frame ms", dt * 1000, warn=20, unit="ms")
dbg.print("enemies:", len(enemies), color="orange")
```

Watched vectors are shown as `(x, y, z)`, floats are trimmed to 3 places and bools print `True` / `False`.

## Cork integrations

Ready-made views of engine objects.

| Method | Shows |
| --- | --- |
| `collider(node)` | One collider exactly as the collision world sees it (same scale and rotation) |
| `colliders(scene_or_nodes, static="#4da6ff", dynamic="#5dff7a", include_static=True)` | Every enabled collider in one batch. Static ones are cached, so calling it every frame is cheap. **Blue** = static, **green** = moving. Meshes show their local bounding box |
| `navgrid(nav, cells=True, links=True, ...)` | The baked [`NavGrid`](../ai/navigation.md): a dot per cell (colour = steepness) and a line per link (yellow = a climb). Persistent by default; hold the handle or toggle tag `"nav"` |
| `nav_roles(nav, labels=True)` | Which colliders the nav bake treated specially: **red** excluded, **orange** obstacle, others walkable. Call every frame or register as a layer |
| `agent(agent, color=None, path=True, label=True)` | A [`NavAgent`](../ai/agents.md): remaining route, goal, and a state tag above its head (`chase wp 4`, `stuck 0.6s`, `arrived`, `no path`) |
| `agents(agents_or_group)` | `agent()` for each |
| `character(ctl, velocity=True, ground=True, label=True)` | A [`CharacterController`](../physics/character-controller.md): capsule, velocity arrow, ground normal and a GROUND / AIR tag |
| `hit(hit, origin=None)` | A [`raycast`](../physics/raycasting.md) `Hit`: the point, the surface normal, the ray and the distance |
| `mixer.draw_debug(dbg)` | Audio sources and ranges, see the [mixer](../audio/mixer.md#debugging) |

```python
dbg.layer("colliders", lambda d: d.colliders(scene))
dbg.layer("ai", lambda d: (d.agents(group), d.character(player_ctl)))
dbg.navgrid(nav)

hit = raycast(scene.root, camera.position, camera.forward, 100, colliders=True)
if hit:
    dbg.hit(hit, camera.position, duration=1.0)
```

## Shapes module

`corkpy.debug.shapes` is pure numpy geometry (no GL) that returns `(N, 2, 3)` segment arrays: `polyline`, `circle`,
`sphere`, `box_segments`, `aabb`, `obb_from_matrix`, `cylinder`, `capsule`, `arrow`, `axes`, `cross`, `grid`,
`frustum`. Draw them with `dbg.segs(...)`.

## Cleaning up

`dbg.release()` frees GL resources and unhooks from the renderer; `dbg.detach()` removes it from `renderer.overlays`
without freeing.

!!! warning "Performance"

    Disable the overlay for release builds (`Debug(renderer, enabled=False)` costs almost nothing), and prefer `segments`
    and cached layers over per-object calls for big scenes.
