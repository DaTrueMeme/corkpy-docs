---
icon: lucide/volume-2
---

# 3D audio mixer

The `Mixer` is **one object that owns every sound in the game**. All per-sound state lives in numpy arrays (one slot per
playing sound), so what must happen every frame (distance falloff, panning, doppler, voice selection) is a handful of
vectorised operations over *all* sounds, not a Python loop.

```python
from corkpy.audio import Mixer

mixer = Mixer()                                         # opens the sound card; one Mixer per game
boom = mixer.load("boom.wav", min_distance=2, max_distance=80)

# anywhere, any time
src = mixer.play(boom, position=(5, 0, -3))             # plays at that spot
mixer.play("ui_click.wav")                              # no position = plain 2D sound
wind = mixer.play("wind.ogg", position=(0, 20, 0), loop=True, group="ambience", max_distance=120)

# change anything while it plays
src.position = (6, 0, -3); src.volume = 0.5; src.pitch = 1.2; src.max_distance = 30
wind.stop(fade=2.0)

# once per frame, instead of touching sounds one by one
mixer.update(dt, camera)                                # moves the listener, updates EVERY sound

mixer.volume = 0.8                                      # master
mixer.group("music").volume = 0.4                       # per category
mixer.close()                                           # at exit (also runs automatically via atexit)
```

The mixer is also a context manager: `with Mixer() as mixer: ...`.

## What `update()` does

For every sound at once: **distance falloff** (inverse, linear or exponential, silent beyond `max_distance`),
**left/right panning**, **doppler** shift from movement (measured automatically, or give `.velocity`), volume **fades**,
and the choice of **which sounds are actually mixed**.

Only the `max_voices` loudest are mixed (priority can tip the balance); the rest are **virtual**: they keep their place
in time but cost nothing, and switch on by themselves when they come within hearing range. So thousands of sounds can
exist, only the audible ones cost CPU.

```python
mixer.update(dt=None, camera=None)    # dt defaults to the wall-clock time since the last call
```

It also fires `on_finish` callbacks on your thread.

## Listening distance

| Setting | Meaning |
| --- | --- |
| `min_distance` | Full volume inside it |
| `max_distance` | The listen distance: silence beyond it (it fades out over the **last 10%**, so there is no pop) |
| `rolloff`, `model` | Shape the curve in between. `model` is `"inverse"` (natural, 1/distance), `"linear"` or `"exponential"` |

`0 < min_distance < max_distance` is required (otherwise `ValueError`).

## Constructor

```python
Mixer(sample_rate=48000, max_voices=64, max_sources=2048, block_size=512,
      backend="auto", device=None, master_volume=1.0)
```

