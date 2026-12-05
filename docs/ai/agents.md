---
icon: lucide/bot
---

# Agents and crowds

## NavAgent

`NavAgent` walks a [`CharacterController`](../physics/character-controller.md) along [`NavGrid`](navigation.md) paths.

```python
from corkpy.ai import NavAgent

ctl = CharacterController(scene.collision, enemy_node, speed=3.5)
agent = NavAgent(ctl, nav)

# every frame
agent.update(dt, target=player_ctl.feet)                     # chase
enemy_node.transform.rotation[1] = math.degrees(agent.yaw)   # face where it walks (if your model needs it)
# agent.update(dt)    # no target: keeps going to the last one, then idles
```

It re-plans **only when it has to**: the target moved, the path finished short of the goal, or it got stuck. Never every
frame.

### Parameters

```python
NavAgent(controller, nav, *, stop_distance=1.0, repath_distance=1.5, repath_cooldown=0.25,
         waypoint_radius=0.45, stuck_time=0.8, sleep_when_idle=True, stop_height=1.5)
```

| Parameter | Meaning |
| --- | --- |
| `stop_distance` | Stop this far (horizontally) from the target: melee range, say. `0` walks onto it |
| `stop_height` | ...but only if also within this vertical distance, so an agent on the floor under your platform doesn't count as arrived |
| `repath_distance` | Plan again when the target has moved this far from where the current path ends |
| `repath_cooldown` | Never plan more often than this many seconds, so a fleeing target can't make it thrash |
| `waypoint_radius` | A waypoint counts as reached inside this horizontal distance |
| `stuck_time` | Seconds of pushing without moving before it re-plans |
| `sleep_when_idle` | Skip the physics step entirely while it has nothing to do and stands still (most of a crowd's time) |

### State

| Member | Meaning |
| --- | --- |
| `agent.path`, `agent.remaining_path` | Planned waypoints / those not yet reached (feet positions) |
| `agent.goal` | The target position the current path was planned to, or `None` |
| `agent.yaw` | Direction of travel, same convention as `Camera.yaw` (radians) |
| `agent.arrived` | Within `stop_distance` of the target |
| `agent.unreachable` | The last plan found no route at all |

`update(dt, target=None, avoid=None)`: `avoid` is an optional `(x, z)` steering push added to the walking direction
(`AgentGroup` uses it for separation).

## AgentGroup

`AgentGroup` runs **many agents without letting them eat the frame**.

```python
from corkpy.ai import AgentGroup

group = AgentGroup(budget_ms=2.0)
for e in enemies:
    group.add(e.agent)

# every frame, instead of looping over agent.update yourself
group.update(dt, target=player_ctl.feet)
```

```python
AgentGroup(agents=(), *, lod=((15.0, 60.0), (35.0, 30.0), (math.inf, 15.0)),
           budget_ms=2.0, max_catchup=1/15, separation=0.9, separation_strength=1.0)
```

### What it does

- **Fixed, staggered tick rates.** An agent is stepped `rate` times a second (not once per rendered frame), phase-shifted so
  work spreads evenly across frames. The controller splits long steps itself, so 30 to 60 Hz agents are fine.
- **Distance LOD.** `lod` is `((max_distance, rate_hz), ...)` measured from `focus` (the player or camera position;
  defaults to `target`). The default: within 15 units 60 Hz, within 35 units 30 Hz, beyond that 15 Hz.
- **Hard time budget.** Once `budget_ms` has been spent this frame, remaining due agents wait for the next frame (their
  elapsed time keeps accumulating, so they move correctly, just a little later). A rotating start index stops the same
  agents being starved. With lots of enemies the game stays at frame rate and far ones get choppy instead of everything
  freezing.
- **Separation.** A cheap steering push away from nearby agents on about the same floor (within 1.5 vertically)
  inside `separation` units, scaled by `separation_strength`. Set `separation=0` to disable.

| Member | Description |
| --- | --- |
| `add(agent)`, `remove(agent)` | Manage membership |
| `update(dt, target=None, focus=None)` | Step due agents |
| `agents` | The list |
| `last_updated`, `last_deferred` | Agents stepped last frame / due but pushed back by the budget (for tuning) |

!!! tip "Tuning a crowd"

    Watch `last_deferred` with [`dbg.watch`](../debug/debug-overlay.md#hud): if it is regularly above zero, raise
    `budget_ms`, lower the `lod` rates, or share fewer agents. Use `dbg.agents(group)` to see every route.

!!! note "Same target for the whole group"

    `group.update(dt, target)` passes one target to every agent. For different targets per agent, call
    `agent.update(dt, target)` yourself for those agents.
