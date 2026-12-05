---
icon: lucide/download
---

# Installation

## Requirements

| Requirement | Version |
| --- | --- |
| Python | 3.10 or newer |
| OpenGL | **3.3 core profile** or newer |
| Operating system | Windows, macOS and Linux (anything Pygame and ModernGL run on) |

## Install

```sh
pip install corkpy
```

This installs the required dependencies:

| Package | Why corkpy needs it |
| --- | --- |
| [`pygame-ce`](https://pyga.me/) `>=2.1.3` | Window, input, image loading, fonts and the fallback audio output |
| [`moderngl`](https://github.com/moderngl/moderngl) `>=5.8` | All OpenGL access |
| `numpy` | Every vector, matrix and per-frame batch operation in the engine |
| `pysdl3` | The SDL3 gamepad layer behind [`Controller`](../input/controller.md) |

!!! warning "pygame-ce, not pygame"

    corkpy depends on **pygame-ce** (the community edition). Having the original `pygame` installed in the same
    environment can cause import conflicts. If you see odd Pygame errors, reinstall cleanly:

    ```sh
    pip uninstall pygame
    pip install --force-reinstall pygame-ce
    ```

## Optional extras

Some features need extra packages. They are optional and corkpy falls back gracefully without them.

=== ":lucide-volume-2: audio"

    ```sh
    pip install "corkpy[audio]"
    ```

    Installs `soundfile` and `sounddevice`.

    - `sounddevice` (PortAudio) gives the lowest-latency output for the [`Mixer`](../audio/mixer.md).
      Without it the mixer uses `pygame.mixer`.
    - `soundfile` decodes **ogg, flac, mp3 and more**. Without it WAV files still load (the decoder is built in),
      and other formats go through Pygame's decoder.

=== ":lucide-image: images"

    ```sh
    pip install "corkpy[images]"
    ```

    Installs `pillow`, which is required for **animated GIF textures**
    (see [Materials](../rendering/materials.md#animated-textures)). Without it a GIF shows only its first frame
    and a one-time warning is printed.

=== ":lucide-package-plus: everything"

    ```sh
    pip install "corkpy[audio,images]"
    ```

## Verify the install

```python
import corkpy
print(corkpy.__version__)   # 0.1.0
```

To check that your machine can open an OpenGL 3.3 context, run the [Quickstart](quickstart.md).

## Using a virtual environment

A virtual environment is recommended:

=== "Windows"

    ```powershell
    python -m venv .venv
    .venv\Scripts\activate
    pip install corkpy
    ```

=== "macOS / Linux"

    ```sh
    python3 -m venv .venv
    source .venv/bin/activate
    pip install corkpy
    ```

## Troubleshooting

??? question "A black window, or `cannot detect OpenGL version`"

    Your window must be created with the `pygame.OPENGL` flag **before** you create the `CorkRenderer`:

    ```python
    screen = pygame.display.set_mode((1280, 720), pygame.OPENGL | pygame.DOUBLEBUF)
    ```

    On Linux inside a VM or over a remote desktop, OpenGL 3.3 may not be available. Try a Mesa software driver
    (`LIBGL_ALWAYS_SOFTWARE=1`) to confirm.

??? question "`corkpy.audio: no audio output available`"

    No audio backend could start. Install `sounddevice` (`pip install "corkpy[audio]"`) or make sure
    `pygame.mixer` can open a device. Use `Mixer(backend="none")` on headless machines and in tests.

??? question "Animated GIFs only show their first frame"

    Install Pillow: `pip install "corkpy[images]"`.

??? question "Shadows look blocky or use too much video memory"

    See [shadow cost and quality](../rendering/lighting.md#cost-and-quality).
