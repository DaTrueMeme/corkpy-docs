---
icon: lucide/house
title: corkpy
hide:
  - navigation
  - toc
---

<p align="center">
  <img src="assets/logo_full.png" alt="corkpy" width="560">
</p>

# corkpy

**A Python 3D game engine built on [ModernGL](https://github.com/moderngl/moderngl) and [Pygame](https://pyga.me/).**
Real-time lighting, shadows, PBR materials, skeletal animation, collision, physics, navigation, positional audio and
a full debug overlay, all in plain Python and numpy.

```sh
pip install corkpy
```

[Get started :lucide-rocket:](getting-started/installation.md){ .md-button .md-button--primary }
[Quickstart :lucide-timer:](getting-started/quickstart.md){ .md-button }
[corkpy.com :lucide-external-link:](https://corkpy.com){ .md-button }

---

## What's inside

<div class="grid cards" markdown>

-   :lucide-clapperboard: **Rendering**

    ---

    Forward renderer with a scene graph, Blinn-Phong and PBR (GGX) materials, parallax displacement, alpha modes,
    animated GIF textures and multi-pass post effects.

    [:lucide-arrow-right: Renderer](rendering/renderer.md)

-   :lucide-sun: **Lights, sun and shadows**

    ---

    Point, spot and area lights with soft shadows packed into one atlas, plus a camera-following sun with
    stable shadow maps.

    [:lucide-arrow-right: Lighting](rendering/lighting.md)

-   :lucide-cloud-fog: **Volumetric fog**

    ---

    Box, sphere and global fog volumes with light scattering, light shafts, wind-driven noise and height falloff.

    [:lucide-arrow-right: Fog](rendering/fog.md)

-   :lucide-boxes: **Batching and LOD**

    ---

    GPU-instanced `Batch` with frustum culling and chunking for forests and grass, and `LODModel` for
    distance-based detail levels.

    [:lucide-arrow-right: Batching](rendering/batch.md)

-   :lucide-person-standing: **Skeletal animation**

    ---

    glTF / GLB import, GPU skinning, crossfades, animation events and bone queries.

    [:lucide-arrow-right: Animator](animation/animator.md)

-   :lucide-shield: **Collision and physics**

    ---

    Sphere, box, capsule and mesh colliders, a kinematic character controller with stairs and slopes,
    rigid bodies with rotation and friction, and ray casting.

    [:lucide-arrow-right: Collision](physics/collision.md)

-   :lucide-route: **AI navigation**

    ---

    Vectorised nav-grid baking, A\* with path smoothing, agents, and a budgeted `AgentGroup` for crowds.

    [:lucide-arrow-right: Navigation](ai/navigation.md)

-   :lucide-volume-2: **3D audio**

    ---

    A vectorised mixer with distance falloff, panning, doppler, voice limiting and volume groups.

    [:lucide-arrow-right: Mixer](audio/mixer.md)

-   :lucide-bug: **Debug overlay**

    ---

    Immediate-mode lines, shapes, billboard text, HUD watches and graphs, with ready-made views for colliders,
    nav grids and agents.

    [:lucide-arrow-right: Debug](debug/debug-overlay.md)

</div>

---

## At a glance

=== ":lucide-box: A lit cube"

    ```python
    import pygame
    from corkpy.renderer import CorkRenderer
    from corkpy.env.scene import Scene
    from corkpy.env.camera import Camera
    from corkpy.core.node import Node

    pygame.init()
    screen = pygame.display.set_mode((1280, 720), pygame.OPENGL | pygame.DOUBLEBUF)

    scene, camera = Scene(), Camera(position=(0, 1.5, 4))
    renderer = CorkRenderer(screen, scene, camera)

    brick = renderer.make_material(color=(0.8, 0.3, 0.2))
    cube = scene.add(Node.primitive(renderer.ctx, "cube", brick, name="cube"))

    clock = pygame.time.Clock()
    while not any(e.type == pygame.QUIT for e in pygame.event.get()):
        dt = clock.tick(60) / 1000
        cube.transform.rotation[1] += 45 * dt
        renderer.render()
        pygame.display.flip()
    ```

=== ":lucide-footprints: A walking player"

    ```python
    from corkpy.collision import Collider, CharacterController, wish_from_yaw

    player = scene.add(Node("player", Transform(position=(0, 2, 0)),
                            collider=Collider.capsule(0.4, 1.8, static=False)))
    ctl = CharacterController(scene.collision, player)

    # every frame
    scene.collision.update()
    ctl.update(dt, wish=wish_from_yaw(camera.yaw, forward=1), jump=False)
    camera.set_position(ctl.eye)
    ```

=== ":lucide-volume-2: A positional sound"

    ```python
    from corkpy.audio import Mixer

    mixer = Mixer()
    mixer.play("engine.wav", position=(10, 0, -4), loop=True, max_distance=60)

    # every frame
    mixer.update(dt, camera)
    ```

---

## About

corkpy is created by **DaTrueMeme** and released under the [MIT license](reference/license.md).
The official website is [corkpy.com](https://corkpy.com) and these docs live at
[docs.corkpy.com](https://docs.corkpy.com).

!!! info "Status"

    corkpy is currently **Alpha** (`0.1.0`). The API is stable enough to build games on, but expect additions
    and the occasional breaking change before `1.0`.
