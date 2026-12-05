---
icon: lucide/timer
---

# Quickstart

This page builds a small playable scene: a lit floor, a few objects, a sun with shadows, a point light and
mouse-look flying camera. Every step is explained in the pages that follow.

## 1. Open a window and create the engine

corkpy does **not** create the window for you. You open it with Pygame, using the `OPENGL` flag, and hand the
resulting surface to the renderer.

```python
import pygame
from corkpy.renderer import CorkRenderer
from corkpy.env.scene import Scene
from corkpy.env.camera import Camera

pygame.init()
screen = pygame.display.set_mode((1280, 720), pygame.OPENGL | pygame.DOUBLEBUF)

scene = Scene()                              # the scene graph, lights, sun and collision world
camera = Camera(position=(0, 2, 6))
renderer = CorkRenderer(screen, scene, camera)
```

!!! tip "The loading logo"

    The renderer draws the corkpy logo as soon as it is constructed, before it builds its shaders and shadow
    atlas. The logo stays up while you load your own assets, until the first `render()` call.

## 2. Add objects

Everything you see is a [`Node`](../rendering/scene-and-nodes.md) holding one or more
`(Mesh, Material)` parts. `Node.primitive()` builds one from a procedural shape.

```python
from corkpy.core.node import Node
from corkpy.core.transform import Transform

ctx = renderer.ctx

grass = renderer.make_material(color=(0.35, 0.65, 0.3))
brick = renderer.make_material(color=(0.8, 0.3, 0.2), specular=0.5, shininess=48)

ground = scene.add(Node.primitive(ctx, "plane", grass, name="ground", width=60, height=60))
cube = scene.add(Node.primitive(ctx, "cube", brick, name="cube",
                                transform=Transform(position=(0, 0.5, 0))))
ball = scene.add(Node.primitive(ctx, "sphere", brick, name="ball", radius=0.5,
                                transform=Transform(position=(2.5, 0.5, 0))))
```

To load a model file instead (`.obj` or `.glb` / `.gltf`):

```python
parts = renderer.load_model("assets/tree.glb")
tree = scene.add(Node("tree", Transform(position=(-3, 0, 0)), parts=parts))
```

## 3. Light it

A scene always has a [`Sun`](../rendering/lighting.md#the-sun) (casting shadows by default). Add local lights by
appending them to `scene.lights`.

```python
from corkpy.env.light import PointLight

scene.sun.pitch = 35                         # elevation above the horizon, degrees
scene.sun.yaw = 40
scene.lights.append(PointLight((0, 3, 2), (3.0, 2.6, 2.0), cast_shadows=True, range=12))
```

## 4. The main loop

```python
clock = pygame.time.Clock()
pygame.event.set_grab(True)
pygame.mouse.set_visible(False)

running = True
while running:
    dt = clock.tick(60) / 1000.0

    for event in pygame.event.get():
        if event.type == pygame.QUIT or (event.type == pygame.KEYDOWN and event.key == pygame.K_ESCAPE):
            running = False

    # --- mouse look (camera angles are in radians; positive yaw turns left)
    dx, dy = pygame.mouse.get_rel()
    camera.look(-dx * 0.002, -dy * 0.002)

    # --- fly with WASD
    keys = pygame.key.get_pressed()
    speed = 5.0 * dt
    camera.move(forward=(keys[pygame.K_w] - keys[pygame.K_s]) * speed,
                right=(keys[pygame.K_d] - keys[pygame.K_a]) * speed)

    cube.transform.rotation[1] += 40 * dt    # euler degrees

    renderer.render()                        # draws the frame...
    pygame.display.flip()                    # ...but does not flip: that is yours to call

pygame.quit()
```

!!! note "`render()` never flips the buffers"

    `CorkRenderer.render()` draws into the window's back buffer and returns. You always call
    `pygame.display.flip()` yourself, which also lets you draw your own things (UI, overlays) before presenting.

## 5. Where to go next

<div class="grid cards" markdown>

-   :lucide-lightbulb: **[Core concepts](concepts.md)**

    Coordinate system, units, matrices and the shape of a typical frame.

-   :lucide-footprints: **[Character controller](../physics/character-controller.md)**

    Replace the flying camera with a walking, jumping player.

-   :lucide-bug: **[Debug overlay](../debug/debug-overlay.md)**

    Draw colliders, paths and live values on screen while you build.

-   :lucide-volume-2: **[3D audio](../audio/mixer.md)**

    Make your world sound like somewhere.

</div>
