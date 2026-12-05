---
icon: lucide/gamepad-2
---

# Gamepad controller

`Controller` is a drop-in **SDL3 gamepad** class (via `pysdl3`) for Pygame projects.

```python
from corkpy.core.controller import Controller, Btn, Axis

ctrl = Controller()         # auto-connects the first gamepad found
ctrl.init()                 # once, before the game loop

# every frame
ctrl.update()               # must be called every frame, before reading input

if ctrl.pressed(Btn.A):  jump()
if ctrl.held(Btn.LB):    aim()
if ctrl.released(Btn.B): release()

vx, vy = ctrl.left_stick()
look_x, look_y = ctrl.right_stick()
throttle = ctrl.axis(Axis.RT)        # 0.0 to 1.0

ctrl.quit()                 # on exit
```

## Constructor

```python
Controller(deadzone=0.08, trigger_threshold=0.12, on_connect=None, on_disconnect=None)
```

| Parameter | Meaning |
| --- | --- |
| `deadzone` | Stick deadzone `0..1`: values inside it read as `0.0` |
| `trigger_threshold` | Triggers above this count as a digital press for `trigger_pressed()` |
| `on_connect` | `callable(name)` when a gamepad connects |
| `on_disconnect` | `callable()` when the active gamepad disconnects |

If the active pad is unplugged, another connected pad is used as a fallback.

## Buttons (`Btn`)

`A`, `B`, `X`, `Y` (south, east, west, north), `LB`, `RB`, `LS`, `RS` (stick clicks), `START`, `BACK`, `GUIDE`,
`DPAD_U`, `DPAD_D`, `DPAD_L`, `DPAD_R`.

| Method | True when |
| --- | --- |
| `pressed(btn)` | Only on the frame the button was first pressed |
| `held(btn)` | Every frame it is down |
| `released(btn)` | Only on the frame it was released |
| `any_pressed(*btns)` | Any of them was pressed this frame |
| `all_held(*btns)` | All are held (combos) |

## Axes (`Axis`)

`LX`, `LY`, `RX`, `RY` (sticks, `-1.0` to `+1.0`), `LT`, `RT` (triggers, `0.0` to `1.0`).

| Method | Returns |
| --- | --- |
| `axis(ax)` | The current value (deadzone applied to sticks) |
| `left_stick()`, `right_stick()` | `(x, y)` |
| `left_trigger()`, `right_trigger()` | `0..1` |
| `trigger_pressed(ax)` | `True` when a trigger is above `trigger_threshold` |

## Info

`ctrl.connected` (bool), `ctrl.name` (device name), and a readable `repr(ctrl)` for debugging.

## Rumble

`rumble(low, high, duration_ms)` and `rumble_once(low, high)` exist, and `stop_rumble()` stops any active rumble.

!!! warning "Rumble is currently disabled in 0.1.0"

    `rumble()` and `rumble_once()` currently return immediately and do nothing. `stop_rumble()` works.

## Using it with the engine

```python
wish = (ctrl.axis(Axis.LX), ctrl.axis(Axis.LY))            # stick Y is negative when pushed up
ctl.update(dt, wish=wish_from_yaw(camera.yaw, forward=-wish[1], right=wish[0]),
           jump=ctrl.pressed(Btn.A))
camera.look(-ctrl.axis(Axis.RX) * 3 * dt, -ctrl.axis(Axis.RY) * 3 * dt)
```

!!! note "SDL lifecycle"

    `init()` initialises SDL's gamepad subsystem and `quit()` calls `SDL_Quit()`, so call `quit()` only when the program is
    exiting. `update()` polls SDL events for gamepads; your normal Pygame event loop is separate.