| Parameter | Meaning |
| --- | --- |
| `sample_rate` | Output rate (the device's rate is used if it refuses this one) |
| `max_voices` | Sounds actually mixed at once (the loudest win). 64 is plenty for stereo |
| `max_sources` | Sounds that can exist at once (playing + virtual). When full, the **quietest** is replaced, unless it has higher priority than the new sound, in which case the new sound is dropped and `play()` returns a dead `Source` |
| `block_size` | Audio block in frames. Smaller is lower latency, larger is safer (512 is about 11 ms at 48 kHz) |
| `backend` | `"auto"`, `"sounddevice"`, `"pygame"` or `"none"` |
| `device` | Output device (sounddevice) |

### Backends

| Backend | Notes |
| --- | --- |
| `sounddevice` | PortAudio callback stream (`pip install "corkpy[audio]"`). Lowest latency; **preferred** |
| `pygame` | Feeds `pygame.mixer` from a small thread. Higher latency (about 2 to 3 blocks) but Pygame is already a dependency |
| `none` | No output. Pull samples yourself with `mixer.render(frames)` (tests, offline rendering, headless servers) |

`"auto"` tries them in that order; if none works it warns and continues silently, so the game never crashes for lack of a
sound card. Forcing a backend that fails raises.

```python
mixer = Mixer(backend="none")
samples = mixer.render(512)           # float32 array of shape (512, 2)
```

### Mixer-wide settings

Plain attributes, change any time:

| Attribute | Default | Meaning |
| --- | --- | --- |
| `volume` | `1.0` | Master volume |
| `speed_of_sound` | `343.0` | World units per second (for doppler) |
| `doppler_factor` | `1.0` | `0` disables doppler |
| `doppler_smoothing` | `30.0` | Per second: how quickly pitch follows the doppler shift |
| `cull_threshold` | `1e-3` | Gain below which a sound is not mixed (about -60 dB) |
| `default_min_distance`, `default_max_distance`, `default_rolloff`, `default_model` | | Used when neither `play()` nor the asset's defaults say otherwise |
| `paused` | `False` | `pause()` / `resume()`: pauses everything with a few ms fade; sounds freeze but the listener keeps working |
| `stats` | | `{"sources": n, "mixed": n, "virtual": n}` as of the last update |

## Loading sounds

```python
asset = mixer.load("boom.wav", min_distance=2, max_distance=80, group="sfx")
```

`load()` decodes a whole file into the **sample bank** and returns a `SoundAsset`. Loading the same path twice returns
the same asset. Keyword settings become the asset's **defaults**: `volume`, `pitch`, `loop`, `min_distance`,
`max_distance`, `rolloff`, `model`, `priority`, `group`, `doppler`, `spatial`. They stay editable:
`asset.defaults["max_distance"] = 60`.

| Format | Decoder |
| --- | --- |
| WAV (PCM 8/16/24/32-bit and float) | Built in, no dependencies |
| ogg, flac, mp3, ... | `soundfile` if installed, otherwise Pygame's decoder |

Samples are float32; files with more than two channels keep their first two. Procedural audio:

```python
t = np.linspace(0, 1, 48000, endpoint=False)
beep = mixer.from_array(np.sin(2 * np.pi * 440 * t).astype("f4"), 48000, "beep")   # (n,) mono or (n, 2) stereo
```

`mixer.unload(asset)` stops every sound using it and frees the memory. `asset.duration`, `asset.stereo`, `asset.sample_rate`
and `asset.play(position, **kw)` are available.

!!! warning "Whole files are decoded into memory"

    That is right for effects and ambience. For long music tracks that you don't need in 3D,
    `pygame.mixer.music` is still the better tool because it **streams**.

## Playing

```python
mixer.play(sound, position=None, *, volume=None, pitch=None, loop=None, spatial=None,
           min_distance=None, max_distance=None, rolloff=None, model=None, priority=None, group=None,
           pan=None, doppler=None, velocity=None, paused=False, start=0.0, fade_in=0.0,
           follow=None, offset=None, on_finish=None)
```

`sound` is a `SoundAsset` or a path (loaded and cached on first use). Anything left out falls back to the asset's
defaults, then to the mixer's.

| Parameter | Meaning |
| --- | --- |
| `position` | World position. `None` is a plain **2D** sound (UI, music) unless `spatial=True` |
| `volume`, `pitch` | `1.0` = unchanged. `pitch` 2.0 is an octave up and twice as fast |
| `loop` | Repeat forever |
| `priority` | `-8..8`; each `+1` counts as **6 dB louder** when the mixer chooses what to mix |
| `group` | Name of a volume group |
| `pan` | Stereo position of 2D sounds (`-1` to `1`) |
| `doppler` | Doppler strength (`0` off) |
| `velocity` | Explicit velocity for doppler (default: measured from movement) |
| `paused`, `start`, `fade_in` | Start paused / start offset in seconds / fade up over seconds |
| `follow`, `offset` | A `Node` to stay attached to (`offset` is in that node's local space) |
| `on_finish` | `callable(source)` called from `update()` when it ends on its own |

Returns a **`Source`**.

## Source

A `Source` is a cheap **handle onto the mixer's arrays**. Change anything at any time and the next `update()` picks it up.
When the sound finishes, is stopped, or is stolen because the mixer ran out of slots, the handle goes **dead**:
`src.alive` is `False`, reads return the last values and writes are ignored, so you never need to check whether a sound
is still alive.

| Property | Meaning |
| --- | --- |
| `volume`, `pitch` (0.01 to 32), `rolloff`, `priority`, `pan`, `doppler` | Settings |
| `spatial` | `False` makes it a plain 2D sound |
| `loop`, `paused` | Switch at any time |
| `position` | World position; `teleport(pos)` moves without a doppler effect |
| `velocity` | For doppler; assign a vector to override, `None` to return to measuring |
| `min_distance`, `max_distance`, `set_range(min, max)`, `model`, `group` | Range and falloff |
| `time` | Playback position in seconds (assignable: seek); `duration` |
| `alive`, `playing`, `audible` | State. `audible` is `False` for **virtual** sounds (too quiet, too far, or beyond `max_voices`) |
| `loudness`, `distance` | As of the last `update()` |
| `on_finish` | Callback |

| Method | Description |
| --- | --- |
| `pause()`, `resume()` | |
| `stop(fade=0.0)` | Stop, optionally fading out first |
| `fade_to(volume, seconds, stop=False)` | Ramp the volume (composes with `.volume`); `stop=True` stops at the end |
| `follow(node, offset=None)` | Keep the sound at a Node's world position. One `world_matrix()` per followed sound per update; for thousands of sounds use `mixer.set_positions()`. `follow(None)` stops |

```python
engine = mixer.play("engine.wav", loop=True, follow=car, offset=(0, 0.5, 1.5), max_distance=50)
engine.pitch = 0.8 + rpm / 6000
```

### Bulk operations

```python
mixer.set_positions(sources, positions)     # positions: (n, 3) array matching sources; one vectorised write
mixer.stop_all(group=None, fade=0.0)        # everything, or one group
```

## Groups

A **volume bus** for a category of sounds. `mixer.group(name)` gets (or creates) one; at most 64 groups.

```python
mixer.group("music").volume = 0.4
mixer.group("sfx").stop(fade=0.5)
mixer.play("theme.wav", group="music")
```

`Group.volume` and `Group.stop(fade)`.

## The listener

The ears: a position and an orientation. Normally you just pass the camera to `mixer.update()`, but you can set it by
hand or let it follow something:

```python
mixer.listener.set(position=(0, 1.7, 0), forward=(0, 0, -1))
mixer.listener.follow(camera)            # a Camera or a Node; then mixer.update() needs no camera argument
mixer.listener.velocity = (0, 0, 5)      # optional; measured from movement by default
mixer.listener.teleport((100, 0, 0))     # jump without a doppler whoosh
```

For a `Node`, **-Z is forward** and +Y is up.

## Threading

`update()`, `play()` and all `Source` setters are meant for **your game thread**; the backend's thread calls `render()`.
They share one lock held only for the few vectorised operations each performs. `on_finish` callbacks run on your thread,
inside `update()`.

## Debugging

```python
mixer.draw_debug(dbg, ranges=True, labels=False, limit=256)   # call every frame
```

Draws a dot per spatial sound (**green** = mixed, **grey** = virtual), and with `ranges=True` the `min_distance` (solid) and
`max_distance` (faint) circles, plus a HUD line of mixed/total sources. See the [debug overlay](../debug/debug-overlay.md).

!!! tip "Footsteps"

    ```python
    if ctl.grounded and stepped:
        mixer.play(step_sounds[surface_type(ctl.ground_node)], position=ctl.feet,
                   pitch=random.uniform(0.9, 1.1), volume=0.6, group="sfx")
    ```
