---
icon: lucide/person-standing
---

# Skeletal animation

corkpy plays the animations of **animated glTF models** (`.glb` / `.gltf` with a skin or animations). Skeleton and clip
data are shared by every copy of a model; each character gets its own `Animator`.

```python
from corkpy.env.animator import Animator, update_animators

parts = renderer.load_model("assets/hero.glb")
print(list(parts.animations))                    # clip names inside the file

hero = scene.add(Node("hero", Transform(position=(0, 0, 0)), parts=parts))
anim = Animator(hero)                            # also sets hero.animator, which the renderer reads
anim.play("Idle")
anim.crossfade("Run", 0.25)                      # blend into Run over a quarter second
anim.speed = 1.5                                 # everything 1.5x faster

# every frame, once
update_animators(scene, dt)
```

An animated model without an `Animator` simply stands in its rest (bind) pose. `Animator(target)` accepts the `Node`
or the `ModelParts`; a model with no rig raises `ValueError`.

## Playing

| Method | Description |
| --- | --- |
| `play(name, loop=True, speed=1.0, fade=0.0, restart=False)` | Start a clip. `fade > 0` blends it in over that many seconds while the previous one fades out. Playing the clip already playing only updates `loop` / `speed` (`restart=True` starts it over) |
| `crossfade(name, duration=0.25, ...)` | Same as `play(..., fade=duration)` |
| `stop()` | Return to the rest pose |
| `pause()`, `resume()` | Freeze and unfreeze |
| `update(dt)` | Advance one animator by hand (what to use for a [`Layer`](../rendering/layers.md)'s nodes) |

An unknown clip name raises `KeyError` listing the clips the model has.

## State

| Property | Meaning |
| --- | --- |
| `clips` | Names of the clips |
| `current` | Name of the clip playing now (the newest while fading), or `None` |
| `time` | Playhead of the current clip in seconds (settable) |
| `normalized_time` | `0..1` |
| `finished` | `True` once a non-looping current clip reached its end (it holds its last pose) |
| `playing` | Not paused and not finished |
| `speed` | Global speed multiplier (`>= 0`) on top of each clip's own speed |
| `on_finish` | Optional `callback(animator, clip_name)` when a non-looping clip ends |
| `update_when_hidden` | `False` (default): skipped while its node is hidden. `True` keeps it running (an NPC whose footsteps must stay in sync) |

## Events

Callbacks tied to a time in a clip (footsteps, a sword's hit frame). Each fires once per pass of the playhead (once per
loop), only for the clip that is **dominant** while two are crossfading:

```python
anim.add_event("Walk", 0.25, lambda a, clip: play_footstep())
anim.add_event("Attack", 0.4, lambda a, clip: deal_damage())
anim.clear_events("Walk")          # or clear_events() for all
```

Callbacks run inside `update()`, before the pose is built, so they may call `play()` or `crossfade()`.

## Bones

```python
m = anim.bone_matrix("Hand.R")            # 4x4 in the model's own space, as posed right now
w = anim.bone_world_matrix("Hand.R")      # in the world (needs the Animator to belong to a node)
muzzle_pos = w[:3, 3]
```

Use bone matrices to attach weapons, spawn effects at a hand, or aim at a head.

## `update_animators`

```python
update_animators(scene, dt, point=None, max_distance=None, include_hidden=False)
```

Advances every animator in the scene. **Hidden** nodes (themselves or any ancestor, such as beyond an `LODModel`'s
range) are skipped, so they cost nothing and their playhead freezes. Pass `point` and `max_distance` to also freeze
characters too far from the camera.

## Collision for animated models

`positions` / `indices` of a skinned mesh are the **bind pose**, so give animated characters a capsule or box collider
rather than a mesh collider.

## Limits

!!! info "Details"

    - All clips are **baked to 30 fps on load**, so playback cost does not grow with keyframe count. `LINEAR`, `STEP` and
      `CUBICSPLINE` interpolation are all resolved while baking (a `STEP` track is held to the nearest frame).
    - A skin may have at most `corkpy.core.animation.MAX_JOINTS` (**128**) joints.
    - Animated models can't go in a [`Batch`](../rendering/batch.md) (use one node + animator per character) and only work
      with the built-in `"lit"` and `"screen"` shaders.
    - Morph targets are not supported.

??? abstract "Under the hood (`corkpy.core.animation`)"

    `Rig` holds the node hierarchy and rest pose, `Skin` the joints and inverse bind matrices of one skinned mesh, and
    `AnimationClip` the dense baked frames. Quaternions are `(x, y, z, w)`; matrices are row-major and transform column
    vectors, exactly like `Transform.matrix()`. Helpers: `quat_slerp`, `blend_poses`, `bake_clip`, `trs_matrices`.
