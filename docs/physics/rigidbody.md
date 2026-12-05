---
icon: lucide/dices
---

# Rigid bodies

`RigidBody` is a simple **dynamic body**: gravity, mass, friction, bounce, rotation and body-vs-body impulses, on top of
[`CollisionWorld`](collision.md).

```python
from corkpy.collision import Collider, RigidBody

ball = Node("ball", Transform(position=(0, 5, 0)),
            collider=Collider.sphere(0.5, static=False))
scene.add(ball)                                        # root + collision world
rb = RigidBody(scene.collision, ball, mass=2.0, restitution=0.6, friction=0.4)

# every frame
rb.update(dt)

rb.add_impulse((0, 6, 0))                              # kick it (velocity change = impulse / mass)
rb.add_impulse((4, 0, 0), point=ball_top)              # off-centre hit: also spins it
rb.add_force((10, 0, 0))                               # next update only: call every frame to keep pushing
rb.angular_velocity = (0, 0, -8)                       # rad/s, world axes, right-hand rule
```

The collider must be a **sphere, box or capsule** with `static=False`, and registered with the world. If it sits on a child
hitbox node, pass `hitbox=` and the whole `body` moves. A spinning body's collider must be centred on the body node
(or use `rotate=False`).

## Parameters

```python
RigidBody(world, body, hitbox=None, *, mass=1.0, gravity=9.81, gravity_scale=1.0,
    friction=0.5, restitution=0.0, linear_drag=0.05, max_speed=100.0,
    rotate=True, lock_rotation=False, angular_drag=0.05, rolling_friction=0.03, max_angular_speed=60.0,
    kinematic=False, can_sleep=True, sleep_time=0.5, sleep_threshold=0.01,
    bounce_threshold=1.0, collide_min_speed=1.0, skin=1e-4, on_collide=None)
```

| Parameter | Meaning |
| --- | --- |
| `mass` | Only ratios matter; must be `> 0`. Heavier bodies are pushed less and respond less to forces |
| `gravity` | A number (downward acceleration along -Y) or an `(x, y, z)` vector |
| `gravity_scale` | Per-body multiplier: `0` floats, `0.3` moon-ish, `-1` falls upward |
| `friction` | Coulomb coefficient: `0` ice, `~0.5` wood on wood, `1+` grippy |
| `restitution` | Bounciness: `0` dead stop, `1` perfectly elastic |
| `linear_drag`, `angular_drag` | Velocity is divided by `1 + drag · dt` each step |
| `max_speed`, `max_angular_speed` | Caps (units/s, rad/s) |
| `rotate` | `False`: never spins (it still collides) |
| `lock_rotation` | `True` for none, or `(x, y, z)` booleans to freeze rotation about world axes |
| `rolling_friction` | Rolling resistance of a sphere (`~0.01` steel ball, `~0.03` rubber ball); without it a ball rolls forever |
| `kinematic` | Moved only by its own `velocity` (see below) |
| `can_sleep`, `sleep_time`, `sleep_threshold` | Switch off after resting `sleep_time` s while moving less than `sleep_threshold` |
| `bounce_threshold` | Impacts slower than this don't bounce (stops micro-bouncing at rest) |
| `collide_min_speed` | `on_collide` only fires for impacts at least this fast |
| `skin` | Gap kept from surfaces after a push-out |
| `on_collide` | `callable(rigidbody, other_node, normal, impact_speed)`; `normal` points from the other object toward this body |

## Control and state

| Member | Description |
| --- | --- |
| `update(dt)` | Advance; frames over 0.1 s are capped and split into sub-steps |
| `velocity`, `angular_velocity` | Read or assign (assigning wakes the body) |
| `add_force(f)`, `add_torque(t)` | For the **next update only** |
| `add_impulse(impulse, point=None)` | Instant velocity change of `impulse / mass`; with a world `point` it also spins |
| `add_angular_impulse(impulse)` | Instant spin change |
| `teleport(position, keep_velocity=False)` | Move the collider centre to a world position |
| `wake()` | Switch on and restart the sleep countdown |
| `position`, `speed`, `angular_speed`, `momentum`, `mass`, `inv_inertia` | Read-only helpers |
| `grounded` | Resting on (or just left) a mostly upward-facing surface |
| `ground_node` | The node it last stood on |
| `sleeping` | Asleep |
| `contacts` | `[(other_node, normal, impact_speed)]` seen during the last update |

## What it simulates

- **Semi-implicit Euler** integration in sub-steps: each moves at most half the collider's smallest dimension and never
  lasts longer than 1/120 s (at most 32 per update), so fast bodies don't tunnel.
- **Contact response:** an impulse along the normal (bounce, using `restitution`) followed by Coulomb friction along the
  surface (limited to `friction × normal impulse`). A resting body holds on a slope while `tan(slope) < friction`.
- **Body vs body:** momentum is exchanged by mass; positional push-out is shared by inverse mass.
- **Rotation:** proper inertia tensors (solid sphere, solid box, capsule as a cylinder plus two hemispheres), contact
  impulses applied at the contact point. Friction makes a sliding ball start rolling (a solid sphere ends at 5/7 of its
  sliding speed), balls roll down ramps, boxes tip and tumble, off-centre hits leave spin.
- **Sleeping:** resting bodies cost nothing and wake when hit, pushed or teleported, or when what they rest on moves or
  disappears (so a crate on a pushed crate falls instead of floating).

## Kinematic bodies

`kinematic=True` bodies are driven **only** by their own velocity: gravity and hits don't affect them, but they shove
dynamic bodies and carry them with friction. Ideal for moving platforms and doors.

```python
platform_rb = RigidBody(world, platform, kinematic=True)
platform_rb.velocity = (2, 0, 0)
platform_rb.update(dt)
```

## Surface materials

Friction between two bodies is the **geometric mean** of both values; bounce is the **larger** of the two. Static level
geometry has no material, so give any node (or an ancestor) a `surface = (friction, restitution)` attribute (either value
may be `None`):

```python
ice.surface = (0.02, None)
trampoline.surface = (None, 1.2)
```

## Limits

!!! warning "Know the approximations"

    - Orientation is written to `body.transform.rotation` (Euler degrees, same `Rz·Ry·Rx` convention as `Transform`) and
      assumes the body's parent isn't rotated.
    - The narrow phase reports only a normal and depth, so the **contact point is estimated** from the shape (exact for
      spheres; for boxes the average of the deepest corners; for capsules the deepest end cap or the middle of the side).
      Each contact is a single point, so things that depend on the contact *patch* are approximate: a box half off a ledge,
      or a stack offset by half a box, can tip too early or late.
    - Upright capsules and boxes balanced exactly on an edge or vertex are in perfect (unstable) equilibrium and stay up
      until something disturbs them.
    - Mesh colliders can be hit but never moved.
