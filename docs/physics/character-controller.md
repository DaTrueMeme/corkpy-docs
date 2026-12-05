---
icon: lucide/footprints
---

# Character controller

`CharacterController` is a **kinematic capsule mover**: walking, sliding along walls, slopes, stairs and jumping, built
on the [`CollisionWorld`](collision.md).

```python
from corkpy.collision import Collider, CharacterController, wish_from_yaw

player = Node("player", Transform(position=(0, 1, 0)),
              collider=Collider.capsule(radius=0.4, height=1.8, static=False))
scene.add(player)
ctl = CharacterController(scene.collision, player)

# every frame
scene.collision.update()
wish = wish_from_yaw(camera.yaw, forward=keys[K_w] - keys[K_s], right=keys[K_d] - keys[K_a])
ctl.update(dt, wish=wish, jump=space_pressed)
camera.set_position(ctl.eye)
```

The collider must be a **capsule** with `static=False` (otherwise `ValueError`). It is centred on the node's origin, so
`ctl.feet` is the point on the ground under the capsule. If the capsule is a child hitbox of a bigger object, pass it as
`hitbox=` and the whole `body` moves:

```python
CharacterController(world, body=enemy_node, hitbox=enemy_hitbox)
```

## Input: `wish`

`wish` is a **world-space `(x, z)` direction of length 0 to 1** (longer vectors are normalised). Build it from camera
yaw with `wish_from_yaw(yaw, forward=0, right=0)` (yaw in radians, same convention as `Camera`). `jump=True` means the jump
button went down this frame; it is **buffered**, so holding it also works.

`update(dt, wish, jump)` splits frames longer than 1/30 s into sub-steps and caps `dt` at 0.25 s.

## Parameters

```python
CharacterController(world, body, hitbox=None, *,
    speed=6.0, ground_accel=60.0, ground_friction=50.0, air_accel=12.0, air_drag=0.5,
    gravity=28.0, jump_speed=8.5, terminal_velocity=50.0,
    max_slope=50.0, step_height=0.4, snap_distance=None,
    coyote_time=0.1, jump_buffer=0.1, eye_height=None, skin=1e-3)
```

| Parameter | Meaning |
| --- | --- |
| `speed` | Top horizontal speed (units/s) |
| `ground_accel` / `ground_friction` | How fast it reaches `speed` on the ground / how fast it stops |
| `air_accel` / `air_drag` | Air control / how fast speed bleeds off in the air with no input (`0` = none) |
| `gravity`, `terminal_velocity` | Downward acceleration and the fall-speed cap |
| `jump_speed` | Upward speed at takeoff. Peak height is `jump_speed² / (2 · gravity)` (about 1.29 units by default) |
| `max_slope` | Steepest surface in **degrees** you can stand and walk on |
| `step_height` | Tallest ledge or stair riser you walk up without jumping (`0` disables stepping) |
| `snap_distance` | How far down to stick to the ground walking off a lip (default `step_height`) |
| `coyote_time` | Seconds after leaving the ground in which a jump still works |
| `jump_buffer` | Seconds a jump press is remembered before landing |
| `eye_height` | Camera height above the feet (default: 0.1 below the top of the capsule) |
| `skin` | Separation kept from surfaces after a push-out |

All are plain attributes you can change at runtime (for example `ctl.speed = 9` while sprinting).

## State

| Property | Meaning |
| --- | --- |
| `ctl.velocity` | numpy velocity (read or modify) |
| `ctl.grounded` | Standing on walkable ground |
| `ctl.ground_normal`, `ctl.ground_node` | The surface under you and the node it belongs to |
| `ctl.position` | World position of the hitbox centre |
| `ctl.feet` | Lowest point of the capsule, straight below its centre |
| `ctl.eye` | `feet + eye_height` upward: put the camera here |
| `ctl.horizontal_speed` | Speed ignoring vertical |
| `ctl.max_slope` | Property; also updates the cosine used per contact |
| `ctl.teleport(feet)` | Put the feet at a world position and stop all motion |

`ground_node` is great for footstep sounds (look up a surface type) and moving platforms.

## How it moves (and why it feels solid)

- **Sub-stepping:** movement is cut into steps shorter than half the capsule radius, so nothing tunnels through walls.
- **Contacts are resolved by type**, not just by the raw normal:

  | Surface | Resolution |
  | --- | --- |
  | Walkable ground (slope ≤ `max_slope`) | Pushed straight **up**: no sideways slip, no speed loss on ramps, and you never slide down a slope you may stand on |
  | Walls and steep slopes | Pushed purely **horizontally**: a steep ramp can't launch you |
  | Ceilings and overhangs | Pushed along the contact normal |

- **Velocity clipping:** velocity is clipped against what you touched, so you slide along walls and bonk your head
  properly. Overlapping walls (a wedge) are solved together so they converge instead of ping-ponging.
- **Step-up:** blocked by a low ledge? It tries *up, forward, down* and keeps the result if it lands on walkable ground.
- **Ground snap:** walking down stairs or over small drops keeps you on the ground instead of going airborne.
- **Coyote time and jump buffering** make jumps forgiving.

!!! tip "Tuning feel"

    - Snappier: raise `ground_accel` and `ground_friction`. Floatier: lower `gravity`.
    - Want a higher jump? `jump_speed = sqrt(2 · gravity · height)`.
    - Make `step_height` smaller than your tallest *intended* obstacle, and remember [`NavGrid`](../ai/navigation.md)
      should be baked with the same `step_height` and `max_slope`.

!!! note "Characters do not push each other"

    Other characters are ordinary colliders, handled by push-out. For crowds, [`AgentGroup`](../ai/agents.md) adds a
    separation steering force.
