# Contributing to Buzz (Intel Mac fork)

This is a **best-effort** fork of [chidiwilliams/buzz](https://github.com/chidiwilliams/buzz)
focused on **Intel (x86_64) Mac** packaging. Tracking upstream is not guaranteed —
see [README.md](README.md) → **Scope & maintenance**.

Product/usage docs: [upstream documentation](https://chidiwilliams.github.io/buzz/).
For app bugs that are not Intel-specific, prefer reporting upstream when possible.

## Issues

Open issues on **this** repository: https://github.com/webgkv/buzz/issues

Please include:

- Buzz version / release tag (e.g. `v1.4.5-intel`)
- macOS version and CPU (Intel)
- Steps to reproduce, model type/size, backend
- Logs from `~/Library/Logs/Buzz`

**First launch** can be slow: the app may install plugin dependencies (e.g. DeepFilterNet)
into `~/Library/Caches/Buzz/` — same behavior as upstream. Later launches are faster.

## Internationalization

Same as upstream:

1. `make translation_po locale=[locale]` (e.g. `en_US`)
2. Edit `.po` under `locale/[locale]/LC_MESSAGES`
3. `make translation_mo` and test
4. Open a pull request here (or upstream, if the string change belongs there)

## Running from source

### Intel Mac (x86_64) — primary path for this fork

PyPI has no current `torch` wheels for darwin/x86_64. Use **pixi + conda-forge**:

```bash
git clone --recursive https://github.com/webgkv/buzz.git
cd buzz
# install pixi (https://pixi.sh) and uv if needed
pixi install
pixi run sync
pixi run make buzz/whisper_cpp
pixi run buzz
```

Unsigned `.dmg`:

```bash
pixi run bundle-unsigned   # → dist/
```

`KMP_DUPLICATE_LIB_OK` is set automatically on Intel Mac so Faster Whisper works
with torch without manual environment variables.

### Apple Silicon Mac

Prefer [upstream binaries](https://github.com/chidiwilliams/buzz). From this tree
(when PyPI torch resolves):

```bash
git clone --recursive https://github.com/webgkv/buzz.git
cd buzz
# uv: https://docs.astral.sh/uv/
brew install ffmpeg   # if needed
uv sync
uv run make buzz/whisper_cpp
uv run buzz
```

### Linux (Ubuntu)

Prefer [upstream](https://github.com/chidiwilliams/buzz) Flatpak/Snap/AppImage for
binaries. From this source:

```bash
git clone --recursive https://github.com/webgkv/buzz.git
cd buzz
curl -LsSf https://astral.sh/uv/install.sh | sh
sudo apt-get install --no-install-recommends libyaml-dev libtbb-dev \
  libxkbcommon-x11-0 libxcb-icccm4 libxcb-image0 libxcb-keysyms1 libxcb-randr0 \
  libxcb-render-util0 libxcb-xinerama0 libxcb-shape0 libxcb-cursor0 \
  libportaudio2 gettext libpulse0 ffmpeg
# Ubuntu < 24.04: sudo apt-get install --no-install-recommends libegl1-mesa
uv sync
uv run buzz
```

Faster Whisper GPU / Vulkan: see [upstream CONTRIBUTING](https://github.com/chidiwilliams/buzz/blob/main/CONTRIBUTING.md).

### Windows

Prefer [upstream](https://github.com/chidiwilliams/buzz) installers. Building from
this source follows the same steps as upstream (Git, Python, Chocolatey, CMake,
VS Build Tools, Vulkan, uv) — see
[upstream CONTRIBUTING → Windows](https://github.com/chidiwilliams/buzz/blob/main/CONTRIBUTING.md#windows),
cloning `https://github.com/webgkv/buzz.git` instead.

## Pull requests

- Intel packaging / pixi / PyInstaller fixes belong in this fork
- General Buzz features and non-Intel bugfixes are usually better upstream
- Keep changes focused; say if something is fork-only vs intended for upstream merge
